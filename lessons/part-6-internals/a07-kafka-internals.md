# A7: Kafka internals

> ← [A6, Consistent hashing and rebalancing](a06-consistent-hashing.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A8, Redis internals](a08-redis-internals.md) →

## Why interviewers ask

Kafka appears in most senior designs. Expect questions on durability, ordering, rebalancing and what "exactly once" really means.

## Storage

- A **partition** is an append-only log split into **segment** files on disk. Messages get sequential **offsets**.
- Writes are sequential appends, and reads are mostly sequential, served from the OS page cache with zero-copy transfer. That's why Kafka handles huge throughput on ordinary disks.
- **Retention** by time or size deletes old segments. **Log compaction** instead keeps the latest value per key, which turns a topic into a changelog (useful for state and CDC).

## Replication and durability

- Each partition has one **leader** and several **followers** on other brokers. Producers and consumers talk to the leader.
- The **ISR (in-sync replicas)** is the set of replicas that are caught up.
- `acks=all` means the leader waits for all ISR members. With `min.insync.replicas=2` and replication factor 3, an acknowledged write is on at least two brokers, and if the ISR shrinks below 2, writes are rejected instead of silently losing durability.
- `unclean.leader.election.enable=false` (the default) prevents an out-of-sync replica becoming leader, which would lose data.
- Cluster metadata is managed by a Raft-based controller quorum (**KRaft**); ZooKeeper is no longer used in current Kafka versions.

## Producers

- `hash(key) % partitions` chooses the partition. Null keys are spread across partitions.
- **Batching** (`linger.ms`, `batch.size`) and compression trade a little latency for throughput.
- **Idempotent producer** (`enable.idempotence=true`, the default in modern clients): the broker deduplicates retries using a producer ID and sequence numbers, so retries don't duplicate or reorder messages within a partition.

## Consumers and rebalancing

- A consumer group divides partitions among its members. Each partition goes to one consumer.
- Consumers **commit offsets** to an internal topic (`__consumer_offsets`). Committing after processing gives at-least-once delivery.
- When a consumer joins, leaves or misses heartbeats, the group **rebalances**. Older eager rebalancing stopped all consumers; **cooperative incremental** rebalancing moves only the affected partitions. Static membership avoids rebalances during quick restarts.
- `max.poll.interval.ms`: if processing a batch takes longer, the consumer is considered dead and its partitions move, which often causes duplicate processing. Keep processing per poll bounded.

## Exactly-once semantics

Kafka transactions let a producer write to several partitions **and commit consumer offsets** atomically. A consume-transform-produce pipeline within Kafka (e.g. Kafka Streams with `processing.guarantee=exactly_once_v2`) then processes each message exactly once. Consumers must read with `isolation.level=read_committed`.

This does **not** cover side effects outside Kafka (writing to Postgres, calling an API). There, use at-least-once delivery plus idempotent consumers, or store the consumed offset in the same database transaction as the result.

## What it means for your design

- Order exists only per partition, so key by the entity whose events must stay ordered, and pick the narrowest such key to avoid hot partitions.
- Partition count caps consumer parallelism, and changing it remaps keys, so over-provision.
- `acks=all`, `min.insync.replicas=2`, replication factor 3 for anything that matters.
- Monitor consumer lag; it's your backpressure signal.

## Defend it

> "Events are keyed by order ID, so they're ordered per order. The topic has replication factor 3 with min.insync.replicas of 2 and producers use acks=all with idempotence, so an acknowledged event survives a broker loss and retries don't duplicate it. Consumers commit after processing and deduplicate by event ID, because Kafka's exactly-once only covers writes back into Kafka."

---

**Next: [A8, Redis internals](a08-redis-internals.md)**
