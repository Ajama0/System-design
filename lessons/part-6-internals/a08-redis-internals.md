# A8: Redis internals

> ← [A7, Kafka internals](a07-kafka-internals.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A9, Time, clocks and ordering](a09-time-and-clocks.md) →

## Why interviewers ask

Redis is in almost every design as a cache, rate limiter, lock or leaderboard. Interviewers check whether you know its durability and concurrency model.

## Execution model

- Commands execute on a **single main thread** (I/O threads exist for network handling in newer versions). Each command is atomic, and there are no locks to worry about.
- That's why `INCR`, `SET NX`, and **Lua scripts** (`EVAL`, run atomically) are safe building blocks for counters, locks and rate limiters.
- The flip side: one slow command (`KEYS *`, a huge `SMEMBERS`, an expensive Lua script) blocks everyone. Use `SCAN` and bounded operations.

## Persistence

| Mode | How | Data loss on crash |
|---|---|---|
| None | Pure cache | Everything |
| RDB snapshots | Periodic fork and dump | Everything since the last snapshot |
| AOF, `appendfsync everysec` | Append every write, fsync each second | About 1 second |
| AOF, `appendfsync always` | fsync every write | Minimal, but much slower |

Replication to replicas is **asynchronous**, so a failover can lose recent writes. Treat Redis as rebuildable unless you deliberately accept these limits.

## Expiry and eviction

- **Expiry:** lazy (checked on access) plus active sampling of keys with TTLs, about 10 times a second. Expired keys may sit in memory briefly but are never returned.
- **Eviction** when `maxmemory` is reached: `allkeys-lru`, `allkeys-lfu`, `volatile-*` (only keys with TTLs), or `noeviction` (writes fail). For a cache, use `allkeys-lru` or `allkeys-lfu`.

## Scaling

- **Replication + Sentinel:** one primary, replicas, automatic failover.
- **Redis Cluster:** 16,384 hash slots spread across primaries, each with replicas. Clients learn the slot map and follow `MOVED` redirects. Multi-key operations only work when keys share a slot (use hash tags: `{user42}:cart`, `{user42}:profile`).

## Distributed locks and their limits

`SET lock:job token NX PX 30000` gives a lock with an expiry; release only if the token matches (via Lua). But a client paused longer than the TTL can believe it still holds the lock. Redlock (multiple independent Redis nodes) is debated for this reason. For correctness-critical locks, use **fencing tokens** checked by the resource, or a consensus store (etcd, ZooKeeper).

## What it means for your design

- Great for caches, counters, rate limiting, sessions, leaderboards (sorted sets), pub/sub and short-lived coordination.
- Not your system of record, unless you've explicitly designed for its persistence and failover semantics.
- Watch for hot keys and big keys, both of which concentrate load on one node.

## Going deeper

### Data structures and their costs

| Structure | Typical commands | Complexity | Uses |
|---|---|---|---|
| String | `GET`, `SET`, `INCR`, `SETNX` | O(1) | Cache values, counters, locks |
| Hash | `HGET`, `HSET`, `HINCRBY` | O(1) per field | Objects, per-field counters, token buckets |
| List | `LPUSH`, `RPOP`, `LRANGE` | O(1) ends, O(N) ranges | Simple queues, recent items |
| Set | `SADD`, `SISMEMBER`, `SINTER` | O(1) membership | Tags, unique members, mutual follows |
| Sorted set | `ZADD`, `ZRANGE`, `ZREVRANK`, `ZRANGEBYSCORE` | O(log N) | Leaderboards, top-K, time-ordered jobs, sliding windows |
| HyperLogLog | `PFADD`, `PFCOUNT` | O(1), ~12 KB | Unique counts |
| Bitmap | `SETBIT`, `BITCOUNT` | O(1) per bit | Daily active flags, feature sets |
| Geo | `GEOADD`, `GEOSEARCH` | O(log N) + results | Nearby search |
| Stream | `XADD`, `XREADGROUP`, `XACK` | O(1) append | Event logs with consumer groups |

Small hashes, sets and sorted sets use compact encodings (listpacks) that save a lot of memory; very large collections switch to full data structures.

**Big keys** (a sorted set with 10 million members, a 50 MB string) are dangerous: deleting or reading them blocks the single thread, and they can't be spread across a cluster. Use `UNLINK` (asynchronous free) instead of `DEL` for big keys, and split them by design.

### Atomicity options

- **Single commands** are atomic.
- **`MULTI`/`EXEC` transactions:** queue commands and execute them together, without interleaving. No rollback on errors; `WATCH` gives optimistic check-and-set.
- **Lua scripts / functions:** arbitrary logic executed atomically. Keep them short; a slow script blocks everything.
- In **Redis Cluster**, multi-key operations and scripts require all keys in the **same hash slot**: use hash tags (`{user:42}:cart`, `{user:42}:views`).

