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

## Defend it

> "Clients hold WebSockets to a gateway tier, with a Redis registry mapping users to gateways. A message is persisted with a per-conversation sequence number before it's acknowledged, then routed through Kafka keyed by conversation to the recipient's gateway, or to push notifications if they're offline. Client-generated message IDs make retries idempotent, and reconnecting clients fetch everything after their last sequence number, so nothing is lost even if a socket drops."

---

**Next: [B5, Notification system](b05-notifications.md)**
