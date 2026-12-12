# Lesson 25: Concurrency control and contention

> ← [Lesson 24, Rate limiting](24-rate-limiting.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 26, Transactions across services: 2PC, sagas and the outbox](26-distributed-transactions.md) →

## What you'll learn

- Why concurrent writes lose data even in a single database, and how that differs from replica consistency
- Atomic conditional updates, unique constraints, optimistic locking and pessimistic locking: mechanics, costs and when each wins
- How to handle high contention: reservations, queues, sharded counters and single-writer designs
- Distributed locks, why lease-based locks are unsafe on their own, and fencing tokens
- How these choices show up in classic problems: ticketing, inventory, counters, wallets

---

## Why it matters

Locking is about **concurrent writes to the same data**, not about replication. Even a perfectly consistent single-node database loses updates if two requests read, modify and write the same row without protection. Under contention (a flash sale, a popular concert, a viral post) the naive approaches either corrupt data or collapse under lock queues.

High-contention problems are interview favourites precisely because the obvious answers ("lock it") are wrong at scale, and the right answers are about reducing or restructuring contention.

---

## The concept

### The lost update

```text
A: SELECT stock FROM items WHERE sku = 'X'     → 1
B: SELECT stock FROM items WHERE sku = 'X'     → 1
A: UPDATE items SET stock = 0 WHERE sku = 'X'  (A sold the last one)
B: UPDATE items SET stock = 0 WHERE sku = 'X'  (B also sold it)
```

Two sales, one item. Postgres's default isolation level (read committed) allows this, because each statement sees committed data and nothing links B's write to what B read. Read-modify-write in application code is unsafe unless something below makes it safe.

A related anomaly, **write skew**, involves two transactions reading the same rows and writing *different* rows, together breaking an invariant (covered in [A2](../part-6-internals/a02-transactions-and-mvcc.md)).

### Technique 1: atomic conditional updates (usually the best answer)

Let the database do the check and the write in one statement:

```sql
UPDATE items SET stock = stock - 1
WHERE sku = 'X' AND stock >= 1;
-- 1 row updated → you got it; 0 rows → sold out
```

- The row is locked only for the duration of the statement.
- No separate read, no race, no retry loop.
- Works for counters (`likes = likes + 1`), balances (`WHERE balance >= :amount`), state transitions (`SET status = 'SHIPPED' WHERE status = 'PAID'`).

### Technique 2: unique constraints

Let the database reject the second writer:

```sql
CREATE UNIQUE INDEX one_booking_per_seat ON bookings (event_id, seat_id)
    WHERE status IN ('HELD', 'CONFIRMED');
INSERT INTO bookings (event_id, seat_id, user_id, status) VALUES (...);
-- unique violation → seat taken
```

Works under any isolation level, which makes it the most robust way to enforce "at most one". Also the basis of idempotency keys and deduplication tables.

### Technique 3: optimistic locking

Read freely, and at write time check nothing changed:

```sql
-- read
SELECT id, content, version FROM documents WHERE id = 42;   -- version = 7
-- write
UPDATE documents SET content = :new, version = 8
WHERE id = 42 AND version = 7;
-- 0 rows → someone else changed it: reload, merge or report a conflict
```

- No locks held between read and write (good for user think-time: a form open for minutes).
- **Great at low contention**, where conflicts are rare.
- **Bad at high contention:** most attempts fail and retry, creating a retry storm that wastes work and raises latency.
- Exposed over HTTP as ETags with `If-Match` ([Lesson 10](../part-2-building-blocks/10-api-design.md)).

### Technique 4: pessimistic locking

Lock the row when reading, so others wait:

```sql
BEGIN;
SELECT * FROM seats WHERE id = 7 FOR UPDATE;        -- others block here
-- check and update
UPDATE seats SET status = 'HELD', held_by = :user WHERE id = 7;
COMMIT;                                             -- lock released
```

