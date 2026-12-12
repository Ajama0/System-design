# A7: Kafka internals

> ← [A6, Consistent hashing and rebalancing](a06-consistent-hashing.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A8, Redis internals](a08-redis-internals.md) →

## What you'll learn

- How Kafka stores data: partitions, segments, offsets, retention and compaction, and why it's so fast
- Replication: leaders, followers, the ISR, high watermark, and exactly when a write is durable
- Producers: partitioning, batching, `acks`, idempotence and ordering under retries
- Consumers: groups, offsets, rebalancing protocols, and the poll loop pitfalls
- Exactly-once semantics: what Kafka transactions actually guarantee and where they stop
- Operational realities: KRaft, partition counts, lag, and multi-cluster setups

---

## Why interviewers ask

Kafka appears in most senior designs, so interviewers check whether you understand it beyond "a queue": what `acks=all` really means, why adding partitions breaks ordering, what happens to in-flight messages during a rebalance, and why exactly-once doesn't cover your database writes.

---

## Storage: the log

A **topic** is split into **partitions**. Each partition is an ordered, append-only log stored on a broker's disk as a sequence of **segment** files:

```text
orders-3/
  00000000000000000000.log     ← segment: messages with offsets 0 ... 1,048,575
  00000000000000000000.index   ← sparse offset → file position index
  00000000000000000000.timeindex
  00000000000001048576.log     ← active segment (being appended)
  ...
```

- Each message gets a sequential **offset** within its partition.
- Writes append to the active segment; segments roll over by size or time.
- Reads seek by offset using the sparse index, then read sequentially.

**Why it's fast:**
- **Sequential I/O** for both writes and most reads, which disks (and SSDs) handle far better than random I/O.
- The **OS page cache** serves recent data from memory; Kafka doesn't maintain its own cache.
- **Zero-copy** transfer (`sendfile`) from page cache to network socket for consumers.
- **Batching and compression** end to end: producers send batches, brokers store them as batches, consumers fetch batches.

**Retention:**
- **Delete policy:** remove whole segments older than `retention.ms` or beyond `retention.bytes`.
- **Compact policy:** keep at least the **latest value per key**, removing older values for the same key (a value of `null`, a **tombstone**, deletes the key after a grace period). A compacted topic is a durable changelog: perfect for "current state of every entity", CDC tables and Kafka Streams state stores.
- **Tiered storage** offloads old segments to object storage, making long retention affordable.

## Replication and durability

Each partition has one **leader** and several **followers** on other brokers (replication factor, typically 3, spread across AZs with rack awareness).

```mermaid
flowchart LR
    P["Producer"] -->|"acks=all"| L["Leader (broker 1)<br/>offsets 0..1050"]
    L --> F1["Follower (broker 2)<br/>fetched to 1050"]
    L --> F2["Follower (broker 3)<br/>fetched to 1031"]
    C["Consumer"] -->|"reads up to the high watermark"| L
```

- Followers **fetch** from the leader, like consumers do.
- The **ISR (in-sync replicas)** is the set of replicas caught up within `replica.lag.time.max.ms` (default 30 s). Lagging followers drop out of the ISR and rejoin when caught up.
- The **high watermark** is the highest offset replicated to all ISR members. Consumers can only read up to it, so they never see data that could be lost in a leader failover.

**When is a write durable?** It depends on the producer's `acks` and the topic's `min.insync.replicas`:

| `acks` | Leader responds when | Risk |
|---|---|---|
| `0` | Never waits | Messages lost silently on any failure |
| `1` | Leader wrote it locally | Lost if the leader dies before followers fetch it |
| `all` (`-1`) | All current ISR members have it | Safe, **if** the ISR is big enough |

**The trap:** with `acks=all`, if the ISR has shrunk to just the leader, "all ISR members" means one broker. That's why you set **`min.insync.replicas=2`** (with RF 3): if fewer than 2 replicas are in sync, the leader **rejects** writes with `NotEnoughReplicas` instead of silently accepting under-replicated data. Durability over availability, which is the right choice for important topics.

**Leader election:** when a leader fails, the controller picks a new leader from the ISR. `unclean.leader.election.enable=false` (default) forbids electing an out-of-sync replica, which would lose committed data; enabling it trades data loss for availability. **Leader epochs** fence stale leaders and let followers truncate divergent log tails correctly after a failover.

**Metadata and KRaft:** cluster metadata (topics, partitions, leaders, ISR) is managed by a Raft-based **controller quorum** (KRaft), stored as an internal metadata log. ZooKeeper has been removed in current Kafka versions. Controllers are typically 3 or 5 nodes.

## Producers

**Partitioning:**
- With a key: `murmur2(key) % numPartitions`. Same key, same partition, same order.
- Without a key: the default partitioner sticks to one partition per batch then moves on, for efficient batching (not strict round robin).
- Choose the key as the entity whose events must be ordered; the narrowest such key spreads load best.

