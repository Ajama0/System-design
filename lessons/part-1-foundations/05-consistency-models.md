# Lesson 5: Consistency models

> ← [Lesson 4, CAP and PACELC](04-cap-and-pacelc.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 6, Durability, RPO and RTO](06-durability-rpo-rto.md) →

## What you'll learn

- The consistency spectrum from linearizable to eventual, with a concrete anomaly for each level
- The session guarantees (read-your-writes, monotonic reads, monotonic writes, writes-follow-reads) and how to implement them
- Where staleness really comes from, even with a single primary
- How to choose a consistency level per operation and explain what the user experiences
- How consistency models differ from transaction isolation levels

---

## Why it matters

"Strong versus eventual" is too coarse for a senior interview. Users rarely need full linearizability everywhere, but they do need specific things: to see their own edits, never to see data go backwards, never to see a reply before the comment it answers. Each of those is a named guarantee with a known implementation, and each is much cheaper than strong consistency everywhere.

Knowing the spectrum lets you say exactly what a user will experience during replication lag, and pay only for the guarantees that matter.

---

## The concept

### The spectrum

```mermaid
flowchart TD
    L["Linearizable<br/>one up-to-date copy, real-time order"] --> S["Sequential<br/>everyone sees the same order"]
    S --> C["Causal<br/>cause before effect for everyone"]
    C --> SG["Session guarantees<br/>read-your-writes, monotonic reads..."]
    SG --> E["Eventual<br/>converges once writes stop"]
```

Stronger at the top: easier to reason about, more coordination, more latency, less availability during partitions.

### Linearizable (strong)

Every operation appears to take effect at a single instant between its start and end, and every read sees the latest completed write. The system behaves like one copy.

- **Example need:** a bank balance check before debiting, a distributed lock, leader election, unique username claims.
- **How:** a single leader serving reads and writes, consensus (Raft, Paxos), or quorum reads with linearizable-read protocols.
- **Cost:** coordination on every operation; unavailable on the minority side of a partition.

**Anomaly it prevents:** you transfer money, the app says "done", you refresh and the old balance shows.

### Sequential

All nodes see all operations in the same order, and each client's operations appear in the order it issued them, but the order may not match real time across clients. Mostly of theoretical interest in interviews; replicated state machines provide it.

### Causal

If operation B was caused by (could have seen) operation A, then everyone sees A before B. Concurrent, unrelated operations can appear in different orders on different replicas.

- **Example need:** comments and replies; a "remove user from group, then post a secret message" sequence (the removed user must not see the message because the removal happened first).
- **How:** track dependencies (vector clocks, or a "happened-after" position) and delay making B visible until A is.
- **Cost:** metadata and some delay, but it stays available during partitions. It's the strongest model that does.

**Anomaly it prevents:** seeing "Yes, totally agree!" before the post it replies to.

### Session guarantees

These are per-client, which makes them cheap: they only constrain what **one user** sees.

| Guarantee | Promise | Anomaly prevented |
|---|---|---|
| **Read-your-writes** | After you write, your reads see that write | "I updated my bio and it reverted on refresh" |
| **Monotonic reads** | You never see older data after seeing newer data | A comment appears, then disappears on refresh |
| **Monotonic writes** | Your writes are applied in the order you made them | Your second edit applied before your first, so the first wins |
| **Writes follow reads** | A write you make after reading X is ordered after X | Replying to a post that other replicas haven't received yet |

### Eventual

If no new writes arrive, all replicas eventually return the same value. No promise about when, and no promise about what you see in between.

- **Example fit:** like counts, view counts, search indexes, recommendations, analytics, CDN-cached content.
- **Cost:** stale reads and, in multi-writer systems, conflicts to resolve.

### Where staleness actually comes from

Even with a **single primary database**, eventual consistency appears as soon as reads are served from somewhere else:

```mermaid
flowchart LR
    W["Write"] --> P[("Primary")]
    P -->|"async replication"| R[("Read replica")]
    P -->|"CDC / outbox"| K["Kafka"] --> ES["Search index"]
    P -.->|"invalidate"| C["Redis cache"]
    C --> CDN["CDN"]
```

