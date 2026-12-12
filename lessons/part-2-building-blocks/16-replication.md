# Lesson 16: Replication

> ← [Lesson 15, Indexes](15-indexes.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 17, Partitioning and sharding](17-partitioning-and-sharding.md) →

## Why it matters

Replication gives you read scaling, high availability and durability. Its mode (sync or async, single or multi-leader) decides your consistency, failover behaviour and data-loss risk.

## The three topologies

| Topology | Writes go to | Pros | Cons | Examples |
|---|---|---|---|---|
| **Single leader** | One primary; followers replicate | Simple, no write conflicts | Primary is the write bottleneck; failover needed | Postgres, MySQL, MongoDB, Kafka partitions |
| **Multi-leader** | Several leaders (often one per region) | Local writes in each region, survives region loss | Write conflicts must be resolved | Multi-region active-active setups, CouchDB |
| **Leaderless** | Any replica; quorum reads and writes | No failover, very available | Conflicts, read repair, tunable consistency complexity | Cassandra, DynamoDB-style |

## Sync vs async

- **Async:** the primary acknowledges after its own WAL is durable and streams to replicas in the background. Fast, but replicas lag (stale reads) and failover can lose the last writes.
- **Sync:** the primary waits for at least one replica to confirm. No acknowledged write is lost on failover, but every commit pays a round trip, and writes stall if the sync replica is unavailable.
- **Semi-sync / quorum:** wait for some replicas (e.g. one of two, or a majority). The usual compromise.

## Failover

When the primary dies:
1. Detect it (missed heartbeats, timeouts).
2. Choose the most up-to-date replica.
3. Promote it and redirect writes (update DNS, a virtual IP or the routing layer).
4. Fence the old primary so it can't accept writes if it comes back (**split brain** prevention).

Tools like Patroni (Postgres) or managed services (RDS Multi-AZ, Aurora) automate this. The details (fencing, timelines, lost writes) are in [A3, Replication internals and failover](../part-6-internals/a03-replication-internals.md).

## Reading from replicas

- Writes always go to the primary.
- Reads go to replicas by default, and to the primary when the operation needs the latest data (read-your-writes, check-then-act logic).
- Monitor replication lag and remove lagging replicas from the read pool.

## Defend it

> "Postgres primary with two replicas across AZs. One replica is synchronous so failover loses no acknowledged writes, and the other is async for reads. Reads go to replicas except read-your-writes and check-then-act flows. Patroni or the managed service handles failover with fencing so the old primary can't take writes."

## Common mistakes

- "We have replicas, so we're consistent." Async replicas are eventually consistent.
- Ignoring data loss on failover with async replication.
- Using replicas to solve storage growth. Every replica holds a full copy.
- Reading from a replica and then writing a decision based on that read.

## Check yourself

<details>
<summary>1. Why does adding read replicas not help when the database is running out of disk?</summary>

Each replica stores a full copy of the data. Replicas scale reads and availability, not storage. Storage growth needs partitioning, archiving, moving blobs out, or sharding.
</details>

<details>
<summary>2. What's split brain and how is it prevented?</summary>

Two nodes both believe they are the primary and accept writes, so data diverges. It's prevented with quorum-based leader election (a leader needs a majority), and fencing: the old leader's writes are rejected using fencing tokens or by cutting it off (STONITH).
</details>

---

**Next: [Lesson 17, Partitioning and sharding](17-partitioning-and-sharding.md)**
