# A2: Transactions, isolation levels and MVCC

> ← [A1, Storage engines: B-trees vs LSM trees](a01-storage-engines.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A3, Replication internals and failover](a03-replication-internals.md) →

## What you'll learn

- What each letter of ACID really guarantees, and what it doesn't
- How MVCC works in Postgres: row versions, snapshots, visibility, and vacuum
- Every common anomaly (dirty read, non-repeatable read, phantom, lost update, read skew, write skew) with a concrete example
- What each isolation level prevents in Postgres and MySQL, and the cost of serializable
- How locks interact with MVCC, how deadlocks happen, and how to design transactions that stay fast

---

## Why interviewers ask

"Can two users book the same seat?", "Why did our balance go negative?" and "Why is this table 10× bigger than its data?" are all questions about transactions and MVCC. A senior engineer knows which anomalies the default isolation level allows, picks the cheapest technique that prevents the ones that matter, and understands the operational side (bloat, long transactions, connection limits).

---

## ACID, precisely

| Property | Guarantees | Implemented by |
|---|---|---|
| **Atomicity** | All of a transaction's writes happen, or none do (including after a crash) | WAL; aborted transactions' changes are invisible and cleaned up |
| **Consistency** | Declared constraints (foreign keys, unique, check) hold after every transaction | Constraint checks. Application invariants are the application's job |
| **Isolation** | Concurrent transactions don't interfere beyond what the isolation level allows | MVCC snapshots, locks, serializable checks |
| **Durability** | Committed data survives crashes | WAL flushed (fsync) before commit returns; replication for machine loss |

Note: ACID's "C" is not CAP's "C". And "isolation" is a dial, not a single guarantee: the default level in most databases is weaker than "as if transactions ran one at a time".

## How MVCC works (Postgres)

**Multi-version concurrency control** keeps multiple versions of each row so readers and writers don't block each other.

Every row version (a **tuple**) carries hidden system columns:
- `xmin`: the ID of the transaction that created this version
- `xmax`: the ID of the transaction that deleted or replaced it (0 if still current)

An `UPDATE` doesn't overwrite: it marks the old version's `xmax` and inserts a new version with a new `xmin`.

```text
Row id=1, balance:

version A: xmin=100, xmax=205, balance=50     ← created by tx 100, replaced by tx 205
version B: xmin=205, xmax=0,   balance=30     ← current version
```

**Snapshots:** when a statement (read committed) or transaction (repeatable read and above) starts, it takes a snapshot: which transactions had committed at that moment. A version is **visible** if its creator committed before the snapshot and its deleter hadn't.

Consequences:
- **Readers never block writers, writers never block readers.** A long report reads its snapshot while updates continue.
- **Writers do block writers on the same row:** a second `UPDATE` of the same row waits for the first transaction to commit or abort.
- **Dead versions accumulate.** Old versions no snapshot can see are garbage.

### Vacuum and bloat

**VACUUM** (usually autovacuum) reclaims space from dead versions so it can be reused, updates the **visibility map** (enabling index-only scans), and freezes old transaction IDs (preventing transaction ID wraparound, which would otherwise force an emergency shutdown).

What goes wrong:
- **Long-running transactions** (or an idle-in-transaction session, or a forgotten replication slot) hold back the "oldest visible snapshot", so vacuum can't remove anything newer. Tables and indexes **bloat**, queries slow down.
- **Update-heavy tables** generate dead versions fast; autovacuum must be tuned to keep up.
- Postgres reduces churn with **HOT updates** (heap-only tuples): if no indexed column changes and there's room on the page, the new version stays on the same page and indexes don't need new entries.

MySQL InnoDB uses MVCC differently (in-place updates with **undo logs** to reconstruct old versions; a purge thread cleans up), but the operational lesson is the same: long transactions are expensive.

## The anomalies

| Anomaly | What happens | Example |
|---|---|---|
| **Dirty read** | Read another transaction's uncommitted write | Seeing a transfer that later rolls back |
| **Dirty write** | Overwrite another's uncommitted write | Two half-finished updates interleaving |
| **Non-repeatable read** | Same row read twice gives different values | A report reads a balance twice and gets two numbers |
| **Phantom** | Same query returns new rows on re-execution | `COUNT(*)` of bookings changes within one transaction |
| **Read skew** | Read two related values at different moments | Sees account A after a transfer and account B before it: money appears to vanish |
| **Lost update** | Two read-modify-write cycles; one overwrites the other | Two withdrawals both read 100 and write their result |
| **Write skew** | Two transactions read overlapping data, write different rows, together violate an invariant | The on-call doctors example below |