- Correct under high contention, without retry storms.
- Every waiter queues behind the holder, so throughput on one row is limited to one transaction at a time.
- **Keep the critical section tiny:** never call another service, wait for user input, or do slow work while holding the lock.
- Set a **lock timeout** so waiters don't queue forever; handle deadlocks (lock rows in a consistent order).
- Variants: `FOR UPDATE NOWAIT` (fail immediately if locked) and `FOR UPDATE SKIP LOCKED` (take a different unlocked row: perfect for job queues and claiming work).

### Choosing

| Situation | Best technique |
|---|---|
| Counter or quantity change with a simple condition | Atomic conditional update |
| "At most one of these" | Unique constraint |
| User edits a record, conflicts rare | Optimistic locking (version / ETag) |
| Several rows must be checked and changed together, contention moderate | Pessimistic locks, short transaction, consistent lock order |
| Workers claiming jobs or rows | `FOR UPDATE SKIP LOCKED` |
| Invariant across rows (write skew) | `SERIALIZABLE` with retries, or locks on the rows the decision depends on, or a constraint |
| Extreme contention on one item | Restructure: reservations, queues, sharded counters, single writer |

### High contention: change the shape of the problem

When thousands of requests per second target **one row**, even perfect locking serialises them: the row becomes the bottleneck. Senior answers reduce contention instead.

**Reservations with expiry:** hold the item for the user for a short time (10 minutes), then confirm with payment. Contention moves to a fast "hold" step; holds expire automatically if abandoned.

**Queue per hot item (single writer):** send purchase requests for the hot SKU to a Kafka partition keyed by SKU; one consumer processes them in order and decrements stock without contention. Users get "you're in the queue" and then a result. This is how many flash-sale systems work.

