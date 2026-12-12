# Lesson 5: Consistency models

> ← [Lesson 4, CAP and PACELC](04-cap-and-pacelc.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 6, Durability, RPO and RTO](06-durability-rpo-rto.md) →

## Why it matters

"Strong versus eventual" is too coarse. Users usually need something specific, like seeing their own edits, and you can give them that without paying for full strong consistency everywhere.

## The spectrum

From strongest to weakest:

| Model | Guarantee | Example of where it matters |
|---|---|---|
| **Linearizable** (strong) | Every read sees the latest completed write, as if there were one copy | Bank balance, distributed lock, leader election |
| **Sequential / serializable ordering** | All nodes see operations in the same order | Replicated state machines |
| **Causal** | If B depends on A, nobody sees B without A | A reply never appears before the comment it replies to |
| **Read-your-writes** | After you write, *you* always see your write | "I updated my bio and it reverted on refresh" |
| **Monotonic reads** | You never see data go backwards in time | A comment appearing then disappearing |
| **Eventual** | If writes stop, replicas converge | Like counts, view counts, search indexes |

Don't confuse these with **isolation levels** (read committed, repeatable read, serializable), which describe concurrent transactions on one database. That's covered in [A2, Transactions, isolation levels and MVCC](../part-6-internals/a02-transactions-and-mvcc.md).

## How the session guarantees are implemented

- **Read-your-writes:**
  - Route the writer's reads to the primary for a short window after a write (longer than normal replication lag).
  - Or track the WAL position of the write and only read from a replica that has replayed past it.
  - Invalidate or update the cache on write.
  - Or let the client render what it just submitted (optimistic UI).
- **Monotonic reads:** pin a user to one replica (sticky routing), or track the highest position they've seen.
- **Causal:** carry version information (vector clocks, or a "happened-after" position) and don't serve data that's missing its causes.

## Where staleness actually comes from

Even with a single primary database, eventual consistency shows up as soon as reads come from somewhere else:
- async read replicas (replication lag)
- caches (TTL, missed invalidation)
- CDNs
- derived stores fed by events: search indexes, read models, analytics

## In Spring Boot

Read-your-writes using a short "recent writer" window and a routing data source:

```java
public class ReplicaRoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        boolean readOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        boolean recentWriter = RecentWriteContext.wroteWithin(Duration.ofSeconds(5)); // set after commits, e.g. from Redis or session
        return (readOnly && !recentWriter) ? "replica" : "primary";
    }
}

@Service
class ProfileService {
    @Transactional(readOnly = true)          // goes to a replica unless this user just wrote
    public Profile get(long userId) { ... }

    @Transactional                           // always the primary
    public Profile update(long userId, ProfileUpdate update) { ... }
}
```

Wrap the routing data source in a `LazyConnectionDataSourceProxy` so the routing decision happens when the connection is first used, after the transaction's read-only flag is set.

## Defend it

> "Feeds are eventually consistent, but the author gets read-your-writes: for a few seconds after posting, their reads go to the primary and the cache key is invalidated on write. Everyone else reads from replicas and caches. If lag were unpredictable, I'd track the WAL position of the write and only read from replicas that have caught up."

## Common mistakes

- Treating "eventual" as "anything goes". Users notice their own edits disappearing.
- Fixing staleness only at the database while the cache keeps serving the old value.
- Reading from a replica inside a check-then-write flow (check stock on a replica, then decrement on the primary).

## Check yourself

<details>
<summary>1. A user edits their profile, refreshes and sees the old value, refreshes again and sees the new one, and once more sees the old one. Which two guarantees are violated?</summary>

Read-your-writes (they didn't see their own write) and monotonic reads (the value went backwards). The fix is routing their reads to the primary briefly after writing, and pinning their reads to one replica.
</details>

<details>
<summary>2. Why is the time-window approach to read-your-writes not airtight?</summary>

It guesses that replication lag stays below the window. Under heavy load, lag can spike past it and the user sees stale data. Tracking the replication position is exact.
</details>

---

**Next: [Lesson 6, Durability, RPO and RTO](06-durability-rpo-rto.md)**