### Write skew, step by step

Invariant: at least one doctor must be on call.

```text
Initially: Alice on_call = true, Bob on_call = true

T1 (Alice):  SELECT count(*) FROM doctors WHERE on_call   → 2  (ok to leave)
T2 (Bob):    SELECT count(*) FROM doctors WHERE on_call   → 2  (ok to leave)
T1:          UPDATE doctors SET on_call = false WHERE name = 'Alice'
T2:          UPDATE doctors SET on_call = false WHERE name = 'Bob'
T1, T2:      COMMIT
Result: nobody on call
```

Each transaction's decision was based on a premise the other invalidated, and they wrote **different rows**, so row-level write conflicts don't catch it. The same pattern appears in: booking a meeting room by checking for overlapping bookings, claiming a username by checking it's unused, spending from two accounts that share a combined limit.

## Isolation levels

**Postgres:**

| Level | Prevents | Still allows | Mechanism |
|---|---|---|---|
| Read uncommitted | (Behaves as read committed in Postgres) | | |
| **Read committed** (default) | Dirty reads/writes | Non-repeatable reads, phantoms, read skew, lost updates, write skew | New snapshot per statement |
| **Repeatable read** | + non-repeatable reads, phantoms, read skew; **detects** concurrent updates to the same row (aborts with a serialization error) | Write skew | One snapshot per transaction (snapshot isolation) |
| **Serializable** | Everything: the result equals some serial order | Nothing, but transactions can abort | Serializable Snapshot Isolation (SSI): tracks read/write dependencies and aborts transactions that could form a cycle |

**MySQL InnoDB** defaults to repeatable read, using next-key (gap) locks for locking reads to prevent phantoms in some cases; its serializable level turns plain reads into locking reads. The names are the same across databases, the exact behaviour isn't, so check your database's documentation.

### The cost of serializable

- Transactions may fail with serialization errors (SQLSTATE `40001`) and **must be retried** by the application.
- More tracking overhead; abort rates rise under contention.
- Keep serializable transactions short and retry them automatically.

It's the simplest way to make complex invariants safe, and in Postgres it's often cheaper than people expect for low-contention workloads.

## Techniques per anomaly

| Problem | Cheapest correct fix |
|---|---|
| Lost update on a counter or quantity | Atomic update: `SET qty = qty - 1 WHERE qty > 0` |
| Lost update on an edited record | Optimistic locking (`version` column) |
| "At most one" invariants | Unique constraint (partial if needed) |
| Write skew on a small set of rows | `SELECT ... FOR UPDATE` on the rows the decision depends on |
| Write skew where the conflict is "absence" (no overlapping booking exists) | Serializable, or an exclusion constraint, or materialise the conflict (lock a row representing the room/day) |
| Complex multi-row invariants | Serializable with retries |
| Read skew in reports | Repeatable read (one snapshot), or read from a single consistent replica snapshot |

**Exclusion constraints** (Postgres) express "no two rows overlap", e.g. no overlapping bookings for the same room:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE room_bookings ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (room_id WITH =, during WITH &&);
```

## Locks, briefly

MVCC handles reads; writes still take locks:

- **Row locks:** `UPDATE`/`DELETE` lock the rows they change; `SELECT ... FOR UPDATE` / `FOR SHARE` lock explicitly. Held until commit.
- **Table locks:** most DDL (`ALTER TABLE`) takes strong locks; even brief ones can queue behind long transactions and block everything behind them. Use `lock_timeout` for migrations.
- **Advisory locks:** application-defined locks (`pg_advisory_xact_lock(key)`), handy for "only one worker per tenant".
- **Deadlocks:** T1 locks row A then wants B; T2 locks B then wants A. The database detects the cycle and aborts one. Avoid by locking rows in a consistent order (e.g. by ID); handle the error with a retry.

## Designing transactions that stay fast

- **Keep them short.** No network calls, user think-time or slow computation inside a transaction.
- **Do reads that drive writes inside the same transaction, on the primary.**
- **Set timeouts:** `statement_timeout`, `lock_timeout`, `idle_in_transaction_session_timeout`.
- **Batch large updates** (10,000 rows at a time) instead of one giant transaction that bloats and blocks.
- **Retry on serialization failures and deadlocks** with a bounded loop.
- **Connection pooling:** each Postgres connection is a process (several MB of memory); hundreds of connections hurt throughput. Use a small application pool and, at scale, PgBouncer in transaction mode.

---

## What it means for your design

- Under the default isolation level, **read-modify-write in application code is unsafe**: use atomic statements, constraints or locks.
- Name the anomaly you're preventing and the technique, rather than "use a transaction".
- Watch for write skew in booking, scheduling and limit-checking logic.
- Long transactions are an operational risk (bloat, lock queues), not just a performance smell.

---

## In Spring Boot

```java
// Serializable with automatic retry on serialization failure
@Retryable(retryFor = ConcurrencyFailureException.class, maxAttempts = 5,
           backoff = @Backoff(delay = 20, multiplier = 2, random = true))