| Source | Typical lag | Read-your-writes fix |
|---|---|---|
| Async read replica | ms to seconds (more under load) | Route the writer to the primary briefly, or wait for the replica to catch up to the write's WAL position |
| Cache | Until invalidation or TTL | Delete or update the key on write, after commit |
| CDN | Until TTL or purge | Versioned URLs; don't edge-cache content users edit |
| Search index, read models | Seconds (CDC pipeline) | Show the write from the primary on the confirmation page; set expectations ("may take a moment to appear in search") |
| Other services' copies | Seconds to minutes | Design the UI around pending states |

### Implementing the session guarantees

**Read-your-writes:**

1. **Time window:** after a user writes, route their reads to the primary for N seconds (longer than normal replication lag). Simple, but a guess.
2. **Replication position:** record the primary's WAL position after the write (`pg_current_wal_lsn()` in Postgres) in the session; only read from a replica whose replayed position (`pg_last_wal_replay_lsn()`) is at or past it, otherwise use the primary. Exact.
3. **Read own data from the primary always:** e.g. a user's own profile and settings. Simple when "own data" reads are a small share.
4. **Client-side:** the client renders what it just submitted (optimistic UI).
5. **Cache:** delete or update the cache key on write.

**Monotonic reads:**
- Pin each user to one replica (hash the user ID to a replica).
- Or track the highest position the user has seen and never read from a replica behind it.

**Causal:**
- Carry a causality token with requests (the last position or version the client has seen) and serve reads only from replicas at or past it. MongoDB's causally consistent sessions do this.

### Consistency models are not isolation levels

| | Consistency models | Isolation levels |
|---|---|---|
| About | What reads see across **replicas** and over time | How **concurrent transactions** interact on one database |
| Examples | Linearizable, causal, eventual | Read committed, repeatable read, serializable |
| Typical anomaly | Stale read from a lagging replica | Lost update, write skew |

They combine: you can have serializable transactions on the primary and eventually consistent replica reads. Isolation levels are covered in [A2](../part-6-internals/a02-transactions-and-mvcc.md).

---

## Worked example: a social profile

| Operation | Guarantee | Implementation |
|---|---|---|
| User edits their bio | Read-your-writes for that user | Route their reads to the primary for 5 s; delete the profile cache key after commit |
| Others view the profile | Eventual (seconds) | Replicas and Redis |
| Scrolling comments on a post | Monotonic reads | Pin the user's session to one replica |
| Replies to comments | Causal | Comments carry their parent ID; the client hides replies whose parent hasn't loaded, or the API waits for the parent's position |
| Changing a username (must be unique) | Linearizable | Unique constraint on the primary |
| Follower counts | Eventual, approximate | Async counters |

Notice how little needs to be linearizable.

---

## Trade-offs

| Stronger | Weaker |
|---|---|
| Easier to reason about and to explain to users | Lower latency, higher availability |
| More coordination (leader, quorum, waits) | More anomalies the UI and logic must tolerate |
| Less available in partitions | Conflicts to resolve in multi-writer setups |
| Scales writes poorly across regions | Scales well across regions |

---

## In Spring Boot

**Read-your-writes with a time window and routing data source:**

```java
public class ReplicaRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        boolean readOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        boolean recentWriter = RecentWriteContext.wroteWithin(Duration.ofSeconds(5));
        return (readOnly && !recentWriter) ? "replica" : "primary";
    }
}

@Component
class RecentWriteMarker {
    private final StringRedisTemplate redis;

    RecentWriteMarker(StringRedisTemplate redis) { this.redis = redis; }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void onCommit(UserWroteEvent e) {
        redis.opsForValue().set("recent-write:" + e.userId(), "1", Duration.ofSeconds(5));
    }
}
```

`RecentWriteContext` reads that Redis key (or a short-lived cookie) at the start of each request and stores the result in a request-scoped holder. Wrap the routing data source in `LazyConnectionDataSourceProxy` so the routing happens after the transaction's read-only flag is set.

**Exact read-your-writes with the WAL position (Postgres):**

```java
// After the write commits, record where the primary's WAL is
String lsn = primaryJdbc.queryForObject("select pg_current_wal_lsn()::text", String.class);
session.setAttribute("minLsn", lsn);

// Before a read, check whether the replica has replayed that far
boolean caughtUp = Boolean.TRUE.equals(replicaJdbc.queryForObject(
        "select pg_last_wal_replay_lsn() >= ?::pg_lsn", Boolean.class, lsn));
JdbcTemplate target = caughtUp ? replicaJdbc : primaryJdbc;
```

---

## Failure modes

