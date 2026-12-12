# Lesson 15: Indexes

> ← [Lesson 14, Choosing and modelling a database](14-choosing-a-database.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 16, Replication](16-replication.md) →

## What you'll learn

- How a B-tree index works and why it makes lookups O(log n)
- Composite index column order, covering indexes, and index-only scans
- The other index types (hash, GIN, GiST, BRIN, partial, expression) and when each fits
- Why indexes are ignored, and how to read a query plan
- The write and storage cost of indexes, and safe index changes on live tables

---

## Why it matters

Most "the database is slow" incidents are index problems: a missing index, an index in the wrong column order, or a query written so the index can't be used. Interviewers expect you to name the index that serves each hot query, and to know the cost of every index you add.

The classic "50 ms locally, 8 seconds in production" story is usually an index that doesn't exist or can't be used, hidden by small test data.

---

## The concept

### What an index is

An index is a separate data structure, kept in sync with the table, that maps column values to row locations. Without one, the database must read every row (a sequential scan). With one, it navigates directly to the matching rows.

### B-trees

The default index in Postgres, MySQL and most relational databases is a **B-tree** (strictly, a B+tree):

```mermaid
flowchart TD
    R["Root: 100 | 200"] --> A["< 100: 30 | 60"]
    R --> B["100–199: 130 | 160"]
    R --> C["≥ 200: 230 | 260"]
    A --> L1["Leaf: 10, 20, 30 ... → row pointers"]
    B --> L2["Leaf: 130, 140, 150 ... → row pointers"]
    C --> L3["Leaf: 230, 240, 250 ... → row pointers"]
```

- Sorted, balanced, with a high fan-out (hundreds of keys per page), so even a billion-row table is only 4 or 5 levels deep.
- Lookups, range scans (`BETWEEN`, `>`), sorting (`ORDER BY`) and prefix matches (`LIKE 'abc%'`) are all efficient.
- Leaves are linked, so range scans walk sideways along them.
- The upper levels are small and usually stay in memory, so a lookup is typically one or two disk reads at most.

### Composite indexes and column order

An index on `(customer_id, status, created_at)` is sorted by customer, then status within customer, then time. It's usable when the query constrains a **leftmost prefix**:

