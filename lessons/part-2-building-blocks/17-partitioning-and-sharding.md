# Lesson 17: Partitioning and sharding

> ← [Lesson 16, Replication](16-replication.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 18, Object storage](18-object-storage.md) →

## Why it matters

When writes or data size outgrow a single primary, you split the data. Sharding is powerful and hard to undo, so a senior engineer knows when it's justified, how to pick the key, and how to avoid reshuffling everything when capacity is added.

## The concept

- **Partitioning:** splitting a table into pieces *within one database* (Postgres `PARTITION BY RANGE (created_at)`). Helps manageability: dropping old partitions, pruning queries.
- **Sharding:** splitting data across *multiple database servers*, each holding a subset. Scales writes and storage.
- **Replication** is orthogonal: each shard has its own primary and replicas.

```mermaid
flowchart TD
    APP["App / router"] -->|"hash(user_id) → shard"| S1["Shard 1<br/>primary + replicas"]
    APP --> S2["Shard 2<br/>primary + replicas"]
    APP --> S3["Shard 3<br/>primary + replicas"]
```

## Choosing the shard key

A good shard key:
1. Spreads data and traffic evenly.
2. Is present in the hot queries, so they hit one shard.
3. Keeps data that's transacted together on the same shard.

`user_id` is common for user-centric systems. `tenant_id` for B2B SaaS. A bad key (country, creation date, a celebrity's ID) creates hot shards.

## Strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| Range | Key ranges per shard | Range queries | Hotspots on recent or sequential keys |
| Hash mod N | `hash(key) % N` | Even spread | Changing N remaps about N/(N+1) of keys |
| **Consistent hashing** | Keys and nodes on a ring, key → next node clockwise | Adding a node moves ~1/N of keys | Uneven without virtual nodes |
| **Fixed logical shards** | `hash(key) % 1024` → map logical shard → machine | Move whole logical shards, explicit control | Needs a shard map service |
| Directory | Lookup table key → shard | Maximum flexibility | Lookup must be fast and highly available |

Most Postgres-based sharding (Citus, Instagram's design) uses fixed logical shards. Cassandra and Dynamo-style stores use consistent hashing with virtual nodes. The mechanics are in [A6, Consistent hashing and rebalancing](../part-6-internals/a06-consistent-hashing.md).

## What sharding costs you

- **Cross-shard queries** become scatter-gather (ask every shard, merge).
- **Cross-shard transactions** need 2PC or sagas.
- **Joins across shards** are gone, so you denormalise.
- **Global uniqueness** needs globally unique IDs.
- **Hot shards** (the celebrity problem).
- **Resharding** while live.
- Much more operational work.

## When to shard

In order: optimise queries and indexes, scale up, cache, add read replicas, partition and archive, and **only then** shard, when writes or storage genuinely exceed one primary.

## Defend it

> "Metadata grows about 18 TB a year, so a single primary won't hold it for long. I'd shard by user_id, since the main queries are per user, hashing into 1,024 logical shards mapped to physical Postgres nodes. Initially all logical shards sit on two machines, and adding capacity means moving whole logical shards and updating the map. The costs are cross-shard queries, which I avoid on hot paths, and globally unique IDs, which I generate with a Snowflake-style service."

## Common mistakes

- Sharding before you need to.
- Picking a key that isn't in the hot queries.
- Using `hash % N` without a plan for adding shards.
- Forgetting that unique constraints only work within a shard.

## Check yourself

<details>
<summary>1. Why does adding a fifth shard to `hash(key) % 4` move most of the data?</summary>

The modulus changes, so most keys produce a different remainder: going from N to N+1 remaps about N/(N+1) of keys, around 80% here. Consistent hashing or fixed logical shards avoid this by keeping the key-to-slot mapping stable.
</details>

<details>
<summary>2. Does caching help you postpone sharding? How?</summary>

Indirectly. Caching doesn't scale writes, but it removes reads from the primary, so all its capacity goes to writes, and it confirms whether you really have a write or storage problem. Write-behind caches can also batch counter-style writes.
</details>

---

**Next: [Lesson 18, Object storage](18-object-storage.md)**
