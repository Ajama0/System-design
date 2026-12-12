# B4: Chat and messaging

> ← [B3, News feed](b03-news-feed.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md) · [B5, Notification system](b05-notifications.md) →

## Requirements

- **Functional:** 1:1 and group chats; send and receive in real time; message history; delivered and read receipts; online presence; offline users get messages later (plus a push notification).
- **Non-functional:** delivery p99 < 500 ms for online users; messages never lost once acknowledged; ordered within a conversation; very high write volume; 99.99% availability.

## Estimates

```
DAU 500M, 40 messages/day → 20B/day ≈ 200,000/s average, ~1M/s peak
Concurrent connections: ~100M+ → at ~100k per gateway server, 1,000+ gateways
Storage: 20B × ~200 B ≈ 4 TB/day
```

## High-level design

```mermaid
flowchart LR
    A["Sender"] <-->|"WebSocket"| G1["Gateway 1"]
    B["Recipient"] <-->|"WebSocket"| G2["Gateway 2"]
    G1 --> MS["Message service"]
    MS --> DB[("Messages<br/>Cassandra: conversation_id, seq")]
    MS --> K["Kafka<br/>key = conversation_id"]
    K --> DLV["Delivery workers"]
    DLV --> REG["Connection registry<br/>(Redis: user → gateway)"]
    DLV --> G2
    DLV --> PUSH["Push notifications<br/>(APNs / FCM)"]
```

## Deep dive 1: send path and delivery guarantees

1. The client sends the message with a **client-generated message ID** (for idempotent retries) over its WebSocket.
2. The message service assigns a **per-conversation sequence number**, persists it, and only then **acknowledges** to the sender (one tick).
3. It publishes to Kafka keyed by conversation ID (ordered per conversation).
4. Delivery workers look up each recipient's gateway in the registry and push. The recipient's client acknowledges receipt (two ticks).
5. Offline recipients get a push notification and fetch missed messages on reconnect by asking for everything after their last seen sequence number.

The WebSocket is a delivery optimisation; the database is the source of truth. Retries are safe because the message ID is deduplicated.

## Deep dive 2: storage and ordering

- Cassandra/ScyllaDB with `PRIMARY KEY ((conversation_id, bucket), seq)`: writes are appends, reads are "latest N in a conversation". Time buckets stop huge group chats from creating unbounded partitions.
- Ordering comes from the per-conversation sequence (one writer per conversation, e.g. the Kafka partition owner or a counter), not from client clocks.

## Deep dive 3: groups and presence

- Small groups: fan out on write to each member's delivery queue. Very large groups or channels: store once and let members pull, like the celebrity case.
- Presence: gateways send heartbeats to Redis with a short TTL. Broadcast presence changes only to contacts who are online and viewing, and batch or debounce them, because presence updates are far more frequent than messages.

## What a senior adds

- End-to-end encryption changes the server's role: it routes opaque ciphertext, and features like server-side search disappear.
- Gateway deploys: drain connections gradually with jittered client reconnects to avoid a stampede.
- Multi-device: each device has its own delivery cursor.

## Data model

```text
messages_by_conversation   (Cassandra/ScyllaDB)
  PRIMARY KEY ((conversation_id, bucket), seq)  → sender_id, client_msg_id, body/ciphertext, sent_at

conversation_members       (conversation_id → user_id, role, joined_at, last_read_seq)
user_conversations         ((user_id), last_activity DESC, conversation_id)  → inbox ordering
device_cursors             (user_id, device_id → last_delivered_seq per conversation)
dedup                      (conversation_id, client_msg_id) → seq   (idempotent sends)
connection registry        (Redis: user_id/device_id → gateway_id, TTL 60 s)
```

## Send and receive flow

```mermaid
sequenceDiagram
    participant S as Sender device
    participant G1 as Gateway (sender)
    participant M as Message service
    participant DB as Message store
    participant K as Kafka (key = conversation)
    participant D as Delivery worker
    participant G2 as Gateway (recipient)
    participant R as Recipient device
    S->>G1: send {client_msg_id, conversation, body}
    G1->>M: forward
    M->>DB: dedup check + assign seq + persist
    M-->>S: ack (seq) ✓
    M->>K: MessageStored
    K->>D: consume
    D->>G2: push to recipient's gateway (from registry)
    G2->>R: deliver
    R-->>G2: delivered ack → update cursor ✓✓
```

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Sender's connection drops before ack | Client unsure if sent | Client retries with the same `client_msg_id`; dedup returns the existing seq |
| Recipient offline | No socket | Push notification; fetch after last seq on reconnect |
| Gateway crashes | Many clients disconnect | Jittered reconnect; registry entries expire; replay from cursors |
| Message store partition slow | Sends delayed | Retries with timeouts; per-conversation ordering preserved by seq |
| Huge group (100k members) | Fan-out storm | Store once, members pull; push only to online members of active channels |
| Presence storms | Too many updates | Debounce, batch, only to interested online contacts |

## Scaling to 10×

- Gateways scale horizontally; capacity planning by connections and messages per second per node.
- Message store scales by adding nodes (partitioned by conversation and bucket).
- Kafka partitions by conversation; over-provisioned so ordering per conversation is preserved.
- Multi-region: users connect to the nearest region; each conversation has a home region for sequencing, with cross-region delivery.

## Interviewer follow-ups

1. **"How do you guarantee order?"** → A per-conversation sequence assigned at one place (the conversation's partition owner), not client clocks.
2. **"How do you avoid duplicate messages on retry?"** → Client-generated message IDs deduplicated per conversation.
3. **"What about read receipts in a 500-person group?"** → Store per-member last-read seq; aggregate counts lazily; don't broadcast every receipt.
4. **"End-to-end encryption?"** → The server stores and routes ciphertext; keys live on devices; features like server-side search disappear.

---

## Defend it

> "Clients hold WebSockets to a gateway tier, with a Redis registry mapping users to gateways. A message is persisted with a per-conversation sequence number before it's acknowledged, then routed through Kafka keyed by conversation to the recipient's gateway, or to push notifications if they're offline. Client-generated message IDs make retries idempotent, and reconnecting clients fetch everything after their last sequence number, so nothing is lost even if a socket drops."

---

## Check yourself

<details>
<summary>1. Why acknowledge to the sender only after persisting?</summary>

The tick means "we have it and won't lose it". Acknowledging before persistence would let a crash lose a message the user believes was sent.
</details>

<details>
<summary>2. Why bucket the Cassandra partition key by time for chat?</summary>

Busy group conversations would otherwise create unbounded partitions that hurt reads, compaction and repairs. Buckets (e.g. per day) bound partition size.
</details>

<details>
<summary>3. How does a phone that was offline for a day catch up?</summary>

It sends its last delivered sequence per conversation; the server returns everything after it from the message store, paginated, and the device acknowledges as it receives.
</details>

---

## Recap

- Persist with a per-conversation sequence before acking; push is an optimisation.
- Client message IDs make retries idempotent; cursors make catch-up exact.
- Gateways plus a registry route messages; Kafka keyed by conversation preserves order.
- Large groups pull instead of push; presence is debounced.

---

**Next: [B5, Notification system](b05-notifications.md)**