**Batching:**
- `batch.size` (bytes per partition batch) and `linger.ms` (how long to wait to fill a batch). A few milliseconds of linger can multiply throughput.
- `compression.type` (lz4, zstd) per batch.
- This is the throughput/latency dial.

**Retries, ordering and idempotence:**
- Producers retry transient errors automatically (`delivery.timeout.ms` bounds the total time).
- Without idempotence, a retry after a lost acknowledgement **duplicates** the message, and with several in-flight batches a retried batch can land **after** a later one (reordering).
- **Idempotent producer** (`enable.idempotence=true`, the default in modern clients): each producer gets a **producer ID**, and each batch a **sequence number** per partition. The broker rejects duplicates and out-of-order sequences, so retries neither duplicate nor reorder, with up to 5 in-flight requests per connection.
- Idempotence is per producer session and per partition. It doesn't deduplicate across producer restarts or across your application retrying a `send()` itself.

## Consumers

**Groups and assignment:**
- Members of a **consumer group** divide the partitions; each partition is consumed by exactly one member.
- Parallelism is capped by the partition count.
- Different groups consume independently, each with its own offsets.

**Offsets:**
- Consumers commit offsets to the internal `__consumer_offsets` topic (itself compacted).
- **Commit after processing** for at-least-once; commit before for at-most-once.
- Auto-commit commits periodically in the background regardless of processing outcome, which can lose or duplicate messages around crashes. Production consumers usually commit explicitly.

**The poll loop:**
- `poll()` fetches a batch (`max.poll.records`). Heartbeats are sent from a background thread.
- If processing a batch takes longer than **`max.poll.interval.ms`** (default 5 minutes), the consumer is considered stuck, leaves the group, and its partitions are reassigned. Its uncommitted work gets processed again by another consumer.
- Fixes: smaller batches, faster processing, or pausing partitions while handing work to other threads (carefully, preserving per-key order).

**Rebalancing:**
- Triggered when members join, leave, crash (missed heartbeats, `session.timeout.ms`) or exceed the poll interval, or when partitions change.
- **Eager** rebalancing (older): everyone revokes all partitions, then gets a new assignment: a stop-the-world pause.
- **Cooperative incremental** rebalancing: only partitions that need to move are revoked, and others keep consuming.
- **Static membership** (`group.instance.id`): a consumer restarting within the session timeout gets its partitions back without a rebalance: great for rolling deploys.
- The newer consumer group protocol (KIP-848) moves assignment logic to the broker, making rebalances faster and less disruptive.
- During a rebalance, uncommitted in-flight work is redelivered to the new owner: one more reason consumers must be idempotent.

**Lag** = log end offset − committed offset, per partition. It's the key health metric for consumers, the backpressure signal, and the autoscaling input.

## Exactly-once semantics

Kafka **transactions** let a producer:
1. write to **multiple partitions** atomically, and
2. **commit consumer offsets** as part of the same transaction.

```text
consume from input  →  process  →  produce to output + commit input offsets   (one transaction)
```

- A `transactional.id` identifies the producer across restarts; a new instance with the same ID **fences** the old one (zombie fencing), so a paused old instance can't commit.
- Consumers reading with `isolation.level=read_committed` only see messages from committed transactions.
- Kafka Streams wraps this as `processing.guarantee=exactly_once_v2`.

**What it covers:** read-from-Kafka, process, write-to-Kafka pipelines.

**What it doesn't cover:** side effects outside Kafka. Writing to Postgres, calling an API or sending an email inside the processing step can still happen twice (the transaction aborts and the step is retried). For those:
- make the consumer **idempotent** (dedup by event ID in the same database transaction), or
- store the consumed **offset in the same database transaction** as the result, and seek to it on startup.

## Operational realities

**Partition count:**
- Determines max consumer parallelism and spreads load across brokers.
- More partitions cost more file handles, memory, replication traffic and longer leader elections; modern clusters handle many thousands, but don't create millions.
- **Adding partitions changes `hash(key) % partitions`**, so keys move to new partitions; ordering between old and new events for the same key isn't guaranteed during the transition. Over-provision for the topic's lifetime, or migrate to a new topic deliberately.

**Hot partitions:** one key with huge volume overloads one partition and one consumer. Use a narrower key if ordering allows, or split the key with a suffix when per-key order doesn't matter.

**Multi-cluster and multi-region:**
- A cluster usually lives in one region (stretched clusters across regions suffer from latency).
- **MirrorMaker 2** or similar tools replicate topics between clusters asynchronously, with offset translation for consumer failover.

**Monitoring:** under-replicated partitions, offline partitions, ISR shrink/expand rate, request latency, consumer lag per group, and disk usage.

---

## What it means for your design