| Query | Uses the index? |
|---|---|
| `WHERE customer_id = ?` | Yes |
| `WHERE customer_id = ? AND status = ?` | Yes |
| `WHERE customer_id = ? AND status = ? AND created_at > ?` | Yes, fully |
| `WHERE customer_id = ? ORDER BY status, created_at` | Yes, including the sort |
| `WHERE status = ?` | No (status isn't the leftmost column) |
| `WHERE customer_id = ? AND created_at > ?` | Partly: customer only, then filters status-agnostically through the range |

**Ordering rule:** columns compared with **equality first**, then the **range or sort** column last. `(customer_id, created_at)` serves "a customer's recent orders" as one contiguous range of the index; `(created_at, customer_id)` doesn't.

### Covering indexes and index-only scans

If the index contains every column the query needs, the database never visits the table:

```sql
CREATE INDEX idx_orders_customer_recent
    ON orders (customer_id, created_at DESC) INCLUDE (status, total_minor);

SELECT created_at, status, total_minor
FROM orders WHERE customer_id = ? ORDER BY created_at DESC LIMIT 20;
-- Index Only Scan: no table lookups
```

In Postgres, index-only scans also depend on the visibility map being up to date (vacuum), because MVCC visibility is stored with the rows.

### Selectivity

An index helps when it narrows the result to a small fraction of rows. For a `status` column where 95% of rows are `COMPLETED`, an index on status is useless for `WHERE status = 'COMPLETED'` (a sequential scan is cheaper) but very useful for `WHERE status = 'PENDING'`, which is where **partial indexes** shine.

### Other index types (Postgres)

| Type | Good for | Example |
|---|---|---|
| B-tree | Equality, ranges, sorting | Almost everything |
| Hash | Equality only | Rarely better than B-tree |
| **GIN** | Many values per row: arrays, `jsonb`, full-text | `attributes @> '{"colour":"red"}'`, `to_tsvector(...) @@ query` |
| **GiST / SP-GiST** | Geometric, ranges, nearest-neighbour | PostGIS distance queries, overlapping time ranges |
| **BRIN** | Huge tables naturally ordered by a column | Append-only events by `created_at`: tiny index, coarse ranges |
| **Partial** | A subset of rows | `WHERE status = 'PENDING'` |
| **Expression** | A computed value | `ON lower(email)` for case-insensitive lookups |
| **Unique** | Enforcing uniqueness | Usernames, idempotency keys, one booking per seat |

Unique indexes are also **concurrency control**: they're how "two users can't book the same seat" is enforced under any isolation level.

### Why an index isn't used

- **Function on the column:** `WHERE lower(email) = ?` needs an expression index on `lower(email)`.
- **Type mismatch or implicit cast:** comparing a `varchar` column to a numeric parameter.
- **Leading wildcard:** `LIKE '%abc'` can't use a B-tree (use trigram GIN indexes or full-text search).
- **Wrong column order** for the query's predicates.
- **`OR` across different columns** may need separate indexes combined with bitmap scans.
- **Low selectivity:** the planner correctly prefers a sequential scan.
- **Stale statistics:** run `ANALYZE`; check autovacuum.
- **Parameter-dependent plans:** a generic plan chosen for prepared statements may be bad for skewed values.

### Reading a plan

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM orders WHERE customer_id = 42 ORDER BY created_at DESC LIMIT 20;
```

What to look for:
- **Seq Scan** on a big table where you expected an index.
- **Rows estimated vs actual** far apart: stale statistics or correlated columns.
- **Sort** with "external merge": sorting spilled to disk (`work_mem` too low, or a missing index for the order).
- **Buffers read** (disk) vs **hit** (memory).
- **Nested loops** over large row counts (often an N+1 pattern in SQL form).

### The cost of indexes

- **Writes:** every insert updates every index; updates to indexed columns update those indexes. Ten indexes can make writes several times slower.
- **Storage and memory:** indexes compete with data for the buffer cache.
- **Bloat:** MVCC leaves dead index entries until vacuum cleans them.
- **Random UUIDv4 keys** insert all over the B-tree, causing page splits and poor cache locality. Time-ordered keys (UUIDv7, Snowflake) insert at the right edge.

Index for the queries you have, measure, and drop unused indexes (`pg_stat_user_indexes` shows usage).

### Changing indexes on live tables

- `CREATE INDEX CONCURRENTLY` builds without blocking writes (slower, can't run inside a transaction, may leave an invalid index on failure that you must drop and retry).
- Drop with `DROP INDEX CONCURRENTLY`.
- On very large tables, build during low traffic and watch replication lag (the index build is replicated).

---

## Worked example: "50 ms locally, 8 seconds in production"

```sql
SELECT * FROM orders
WHERE lower(customer_email) = lower(:email) AND status = 'PENDING'
ORDER BY created_at DESC LIMIT 10;
```

Investigation:
1. `EXPLAIN ANALYZE` on production-sized data shows a **Seq Scan** over 80M rows.
2. There's an index on `customer_email`, but the query wraps it in `lower()`, so it can't be used.
3. `status = 'PENDING'` matches 0.2% of rows, a perfect partial index.

Fix:

```sql
CREATE INDEX CONCURRENTLY idx_orders_pending_email
    ON orders (lower(customer_email), created_at DESC)
    WHERE status = 'PENDING';
```

Now the query is an index range scan over a tiny index: a few milliseconds. Then add a regression guard: slow-query logging (`pg_stat_statements`), and tests against realistic data volumes.

---

## Trade-offs

| Gain | Cost |
|---|---|
| Fast reads, efficient sorts | Slower writes for every index |
| Index-only scans | Wider indexes, more memory |
| Partial indexes: tiny and targeted | Only help queries that match the predicate exactly |
| Unique indexes enforce correctness | Write fails on conflict (which is the point) |
| GIN for `jsonb`/full-text | Slower writes, larger indexes |

---

## In Spring Boot

Declare indexes on entities for documentation, but manage them with migrations:

```java
@Entity
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_customer_created", columnList = "customer_id, created_at DESC")
})
class Order { ... }
```

```sql
-- Flyway: V14__orders_pending_partial_index.sql
-- flyway:executeInTransaction=false      (CONCURRENTLY can't run inside a transaction)
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_pending
    ON orders (created_at) WHERE status = 'PENDING';
```

Spotting missing indexes caused by the ORM: enable SQL logging in tests, count queries per request (to catch N+1), and check slow queries with `pg_stat_statements` in production.

```yaml
spring:
  jpa:
    properties:
      hibernate:
        generate_statistics: true     # in tests: assert query counts per use case
```

---

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Fast locally, slow in production | Small test data hides seq scans | `EXPLAIN ANALYZE` on production-like data |
| Index exists but unused | Function, cast, wildcard, wrong order | Expression index, fix types, reorder columns |
| Writes slowed over time | Too many indexes | Drop unused ones |
| Sudden plan change | Stale statistics after bulk load | `ANALYZE`, autovacuum tuning |
| Migration locks the table | `CREATE INDEX` without `CONCURRENTLY` | Concurrent builds in non-transactional migrations |
| Index bloat | Heavy updates, vacuum falling behind | Tune autovacuum, `REINDEX CONCURRENTLY` |

---

## At scale: what changes

- Index size relative to RAM decides performance: once hot indexes don't fit in memory, latency jumps.
- Partitioning gives each partition smaller indexes, and old partitions can drop their indexes entirely.
- Sharded systems need the shard key at the front of most indexes so queries stay on one shard.
- Global secondary indexes in distributed stores (DynamoDB GSIs) are eventually consistent and cost extra writes.

---

## The follow-up ladder

1. **"How is 'a customer's recent orders' fast?"** → A composite index on `(customer_id, created_at DESC)`, so it's a single index range scan.
2. **"Why that column order?"** → Equality column first, then the sort/range column, so the matching rows are contiguous and already sorted.
3. **"Could it avoid touching the table at all?"** → Yes, with `INCLUDE` columns for a covering index, giving an index-only scan if the visibility map is current.
4. **"What does that index cost?"** → Every order insert updates it, it uses memory and disk, and it bloats under updates, so I'd only add it because this is a hot path.

---

## Defend it

> "The hot query is a customer's recent orders, so a composite index on (customer_id, created_at DESC), with status and total as included columns, makes it an index-only range scan. The cleanup job looks up pending orders by age, so a partial index on created_at where status is pending keeps that index tiny. Both are created concurrently in migrations so we don't lock the table, and I'd check unused indexes periodically because each one taxes every write."

---

## Common mistakes

- Indexing every column.
- Wrong composite column order.
- Functions on indexed columns without expression indexes.
- Creating indexes without `CONCURRENTLY` on live tables.
- Assuming an index is used without checking the plan.
- Random UUIDv4 primary keys on high-write tables without considering locality.

---

## Check yourself

<details>
<summary>1. You have an index on `(created_at, customer_id)`. Why is `WHERE customer_id = ? ORDER BY created_at DESC LIMIT 20` slow?</summary>

The leftmost column is `created_at`, so the customer's rows are scattered across the whole index. Reverse the order to `(customer_id, created_at DESC)` so the customer's rows are contiguous and sorted.
</details>

<details>
<summary>2. Why might the planner ignore an index on `status`?</summary>

If the queried value matches a large fraction of rows, reading the index then the table costs more than a sequential scan. A partial index for the rare values is the better tool.
</details>

<details>
<summary>3. How does a unique index help with concurrency?</summary>

It makes the database reject the second insert of the same key even if two transactions run concurrently, under any isolation level. That's how "one booking per seat" or "one row per idempotency key" is enforced.
</details>

<details>
<summary>4. Why can UUIDv4 primary keys hurt a write-heavy table?</summary>

Random keys insert into random leaf pages across the B-tree, causing page splits, poor cache locality and more I/O. Time-ordered IDs (UUIDv7, Snowflake) append near the right edge.
</details>

<details>
<summary>5. What's the danger of `CREATE INDEX` (without `CONCURRENTLY`) on a 500 GB table?</summary>

It blocks writes to the table for the whole build, which could be many minutes or hours, causing an outage. Use `CREATE INDEX CONCURRENTLY` in a non-transactional migration and watch replication lag.
</details>

---

## Recap

- B-trees give O(log n) lookups, range scans and sorts; they're shallow even for huge tables.
- Composite indexes: equality columns first, range or sort column last; leftmost prefix rule.
- Covering indexes enable index-only scans; partial and expression indexes target specific queries.
- Check plans with `EXPLAIN (ANALYZE, BUFFERS)`; know why indexes get ignored.
- Every index costs writes, memory and maintenance; build and drop concurrently.

---

**Next: [Lesson 16, Replication](16-replication.md)**