### Persistence in practice

- **RDB:** `fork()` and write a snapshot. Forking a large instance briefly pauses it and copy-on-write can double memory under heavy writes; plan memory headroom.
- **AOF:** append every write; `everysec` fsync is the common setting (≤ ~1 s loss). AOF rewrite compacts it in the background.
- **Both** together are common: AOF for durability, RDB for fast restarts and backups.

### Replication, Sentinel and Cluster

- **Replication is asynchronous.** `WAIT numreplicas timeout` makes a client wait until N replicas acknowledge, reducing (not eliminating) loss on failover.
- **Sentinel:** monitors a primary and replicas, runs failover by quorum, and tells clients the new primary.
- **Cluster:** 16,384 hash slots across primaries, each with replicas; automatic failover per shard; clients route by slot and follow `MOVED`/`ASK` redirects. Resharding moves slots live.
- During failover, writes acknowledged by the old primary but not replicated are lost; a partitioned primary may accept writes briefly before it stops (bounded by settings like `min-replicas-to-write`).

### Memory management

- `maxmemory` plus an eviction policy: `allkeys-lru` / `allkeys-lfu` for caches; `volatile-*` only evicts keys with TTLs; `noeviction` makes writes fail when full (for data that must not be silently dropped).
- Memory fragmentation and the overhead per key (tens of bytes) matter at hundreds of millions of keys; use hashes to group small values.

### Pub/Sub vs Streams

| | Pub/Sub | Streams |
|---|---|---|
| Delivery | Fire-and-forget to currently connected subscribers | Persisted log; consumer groups with acknowledgements |
| Missed messages | Lost if a subscriber is disconnected | Read later from the last ID |
| Use | Real-time fan-out to online nodes (WebSocket routing) | Lightweight durable queues |

### Common production issues

| Issue | Cause | Fix |
|---|---|---|
| Latency spikes | `KEYS *`, big key deletes, long Lua scripts, fork for RDB | `SCAN`, `UNLINK`, short scripts, memory headroom |
| Hot key | One key gets most traffic | Local caching, key replication, read replicas |
| Memory exhaustion | No `maxmemory`, missing TTLs | Limits, TTLs, eviction policy |
| Lost writes on failover | Async replication | Treat as cache or accept bounded loss; `WAIT` for important writes |
| Cross-slot errors in Cluster | Multi-key ops on different slots | Hash tags |

## The follow-up ladder

1. **"Why is the Lua rate-limit script safe without locks?"** → Redis executes each script atomically on its main thread, so no other command interleaves.
2. **"What's the catch with that model?"** → One slow command or script blocks every client; big keys and `KEYS *` cause latency spikes.
3. **"Can you lose data?"** → Yes: persistence is periodic or per-second, and replication is async, so failover can drop recent writes. That's why it holds caches and counters, not the source of truth.
4. **"How do you scale past one node?"** → Redis Cluster shards 16,384 slots across primaries with replicas; related keys share a slot via hash tags.

---

## Defend it

> "Redis holds the rate-limit buckets and cached reads. Its single-threaded execution makes the Lua token-bucket script atomic without locks. It's replicated with automatic failover, but replication is async, so it's never the source of truth: losing a few seconds of rate-limit state is harmless, and the cache rebuilds from Postgres."

---

## Check yourself

<details>
<summary>1. Why should you use `UNLINK` instead of `DEL` for large keys?</summary>

`DEL` frees memory synchronously on the main thread, blocking all clients for large keys. `UNLINK` removes the key immediately and frees memory in a background thread.
</details>

<details>
<summary>2. How do you make a Lua script work in Redis Cluster when it touches two keys?</summary>

Put both keys in the same hash slot using a hash tag, e.g. `{user42}:tokens` and `{user42}:ts`, so only the tag is hashed.
</details>

<details>
<summary>3. When would you choose Redis Streams over Pub/Sub?</summary>

When messages must not be lost if a consumer is disconnected: Streams persist entries and track consumer groups with acknowledgements; Pub/Sub only delivers to currently connected subscribers.
</details>

<details>
<summary>4. Which eviction policy suits a pure cache, and which suits data you must not drop silently?</summary>

`allkeys-lru` or `allkeys-lfu` for a cache; `noeviction` (writes fail when full, so you notice) for data that must not disappear.
</details>

---

## Recap

- Single-threaded command execution makes commands, transactions and Lua scripts atomic; slow operations block everyone.
- Choose the structure for the access pattern; avoid big keys.
- Persistence (RDB, AOF) and async replication bound, but don't eliminate, data loss.
- Sentinel for failover, Cluster for sharding (hash slots, hash tags).
- Configure memory limits and eviction deliberately.

---

**Next: [A9, Time, clocks and ordering](a09-time-and-clocks.md)**
