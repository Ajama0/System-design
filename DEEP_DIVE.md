# Deep Dives: Internals and Classic Designs

> Part of the [System Design for Senior Engineers](README.md) course. Read [HLD.md](HLD.md) first.

The HLD file teaches the building blocks. This file goes one level down, which is where senior interviews are won or lost:

- **Part A: Internals.** How the building blocks actually work, so you can answer "why?" three times in a row. Interviewers push here to separate people who have used a technology from people who understand it.
- **Part B: Classic designs.** Twelve full walkthroughs of the problems that come up most, each focused on the two or three deep dives that make the problem hard.

Every internals lesson ends with **"What it means for your design"**, because internals only matter when they change a decision.

---

## Contents

**Part A: Internals**
- [A1. Storage engines: B-trees vs LSM trees](#a1-storage-engines-b-trees-vs-lsm-trees)
- [A2. Transactions, isolation levels and MVCC](#a2-transactions-isolation-levels-and-mvcc)
- [A3. Replication internals and failover](#a3-replication-internals-and-failover)
- [A4. Consensus and Raft](#a4-consensus-and-raft)
- [A5. Quorums and leaderless replication](#a5-quorums-and-leaderless-replication)
- [A6. Consistent hashing and rebalancing](#a6-consistent-hashing-and-rebalancing)
- [A7. Kafka internals](#a7-kafka-internals)
- [A8. Redis internals](#a8-redis-internals)
- [A9. Time, clocks and ordering](#a9-time-clocks-and-ordering)
- [A10. Conflict resolution and CRDTs](#a10-conflict-resolution-and-crdts)
- [A11. Probabilistic data structures](#a11-probabilistic-data-structures)
- [A12. Geospatial indexing](#a12-geospatial-indexing)
- [A13. Search internals](#a13-search-internals)

**Part B: Classic designs**
- [B1. URL shortener and Pastebin](#b1-url-shortener-and-pastebin)
- [B2. Distributed rate limiter](#b2-distributed-rate-limiter)
- [B3. News feed](#b3-news-feed)
- [B4. Chat and messaging](#b4-chat-and-messaging)
- [B5. Notification system](#b5-notification-system)
- [B6. Ticket booking](#b6-ticket-booking)
- [B7. Payment system](#b7-payment-system)
- [B8. Image and video upload and delivery](#b8-image-and-video-upload-and-delivery)
- [B9. Search autocomplete](#b9-search-autocomplete)
- [B10. Top-K and trending](#b10-top-k-and-trending)
- [B11. Distributed job scheduler](#b11-distributed-job-scheduler)
- [B12. Ride sharing and proximity search](#b12-ride-sharing-and-proximity-search)

---

# Part A: Internals

## A1. Storage engines: B-trees vs LSM trees

### Why interviewers ask

"Why is Cassandra good at writes?" and "why are Postgres writes slower under heavy load?" both come down to the storage engine.

### B-trees (Postgres, MySQL InnoDB, most relational databases)

- Data and indexes are stored in fixed-size **pages** (8 KB in Postgres, 16 KB in InnoDB) organised as a balanced tree.
- A write finds the right page and **updates it in place** (or, in Postgres, writes a new row version into a page).
- Every change is first appended to the **write-ahead log (WAL)** and fsynced, so a crash can be recovered by replaying the log. Dirty pages are flushed to disk later at **checkpoints**.
- Reads are fast and predictable: O(log n) page reads, usually just a few, mostly from memory.
- Writes cause **random I/O** (pages scattered across the disk) and **page splits** as data grows.

### LSM trees (Cassandra, RocksDB, ScyllaDB, LevelDB, HBase)

```mermaid
flowchart LR
    W["Write"] --> WAL["Commit log<br/>(append)"]
    W --> MT["Memtable<br/>(sorted, in memory)"]
    MT -->|"flush when full"| L0["SSTable L0<br/>(immutable, sorted)"]
    L0 -->|"compaction"| L1["SSTables L1"]
    L1 -->|"compaction"| L2["SSTables L2 ..."]
    R["Read"] --> MT
    R --> BF["Bloom filters"] --> L0
```

- A write appends to a commit log and inserts into an in-memory sorted **memtable**. That's it: **sequential I/O only**, which is why writes are very fast.
- When the memtable is full it's flushed as an immutable, sorted file (**SSTable**).
- Background **compaction** merges SSTables, discarding overwritten and deleted values (deletes are written as **tombstones**).
- A read may check the memtable plus several SSTables. **Bloom filters** skip SSTables that definitely don't contain the key, and sparse indexes find the right block.

### The amplification trade-off

| | B-tree | LSM tree |
|---|---|---|
| Write amplification | High (page rewrites, WAL, full-page writes) | Moderate (rewritten during compaction) |
| Write throughput | Good | Excellent |
| Read latency | Low, predictable | Higher, more variable (multiple files) |
| Space | Fragmentation, page slack | Better compression, but temporary space during compaction |
| Range scans | Excellent | Good |
| Gotchas | Page splits, vacuum (Postgres) | Compaction stalls, tombstone build-up, read amplification |

### What it means for your design

- **Write-heavy, append-mostly data** (messages, events, metrics, IoT): LSM-based stores shine.
- **Read-heavy, transactional, relational data:** B-tree stores.
- Lots of deletes in Cassandra cause tombstone build-up and slow reads, so model data with TTLs or time-bucketed partitions instead of frequent deletes.

### Defend it

> "Message writes are append-only at very high volume, so an LSM-based store like Cassandra suits them: writes are sequential appends to a commit log and memtable, and compaction happens in the background. The trade-off is less predictable read latency, which is fine because we read a conversation's recent messages from one partition."

### Check yourself

<details>
<summary>Why are deletes expensive in an LSM tree?</summary>

SSTables are immutable, so a delete is written as a tombstone. Reads must skip tombstones until compaction removes them, and compaction can't drop a tombstone until it's sure no older copy of the value exists on any replica. Many deletes mean slow reads and heavy compaction.
</details>

---

## A2. Transactions, isolation levels and MVCC

### Why interviewers ask

"Can two users book the same seat?" is really a question about isolation levels. You need to know which anomalies each level allows.

### ACID

- **Atomicity:** all of a transaction's changes happen, or none do.
- **Consistency:** constraints and invariants hold (this is *not* CAP's consistency).
- **Isolation:** concurrent transactions don't interfere in ways the level forbids.
- **Durability:** committed data survives crashes (the WAL).

### MVCC (multi-version concurrency control)

Postgres (and InnoDB, Oracle) keep **multiple versions** of each row. A transaction reads from a **snapshot**: the versions committed when its snapshot was taken. So:

- **Readers never block writers, and writers never block readers.**
- An update writes a new row version and marks the old one as dead.
- Dead versions are cleaned up later by **VACUUM** in Postgres. Long-running transactions prevent cleanup, causing table bloat.

### Isolation levels and anomalies

| Anomaly | Example |
|---|---|
| Dirty read | Reading another transaction's uncommitted change |
| Non-repeatable read | Reading the same row twice and getting different values |
| Phantom | Re-running a range query and getting new rows |
| **Lost update** | Two read-modify-write cycles overwrite each other |
| **Write skew** | Two transactions read the same data, each writes a different row, and together break an invariant |

| Level (Postgres behaviour) | Prevents | Still allows |
|---|---|---|
| Read committed (**default**) | Dirty reads | Non-repeatable reads, phantoms, lost updates, write skew |
| Repeatable read (snapshot isolation) | The above plus non-repeatable reads, phantoms; detects concurrent updates to the same row | Write skew |
| Serializable (SSI) | Everything: behaves as if transactions ran one at a time | Nothing, but transactions may abort and must be retried |

**Write skew example:** a hospital requires at least one doctor on call. Two doctors each check "are at least two on call?" (yes), and each removes themselves in separate transactions. Both commit, and nobody is on call. Neither transaction updated the same row, so snapshot isolation doesn't catch it.

Fixes for write skew: `SERIALIZABLE`, explicit locks (`SELECT ... FOR UPDATE` on the rows the decision depends on), or a constraint that encodes the invariant.

### What it means for your design

- Under the default (read committed), **read-modify-write in application code is unsafe**. Use atomic updates (`SET x = x - 1 WHERE x > 0`), `SELECT ... FOR UPDATE`, optimistic version checks, or unique constraints.
- Keep transactions short: long ones hold locks, block vacuum and cause bloat.
- If you use `SERIALIZABLE`, the application must retry on serialization failures.
- Postgres connections are expensive (a process each), so use a pooler (PgBouncer) or a small application pool. More connections often makes throughput *worse*.

### Defend it

> "Postgres defaults to read committed, which allows lost updates, so seat booking doesn't do read-then-write in code. It's a single conditional insert guarded by a unique constraint on (event_id, seat_id), so two concurrent bookings can't both succeed. For invariants spanning several rows I'd use SELECT FOR UPDATE on those rows or serializable isolation with retries."

### Check yourself

<details>
<summary>Why doesn't repeatable read prevent write skew?</summary>

Each transaction reads a consistent snapshot and writes *different* rows. Snapshot isolation only detects conflicts when two transactions write the same row, so the combined result can violate an invariant that both checked.
</details>

---

## A3. Replication internals and failover

### Why interviewers ask

"What happens to writes when the primary dies?" separates people who've configured replication from people who've only drawn it.

### How WAL replication works (Postgres)

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant R as Replica
    C->>P: COMMIT
    P->>P: append WAL record, fsync
    P->>R: stream WAL (walsender → walreceiver)
    Note over P,R: async: primary replies before this arrives<br/>sync: primary waits for the replica's ack
    P-->>C: committed
    R->>R: write to its own WAL, replay into its data files
```

- Disk is the permanent home of the data; RAM (the buffer pool) is a cache of hot pages.
- The primary streams WAL records to each replica, which writes them to **its own WAL** and **replays** them. A replica is a primary in permanent crash recovery.
- Each replica has its own full copy on disk and its own RAM cache.
- `synchronous_commit` decides when the client hears "committed": after the local flush, after a replica has received the WAL, flushed it, or applied it.
- **Physical replication** copies the byte-level WAL (an exact replica). **Logical replication** decodes it into row changes, which lets you replicate selected tables, upgrade versions, or feed CDC tools like Debezium.

### Failover, step by step

1. **Detect** the failure (missed heartbeats over a timeout). Too short: false failovers during a GC pause or blip. Too long: more downtime.
2. **Choose** the replica with the highest replayed WAL position (least data loss).
3. **Promote** it. It finishes replaying what it received and starts a new **timeline**.
4. **Redirect** clients (DNS, virtual IP, proxy, or service discovery).
5. **Fence** the old primary.

With async replication, commits the old primary acknowledged but never streamed are **gone**:

```
Old primary WAL:  [1][2][3][4][5][6]   ← 5 and 6 acknowledged, never streamed
Replica WAL:      [1][2][3][4]         ← promoted
                           └─[7'][8']  ← new history
```

If the old primary comes back, its history has diverged, so it must be rewound (`pg_rewind`) or rebuilt from a new base backup.

### Split brain and fencing

If the old primary was only partitioned, not dead, it may still accept writes. Prevent it with:
- **Quorum-based leadership:** a leader must hold a lease from a majority (etcd, as Patroni does).
- **Fencing:** cut the old primary off (STONITH: "shoot the other node in the head"), or reject its writes with fencing tokens.
- The old primary **demoting itself** when it loses contact with the quorum.

### What it means for your design

- RPO = 0 requires synchronous (or quorum) replication to at least one replica.
- Expect a few seconds to tens of seconds of write unavailability during failover. Clients need retries with backoff, and idempotent writes.
- Managed services like Aurora avoid some of this by writing to a shared, multi-AZ storage layer.

### Defend it

> "Async replication means a failover can lose the last acknowledged commits, because a replica only has the WAL it received. For payments I'd configure synchronous replication to one replica in another AZ, so at least one copy has every acknowledged write, and use Patroni with an etcd lease so only one node can be primary, fencing the old one."

---

## A4. Consensus and Raft

### Why interviewers ask

Leader election, distributed locks, configuration stores, Kafka's metadata (KRaft) and strongly consistent databases all rely on consensus. You should be able to explain how a cluster agrees despite failures.

### The problem

Several nodes must agree on a sequence of values (a replicated log) even if some crash and messages are delayed. The core rule is the **majority quorum**: with 2f + 1 nodes, the cluster tolerates f failures. That's why clusters have 3 or 5 nodes: 3 tolerate 1 failure, 5 tolerate 2. Adding a fourth node doesn't increase fault tolerance.

### Raft in three parts

**1. Leader election**
- Nodes are followers, candidates or the leader. Time is divided into numbered **terms**.
- The leader sends heartbeats. A follower that hears nothing for a randomised election timeout becomes a candidate, increments the term and asks for votes.
- A node votes for at most one candidate per term, and only for a candidate whose log is at least as up to date as its own.
- A candidate with a majority becomes leader. Randomised timeouts make split votes rare.

**2. Log replication**
- Clients send writes to the leader, which appends them to its log and sends them to followers.
- Once a **majority** has stored an entry, it's **committed**, and the leader applies it and replies to the client.
- Followers apply committed entries in the same order, so every node's state machine ends up identical.

**3. Safety**
- A committed entry is on a majority, and any new leader needs votes from a majority, so the two groups overlap: every new leader has every committed entry.
- A stale leader (from an older term) is rejected as soon as it sees a higher term.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: write x=5
    L->>F1: AppendEntries(term 3, x=5)
    L->>F2: AppendEntries(term 3, x=5)
    F1-->>L: ok
    Note over L: majority (leader + F1) has it: committed
    L-->>C: success
    F2-->>L: ok (late is fine)
```

### Where you see it

etcd (Kubernetes), Consul, ZooKeeper (ZAB, a similar protocol), Kafka KRaft (cluster metadata, replacing ZooKeeper), CockroachDB and TiDB (Raft per data range), Spanner (Paxos).

### What it means for your design

- Consensus is slow-ish (a majority round trip per write) and doesn't scale writes. Use it for **small, critical data**: leadership, locks, configuration, shard maps.
- A minority partition can't make progress, by design (CP).
- Spread nodes across three AZs so one AZ loss keeps a majority.

### Defend it

> "The shard map and leader election live in etcd, which uses Raft: writes commit once a majority of the three nodes has them, and any new leader must have every committed entry. One AZ can fail and the cluster keeps working. I wouldn't put high-volume data in etcd; it's for small, critical coordination data."

### Check yourself

<details>
<summary>Why is a 4-node consensus cluster no more fault tolerant than a 3-node one?</summary>

A majority of 4 is 3, so it tolerates only 1 failure, the same as 3 nodes (majority 2). The extra node adds cost and slightly slower commits without adding tolerance. Odd sizes are used for that reason.
</details>

---

## A5. Quorums and leaderless replication

### Why interviewers ask

Cassandra and DynamoDB-style systems use quorums instead of a single leader. "What does QUORUM mean, and is it strongly consistent?" is a common follow-up.

### N, W and R

- **N:** number of replicas for each key (e.g. 3).
- **W:** replicas that must acknowledge a write.
- **R:** replicas that must respond to a read.

If **R + W > N**, every read set overlaps every write set, so at least one replica in a read has the latest acknowledged write. With N = 3, W = 2 and R = 2, you tolerate one replica being down for both reads and writes.

| Setting | Behaviour |
|---|---|
| W = N, R = 1 | Fast reads, writes fail if any replica is down |
| W = 1, R = N | Fast writes, slow and fragile reads |
| W = R = majority | Balanced, the usual choice |
| W = 1, R = 1 | Fast and available, eventually consistent |

### Keeping replicas in sync without a leader

- **Read repair:** a read that sees replicas disagree returns the newest value and updates the stale ones.
- **Anti-entropy:** background comparison using **Merkle trees** (hash trees over key ranges), so only differing ranges are transferred.
- **Hinted handoff:** if a replica is down, another node stores the write with a "hint" and forwards it when the replica returns.
- **Sloppy quorum:** during failures, writes count acknowledgements from nodes outside the key's usual replica set. Better availability, but R + W > N no longer guarantees overlap.

### Is R + W > N strongly consistent?

Not fully. Edge cases break linearizability: concurrent writes resolved by last-write-wins with skewed clocks, sloppy quorums, a write that succeeded on fewer than W replicas (reported as failed but still visible later), and read repair races. It gives a strong *probability* of reading recent data, not a linearizability guarantee. For true linearizability you need consensus (lightweight transactions in Cassandra use Paxos).

### What it means for your design

- Tune consistency per query: `QUORUM` for important reads and writes, `ONE` for best-effort ones.
- Use `LOCAL_QUORUM` in multi-region Cassandra so requests don't wait on other regions.
- Concurrent writes to the same key need a resolution strategy (see A10).

### Defend it

> "With replication factor 3 and LOCAL_QUORUM reads and writes, every read overlaps the latest acknowledged write in the region, and we tolerate one replica down. I wouldn't call it linearizable, because concurrent writes are resolved by timestamp, so for a uniqueness constraint like usernames I'd use a lightweight transaction or keep that in Postgres."

---

## A6. Consistent hashing and rebalancing

### Why interviewers ask

"What happens when you add a shard?" is the standard follow-up to any sharding answer.

### The problem with hash mod N

`shard = hash(key) % N` spreads keys evenly, but changing N changes the result for most keys. Going from N to N+1 shards moves about N/(N+1) of the data: 4 to 5 shards moves around 80%.

We hash first, rather than using the raw key, because raw keys are rarely uniform (patterned IDs, strings, clustered values). A good hash makes similar keys land in unrelated places.

### Consistent hashing

1. Map the hash space onto a **ring** (e.g. 0 to 2³² − 1).
2. Hash each node's name to a position on the ring.
3. Hash each key, and walk clockwise to the first node: that node owns the key.

Adding a node only takes over the keys between it and its predecessor, about **1/N** of the data, all from one neighbour. Removing a node hands its keys to the next node clockwise.

**Virtual nodes** fix two flaws: uneven gaps between few nodes, and all moved load landing on one neighbour. Each physical node is placed at many points (100 to 256). The load averages out, a new node takes small slices from many nodes, and bigger machines can take more virtual nodes.

**Replication on the ring:** store each key on the next R distinct physical nodes clockwise.

```java
public final class ConsistentHashRing {
    private final NavigableMap<Long, String> ring = new TreeMap<>();
    private final int virtualNodes;

    public ConsistentHashRing(int virtualNodes) { this.virtualNodes = virtualNodes; }

    public void addNode(String node) {
        for (int i = 0; i < virtualNodes; i++) ring.put(hash(node + "#" + i), node);
    }

    public void removeNode(String node) {
        for (int i = 0; i < virtualNodes; i++) ring.remove(hash(node + "#" + i));
    }

    public String nodeFor(String key) {
        if (ring.isEmpty()) throw new IllegalStateException("no nodes");
        Map.Entry<Long, String> e = ring.ceilingEntry(hash(key));     // first node clockwise
        return (e != null ? e : ring.firstEntry()).getValue();          // wrap around
    }

    private static long hash(String s) {
        try {
            byte[] d = MessageDigest.getInstance("MD5").digest(s.getBytes(StandardCharsets.UTF_8));
            return ((long) (d[3] & 0xFF) << 24) | ((d[2] & 0xFF) << 16) | ((d[1] & 0xFF) << 8) | (d[0] & 0xFF);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

### Fixed logical shards (the other standard answer)

Hash into a fixed number of slots that never changes, and map slots to machines:

```
logical_shard  = hash(key) % 1024         ← never changes
physical_node  = shard_map[logical_shard] ← small table, in etcd/ZooKeeper, cached by routers
```

- A logical shard is just a label, not a machine. Start with all 1,024 on one or two databases.
- Adding a machine means moving some whole logical shards and updating the map.
- Choose a count well above the number of machines you'll ever need, but not so high that per-shard overhead matters (if each logical shard is a schema or database).
- Used by Redis Cluster (16,384 slots), Citus, Vitess and Instagram's Postgres sharding.

### How data actually moves

Neither scheme moves data by itself. A rebalancer runs this per shard or range:

1. Add the empty node; decide which ranges or shards it takes.
2. **Bulk copy** a snapshot while the old owner keeps serving.
3. **Stream changes** made during the copy (logical replication, CDC).
4. **Cut over:** pause writes for that shard briefly, apply the final changes, update the map, resume.
5. **Clean up** the old copy.

Cassandra's version is **bootstrapping**: a new node streams its token ranges from existing replicas while writes for those ranges go to both old and new owners, then old nodes run `nodetool cleanup`.

### How Postgres handles it

Plain Postgres doesn't shard across machines. Native partitioning splits tables within one instance. Cross-machine sharding is done by the application (logical shards plus a shard map), by Citus (a distribution column hashed into a fixed number of shards, with an online shard rebalancer), or by managed distributed Postgres services.

### Defend it

> "Plain hash mod N would remap about 80% of keys when going from 4 to 5 shards. I'd hash into 1,024 fixed logical shards mapped to physical Postgres nodes, so adding a node means moving a few shards with copy, catch-up and a brief cutover, then updating the map. Consistent hashing with virtual nodes achieves the same for Cassandra-style stores, moving only about 1/N of the keys."

---

## A7. Kafka internals

### Why interviewers ask

Kafka appears in most senior designs. Expect questions on durability, ordering, rebalancing and what "exactly once" really means.

### Storage

- A **partition** is an append-only log split into **segment** files on disk. Messages get sequential **offsets**.
- Writes are sequential appends, and reads are mostly sequential, served from the OS page cache with zero-copy transfer. That's why Kafka handles huge throughput on ordinary disks.
- **Retention** by time or size deletes old segments. **Log compaction** instead keeps the latest value per key, which turns a topic into a changelog (useful for state and CDC).

### Replication and durability

- Each partition has one **leader** and several **followers** on other brokers. Producers and consumers talk to the leader.
- The **ISR (in-sync replicas)** is the set of replicas that are caught up.
- `acks=all` means the leader waits for all ISR members. With `min.insync.replicas=2` and replication factor 3, an acknowledged write is on at least two brokers, and if the ISR shrinks below 2, writes are rejected instead of silently losing durability.
- `unclean.leader.election.enable=false` (the default) prevents an out-of-sync replica becoming leader, which would lose data.
- Cluster metadata is managed by a Raft-based controller quorum (**KRaft**); ZooKeeper is no longer used in current Kafka versions.

### Producers

- `hash(key) % partitions` chooses the partition. Null keys are spread across partitions.
- **Batching** (`linger.ms`, `batch.size`) and compression trade a little latency for throughput.
- **Idempotent producer** (`enable.idempotence=true`, the default in modern clients): the broker deduplicates retries using a producer ID and sequence numbers, so retries don't duplicate or reorder messages within a partition.

### Consumers and rebalancing

- A consumer group divides partitions among its members. Each partition goes to one consumer.
- Consumers **commit offsets** to an internal topic (`__consumer_offsets`). Committing after processing gives at-least-once delivery.
- When a consumer joins, leaves or misses heartbeats, the group **rebalances**. Older eager rebalancing stopped all consumers; **cooperative incremental** rebalancing moves only the affected partitions. Static membership avoids rebalances during quick restarts.
- `max.poll.interval.ms`: if processing a batch takes longer, the consumer is considered dead and its partitions move, which often causes duplicate processing. Keep processing per poll bounded.

### Exactly-once semantics

Kafka transactions let a producer write to several partitions **and commit consumer offsets** atomically. A consume-transform-produce pipeline within Kafka (e.g. Kafka Streams with `processing.guarantee=exactly_once_v2`) then processes each message exactly once. Consumers must read with `isolation.level=read_committed`.

This does **not** cover side effects outside Kafka (writing to Postgres, calling an API). There, use at-least-once delivery plus idempotent consumers, or store the consumed offset in the same database transaction as the result.

### What it means for your design

- Order exists only per partition, so key by the entity whose events must stay ordered, and pick the narrowest such key to avoid hot partitions.
- Partition count caps consumer parallelism, and changing it remaps keys, so over-provision.
- `acks=all`, `min.insync.replicas=2`, replication factor 3 for anything that matters.
- Monitor consumer lag; it's your backpressure signal.

### Defend it

> "Events are keyed by order ID, so they're ordered per order. The topic has replication factor 3 with min.insync.replicas of 2 and producers use acks=all with idempotence, so an acknowledged event survives a broker loss and retries don't duplicate it. Consumers commit after processing and deduplicate by event ID, because Kafka's exactly-once only covers writes back into Kafka."

---

## A8. Redis internals

### Why interviewers ask

Redis is in almost every design as a cache, rate limiter, lock or leaderboard. Interviewers check whether you know its durability and concurrency model.

### Execution model

- Commands execute on a **single main thread** (I/O threads exist for network handling in newer versions). Each command is atomic, and there are no locks to worry about.
- That's why `INCR`, `SET NX`, and **Lua scripts** (`EVAL`, run atomically) are safe building blocks for counters, locks and rate limiters.
- The flip side: one slow command (`KEYS *`, a huge `SMEMBERS`, an expensive Lua script) blocks everyone. Use `SCAN` and bounded operations.

### Persistence

| Mode | How | Data loss on crash |
|---|---|---|
| None | Pure cache | Everything |
| RDB snapshots | Periodic fork and dump | Everything since the last snapshot |
| AOF, `appendfsync everysec` | Append every write, fsync each second | About 1 second |
| AOF, `appendfsync always` | fsync every write | Minimal, but much slower |

Replication to replicas is **asynchronous**, so a failover can lose recent writes. Treat Redis as rebuildable unless you deliberately accept these limits.

### Expiry and eviction

- **Expiry:** lazy (checked on access) plus active sampling of keys with TTLs, about 10 times a second. Expired keys may sit in memory briefly but are never returned.
- **Eviction** when `maxmemory` is reached: `allkeys-lru`, `allkeys-lfu`, `volatile-*` (only keys with TTLs), or `noeviction` (writes fail). For a cache, use `allkeys-lru` or `allkeys-lfu`.

### Scaling

- **Replication + Sentinel:** one primary, replicas, automatic failover.
- **Redis Cluster:** 16,384 hash slots spread across primaries, each with replicas. Clients learn the slot map and follow `MOVED` redirects. Multi-key operations only work when keys share a slot (use hash tags: `{user42}:cart`, `{user42}:profile`).

### Distributed locks and their limits

`SET lock:job token NX PX 30000` gives a lock with an expiry; release only if the token matches (via Lua). But a client paused longer than the TTL can believe it still holds the lock. Redlock (multiple independent Redis nodes) is debated for this reason. For correctness-critical locks, use **fencing tokens** checked by the resource, or a consensus store (etcd, ZooKeeper).

### What it means for your design

- Great for caches, counters, rate limiting, sessions, leaderboards (sorted sets), pub/sub and short-lived coordination.
- Not your system of record, unless you've explicitly designed for its persistence and failover semantics.
- Watch for hot keys and big keys, both of which concentrate load on one node.

### Defend it

> "Redis holds the rate-limit buckets and cached reads. Its single-threaded execution makes the Lua token-bucket script atomic without locks. It's replicated with automatic failover, but replication is async, so it's never the source of truth: losing a few seconds of rate-limit state is harmless, and the cache rebuilds from Postgres."

---

## A9. Time, clocks and ordering

### Why interviewers ask

"Just use timestamps" is a classic trap. Clocks on different machines disagree, which breaks last-write-wins, Snowflake IDs, lock expiry and event ordering.

### Physical clocks lie

- Machine clocks drift and are corrected by NTP, which can make time **jump backwards**.
- Skew between machines is typically milliseconds, sometimes far more.
- Measure durations with a **monotonic clock** (`System.nanoTime()`), never with wall-clock time (`System.currentTimeMillis()`), which can go backwards.

### Logical clocks

- **Lamport clock:** a counter incremented on each event and on receiving a message (`max(local, received) + 1`). If A happened before B, A's timestamp is smaller. But a smaller timestamp doesn't prove A happened before B.
- **Vector clock:** one counter per node. Comparing two vectors tells you whether one event happened before another or whether they were **concurrent**. That's what lets a system detect conflicts instead of silently picking a winner. Used by Dynamo-style stores and some CRDTs.
- **Hybrid logical clocks (HLC):** physical time plus a logical counter, close to wall-clock time but still preserving causality. Used by CockroachDB, YugabyteDB and MongoDB.
- **Bounded uncertainty:** Spanner's TrueTime exposes clock uncertainty explicitly and waits it out before committing, which gives globally ordered transactions.

### What it means for your design

- **Last-write-wins on wall-clock timestamps silently drops writes** when clocks skew. Use it only where losing a concurrent update is acceptable (a "last seen" timestamp), or use version numbers, vector clocks or CRDTs.
- For ordering events, use a single sequencer per scope: a Kafka partition offset, a database sequence, or a per-entity version number.
- Lock leases and TTLs must tolerate pauses and skew: use fencing tokens.

### Defend it

> "I wouldn't order messages by client or server wall-clock time, since clocks skew. Each conversation's messages get a sequence number from the partition that owns the conversation, so ordering is defined by one writer. Where concurrent updates are possible, like profile edits from two devices, I'd use a version number with optimistic concurrency rather than last-write-wins."

---

## A10. Conflict resolution and CRDTs

### Why interviewers ask

Any design with multi-leader writes, offline clients or AP stores eventually asks: "two people changed the same thing at the same time; who wins?"

### Strategies

| Strategy | How | Trade-off |
|---|---|---|
| Avoid conflicts | Route all writes for a key to one leader (home region, partition owner) | Simplest; costs latency for distant writers |
| Last-write-wins | Highest timestamp wins | Silently loses data; clock skew picks the "wrong" winner |
| Keep siblings | Store all concurrent versions; the app or user merges | Correct, but pushes complexity to the app |
| Application merge logic | Domain rules, e.g. union of shopping cart items | Correct for that domain; deletes need care (a removed item can reappear) |
| **CRDTs** | Data types whose merge is mathematically guaranteed to converge | Automatic and correct, limited to supported types, metadata overhead |

### CRDTs (conflict-free replicated data types)

Replicas update independently and merge in any order, and all converge to the same state, because merge is commutative, associative and idempotent.

- **G-Counter:** each replica keeps its own count; the value is the sum; merge takes the per-replica maximum.
- **PN-Counter:** two G-Counters, increments and decrements.
- **OR-Set (observed-remove set):** adds and removes tagged with unique IDs, so a concurrent add and remove resolve sensibly.
- **LWW-Register:** last-writer-wins, explicitly.
- **Sequence CRDTs** (RGA, and libraries like Yjs and Automerge) for collaborative text editing.

Used by Riak, Redis Enterprise active-active, and collaborative editors. Google Docs-style editors historically used **operational transformation (OT)**, which needs a central server to order operations; CRDTs work peer-to-peer and offline.

### What it means for your design

- First, try to **avoid** conflicts with single-writer ownership.
- Counters and sets replicated across regions: CRDTs.
- Money: never resolve conflicts automatically. Use a single source of truth and strong consistency.

### Defend it

> "Likes are counted in each region and replicated as a PN-counter CRDT, so concurrent increments merge without losing any. Account balances never use multi-leader writes: each account has one home region that owns its writes, because no automatic merge is acceptable for money."

---

## A11. Probabilistic data structures

### Why interviewers ask

At scale, exact answers can be too expensive. These structures trade a small, bounded error for huge memory savings, and they come up in top-K, unique counts, caching and storage engines.

| Structure | Answers | Error | Memory | Used for |
|---|---|---|---|---|
| **Bloom filter** | "Is X possibly in the set?" | False positives, **never** false negatives | A few bits per element | Skip SSTable reads, avoid cache penetration, "username probably taken", crawler seen-URLs |
| **Count-Min Sketch** | "How often has X occurred?" | Overestimates, never underestimates | Fixed, independent of item count | Heavy hitters, trending topics, top-K |
| **HyperLogLog** | "How many distinct items?" | ~0.8% standard error (Redis) | ~12 KB per counter in Redis | Unique visitors, distinct users per day |
| T-Digest / HDR histogram | Percentiles of a stream | Small, bounded | Small | p99 latency across many hosts |

### How a Bloom filter works

A bit array of m bits and k hash functions. To add X, set the k bits at `hash_i(X)`. To check X, look at those k bits: if any is 0, X is definitely absent; if all are 1, X is **probably** present. You can't delete from a standard Bloom filter (use a counting Bloom filter or cuckoo filter).

### How a Count-Min Sketch works

A grid of d rows × w counters, one hash function per row. To count X, increment one counter per row. To estimate X, take the **minimum** of its counters (collisions only ever add, so the minimum is the closest estimate).

### What it means for your design

- Use them when an approximate answer is acceptable and exactness would be expensive.
- Redis has HyperLogLog built in (`PFADD`, `PFCOUNT`), and Bloom and Count-Min are available as modules.
- Billing and anything audited needs exact counts: use the sketch for the live view and an exact batch job for the final numbers.

### Defend it

> "Trending hashtags use a Count-Min Sketch per time window plus a min-heap of the current top 100, which keeps memory fixed regardless of how many distinct hashtags appear. Small overcounts are fine for a trending list. Unique daily visitors use HyperLogLog, about 12 KB per counter instead of storing every user ID."

---

## A12. Geospatial indexing

### Why interviewers ask

"Find drivers within 2 km", "restaurants near me" and "friends nearby" all need a spatial index. A B-tree on latitude alone doesn't work for two-dimensional proximity.

### Approaches

| Approach | How | Strengths | Weaknesses |
|---|---|---|---|
| **Geohash** | Interleave latitude and longitude bits, encode as base32. Shared prefix ≈ nearby | Works with ordinary string/B-tree indexes and Redis | Edge effects: nearby points can have different prefixes, so query the cell and its 8 neighbours |
| **Quadtree** | Recursively split a region into 4 until each cell has ≤ N points | Adapts to density (cities get small cells) | In-memory structure, rebalancing with moving points |
| **S2 / H3** | Hierarchical cells on a sphere (S2: squares; H3: hexagons, from Uber) | Uniform cells, good neighbour queries, global | More complex libraries |
| R-tree (PostGIS GiST) | Bounding-box tree | Arbitrary shapes, polygons, exact queries | Expensive for very high update rates |

### Static vs moving points

- **Static** (restaurants, shops): PostGIS, Elasticsearch geo queries, or geohash in a normal index. Updates are rare.
- **Moving** (drivers sending a location every few seconds): very high write rates on ephemeral data. Keep current locations **in memory**: Redis `GEOADD`/`GEOSEARCH` (geohash in a sorted set) or an in-memory cell index (H3) sharded by region, with a TTL so stale drivers disappear. Persist the location history asynchronously if needed.

### What it means for your design

- Size the cell to the search radius; query the cell plus neighbours.
- Shard spatial data by region or cell, and watch for hot cells (city centres, airports).
- Combine the spatial filter with other filters (driver available, vehicle type) carefully: filter by location first, then by attributes.

### Defend it

> "Driver locations update every 4 seconds, so they live in Redis using GEOADD, sharded by city, with a TTL so drivers who stop reporting drop out. Matching queries GEOSEARCH within a radius, then filters by availability. Location history goes to Kafka and a time-series store asynchronously, so it never slows the hot path."

---

## A13. Search internals

### Why interviewers ask

Search appears inside many designs (product search, log search, autocomplete). You should know why a search engine is fast and how it scales.

### The inverted index

```
Documents:                      Inverted index:
1: "red running shoes"          red      → [1, 3]
2: "blue running jacket"        running  → [1, 2]
3: "red wool jacket"            shoes    → [1]
                                jacket   → [2, 3]
                                blue     → [2]
                                wool     → [3]
```

A query for "red jacket" intersects (or unions, for OR) the posting lists [1, 3] and [2, 3], then ranks the matches.

**Text analysis** happens at index time and query time: tokenising, lowercasing, removing stop words, stemming ("running" → "run"), synonyms, n-grams for partial matching.

**Relevance:** BM25 scores documents by term frequency (more occurrences, more relevant, with diminishing returns), inverse document frequency (rare terms matter more) and document length. Business signals (popularity, recency) are combined on top.

### Scaling Elasticsearch / OpenSearch

- An index is split into **shards** (each a Lucene index), each with replicas. Queries scatter to all shards and gather the top results.
- Shard count is fixed at index creation (changing it means reindexing), so plan it from expected data size. A common guideline is tens of GB per shard.
- Indexing is **near real-time**: new documents become searchable after a refresh (default 1 second).
- Segments are immutable and merged in the background, similar to LSM compaction.

### What it means for your design

- Search is eventually consistent with the source of truth. Feed it with CDC or an outbox, and keep it rebuildable (reindex from the database into a new index, then switch an alias).
- Deep pagination is expensive (every shard must return `from + size` results); use `search_after` cursors.
- Separate indexing and query load if heavy reindexing would hurt search latency.

### Defend it

> "Products are indexed in OpenSearch from Postgres via CDC, so search lags writes by a second or two and can be fully rebuilt by reindexing into a new index behind an alias. Queries use BM25 with a popularity boost, and pagination uses search_after rather than deep offsets."

---

# Part B: Classic Designs

Each design follows the interview framework from [HLD Lesson 0](HLD.md#0-the-senior-system-design-interview): requirements, estimates, API, high-level design, then the deep dives that make the problem hard. The numbers are assumptions to state out loud, not facts to memorise.

## B1. URL shortener and Pastebin

### Requirements

- **Functional:** create a short link (or paste) and get a short URL; open the short URL; optional custom alias and expiry; visibility (public, unlisted, private) for pastes.
- **Non-functional:** reads p99 < 100 ms (redirects) / < 300 ms (pastes); 99.99% availability on reads; short codes unique and, for unlisted content, unguessable; acknowledged data never lost; read-heavy (about 100:1 for links, 20:1 for pastes).

### Estimates

```
Writes:   100M new links/month ≈ 40/s average, ~200/s peak
Reads:    100:1 → ~4,000/s average, ~20,000/s peak
Keys:     100M/month × 12 × 10 years ≈ 12B → 7 base62 chars (3.5 trillion) is plenty
Storage:  12B × ~500 B metadata ≈ 6 TB over 10 years
Pastes:   bodies average ~10 KB with a multi-MB tail → object storage
```

### API

```
POST   /api/v1/links          { "url": "...", "alias": "optional", "expiresAt": "optional" }  → 201 { "code", "shortUrl" }
GET    /{code}                → 302 Location: long URL   (pastes: 200 with content)
DELETE /api/v1/links/{code}   → 204 (owner only)
```

### High-level design

```mermaid
flowchart LR
    C["Client"] --> CDN["CDN"]
    CDN --> LB["Load balancer"]
    LB --> API["Link service<br/>(stateless)"]
    API --> R["Redis<br/>code → URL/metadata"]
    API --> DB[("Postgres<br/>links / pastes metadata")]
    API --> KGS["Key generation<br/>service"]
    API --> S3["S3<br/>paste bodies"]
    J["Expiry cleanup job"] --> DB
    J --> S3
```

### Deep dive 1: generating short codes

| Method | Collisions | Guessable | Notes |
|---|---|---|---|
| Hash of the URL, truncated | Yes, on truncation | No | Same URL gives the same code, which is wrong when owners or expiries differ |
| Random (CSPRNG) + unique constraint + retry | Rare, retried | No | Simplest correct answer at moderate write rates |
| Counter + base62 | Never | **Yes**, enumerable | Scramble with a keyed reversible permutation, or use ranges per server |
| **Key generation service** | Never at use time | No | Pre-generates random keys, hands out batches, marks them used at handout |

- The **database unique constraint** on the code is the real guarantee in every option.
- Length sets collision and guessing odds: at 600M used codes out of 3.5 trillion, about 1 in 6,000 random guesses hits something, which is too high for unlisted pastes. Use 16+ characters for those.
- A KGS keeps a table of unused keys, generated in batches with `INSERT ... ON CONFLICT DO NOTHING`. App servers claim batches with `UPDATE ... WHERE key IN (SELECT ... FOR UPDATE SKIP LOCKED LIMIT 1000) RETURNING key` and keep them in memory. A crash wastes some keys, which is harmless. Never recycle keys: old links and caches would point at the wrong content.

### Deep dive 2: the read path

- `GET /{code}` checks Redis (hit ratio is high because popularity is skewed), then Postgres.
- **301 vs 302:** a 301 is cached by browsers, so later clicks never reach you (less load, but no analytics and no way to change or expire the link). Most shorteners use 302 (or 307) so every click is counted and expiry is enforced.
- Pastes: metadata in Postgres, body in S3 under a key derived from the code. Public pastes are immutable, so the CDN caches them with a TTL capped at the expiry time. Private pastes check permissions and then return the body or a short-lived presigned URL.
- Click analytics go to Kafka asynchronously, never on the redirect path.

### Deep dive 3: writes across two stores and expiry

- Insert the metadata row as `PENDING` (this also reserves the code), upload the body to S3, then mark it `READY`. Readers ignore pending rows, and a cleanup job removes stale pending rows and their objects.
- Expiry is enforced at read time (`expires_at < now()` returns 410), and a background job deletes expired rows and objects in batches (index on `expires_at`, or time-partitioned tables).

### What a senior adds

- Abuse: rate limits on creation, malware and phishing URL scanning, blocking reserved words and offensive aliases.
- Unlisted pastes: `Referrer-Policy: no-referrer`, `noindex`, and rate-limiting 404s to slow enumeration.
- Scale: one Postgres primary handles these writes comfortably; shard by code only if storage forces it.

### Defend it

> "A KGS hands out pre-generated random 7-character base62 codes in batches, with a unique constraint as the backstop, so codes can't collide or be enumerated. Redirects are 302 so we keep analytics and expiry, served from Redis and Postgres replicas. Paste bodies live in S3 with a pending/ready flag for consistency with the metadata row, public pastes go through the CDN, and expiry is enforced at read time with a background cleanup."

---

## B2. Distributed rate limiter

### Requirements

- **Functional:** limit requests per client (user, API key, IP) per rule; return 429 with retry information; configurable rules.
- **Non-functional:** adds < 2 ms p99; highly available (the limiter must not take the API down); accurate enough (small overshoot acceptable); scales to millions of clients.

### Estimates

```
Traffic:  1M requests/s across the gateway fleet
State:    10M active clients × ~100 B per bucket ≈ 1 GB → fits in a Redis cluster
```

### High-level design

```mermaid
flowchart LR
    C["Clients"] --> GW["API gateways<br/>(limiter middleware)"]
    GW --> RC["Redis Cluster<br/>buckets by client key"]
    GW --> SVC["Backend services"]
    CFG["Rules config<br/>(DB + cache)"] --> GW
```

### Deep dive 1: algorithm

Token bucket per (client, rule): capacity B allows bursts, refill rate R sets the sustained limit. State is two numbers (tokens, last refill time). A sliding window counter is the alternative when you need precise per-window limits. See [HLD Lesson 24](HLD.md#24-rate-limiting).

### Deep dive 2: atomicity and accuracy across gateways

- Read-modify-write from many gateways races, so each check is one atomic Lua script in Redis (read tokens, refill, decrement, write, set TTL).
- Use Redis server time inside the script to avoid gateway clock skew.
- Shard buckets across the Redis Cluster by client key; all of one client's state is on one node.
- **Hot clients** (one huge API customer) concentrate on one Redis node: give them local pre-allocated token batches (take 100 tokens at a time from Redis and spend them locally), accepting slight inaccuracy.

### Deep dive 3: failure behaviour

- Redis timeout of a few milliseconds; if Redis is unavailable, **fail open** with a conservative in-memory limit per gateway, and alert. Failing closed would turn a Redis blip into a total outage.
- Rules are cached in each gateway and refreshed periodically, so rule storage isn't on the hot path.

### What a senior adds

- Layers: coarse per-IP limits at the CDN/WAF for DDoS, per-key quotas at the gateway, and concurrency limits inside services for self-protection.
- Different limits per tier (free versus paid), and clear headers (`Retry-After`, remaining quota).

### Defend it

> "Token buckets per client and rule, stored in a Redis Cluster sharded by client key and updated by a single atomic Lua script using Redis time, so concurrent gateways can't overspend. Very hot clients take token batches locally. If Redis is slow or down, gateways fail open with a local limit, because the limiter must never become the reason the API is down."

---

## B3. News feed

### Requirements

- **Functional:** post; follow users; view a home feed of followed users' posts, newest or ranked first, paginated.
- **Non-functional:** feed load p99 < 200 ms; eventual consistency (a post may take seconds to appear for followers, but the author sees it immediately); 99.99% availability for reading; very read-heavy.

### Estimates

```
DAU 200M, 2 posts/day, 20 feed loads/day
Posts:      400M/day ≈ 4,000/s average, ~15,000/s peak
Feed reads: 4B/day ≈ 40,000/s average, ~150,000/s peak
Average follows: 200; some accounts have 100M+ followers
```

### High-level design

```mermaid
flowchart LR
    U["Client"] --> API["Feed API"]
    U --> PS["Post service"]
    PS --> PDB[("Posts DB<br/>sharded by author")]
    PS --> K["Kafka: post-created"]
    K --> FO["Fan-out workers"]
    FO --> FC["Feed cache (Redis)<br/>user → list of post IDs"]
    FO --> G[("Follow graph")]
    API --> FC
    API --> PC["Post cache"]
    API --> CEL["Celebrity posts cache"]
```

### Deep dive 1: fan-out on write vs read

| | Fan-out on write (push) | Fan-out on read (pull) |
|---|---|---|
| On post | Insert the post ID into every follower's feed | Nothing extra |
| On read | Read one precomputed list | Query every followed account and merge |
| Good for | Most users: fast reads | Accounts with huge follower counts |
| Breaks on | Celebrities: one post means 100M writes | Users who follow thousands of accounts |

**Hybrid (the standard answer):**
- Normal authors: push post IDs into followers' feed lists in Redis (capped at, say, the latest 800 IDs).
- Celebrities (above a follower threshold): not fanned out. At read time, fetch recent posts from the few celebrities the user follows (heavily cached, because everyone reads them) and merge with the precomputed feed.
- Inactive users: skip fan-out for them and build their feed on demand when they return.

### Deep dive 2: hydration and caching

- Feed lists store only IDs. The API fetches post bodies and author info in batches from a post cache, then the database for misses.
- Like and comment counts come from separate counters (eventually consistent, possibly approximate), not from the post row on every like.
- Cursor pagination over the feed (by post ID or score), never offsets.

### Deep dive 3: consistency and edge cases

- Author read-your-writes: insert the new post into the author's own feed synchronously, or have the client render it locally.
- Deletes and privacy changes: remove from feed caches asynchronously, and filter at hydration time (a deleted or now-private post is dropped when its body is fetched).
- Ranking: a ranking service scores candidates (recency, affinity, engagement). The feed then becomes "candidate generation + ranking", which tolerates eventual consistency well.

### What a senior adds

- Feed cache is rebuildable from the posts and follow graph; size it for active users only.
- Kafka decouples posting from fan-out, so a celebrity spike creates lag, not failed posts.
- Hot posts: in-process caches and key replication for viral post bodies and counters.

### Defend it

> "Hybrid fan-out: posts from normal accounts are pushed as IDs into followers' Redis feed lists via Kafka workers, while celebrity posts are pulled at read time from a heavily cached per-author timeline and merged. Feeds hold IDs only and are hydrated in batches from a post cache. Authors see their own post immediately, everyone else within seconds, and counts are approximate and eventually consistent."

---

## B4. Chat and messaging

### Requirements

- **Functional:** 1:1 and group chats; send and receive in real time; message history; delivered and read receipts; online presence; offline users get messages later (plus a push notification).
- **Non-functional:** delivery p99 < 500 ms for online users; messages never lost once acknowledged; ordered within a conversation; very high write volume; 99.99% availability.

### Estimates

```
DAU 500M, 40 messages/day → 20B/day ≈ 200,000/s average, ~1M/s peak
Concurrent connections: ~100M+ → at ~100k per gateway server, 1,000+ gateways
Storage: 20B × ~200 B ≈ 4 TB/day
```

### High-level design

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

### Deep dive 1: send path and delivery guarantees

1. The client sends the message with a **client-generated message ID** (for idempotent retries) over its WebSocket.
2. The message service assigns a **per-conversation sequence number**, persists it, and only then **acknowledges** to the sender (one tick).
3. It publishes to Kafka keyed by conversation ID (ordered per conversation).
4. Delivery workers look up each recipient's gateway in the registry and push. The recipient's client acknowledges receipt (two ticks).
5. Offline recipients get a push notification and fetch missed messages on reconnect by asking for everything after their last seen sequence number.

The WebSocket is a delivery optimisation; the database is the source of truth. Retries are safe because the message ID is deduplicated.

### Deep dive 2: storage and ordering

- Cassandra/ScyllaDB with `PRIMARY KEY ((conversation_id, bucket), seq)`: writes are appends, reads are "latest N in a conversation". Time buckets stop huge group chats from creating unbounded partitions.
- Ordering comes from the per-conversation sequence (one writer per conversation, e.g. the Kafka partition owner or a counter), not from client clocks.

### Deep dive 3: groups and presence

- Small groups: fan out on write to each member's delivery queue. Very large groups or channels: store once and let members pull, like the celebrity case.
- Presence: gateways send heartbeats to Redis with a short TTL. Broadcast presence changes only to contacts who are online and viewing, and batch or debounce them, because presence updates are far more frequent than messages.

### What a senior adds

- End-to-end encryption changes the server's role: it routes opaque ciphertext, and features like server-side search disappear.
- Gateway deploys: drain connections gradually with jittered client reconnects to avoid a stampede.
- Multi-device: each device has its own delivery cursor.

### Defend it

> "Clients hold WebSockets to a gateway tier, with a Redis registry mapping users to gateways. A message is persisted with a per-conversation sequence number before it's acknowledged, then routed through Kafka keyed by conversation to the recipient's gateway, or to push notifications if they're offline. Client-generated message IDs make retries idempotent, and reconnecting clients fetch everything after their last sequence number, so nothing is lost even if a socket drops."

---

## B5. Notification system

### Requirements

- **Functional:** services send notifications to users over push, SMS and email; user preferences and opt-outs; templates; scheduled and bulk sends.
- **Non-functional:** reliable (at-least-once, no silent drops); deduplicated (no double SMS); priority (security codes before marketing); respects provider rate limits; scales to bulk campaigns of tens of millions.

### High-level design

```mermaid
flowchart LR
    SVC["Producer services"] --> API["Notification API<br/>(idempotency key)"]
    API --> PREF["Preferences + templates"]
    API --> Q1["Queue: high priority"]
    API --> Q2["Queue: bulk"]
    Q1 --> W["Channel workers<br/>push / SMS / email"]
    Q2 --> W
    W --> P1["APNs / FCM"]
    W --> P2["SMS provider"]
    W --> P3["Email provider"]
    W --> LOG[("Delivery log")]
    W --> DLQ["DLQ"]
```

### Deep dive 1: reliability and deduplication

- Producers send an idempotency key (e.g. `order-123-shipped`). The API stores it and drops repeats.
- Workers record each attempt in a delivery log keyed by (notification, channel), so a redelivered message doesn't send a second SMS.
- Retries with exponential backoff for provider errors; permanent failures (invalid number, unsubscribed) are not retried; exhausted retries go to a DLQ.
- Provider callbacks (delivered, bounced) update the log and suppress future sends to bad addresses.

### Deep dive 2: priority, rate limits and bulk

- Separate queues or topics per priority so a 20M-user campaign never delays a login code.
- Per-provider token buckets match their rate limits; multiple providers per channel for failover.
- Bulk sends are expanded in batches by a scheduler, spread over time, and respect quiet hours and user time zones.

### What a senior adds

- Preference checks at send time (not just at enqueue), because users may opt out in between.
- Template versioning and localisation; aggregation ("5 people liked your post") to avoid spam.
- Compliance: unsubscribe links, consent records, regional regulations.

### Defend it

> "The notification API dedupes by idempotency key, applies preferences and templates, and enqueues by priority, so security codes never queue behind campaigns. Channel workers send through providers with per-provider rate limits and failover, record every attempt to avoid duplicates on redelivery, retry transient errors with backoff and park permanent failures in a DLQ."

---

## B6. Ticket booking

### Requirements

- **Functional:** browse events and seat maps; reserve seats for a short time; pay and confirm; release on timeout or failure.
- **Non-functional:** **never double-book a seat** (strong consistency on reservations); browsing is eventually consistent and highly available; handle massive spikes on popular releases (millions of users for thousands of seats); fairness.

### High-level design

```mermaid
flowchart LR
    U["Users"] --> CDN["CDN<br/>event pages"]
    U --> WR["Virtual waiting room"]
    WR --> BK["Booking service"]
    U --> EV["Event service<br/>(cached reads)"]
    BK --> DB[("Postgres<br/>seats, reservations")]
    BK --> R["Redis<br/>seat holds with TTL"]
    BK --> PAY["Payment service"]
    EX["Expiry worker"] --> DB
```

### Deep dive 1: preventing double booking

The reservation must be atomic in the source of truth:

```sql
-- Option A: conditional update on the seat row
UPDATE seats
   SET status = 'HELD', held_by = :user, hold_expires_at = now() + interval '10 minutes'
 WHERE event_id = :event AND seat_id = :seat
   AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires_at < now()));
-- 1 row updated → you hold it; 0 rows → someone else does

-- Option B: unique constraint on confirmed bookings
CREATE UNIQUE INDEX one_booking_per_seat ON bookings (event_id, seat_id) WHERE status = 'CONFIRMED';
```

- Holds expire so abandoned carts release seats; an expiry worker (or the conditional update itself) reclaims them.
- Payment uses an idempotency key; confirmation happens only if the hold is still valid and owned by this user.
- A Redis hold with TTL (`SET seat:{event}:{seat} user NX EX 600`) can absorb the read-heavy "is it free?" checks, but the database update is the final authority.

### Deep dive 2: surviving the spike

- **Virtual waiting room:** users join a queue and are admitted at a rate the booking service can handle; everyone else sees their position. This turns an unmanageable spike into a steady flow and gives fairness (first come, first served).
- Event and seat-map pages are served from the CDN and cache with short TTLs. The seat map may be slightly stale; the reservation step is the real check.
- Pre-scale before known on-sale times, and shed load at the edge.

### What a senior adds

- Seat-level contention is per row, so it scales across seats; for general admission (one counter), use a conditional decrement or pre-split inventory into buckets.
- Bot protection: CAPTCHAs, per-account limits, verified fan programmes.

### Defend it

> "Reservations are a conditional update on the seat row, or a unique constraint on confirmed bookings, so two users can't both get the seat. Holds expire after 10 minutes and confirmation requires a valid hold plus an idempotent payment. Browsing is served from CDN and cache, and popular on-sales go through a virtual waiting room that admits users at the rate the booking service can take."

---

## B7. Payment system

### Requirements

- **Functional:** accept payments from customers to merchants via external payment providers (PSPs); refunds; track every money movement; pay out merchants.
- **Non-functional:** **exactly-once effect** (never double-charge, never lose a payment); strong consistency and full auditability; high availability for checkout; security and PCI compliance; reconciliation with providers and banks.

### High-level design

```mermaid
flowchart LR
    C["Checkout"] --> PAPI["Payment API<br/>(idempotency keys)"]
    PAPI --> PDB[("Payments DB<br/>state machine")]
    PAPI --> PSP["External PSP<br/>(Stripe, Adyen)"]
    PSP -->|"webhooks"| WH["Webhook handler"]
    WH --> PDB
    PDB -->|"outbox"| K["Kafka"]
    K --> LED["Ledger service<br/>(double-entry, append-only)"]
    REC["Reconciliation job"] --> LED
    REC --> SET["PSP settlement files"]
```

### Deep dive 1: idempotency end to end

- The client sends an `Idempotency-Key` per checkout attempt. The payment API inserts it under a unique constraint before doing anything ([HLD Lesson 27](HLD.md#27-idempotency-and-delivery-semantics)).
- The same key (or a derived one) is passed to the PSP, so the external charge is also deduplicated.
- The external call happens outside any database transaction, and the result is stored in a second transaction.

### Deep dive 2: the payment state machine and unknown outcomes

```
CREATED → AUTHORISING → AUTHORISED → CAPTURED → (REFUNDED)
                 │
                 └→ FAILED
```

- A timeout from the PSP doesn't mean failure. The payment stays `AUTHORISING` (unknown), and a recovery job queries the PSP by idempotency key, or the webhook arrives and resolves it. **Never retry with a new key** on an unknown outcome.
- Webhooks are delivered at least once and out of order: verify signatures, deduplicate by event ID, and only allow valid state transitions.

### Deep dive 3: the ledger and reconciliation

- A **double-entry ledger**: every movement is recorded as balanced debit and credit entries (customer → merchant → fees). Entries are **append-only**; corrections are new entries, never updates.
- Balances are derived from entries (or maintained alongside them in the same transaction).
- **Reconciliation:** daily jobs compare internal records with PSP settlement reports and bank statements, and flag mismatches for investigation. This is how you catch the bugs and edge cases that no design fully prevents.

### What a senior adds

- PCI scope reduction: card details are tokenised by the PSP and never touch our servers.
- Money as integer minor units (pence) or decimal types, never floating point; currency on every amount.
- Synchronous replication and point-in-time recovery for the payments database (RPO = 0).

### Defend it

> "Idempotency keys run end to end, from client to our API to the PSP, so retries can't double-charge. Payments are a state machine, and a PSP timeout leaves the payment in an unknown state that a recovery job or webhook resolves, never a blind retry. Every movement goes into an append-only double-entry ledger via the outbox, and daily reconciliation against PSP settlement files catches anything that slipped through."

---

## B8. Image and video upload and delivery

### Requirements

- **Functional:** upload images and videos from web and mobile; serve them in several sizes or bitrates; viewable within a couple of seconds of upload even if not all versions are ready.
- **Non-functional:** uploads survive flaky mobile connections; fast delivery worldwide (p99 ~100 to 200 ms on CDN hits); acknowledged uploads never lost; very read-heavy; bytes never pass through app servers.

### Estimates

From [HLD Lesson 3](HLD.md#3-back-of-the-envelope-estimation): 50M uploads/day, ~1,500 writes/s at peak, ~150,000 reads/s at peak, ~100 TB/day of originals, ~10 GB/s egress.

### High-level design

```mermaid
flowchart LR
    C["Client"] -->|"1. request upload"| API["Upload API"]
    API --> DB[("Metadata DB<br/>status per version")]
    API -->|"2. presigned multipart URLs"| C
    C -->|"3. upload parts directly"| S3O["S3: originals"]
    S3O -->|"4. ObjectCreated event"| Q["Queue"]
    Q --> W["Processing workers<br/>resize / transcode"]
    W --> S3D["S3: derived versions"]
    W --> DB
    V["Viewer"] --> CDN["CDN"]
    CDN --> S3D
    CDN --> S3O
```

### Deep dive 1: the upload path (what never touches app servers)

- The app servers handle **metadata and authorisation only**. The bytes go client → S3 directly via presigned **multipart** upload URLs; each part retries independently, so a dropped mobile connection resumes rather than restarting.
- The metadata row starts as `UPLOADING`. S3's completion event (or a client "complete" call that the server verifies) moves it to `UPLOADED`.
- Content type and size are constrained in the presigned request; content is validated and scanned asynchronously.

### Deep dive 2: processing and progressive availability

- Workers consume upload events and generate thumbnail, feed and full sizes (or HLS/DASH renditions at several bitrates for video). Each version has its own status.
- The photo is viewable as soon as **any** usable version exists, which can be the original (served through the CDN, resized at the edge if available) while the others are produced. Clients pick the best version marked ready.
- Processing is idempotent (output keys are deterministic), so retries and duplicate events are safe. Failed jobs retry, then go to a DLQ.

### Deep dive 3: delivery and cost

- Versioned, immutable object keys allow year-long CDN caching with no invalidation.
- Video: segmented adaptive streaming so players switch bitrate with network conditions.
- Originals tier down to infrequent-access and archive storage via lifecycle rules; hot derived versions stay in standard storage.
- The uploader sees their upload immediately (read-your-writes on their own metadata); other users see it when it propagates.

### Defend it

> "The API only creates a metadata row and returns presigned multipart URLs, so clients upload straight to S3 and resume after drops. S3 events trigger idempotent workers that build each size, with a status per version, so the photo is viewable from the first ready version within a second or two. Everything is served from the CDN with immutable keys, and originals tier down to cheaper storage over time."

---

## B9. Search autocomplete

### Requirements

- **Functional:** as the user types, suggest the top 5 to 10 completions for the prefix, ranked by popularity (optionally personalised).
- **Non-functional:** p99 < 50 to 100 ms per keystroke; very high read rate; suggestions can be minutes to hours stale; filter offensive suggestions.

### Estimates

```
DAU 100M × 10 searches × ~6 keystrokes ≈ 6B requests/day ≈ 70,000/s average, ~200,000/s peak
```

### High-level design

```mermaid
flowchart LR
    U["Browser<br/>debounced requests"] --> CDN["CDN / edge cache<br/>by prefix"]
    CDN --> AS["Autocomplete service<br/>in-memory tries"]
    LOGS["Search logs"] --> K["Kafka"]
    K --> AGG["Aggregation job<br/>counts per query, per window"]
    AGG --> BUILD["Trie builder"]
    BUILD --> SNAP["Trie snapshots (S3)"]
    SNAP --> AS
```

### Deep dive 1: the data structure

- A **trie** of queries, where each node stores the **precomputed top K completions** for its prefix. A lookup is just walking to the prefix node: O(length of prefix), no traversal of the subtree at query time.
- Built offline from aggregated query counts (with decay so recent popularity matters), serialised, and loaded into memory by the service. Swap in new snapshots periodically (blue-green style).
- Alternatives: Redis sorted sets per prefix, or a search engine's completion suggester.

### Deep dive 2: serving at keystroke rates

- The client debounces (e.g. 100 to 150 ms) and caches recent responses locally.
- Short prefixes are extremely common and identical for everyone, so cache them at the CDN with a short TTL.
- Shard the trie by prefix range if it doesn't fit on one machine; replicate each shard for throughput.
- Personalisation: merge a small per-user list (recent searches) with global suggestions at request time.

### What a senior adds

- Separate the write path (logs → aggregation → build) from the read path entirely; the read path never computes counts.
- Blocklists and moderation applied at build time, with an emergency override list at serve time.

### Defend it

> "An offline pipeline aggregates search logs with time decay and builds a trie where every node holds its precomputed top 10, so serving is a walk to the prefix node in memory. Snapshots are swapped in every few minutes. Clients debounce, and short prefixes are cached at the CDN, so most keystrokes never reach the service."

---

## B10. Top-K and trending

### Requirements

- **Functional:** most viewed videos, top hashtags or trending products over sliding windows (last 5 minutes, hour, day), globally and per region.
- **Non-functional:** ingest a very high event rate; results refreshed every few seconds to minutes; approximate counts acceptable for trending (exact needed for anything billed).

### Estimates

```
Events: 1M views/s; distinct items per hour: hundreds of millions
Exact counting of every item in memory per window is expensive → approximate and pre-aggregated
```

### High-level design

```mermaid
flowchart LR
    E["View events"] --> K["Kafka<br/>key = item_id"]
    K --> SP["Stream processors<br/>(Flink / Kafka Streams)<br/>per-partition counts"]
    SP --> MERGE["Merge top-K<br/>per window"]
    MERGE --> R["Redis sorted sets<br/>top-K per window/region"]
    API["Trending API"] --> R
    K --> BATCH["Batch job (exact)<br/>data warehouse"]
```

### Deep dive 1: counting at scale

- Partition events by item ID so each processor counts a disjoint set of items, aggregating in memory per **tumbling window** (e.g. 1 minute).
- Each processor emits its local top K per window; a merger combines them. (Local top-K merging is exact if each item lives on exactly one partition.)
- Sliding windows are built from the small tumbling buckets: "last hour" = sum of the last 60 one-minute buckets.
- For unbounded distinct items, a **Count-Min Sketch** plus a min-heap keeps memory fixed with small overcounts.

### Deep dive 2: hot items and correctness

- A viral item makes one partition hot: pre-aggregate on the producer or in a first stage keyed by `item_id + random suffix`, then combine.
- **Lambda-style split:** the streaming path gives fast approximate results; a batch job over the event log computes exact counts for reporting and billing.

### Defend it

> "View events go to Kafka keyed by item, stream processors count per item in one-minute tumbling windows, emit local top-K lists that a merger combines, and the result lands in Redis sorted sets per window and region. Sliding windows are sums of minute buckets. Hot items are pre-aggregated with a salted key, and exact counts for billing come from a separate batch job over the same log."

---

## B11. Distributed job scheduler

### Requirements

- **Functional:** schedule one-off and recurring (cron) jobs; run them on a worker fleet; retries; status and history; cancel.
- **Non-functional:** jobs run at their scheduled time (within seconds); **each run happens at least once and, ideally, effectively once**; scales to millions of scheduled jobs; survives node failures.

### High-level design

```mermaid
flowchart LR
    API["Scheduler API"] --> DB[("Jobs DB<br/>next_run_at index")]
    SCH["Scheduler nodes<br/>poll due jobs"] --> DB
    SCH --> Q["Queue / Kafka<br/>ready jobs"]
    Q --> W["Worker fleet"]
    W --> DB
    W --> DLQ["DLQ"]
```

### Deep dive 1: claiming due jobs without double-running

- Jobs table with `next_run_at` (indexed) and `status`. Several scheduler nodes poll for due jobs and claim them atomically:

```sql
UPDATE jobs SET status = 'QUEUED', locked_by = :node, locked_until = now() + interval '5 minutes'
 WHERE id IN (
   SELECT id FROM jobs
    WHERE next_run_at <= now() AND status = 'SCHEDULED'
    ORDER BY next_run_at
    LIMIT 500
    FOR UPDATE SKIP LOCKED)
RETURNING id;
```

- `SKIP LOCKED` lets nodes claim disjoint batches without blocking each other. No single leader is needed (or use leader election via etcd if you prefer one active scheduler).
- For recurring jobs, compute and store the next `next_run_at` when a run is enqueued.

### Deep dive 2: execution guarantees

- Workers heartbeat while running. If a worker dies, the lease (`locked_until`) expires and the run is retried, so a run can happen twice: **job handlers must be idempotent** (each run has a run ID used for deduplication downstream).
- Retries with exponential backoff, then DLQ and alerting.
- Long jobs checkpoint progress so a retry resumes instead of restarting.

### Deep dive 3: scale

- Millions of jobs: partition the jobs table by `next_run_at` time buckets or shard by job ID, with scheduler nodes owning partitions.
- Timing precision: polling every second gives roughly 1-second accuracy. For very precise or very high-volume delays, use a hierarchical **timing wheel** in memory, fed from the database.
- In Spring, `@Scheduled` plus **ShedLock** gives single-execution per cluster for simple internal jobs; a dedicated scheduler service (or Temporal, Quartz in clustered mode) handles the general case.

### Defend it

> "Jobs live in Postgres indexed by next_run_at. Scheduler nodes claim due jobs in batches with FOR UPDATE SKIP LOCKED, so they share work without a single leader, and push them to a queue for workers. Workers hold leases with heartbeats, so a crashed worker's job is retried, which means handlers must be idempotent using a run ID. Recurring jobs get their next run time written when they're enqueued."

---

## B12. Ride sharing and proximity search

### Requirements

- **Functional:** riders request a ride; nearby available drivers are matched; drivers stream location; riders see the driver approaching; trip lifecycle and pricing.
- **Non-functional:** match in a few seconds; location updates every ~4 s from millions of drivers; a driver must not be assigned two rides at once (strong consistency on assignment); high availability per city.

### Estimates

```
Active drivers: 2M, location every 4 s → 500,000 updates/s
Ride requests: ~10,000/s at peak
Location data is ephemeral: only the latest position matters for matching
```

### High-level design

```mermaid
flowchart LR
    D["Driver app"] -->|"location every 4 s"| LS["Location service"]
    LS --> GEO["Geo index (Redis GEO / H3 cells)<br/>sharded by city"]
    LS --> K["Kafka: location history"]
    R["Rider app"] --> RS["Ride service"]
    RS --> MATCH["Matching service"]
    MATCH --> GEO
    MATCH --> DLOCK["Driver assignment<br/>(atomic claim)"]
    RS --> DB[("Trips DB")]
    RS -->|"WebSocket / push"| R
    RS -->|"offers"| D
```

### Deep dive 1: handling 500,000 location writes per second

- Keep only the **latest** location per driver, in memory: Redis `GEOADD` per city shard, or an in-memory H3 cell index. Writes overwrite; a TTL removes drivers who stop reporting.
- Never write every update to the primary database. Stream history to Kafka for analytics, ETA models and trip records.
- Shard by city or region: matching is local, and hot cities get more shards.

### Deep dive 2: matching without double assignment

1. Query nearby available drivers (`GEOSEARCH` within a radius, or the rider's H3 cell plus neighbours), expanding the radius if too few.
2. Rank by ETA (road distance, not straight-line), rating and other signals.
3. Offer to the best driver with a short timeout. The assignment is an **atomic claim**: `SET driver:{id}:ride {rideId} NX EX 30` in Redis, or a conditional update `UPDATE drivers SET current_ride = ? WHERE id = ? AND current_ride IS NULL`. If the claim fails or the driver declines, move to the next candidate.
4. On accept, create the trip in the trips database (the durable record).

### Deep dive 3: real-time updates and resilience

- Rider and driver apps hold WebSockets (or use push) to receive offers and live location.
- City-level isolation (a cell-based architecture): a failure in one city's shard doesn't affect others.
- Surge pricing from supply and demand per cell, computed from the same location stream.

### Defend it

> "Driver locations are high-volume and ephemeral, so only the latest position per driver lives in an in-memory geo index sharded by city, with a TTL for stale drivers, and history streams to Kafka. Matching queries nearby cells, ranks by ETA, and assigns with an atomic claim on the driver so two riders can't get the same driver. The trip record is the only thing written durably on the hot path."

---

## Where to go from here

1. Pick a design from Part B and do it yourself on a whiteboard, timed, before reading it.
2. For each box you draw, answer the three questions from [HLD Lesson 34](HLD.md#34-the-hld-checklist-and-the-pushback-bank): which requirement, what cost, what happens on failure.
3. When the interviewer asks "why?", go one level down into Part A.