@Transactional(isolation = Isolation.SERIALIZABLE)
public void goOffCall(long doctorId, LocalDate day) {
    long onCall = doctors.countOnCall(day);
    if (onCall < 2) throw new MustKeepSomeoneOnCallException();
    doctors.setOffCall(doctorId, day);
}

// Or: lock the rows the decision depends on (works at read committed)
@Transactional
public void goOffCallWithLock(long doctorId, LocalDate day) {
    List<Doctor> onCall = doctors.lockOnCallForDay(day);   // SELECT ... FOR UPDATE
    if (onCall.size() < 2) throw new MustKeepSomeoneOnCallException();
    doctors.setOffCall(doctorId, day);
}
```

Spring translates Postgres's serialization failure (`40001`) and deadlocks into subclasses of `ConcurrencyFailureException` (the exact subclass depends on the Spring version), so retry on that parent type. Make sure the retry wraps the transaction (the retry proxy must be outside the transactional proxy), so each attempt is a fresh transaction.

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      data-source-properties:
        options: "-c statement_timeout=5000 -c lock_timeout=2000 -c idle_in_transaction_session_timeout=10000"
```

---

## Defend it

> "Postgres defaults to read committed, which allows lost updates and write skew, so seat booking doesn't read then write in code: it's a conditional insert guarded by a partial unique index on event and seat, which is correct under any isolation level. For room bookings, where the conflict is an overlapping time range, I'd use an exclusion constraint. Where invariants span several rows, I'd lock the rows the decision depends on or run serializable with automatic retries. Transactions are kept short with statement, lock and idle timeouts, because long transactions block vacuum and cause bloat."

---

## Check yourself

<details>
<summary>1. Why don't readers block writers in Postgres?</summary>

MVCC: an update creates a new row version instead of overwriting, so readers keep reading the versions visible in their snapshot while the writer works.
</details>

<details>
<summary>2. Why doesn't repeatable read prevent write skew?</summary>

Snapshot isolation only detects conflicts when two transactions write the same row. In write skew they read overlapping data but write different rows, so no conflict is detected.
</details>

<details>
<summary>3. A table's size keeps growing though row count is stable. What's likely and how do you confirm it?</summary>

Bloat from dead row versions that vacuum can't remove, usually because of long-running or idle-in-transaction sessions, an abandoned replication slot, or autovacuum falling behind. Check `pg_stat_activity` for old transactions, `pg_replication_slots`, and dead tuple counts in `pg_stat_user_tables`.
</details>

<details>
<summary>4. Two transactions deadlock regularly. What's the usual cause and fix?</summary>

They lock the same rows in different orders. Lock in a consistent order (e.g. sorted by ID), keep transactions short, and retry on deadlock errors.
</details>

<details>
<summary>5. You run a transaction at serializable isolation. What must the application do?</summary>

Retry it when it fails with a serialization error, from the beginning (a fresh transaction), with a bounded number of attempts and backoff.
</details>

<details>
<summary>6. How would you prevent overlapping meeting-room bookings?</summary>

An exclusion constraint on (room_id, time range) using a GiST index, so the database rejects any overlapping insert. Alternatives: serializable isolation, or locking a row per room before checking.
</details>

---

## Recap

- ACID's isolation is a dial; the default (read committed) allows lost updates and write skew.
- MVCC keeps row versions so reads and writes don't block each other; vacuum cleans up, and long transactions cause bloat.
- Know the anomalies and the cheapest fix for each: atomic updates, optimistic versions, unique and exclusion constraints, `FOR UPDATE`, serializable with retries.
- Keep transactions short, set timeouts, order locks consistently, and pool connections.

---

**Next: [A3, Replication internals and failover](a03-replication-internals.md)**