- Ordering exists **per partition**: key by the entity that needs it, and over-provision partitions.
- For important topics: RF 3 across AZs, `min.insync.replicas=2`, `acks=all`, idempotent producers, unclean election disabled.
- Consumers: explicit commits after processing, idempotent handlers, bounded processing per poll, cooperative rebalancing and static membership.
- Exactly-once stops at Kafka's boundary; idempotency covers the rest.
- Use compacted topics for current-state changelogs, tiered storage for long retention.

---

## In Spring Boot

```yaml
spring:
  kafka:
    bootstrap-servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
    producer:
      acks: all
      properties:
        enable.idempotence: true
        linger.ms: 5
        compression.type: zstd
        delivery.timeout.ms: 120000
    consumer:
      enable-auto-commit: false
      properties:
        isolation.level: read_committed
        max.poll.records: 200
        max.poll.interval.ms: 300000
        partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor
        group.instance.id: ${HOSTNAME}          # static membership for smooth rolling deploys
    listener:
      ack-mode: record
```

Creating a topic with durable settings:

```java
@Bean
NewTopic orders() {
    return TopicBuilder.name("orders")
            .partitions(48)
            .replicas(3)
            .config(TopicConfig.MIN_IN_SYNC_REPLICAS_CONFIG, "2")
            .config(TopicConfig.UNCLEAN_LEADER_ELECTION_ENABLE_CONFIG, "false")
            .build();
}
```

A consume-process-produce step with Kafka transactions (exactly-once within Kafka):

```yaml
spring:
  kafka:
    producer:
      transaction-id-prefix: enricher-   # enables transactions; the container commits offsets in the transaction
```

```java
@KafkaListener(topics = "orders-raw", groupId = "enricher")
public void enrich(OrderRaw raw) {
    kafka.send("orders-enriched", raw.orderId(), enrich(raw));   // sent and offset committed atomically
}
```

---

## Defend it

> "Events are keyed by order ID so each order's events land in one partition and stay ordered, with 48 partitions for parallelism and headroom, because adding partitions later remaps keys. Topics use replication factor 3 across AZs with min.insync.replicas of 2, producers use acks=all and idempotence, and unclean leader election is off, so an acknowledged event survives a broker loss and retries don't duplicate or reorder it. Consumers commit after processing with cooperative rebalancing and static membership, and they deduplicate by event ID, because Kafka's exactly-once only covers writes back into Kafka, not our database."

---

## Check yourself

<details>
<summary>1. With `acks=all` and RF 3, can an acknowledged write still be lost? How do you prevent it?</summary>

Yes, if the ISR has shrunk to just the leader: "all ISR" is then one broker, and losing it loses the write. Set `min.insync.replicas=2` so writes are rejected when fewer than two replicas are in sync.
</details>

<details>
<summary>2. What does the high watermark protect consumers from?</summary>

Reading messages that aren't yet replicated to all in-sync replicas, which could disappear if the leader failed and a follower without them became leader.
</details>

<details>
<summary>3. How does the idempotent producer prevent duplicates and reordering?</summary>

Each producer has an ID and each batch a per-partition sequence number; the broker rejects batches with duplicate or out-of-order sequence numbers, so retries can't duplicate or reorder within a partition.
</details>

<details>
<summary>4. A consumer's processing sometimes takes 8 minutes per batch. What goes wrong?</summary>

It exceeds `max.poll.interval.ms` (default 5 minutes), so it's kicked from the group and its partitions are reassigned; its uncommitted work is redelivered, causing duplicates and repeated rebalances. Reduce batch size, speed up processing, or restructure the work.
</details>

<details>
<summary>5. Why doesn't Kafka's exactly-once guarantee prevent duplicate rows in Postgres?</summary>

Transactions make Kafka writes and offset commits atomic, but a database write inside processing isn't part of the Kafka transaction; if the transaction aborts and the step retries, the database write happens again. Make the consumer idempotent or store offsets in the same database transaction.
</details>

<details>
<summary>6. What's a compacted topic useful for?</summary>

Keeping the latest value per key indefinitely: a durable changelog of current state, used for CDC tables, entity snapshots, configuration, and stream-processing state stores.
</details>

---

## Recap

- Partitions are append-only segmented logs; sequential I/O, page cache, zero-copy and batching make Kafka fast.
- Durability: RF 3, ISR, high watermark, `acks=all` with `min.insync.replicas=2`, no unclean election; KRaft manages metadata.
- Producers: key for ordering, batch for throughput, idempotence for safe retries.
- Consumers: groups cap parallelism at partition count; commit after processing; mind the poll interval; prefer cooperative rebalancing and static membership.
- Exactly-once covers Kafka-to-Kafka; idempotency covers everything else.

---

**Next: [A8, Redis internals](a08-redis-internals.md)**
