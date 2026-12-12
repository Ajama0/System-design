# Lesson 15: Indexes

> ← [Lesson 14, Choosing and modelling a database](14-choosing-a-database.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 16, Replication](16-replication.md) →

## Why it matters

Most "the database is slow" problems are missing or unusable indexes. Interviewers expect you to name the index that serves each hot query.

## The concept

An index is a separate data structure that lets the database find rows without scanning the table. The default is a **B-tree**: sorted, balanced, supports equality and range queries in O(log n).

**Composite indexes** follow the leftmost-prefix rule. An index on `(customer_id, created_at)` serves:
- `WHERE customer_id = ?`
- `WHERE customer_id = ? AND created_at > ?`
- `WHERE customer_id = ? ORDER BY created_at DESC`

But **not** `WHERE created_at > ?` alone. Order columns as equality first, then range or sort.

**Covering index:** includes every column the query needs, so the database never touches the table (`INCLUDE (status, total)` in Postgres).

**Other index types:**
- Hash: equality only.
- GIN: arrays, `jsonb`, full-text (`tsvector`).
- GiST / SP-GiST: geometric and geospatial (PostGIS).
- BRIN: tiny indexes for huge, naturally ordered tables (e.g. append-only time-series).
- Partial: `WHERE status = 'PENDING'`, index only the rows you query.
- Expression: `ON lower(email)`.

## Why an index isn't used

- A function on the column: `WHERE lower(email) = ?` without an expression index.
- Implicit type casts between the column and the parameter.
- Leading wildcard: `LIKE '%abc'`.
- Low selectivity: the planner rightly prefers a sequential scan when most rows match.
- Stale statistics (`ANALYZE`).

## The cost of indexes

Every index slows writes (each insert updates every index), uses disk and memory, and can bloat. Index for the queries you have, not for every column.

## In Spring Boot

Declare indexes with the entity, but manage them with migrations (Flyway or Liquibase) in real systems:

```java
@Entity
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_customer_created", columnList = "customer_id, created_at DESC")
})
class Order { ... }
```

```sql
-- Flyway: V12__orders_pending_partial_index.sql
CREATE INDEX CONCURRENTLY idx_orders_pending
    ON orders (created_at) WHERE status = 'PENDING';
```

`CONCURRENTLY` builds without blocking writes, which matters on a live table (it can't run inside a transaction, so Flyway needs that migration marked as non-transactional).

## Defend it

> "The hot query is a customer's recent orders, so a composite index on (customer_id, created_at DESC) turns it into an index range scan. The cleanup job queries pending orders by age, so a partial index on created_at where status is pending keeps that index tiny."

## Common mistakes

- Indexing every column.
- Composite indexes in the wrong column order.
- Creating indexes on large tables without `CONCURRENTLY`, locking writes.
- Assuming an index exists means it's used. Check with `EXPLAIN (ANALYZE, BUFFERS)`.

---

**Next: [Lesson 16, Replication](16-replication.md)**