| What the user sees | Cause | Fix |
|---|---|---|
| Their edit disappears on refresh | Read from a lagging replica or stale cache | Read-your-writes routing; evict after commit |
| Data flickers old/new between refreshes | Reads load-balanced across replicas with different lag | Sticky replica per session (monotonic reads) |
| A reply appears without its parent | Causality not tracked | Causal tokens, or client-side ordering by parent |
| Oversold stock despite "checking" | Check on a replica, write on the primary | Do check-then-act on the primary in one transaction or a conditional update |
| Everything stale for minutes | Replication lag spike under load | Monitor lag; remove lagging replicas from the read pool |

---

## At scale: what changes

- Replication lag grows with write volume and long-running queries on replicas, so lag-aware routing becomes necessary, not optional.
- Multi-region makes cross-region linearizability expensive; prefer per-entity home regions plus causal or session guarantees for everyone else.
- Derived stores (search, feeds, analytics) multiply, and each has its own lag: product design must expose "pending" and "processing" states honestly.

---

## The follow-up ladder

1. **"Your feed is eventually consistent. What does the author see?"** → Read-your-writes: their own post appears immediately.
2. **"How?"** → For a few seconds after writing, their reads go to the primary, and the feed cache entry is updated on write; or the client renders the post locally.
3. **"What if replication lag is longer than your window?"** → The time window is a guess, so for exactness I'd store the WAL position of their write and only read from a replica that has replayed past it.
4. **"What about the user seeing data go backwards across refreshes?"** → That's monotonic reads, solved by pinning their session to one replica or tracking the highest position they've seen.

---

## Defend it

> "Feeds are eventually consistent, but the author gets read-your-writes: for a few seconds after posting, their reads go to the primary and the cache entry is updated on write. Everyone else reads from replicas and caches. Sessions are pinned to one replica so content never flickers backwards, and only operations where stale data causes damage, like claiming a username, are linearizable on the primary."

---

## Common mistakes

- Treating "eventual" as "anything goes". Users notice their own edits disappearing.
- Fixing staleness in the database while the cache or CDN keeps serving old values.
- Load-balancing a user's reads across replicas with different lag.
- Doing a check on a replica and the write on the primary.
- Confusing consistency models with isolation levels.

---

## Check yourself

<details>
<summary>1. A user edits their profile, refreshes and sees the old value, refreshes again and sees the new one, then the old one again. Which guarantees are violated?</summary>

Read-your-writes (they didn't see their own write) and monotonic reads (the value went backwards). Fix: route their reads to the primary briefly after writing, and pin their session to one replica.
</details>

<details>
<summary>2. Why is the time-window approach to read-your-writes not airtight?</summary>

It assumes replication lag stays under the window. Under load, lag can exceed it. Tracking the write's replication position is exact.
</details>

<details>
<summary>3. Why is causal consistency attractive for geo-distributed systems?</summary>

It's the strongest model that stays available during partitions: it only orders operations that are causally related, so replicas don't need to coordinate on every write, yet users never see effects before causes.
</details>

<details>
<summary>4. A checkout service reads stock from a replica, sees 1 left, then decrements it on the primary. What can go wrong and how do you fix it?</summary>

Two buyers can both see 1 on lagging replicas and both decrement, overselling, or one can act on stale data. Do check-then-act on the primary atomically: `UPDATE stock SET qty = qty - 1 WHERE sku = ? AND qty > 0` and check the row count.
</details>

<details>
<summary>5. Your search index lags the database by about two seconds. A user creates a document and immediately searches for it. What do you do?</summary>

Accept that search is eventually consistent, but avoid the confusing moment: after creation, take the user to the document (read from the primary), and either merge their very recent documents into search results from the primary, or show a "may take a moment to appear in search" hint.
</details>

---

## Recap

- The spectrum: linearizable, sequential, causal, session guarantees, eventual.
- Session guarantees (read-your-writes, monotonic reads) are cheap because they're per user, and they fix the anomalies users actually notice.
- Staleness comes from replicas, caches, CDNs and derived stores, even with a single primary.
- Read-your-writes: time window, replication-position tracking, primary for own data, or client rendering.
- Choose the weakest model that the user experience and correctness allow, per operation.
- Consistency models (replicas) are not isolation levels (concurrent transactions).

---

**Next: [Lesson 6, Durability, RPO and RTO](06-durability-rpo-rto.md)**