**Pre-split inventory (sharded counters):** split 10,000 units into 100 buckets of 100 and let each request decrement a random bucket (moving on if it's empty). Contention drops 100×; the total is the sum.

**Redis atomic counters:** `DECR` or a Lua script in Redis is single-threaded and fast (100,000+ ops/s), useful as a front gate for stock, with the database as the record of truth and reconciliation afterwards.

**Batching:** for counters where slight delay is fine (likes, views), aggregate increments in memory or Redis and flush `+N` periodically.

**Approximate where allowed:** "about 1.2M likes" doesn't need exact real-time counting.

### Distributed locks

Sometimes you need mutual exclusion across processes: only one instance runs a scheduled job, only one worker processes a tenant's migration.

Options:
- **Database:** a row lock or Postgres advisory lock (`pg_try_advisory_lock`). Simple if you already have the database.
- **Redis:** `SET lock:job <token> NX PX 30000`; release only if the token matches (via a Lua script).
- **Consensus stores:** etcd leases or ZooKeeper ephemeral nodes. Strongest guarantees.
- **Libraries:** ShedLock (scheduled jobs in Spring), Redisson.

**The problem with lease-based locks:** a lock with a TTL can expire while its holder is paused (a long GC pause, a VM freeze, a network stall). The holder wakes up believing it still holds the lock, while another process has acquired it. Both act at once.

```mermaid
sequenceDiagram
    participant A as Client A
    participant L as Lock service
    participant S as Storage
    A->>L: acquire → token 33
    Note over A: long GC pause, lease expires
    participant B as Client B
    B->>L: acquire → token 34
    B->>S: write (token 34) ✓
    A->>S: write (token 33) ✗ rejected: older than 34
```

**Fencing tokens:** the lock service issues a monotonically increasing token with each acquisition; the protected resource remembers the highest token it has seen and rejects writes with older tokens. This requires the resource to check tokens (a database row's `last_token` column, or a conditional update). Without fencing, lease locks are an **efficiency** mechanism (avoid duplicate work), not a **correctness** mechanism.

Redis-based Redlock (acquiring the lock on a majority of independent Redis nodes) improves availability but doesn't solve the pause problem, which is why fencing or consensus is recommended when correctness matters.

---

## Worked example: concert ticketing

**Requirements:** 50,000 seats, 2 million users at on-sale, never double-sell, fair ordering.

1. **Waiting room:** users are admitted at a rate the booking tier can sustain (say 5,000 per minute), which caps contention at the source.
2. **Hold:** selecting a seat runs a conditional update:
   ```sql
   UPDATE seats SET status = 'HELD', held_by = :user, hold_expires = now() + interval '10 minutes'
   WHERE event_id = :e AND seat_id = :s
     AND (status = 'AVAILABLE' OR (status = 'HELD' AND hold_expires < now()));
   ```
   One row updated means the user holds it; zero means taken. Each seat is a different row, so contention is spread across 50,000 rows.
3. **Confirm:** payment with an idempotency key, then `UPDATE ... SET status = 'CONFIRMED' WHERE seat_id = :s AND held_by = :user AND hold_expires > now()`. A partial unique index on confirmed bookings is the final guarantee.
4. **General admission (one counter):** pre-split into buckets or route through a single-writer queue, because one counter row would serialise everyone.
5. **Expiry:** a job releases expired holds, or the conditional update treats expired holds as available (no job needed for correctness).

---

## Trade-offs

| Technique | Gain | Cost |
|---|---|---|
| Conditional update | Simple, no race, minimal locking | Only for conditions expressible in one statement |
| Unique constraint | Bulletproof "at most one" | Insert fails, so callers must handle conflicts |
| Optimistic locking | No held locks; great for low contention | Retry storms under contention; clients handle conflicts |
| Pessimistic locking | Correct under contention | Serialisation, lock waits, deadlock risk |
| Queue / single writer | No contention, fairness | Asynchronous UX, extra infrastructure |
| Sharded counters | Massive write throughput | Reads must sum; bucket balancing |
| Distributed lock | Cross-process exclusion | Lease pitfalls; needs fencing for correctness |

---

## In Spring Boot

```java
// 1. Atomic conditional update
@Modifying
@Query("update Inventory i set i.available = i.available - :qty " +
       "where i.sku = :sku and i.available >= :qty")
int reserve(@Param("sku") String sku, @Param("qty") int qty);   // 0 = not enough stock

// 2. Optimistic locking: JPA adds "where version = ?" and throws on conflict
@Entity
class Document {
    @Id Long id;
    @Version Long version;
    String content;
}

@Retryable(retryFor = ObjectOptimisticLockingFailureException.class, maxAttempts = 3)
@Transactional
public void appendNote(long id, String note) {
    Document d = documents.findById(id).orElseThrow();
    d.setContent(d.getContent() + "\n" + note);                    // merge-safe change: retry is fine
}

// 3. Pessimistic locking with a timeout
@Lock(LockModeType.PESSIMISTIC_WRITE)
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "2000"))
@Query("select s from Seat s where s.id = :id")
Optional<Seat> lockSeat(@Param("id") long id);

// 4. Claiming work without contention between workers
@Query(value = """
    select * from jobs where status = 'READY'
    order by created_at limit 50
    for update skip locked
    """, nativeQuery = true)
List<Job> claimBatch();
```

`@Retryable` here is Spring Retry's annotation (`spring-retry` with `@EnableRetry`). Retrying an optimistic-lock failure is only safe when the operation is re-run from a fresh read, as above.

**Single execution of a scheduled job across instances (ShedLock):**

```java
@Scheduled(cron = "0 */5 * * * *")
@SchedulerLock(name = "releaseExpiredHolds", lockAtMostFor = "4m", lockAtLeastFor = "30s")
public void releaseExpiredHolds() {
    seats.releaseExpired();       // idempotent: safe even if two instances ever overlap
}
```

---

## Failure modes

| Failure | Cause | Fix |
|---|---|---|
| Overselling | Read-then-write in application code | Conditional update or constraint |
| Retry storm | Optimistic locking under high contention | Pessimistic lock, queue, or sharding the hot item |
| Lock queue grows, latency explodes | Many waiters on one row | Reduce contention: reservations, queues, sharded counters |
| Deadlocks | Rows locked in different orders | Consistent lock ordering; retries on deadlock errors |
| Locks held during slow calls | External calls inside the transaction | Move external calls outside; short transactions |
| Two job runners at once | Lease expired during a pause | Idempotent jobs; fencing tokens for correctness |
| Write skew | Invariant across rows under snapshot isolation | Serializable with retries, or lock the rows the decision reads |

---

## At scale: what changes

- Contention, not raw throughput, becomes the limit for popular items: architecture shifts to queues, reservations and pre-split resources.
- Sharded databases can't lock across shards cheaply, so design so that contended data lives on one shard and transactions stay local.
- Distributed locks move to consensus-backed systems with fencing for anything correctness-critical.
- Observability on lock waits (`pg_stat_activity`, `pg_locks`) and deadlocks becomes part of on-call.

---

## The follow-up ladder

1. **"Two users buy the last item at the same time. What happens?"** → A conditional update decrements only if stock remains; one gets one row updated, the other gets zero and sees "sold out".
2. **"Why not optimistic locking?"** → It works at low contention, but in a flash sale almost every attempt conflicts and retries, wasting work and raising latency.
3. **"And pessimistic locking?"** → Correct, but every buyer queues behind one row; at thousands of requests per second that row is the bottleneck.
4. **"So how do you handle 100,000 buyers for 1,000 units?"** → Admit users through a waiting room, then either pre-split stock into buckets or serialise purchases through a queue keyed by SKU with one consumer, and give buyers a time-limited reservation.
5. **"You use a Redis lock for a job. What can go wrong?"** → A GC pause past the lease lets two holders run; make the job idempotent and, if correctness matters, fence writes with an increasing token.

---

## Defend it

> "Locking is about write contention, not replication. For stock I'd use a conditional UPDATE that only decrements if enough remains, which is atomic and race-free, with a unique constraint guaranteeing one confirmed booking per seat. Profile edits use optimistic locking because conflicts are rare. For a flash sale on one item I wouldn't lock harder; I'd reduce contention by admitting users through a waiting room and serialising purchases through a queue keyed by SKU, with reservations that expire. Distributed locks are only for avoiding duplicate work unless writes are fenced."

---

## Common mistakes

- "Lock the database" (locks are row-level; bigger locks destroy throughput).
- Read-modify-write in application code under read committed.
- Optimistic locking under heavy contention.
- Holding locks during external calls.
- Trusting Redis or lease locks for correctness without fencing.
- Ignoring write skew.

---

## Check yourself

<details>
<summary>1. Why is `stock = stock - 1 WHERE stock > 0` safer than reading stock and writing the new value?</summary>

The check and the write happen atomically in one statement on the locked row, so no other transaction can change stock in between. Read-then-write in application code leaves a gap where another transaction can do the same.
</details>

<details>
<summary>2. When does optimistic locking beat pessimistic locking, and when does it lose?</summary>

It wins when conflicts are rare and the gap between read and write is long (users editing forms), because nothing is held. It loses under high contention, where most attempts fail and retry.
</details>

<details>
<summary>3. What does `FOR UPDATE SKIP LOCKED` give job workers?</summary>

Each worker locks and takes rows that no one else has locked, skipping rows locked by other workers instead of waiting, so many workers can claim different jobs concurrently without contention or double-processing.
</details>

<details>
<summary>4. A Redis lock has a 30-second TTL. The holder pauses for 40 seconds. What happens, and how do you stay correct?</summary>

The lock expires, another process acquires it, and both act. Make the work idempotent and use fencing tokens: the resource rejects writes with a token older than the newest it has seen.
</details>

<details>
<summary>5. A "general admission" event has 20,000 tickets as a single counter and 500,000 buyers. What's wrong with one row, and what do you do?</summary>

Every purchase contends on one row, serialising all buyers. Pre-split the counter into many buckets decremented randomly, or route purchases through a single-writer queue, behind a waiting room that limits admission rate.
</details>

---

## Recap

- Lost updates happen in a single database under the default isolation level; locking is about write contention.
- Prefer atomic conditional updates and unique constraints.
- Optimistic locking for rare conflicts, pessimistic locking for short, contended critical sections, `SKIP LOCKED` for job claiming.
- Under extreme contention, restructure: waiting rooms, reservations, queues, sharded counters.
- Lease-based distributed locks need fencing tokens for correctness; otherwise they only prevent duplicate work.

---

**Next: [Lesson 26, Transactions across services: 2PC, sagas and the outbox](26-distributed-transactions.md)**
