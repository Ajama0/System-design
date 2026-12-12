# Lesson 17: Partitioning and sharding

> ← [Lesson 16, Replication](16-replication.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 18, Object storage](18-object-storage.md) →

## What you'll learn

- The difference between partitioning, sharding and replication, and what each scales
- How to choose a shard key, and how to test it against your queries
- Range, hash, consistent hashing, logical shards and directory-based sharding
- What sharding breaks (queries, transactions, uniqueness, joins) and how each is handled
- Hot shards and the celebrity problem, resharding live, and when to shard at all

---

## Why it matters

When writes or data size outgrow a single primary, you have to split the data across machines. Sharding is the most powerful scaling tool for stateful systems, and one of the most expensive: it complicates every query, transaction and migration afterwards, and it's very hard to undo or change.

So interviewers test two things: whether you know **when** sharding is justified (and when it's premature), and whether you can choose a shard key and handle the consequences.

---

## The concept

### Partitioning vs sharding vs replication

| | What it does | Scales | Where |
|---|---|---|---|
| **Partitioning** | Splits a table into pieces inside one database | Manageability, query pruning, cheap archival | One server |
| **Sharding** | Splits data across several database servers | Writes, storage, memory | Many servers |
| **Replication** | Copies the same data to several servers | Reads, availability, durability | Many servers |

They combine: each shard is a replicated group, and each shard's tables may be partitioned by time.

```mermaid
flowchart TD
    APP["App / router"] -->|"hash(user_id) → logical shard → node"| S1
    APP --> S2
    APP --> S3
    subgraph S1["Shard 1"]
        P1[("Primary")] --> R1[("Replica")]
    end
    subgraph S2["Shard 2"]
        P2[("Primary")] --> R2[("Replica")]
    end
    subgraph S3["Shard 3"]
        P3[("Primary")] --> R3[("Replica")]
    end
```

### When to shard

Sharding comes last. The usual order:

1. Fix queries and indexes.
2. Scale up (a bigger instance goes a long way).
3. Cache and CDN to remove reads.
4. Read replicas for the remaining reads.
5. Partition by time and archive or tier old data.
6. Move blobs and append-only logs to the right stores.
7. **Shard**, when writes or storage genuinely exceed what one primary can handle, or when restore and failover times on one huge database become unacceptable.

Signals that sharding is needed:
- write throughput near the primary's limit even after optimisation
- data size well beyond a few TB with steady growth
- backups, restores, vacuum and schema changes becoming operationally risky because of size
- noisy-neighbour problems between tenants that need isolation

### Choosing the shard key

The shard key decides which shard each row lives on. A good key:

1. **Spreads load evenly:** many distinct values, no value with a huge share of traffic.
2. **Is in the hot queries:** so they go to one shard instead of all of them.
3. **Keeps transactional data together:** rows updated in one transaction share a shard.
4. **Is stable:** changing a row's shard key means moving the row.

Test candidate keys against the access patterns:

| Query | Shard by `user_id` | Shard by `order_id` | Shard by `created_at` |
|---|---|---|---|
| A user's orders | One shard | All shards | All shards |
| One order by ID | One shard if ID embeds the shard, else lookup | One shard | All shards |
| Orders created today | All shards | All shards | One shard (and it's the hot one) |
| Write distribution | Even, unless huge users | Even | All writes on the newest shard |

Common choices: `user_id` for consumer apps, `tenant_id` for B2B SaaS (isolation as a bonus), `conversation_id` for chat, `merchant_id` for payments, region or city for location-based services.

**Tip:** embed the shard (or logical shard) in generated IDs, e.g. Instagram-style IDs with shard bits, so a lookup by ID alone knows where to go.

### Strategies for mapping keys to shards

**Range-based:** key ranges per shard (`A–H`, `I–P`, `Q–Z`; or ID ranges).
- Efficient range scans.
- Hotspots when keys are sequential or time-based (all new writes go to the last range).
- Used by HBase, Bigtable, and range-based distributed SQL (which split hot ranges automatically).

**Hash mod N:** `shard = hash(key) % N`.
- Even spread.
- Changing N remaps about N/(N+1) of keys: adding a fifth shard to four moves ~80% of data.

**Consistent hashing:** keys and nodes on a ring, each key owned by the next node clockwise; virtual nodes even out the load.
- Adding a node moves only ~1/N of keys.
- Used by Cassandra, DynamoDB-style stores and distributed caches.

**Fixed logical shards (hash slots):**

```text
logical_shard = hash(key) % 1024          ← never changes
physical_node = shard_map[logical_shard]  ← small map in etcd/ZooKeeper, cached by routers
```

- Start with all 1,024 logical shards on a few machines; move whole logical shards to scale.
- Explicit control over placement and rebalancing.
- Used by Redis Cluster (16,384 slots), Citus, Vitess and Instagram.

**Directory-based:** a lookup service maps each key (or tenant) to a shard.
- Maximum flexibility: move one huge tenant to its own shard.
- The directory must be fast, cached and highly available.

The mechanics of rings, virtual nodes and live data movement are in [A6](../part-6-internals/a06-consistent-hashing.md).

### Routing

Something must send each query to the right shard:
- **Application library:** computes the shard and holds a pool per shard.
- **Proxy:** the app talks to one endpoint (Vitess VTGate, MongoDB `mongos`, a Citus coordinator).
- **Database-native:** Cassandra coordinators, DynamoDB request routers.

The shard map lives in a strongly consistent store and is cached; routers must handle map changes during rebalancing (retry on "wrong shard" errors, like Redis Cluster's `MOVED`).

### What sharding breaks, and the fixes

| Problem | Why | Fix |
|---|---|---|
| **Cross-shard queries** | Data for the query is on every shard | Design hot queries around the shard key; scatter-gather only for rare queries; a secondary index or a separate read model (search index, warehouse) |
| **Cross-shard transactions** | No single database to commit atomically | Keep transactional data on one shard; sagas or 2PC when unavoidable |
| **Joins** | Rows to join live on different shards | Denormalise; replicate small reference tables to every shard; join in the application |
| **Global uniqueness** | Unique constraints only work per shard | Globally unique IDs (UUIDv7, Snowflake); a uniqueness table sharded by the unique value itself (e.g. `usernames` sharded by username) |
| **Global ordering / pagination** | No single sorted index | Per-shard queries merged with a k-way merge; cursors per shard |
| **Aggregates** ("total orders today") | Data on every shard | Pre-aggregated counters, stream processing, or the warehouse |
| **Schema migrations** | Must run on every shard | Automation, backwards-compatible migrations, per-shard rollout |

**Secondary lookups** are a classic follow-up: sharded by `user_id`, how do you find an order by `order_id`? Options: embed the shard in the order ID; keep a small global lookup table `order_id → user_id`; or a global secondary index (as DynamoDB GSIs do, eventually consistent).

### Hot shards and the celebrity problem

Even a good key can concentrate load: one huge tenant, a celebrity's posts, a viral product.

- **Cache aggressively** in front of the hot data (in-process plus Redis).
- **Split the hot key:** add a suffix (`post:123#0..9`) for writes like counters, and aggregate on read.
- **Isolate the whale:** move a huge tenant to a dedicated shard using a directory.
- **Change the access pattern:** e.g. hybrid fan-out for celebrity feeds ([B3](../part-7-classic-designs/b03-news-feed.md)).
- **Finer keys:** if ordering or transactions only need to hold per order, shard by order rather than customer.

### Resharding live

Adding capacity means moving data while serving traffic:

1. Add the new node; decide which logical shards or ranges it takes.
2. **Copy** a snapshot of those shards while the old owner keeps serving.
3. **Catch up** with changes made during the copy (logical replication or CDC).
4. **Cut over** per shard: briefly pause writes, apply the final changes, update the shard map, resume.
5. **Verify and clean up** the old copies.

Moving one logical shard at a time keeps each cutover small. With `hash % N` you'd be moving most of the data at once, which is why logical shards or consistent hashing matter.

---

## Worked example: sharding an image service's metadata

**Numbers:** ~1,500 peak writes/s (fine for one primary), but metadata grows ~18 TB a year.

1. **Now:** one Postgres primary with replicas; `photos` partitioned by month; blobs in S3.
2. **Shard key:** `user_id`: the hot queries are "a user's photos" and "this photo" (the photo ID embeds the logical shard).
3. **Scheme:** 1,024 logical shards, `hash(user_id) % 1024`, mapped to physical nodes via a shard map in etcd. Start with all logical shards on two primaries.
4. **IDs:** Snowflake-style 64-bit IDs with 10 bits of logical shard, so `GET /photos/{id}` routes without a lookup.
5. **Cross-shard needs:** the home feed is precomputed in Redis (no scatter-gather); search goes to OpenSearch via CDC; analytics to the warehouse.
6. **Hot users:** celebrity accounts are served mostly from caches; if one user's write volume ever threatens a shard, move their logical shard to a dedicated node.
7. **Growth:** add a node, move 1/3 of the logical shards to it with copy, catch-up and cutover, one shard at a time.

---

## Trade-offs

| Gain | Cost |
|---|---|
| Horizontal write and storage scaling | Cross-shard queries and transactions become hard |
| Fault isolation per shard | More databases to operate, back up, migrate |
| Smaller databases: faster backups and restores | Routing layer and shard map to maintain |
| Tenant isolation (with tenant keys) | Hot shards when load is skewed |
| Logical shards: easy rebalancing | Upfront design effort and ID scheme |

---

## In Spring Boot

Application-level routing to the right shard:

```java
@Component
class ShardRouter {
    private static final int LOGICAL_SHARDS = 1024;
    private final ShardMap shardMap;                       // logical shard → physical node, cached from etcd
    private final Map<String, JdbcTemplate> nodes;         // one pool per physical node

    ShardRouter(ShardMap shardMap, Map<String, JdbcTemplate> nodes) {
        this.shardMap = shardMap;
        this.nodes = nodes;
    }

    int logicalShard(long userId) {
        return Math.floorMod(Long.hashCode(userId) * 0x9E3779B9, LOGICAL_SHARDS);   // mix bits, then slot
    }

    JdbcTemplate forUser(long userId) {
        return nodes.get(shardMap.nodeFor(logicalShard(userId)));
    }
}

@Repository
class PhotoRepository {
    private final ShardRouter router;

    PhotoRepository(ShardRouter router) { this.router = router; }

    List<Photo> recentForUser(long userId, int limit) {
        return router.forUser(userId).query(
                "select * from photos where user_id = ? order by created_at desc limit ?",
                PHOTO_MAPPER, userId, limit);
    }
}
```

For anything beyond a few shards, prefer an established layer (Citus for Postgres, Vitess for MySQL) over hand-rolled routing: rebalancing, cross-shard queries and schema changes are where custom solutions struggle.

---

## Failure modes

| Failure | Cause | Mitigation |
|---|---|---|
| One shard overloaded | Skewed key, whale tenant, celebrity | Caching, key splitting, dedicated shard |
| Most queries hit every shard | Shard key not in hot queries | Re-evaluate key; read models for other access paths |
| Duplicate "unique" values | Uniqueness enforced per shard only | Uniqueness table sharded by the unique value |
| Long, risky migration when adding shards | `hash % N` | Logical shards or consistent hashing |
| Inconsistent shard map during rebalancing | Routers with stale maps | Versioned maps, "wrong shard" retries, short cutover windows |
| Shard failure takes out a subset of users | Expected blast radius | Replication within each shard; fast failover |

---

## At scale: what changes

- Thousands of logical shards across hundreds of nodes, managed by automation (rebalancers, operators).
- Shard-aware everything: IDs, caches, queues (keyed by the same key), observability per shard.
- Cells: groups of shards with their own app tier, for blast-radius isolation.
- Distributed SQL becomes attractive when hand-managed sharding costs more than its latency and price.

---

## The follow-up ladder

1. **"Why shard?"** → Storage grows ~18 TB a year; one instance is comfortable at a few TB, and restores and failovers get slower with size.
2. **"Why user_id?"** → Every hot query includes it, and a user's data is transacted together, so queries and transactions stay on one shard.
3. **"How do you look up a photo by ID?"** → The ID embeds the logical shard, so routing needs no lookup.
4. **"What happens when you add a shard?"** → Keys map to 1,024 fixed logical shards; we move a few logical shards to the new node with copy, catch-up and cutover. Nothing else moves.
5. **"What about a celebrity with 100M followers?"** → Their reads are served from caches and the feed uses pull for celebrities, so their shard sees little extra load. If it did, we'd move their logical shard to a dedicated node.

---

## Defend it

> "Metadata grows about 18 TB a year, so we'll outgrow one primary. I'd shard by user_id, since every hot query includes it and a user's data is transacted together, hashing into 1,024 logical shards mapped to physical Postgres nodes, with the logical shard embedded in photo IDs so lookups by ID route directly. Adding capacity means moving whole logical shards. Cross-shard access paths like search and analytics go to read models fed by CDC, and celebrities are handled by caching and pull-based fan-out rather than by the shard layout."

---

## Common mistakes

- Sharding before the numbers require it.
- A shard key absent from the hot queries.
- `hash % N` with no plan for growth.
- Forgetting uniqueness and secondary lookups.
- Ignoring hot shards.
- Hand-rolling a sharding layer for a large system without considering Citus or Vitess.

---

## Check yourself

<details>
<summary>1. Why does adding a fifth shard to `hash(key) % 4` move most of the data?</summary>

The modulus changes, so most keys get a different remainder: going from N to N+1 remaps about N/(N+1) of keys, around 80% here. Fixed logical shards or consistent hashing keep the key-to-slot mapping stable.
</details>

<details>
<summary>2. You shard orders by `customer_id`. How do you enforce unique order numbers and find an order by number?</summary>

Generate globally unique order IDs (Snowflake or UUIDv7), ideally embedding the logical shard so a lookup routes directly. Otherwise keep a small lookup table mapping order ID to customer ID, sharded by order ID.
</details>

<details>
<summary>3. Usernames must be globally unique, but users are sharded by `user_id`. How?</summary>

A separate `usernames` table sharded by the username itself, with a unique constraint. Claim the username there first (atomic insert), then create the user; or use a saga that releases the claim if user creation fails.
</details>

<details>
<summary>4. A B2B SaaS product has 5,000 tenants; one tenant generates 30% of traffic. How do you shard?</summary>

Shard by `tenant_id` for isolation and query locality, with a directory (or logical shards plus overrides) so the whale tenant gets a dedicated shard. Small tenants share shards.
</details>

<details>
<summary>5. Does caching help postpone sharding?</summary>

Indirectly. It removes reads from the primary so its full capacity goes to writes, and write-behind can batch counter-style writes. It doesn't solve storage growth or genuine write limits.
</details>

<details>
<summary>6. Why is time a poor shard key for an events table, and what would you do instead?</summary>

All new writes hit the newest shard (a hotspot) while old shards sit idle. Shard by something with even write distribution (source or tenant ID), and use time-based partitioning within each shard for archival.
</details>

---

## Recap

- Partitioning splits within a database, sharding across databases, replication copies.
- Shard last, when writes, storage or operational size demand it.
- Choose a key that spreads load, appears in hot queries and keeps transactions together; test it against every access pattern.
- Prefer logical shards or consistent hashing so growth moves little data.
- Plan for cross-shard queries, transactions, uniqueness, secondary lookups and hot shards.
- Reshard with copy, catch-up and short per-shard cutovers.

---

**Next: [Lesson 18, Object storage](18-object-storage.md)**
