# A2: Transactions, isolation levels and MVCC

> ← [A1, Storage engines: B-trees vs LSM trees](a01-storage-engines.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A3, Replication internals and failover](a03-replication-internals.md) →

## Why interviewers ask

"Can two users book the same seat?" is really a question about isolation levels. You need to know which anomalies each level allows.

## ACID

- **Atomicity:** all of a transaction's changes happen, or none do.
- **Consistency:** constraints and invariants hold (this is *not* CAP's consistency).
- **Isolation:** concurrent transactions don't interfere in ways the level forbids.
- **Durability:** committed data survives crashes (the WAL).

## MVCC (multi-version concurrency control)

Postgres (and InnoDB, Oracle) keep **multiple versions** of each row. A transaction reads from a **snapshot**: the versions committed when its snapshot was taken. So:

- **Readers never block writers, and writers never block readers.**
- An update writes a new row version and marks the old one as dead.
- Dead versions are cleaned up later by **VACUUM** in Postgres. Long-running transactions prevent cleanup, causing table bloat.

## Isolation levels and anomalies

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

## What it means for your design

- Under the default (read committed), **read-modify-write in application code is unsafe**. Use atomic updates (`SET x = x - 1 WHERE x > 0`), `SELECT ... FOR UPDATE`, optimistic version checks, or unique constraints.
- Keep transactions short: long ones hold locks, block vacuum and cause bloat.
- If you use `SERIALIZABLE`, the application must retry on serialization failures.
- Postgres connections are expensive (a process each), so use a pooler (PgBouncer) or a small application pool. More connections often makes throughput *worse*.

## Defend it

> "Postgres defaults to read committed, which allows lost updates, so seat booking doesn't do read-then-write in code. It's a single conditional insert guarded by a unique constraint on (event_id, seat_id), so two concurrent bookings can't both succeed. For invariants spanning several rows I'd use SELECT FOR UPDATE on those rows or serializable isolation with retries."

## Check yourself

<details>
<summary>Why doesn't repeatable read prevent write skew?</summary>

Each transaction reads a consistent snapshot and writes *different* rows. Snapshot isolation only detects conflicts when two transactions write the same row, so the combined result can violate an invariant that both checked.
</details>

---

**Next: [A3, Replication internals and failover](a03-replication-internals.md)**
