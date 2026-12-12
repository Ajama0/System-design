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

## Defend it

> "Redis holds the rate-limit buckets and cached reads. Its single-threaded execution makes the Lua token-bucket script atomic without locks. It's replicated with automatic failover, but replication is async, so it's never the source of truth: losing a few seconds of rate-limit state is harmless, and the cache rebuilds from Postgres."

---

**Next: [A9, Time, clocks and ordering](a09-time-and-clocks.md)**
