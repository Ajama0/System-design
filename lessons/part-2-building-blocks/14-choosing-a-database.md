# Lesson 14: Choosing and modelling a database

> ← [Lesson 13, Caching](13-caching.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 15, Indexes](15-indexes.md) →

## What you'll learn

- A repeatable method for choosing a datastore from access patterns, not fashion
- The main database families, how they store data, and what each is genuinely good at
- How to model data for relational stores (normalise, then denormalise deliberately) and for wide-column/key-value stores (query-first design)
- OLTP versus OLAP, and why analytics should leave the primary
- How to defend "why not X?" for the common alternatives

---

## Why it matters

"Why Postgres and not DynamoDB?" is one of the most common pushbacks in a design interview. A weak answer is preference ("I like Postgres"). A strong answer comes from the requirements: the queries you must serve, the consistency each needs, the write volume, and how the data grows.

Choosing the wrong store is expensive to undo: migrations of live data take months. Choosing too many stores multiplies operational work and creates consistency boundaries between them.

---

## The concept

### The method

1. **List the access patterns:** each query or write, its frequency, its latency target, and its consistency need.
2. **Note the data shape:** relationships, nesting, size per item, growth.
3. **Note the constraints:** transactions across entities? uniqueness? ad hoc queries? multi-region writes?
4. **Pick the simplest store that satisfies all of them.** Usually a relational database, until a specific requirement rules it out.
5. **Add a specialised store only for an access pattern the main store serves badly**, and say how it stays in sync.

### The families

**Relational (Postgres, MySQL, SQL Server, Oracle)**
- Tables, rows, joins, SQL, constraints, ACID transactions.
- B-tree storage, WAL, MVCC.
- Strengths: correctness, flexible queries, mature tooling, `jsonb` for semi-structured data, extensions (PostGIS, full-text, `pgvector`).
- Limits: one primary for writes; horizontal scaling requires sharding (application-level, Citus, Vitess).

**Key-value (DynamoDB, Redis, etcd)**
- Get/put by key; DynamoDB adds a sort key for range queries within a partition.
- Strengths: predictable low latency at any scale, managed partitioning (DynamoDB), simple model.
- Limits: you can only query the way you designed the keys; secondary indexes and transactions exist but cost extra.

**Wide-column (Cassandra, ScyllaDB, Bigtable, HBase)**
- Rows grouped by a partition key and sorted by clustering columns; LSM-tree storage.
- Strengths: very high write throughput, linear horizontal scaling, multi-region replication, time-ordered data.
- Limits: no joins, limited ad hoc queries, tunable but mostly eventual consistency, tombstone and compaction behaviour to manage.

**Document (MongoDB, Couchbase, Firestore)**
- JSON-like documents, nested structures, secondary indexes, sharding.
- Strengths: natural fit when you read and write whole aggregates (an order with its lines), flexible schemas.
- Limits: cross-document relationships and transactions are weaker or costlier than in relational databases. Postgres `jsonb` covers many of the same cases.

**Search engines (Elasticsearch, OpenSearch)**
- Inverted indexes; relevance ranking, fuzzy matching, facets, aggregations.
- A secondary store fed from the source of truth.

**Time-series (TimescaleDB, InfluxDB, Prometheus)**
- Optimised for append-heavy, time-ordered data with downsampling and retention.

**Graph (Neo4j, Neptune)**
- Nodes and edges; efficient multi-hop traversals ("friends of friends who like X").
- For shallow relationships, adjacency tables in Postgres are usually enough.

**Analytical / columnar (ClickHouse, BigQuery, Snowflake, Redshift)**
- Column storage and vectorised execution for scans and aggregations over billions of rows.
- Not for high-frequency single-row writes or OLTP.

**Distributed SQL (CockroachDB, Spanner, YugabyteDB)**
- SQL and transactions with automatic sharding and consensus replication, including multi-region.
- Cost: higher write latency (consensus), especially across regions, and operational or price considerations.

### Decision table

| Need | Strong fit | Why |
|---|---|---|
| Transactions across rows, constraints, joins, ad hoc queries | Relational | ACID and SQL |
| Simple key access at massive scale, managed | DynamoDB | Partitioned, predictable latency |
| Very high write rate, time-ordered, append-only | Cassandra / ScyllaDB | LSM writes, linear scale |
| Whole-aggregate reads and writes, flexible schema | Document store or Postgres `jsonb` | Natural document model |
| Full-text relevance, facets | Search engine | Inverted index |
| Metrics, downsampling, retention | Time-series DB | Compression, time partitioning |
| Deep relationship traversal | Graph DB | Index-free adjacency |
| Analytics over large history | Columnar warehouse | Column scans |
| SQL + horizontal writes + multi-region consistency | Distributed SQL | Consensus per range |
| Hot data, counters, rate limits, leaderboards | Redis | In-memory structures |
| Large blobs | Object storage | Cheap, durable, scalable |

### OLTP versus OLAP

| | OLTP | OLAP |
|---|---|---|
| Workload | Many small reads and writes | Few huge scans and aggregations |
| Example | Place an order | Revenue by region per month |
| Store | Postgres, DynamoDB | ClickHouse, BigQuery, Snowflake |
| Layout | Row-oriented | Column-oriented |

Running analytics on the OLTP primary competes with user traffic and can lock or bloat tables. Ship data to a warehouse via CDC or batch ETL, or at least run reports on a dedicated replica.

### Modelling for relational databases

1. **Normalise first:** each fact in one place, foreign keys, constraints. It prevents update anomalies.
2. **Add the indexes for the hot queries** (Lesson 15).
3. **Denormalise deliberately** where a hot read would otherwise need expensive joins or aggregates:
   - store `comment_count` on the post and update it transactionally or asynchronously
   - keep a read model (a precomputed table or materialised view) for a dashboard
   - copy the author's display name into a feed item if a slightly stale name is acceptable
4. **Partition big tables by time** when old data is rarely read and you want cheap archival.

Every denormalisation is a consistency obligation: say how the copy stays in sync (same transaction, event-driven, periodic rebuild).

### Modelling for wide-column and key-value stores

You design **from the queries**, because you can't join or filter arbitrarily.

**Example: chat messages in Cassandra**

Queries:
1. Latest 50 messages in a conversation, newest first.
2. Older messages when scrolling up.
3. A user's conversations ordered by last activity.

```sql
CREATE TABLE messages_by_conversation (
    conversation_id uuid,
    bucket          int,          -- e.g. days since epoch, bounds partition size
    message_ts      timeuuid,
    sender_id       uuid,
    body            text,
    PRIMARY KEY ((conversation_id, bucket), message_ts)
) WITH CLUSTERING ORDER BY (message_ts DESC);

CREATE TABLE conversations_by_user (
    user_id          uuid,
    last_activity    timestamp,
    conversation_id  uuid,
    title            text,
    PRIMARY KEY ((user_id), last_activity, conversation_id)
) WITH CLUSTERING ORDER BY (last_activity DESC);
```

- One table **per query**, data duplicated across them.
- The **partition key** decides distribution and must keep partitions bounded (hence the `bucket`).
- The **clustering key** gives the sort order within a partition.
- Updating "last activity" means deleting and re-inserting the row in `conversations_by_user` (the clustering key changed), which creates tombstones: a known modelling cost.

**DynamoDB single-table design** stores several entity types in one table with generic `PK`/`SK` attributes (`PK = USER#42`, `SK = ORDER#2026-12-01#991`) so related items can be fetched in one query. Powerful for known access patterns, painful when new patterns appear.

### Polyglot persistence

Using several stores is normal (Postgres for orders, Redis for sessions, S3 for files, Elasticsearch for search), but each one adds:
- operations: backups, upgrades, monitoring, on-call knowledge
- a **consistency boundary**: data must be synchronised (CDC, outbox) and will be eventually consistent
- cost

Justify each with an access pattern the main store can't serve well.

---

## Worked example: a marketplace

| Data | Access patterns | Choice | Reason |
|---|---|---|---|
| Users, orders, payments, inventory | Transactions, constraints, reporting joins | Postgres | ACID, uniqueness, flexible queries; writes fit one primary |
| Product catalogue | Read-heavy, flexible attributes per category | Postgres with `jsonb` attributes + cache | Avoids a separate document store |
| Product search | Full text, facets, relevance | OpenSearch fed by CDC | Inverted index; rebuildable |
| Cart | Per-user, frequent small updates, can be lost in extremis | Redis (with persistence) or DynamoDB | Fast key access, TTL for abandoned carts |
| Product images | Large blobs | S3 + CDN | Cheap, durable, offloads bytes |
| Clickstream | Huge append-only volume | Kafka → ClickHouse/BigQuery | Analytics off the OLTP path |
| Recommendations | Precomputed per user | Key-value (DynamoDB/Redis) | Simple lookups at scale |

And the "why not" answers:
- **"Why not Mongo for products?"** Postgres `jsonb` with GIN indexes handles flexible attributes, and keeping one transactional store avoids cross-store consistency for price and stock.
- **"Why not DynamoDB for orders?"** Orders need multi-entity transactions, constraints and ad hoc reporting; write volume fits one Postgres primary, which we can shard by customer later if needed.
- **"Why not Cassandra for everything?"** It would lose transactions and flexible querying for data that's relational and moderate in volume.

---

## Trade-offs

| Relational | Wide-column / key-value |
|---|---|
| Rich queries, joins, transactions, constraints | Only the queries you designed for |
| Scale up, then sharding is your problem | Built-in partitioning and replication |
| Strong consistency by default | Tunable, often eventual |
| Schema migrations | Flexible items, but duplication across tables is your problem |
| Great for evolving requirements | Great for known, stable, high-volume patterns |

---

## In Spring Boot

Using Postgres `jsonb` for flexible attributes while keeping relational integrity:

```java
@Entity
@Table(name = "products")
class Product {
    @Id Long id;
    @Column(nullable = false) String sku;
    @Column(nullable = false) long priceMinor;          // money as integer minor units
    @JdbcTypeCode(SqlTypes.JSON)
    @Column(columnDefinition = "jsonb")
    Map<String, Object> attributes;                     // size, colour, voltage... per category
}
```

```sql
-- GIN index so attribute filters stay fast
CREATE INDEX idx_products_attributes ON products USING gin (attributes jsonb_path_ops);
-- WHERE attributes @> '{"colour": "red"}'
```

And a query-first Cassandra entity:

```java
@Table("messages_by_conversation")
record Message(
        @PrimaryKeyColumn(name = "conversation_id", ordinal = 0, type = PrimaryKeyType.PARTITIONED) UUID conversationId,
        @PrimaryKeyColumn(name = "bucket", ordinal = 1, type = PrimaryKeyType.PARTITIONED) int bucket,
        @PrimaryKeyColumn(name = "message_ts", ordinal = 2, type = PrimaryKeyType.CLUSTERED,
                          ordering = Ordering.DESCENDING) UUID messageTs,
        UUID senderId,
        String body) {}
```

---

## Failure modes

| Failure | Cause | Prevention |
|---|---|---|
| Can't serve a new feature's query | NoSQL table designed for old patterns only | List access patterns up front; accept new tables or a secondary index for new ones |
| Huge Cassandra partitions | Unbounded partition key (all messages of a busy group) | Time buckets in the partition key |
| OLTP slowdown during reports | Analytics on the primary | Replica for reports, or a warehouse via CDC |
| Denormalised copies drift | No sync mechanism | Same-transaction updates, CDC, periodic reconciliation |
| Too many stores | Each feature picked its favourite | Justify each by access pattern; platform standards |

---

## At scale: what changes

- Relational stores need partitioning, then sharding, or a move to distributed SQL.
- Read models multiply (search, feeds, analytics), so CDC pipelines become core infrastructure.
- Multi-region writes push towards distributed SQL, per-entity home regions, or AP stores with conflict resolution.
- Cost per GB and per request starts to dominate the choice between managed and self-hosted options.

---

## The follow-up ladder

1. **"Why Postgres?"** → Orders need transactions across order, payment and inventory rows, unique constraints and ad hoc reporting, and the write volume fits one primary.
2. **"What happens when it doesn't fit?"** → Partition by time and archive first; then shard by customer ID, since nearly every query includes it.
3. **"Why not just start with DynamoDB to avoid that?"** → We'd give up flexible queries and easy multi-entity transactions to solve a scale problem we may not have for years; the shard path is well understood.
4. **"Where would you use something other than Postgres?"** → Messages (write-heavy, append-only: Cassandra), search (OpenSearch via CDC), analytics (a warehouse), blobs (S3).

---

## Defend it

> "Orders and payments go in Postgres because I need transactions, unique constraints and flexible queries, and peak writes fit one primary with room to grow; I'd shard by customer ID later if needed. Message history is append-only, write-heavy and always read by conversation in time order, so Cassandra with a bucketed conversation partition key fits better and scales writes horizontally. Search and analytics are separate read models fed by CDC, so the OLTP primary only serves transactional traffic."

---

## Common mistakes

- Choosing NoSQL "because it scales" when the data is relational and modest.
- Designing NoSQL tables before listing the queries.
- Forgetting Postgres `jsonb` and extensions.
- Unbounded partitions.
- Analytics on the primary.
- A new database for every feature.

---

## Check yourself

<details>
<summary>1. A startup expects 200 writes/s and needs orders, payments and inventory to be consistent. Which database and why?</summary>

Postgres (or another relational database): ACID transactions across entities, constraints, and flexible queries, with write volume far within one primary's capacity.
</details>

<details>
<summary>2. Why does Cassandra modelling start from queries rather than entities?</summary>

It has no joins and limited filtering; a query is only efficient if it hits a partition key and uses the clustering order. So each query gets a table shaped for it, with data duplicated across tables.
</details>

<details>
<summary>3. What's the risk of a partition key of `conversation_id` alone for a chat app, and the fix?</summary>

A very active group conversation creates an unbounded partition, which hurts performance and compaction. Add a time bucket to the partition key, e.g. `(conversation_id, day)`.
</details>

<details>
<summary>4. When would you pick a distributed SQL database over sharded Postgres?</summary>

When you need SQL and transactions with horizontal write scaling and especially multi-region consistency, and you'd rather pay higher write latency and cost than build and operate sharding yourself.
</details>

<details>
<summary>5. Product managers want a dashboard of revenue by region, refreshed hourly. Where does that query run?</summary>

Not on the OLTP primary. Stream changes via CDC (or batch ETL) into a columnar warehouse and run it there, or at minimum on a dedicated replica.
</details>

---

## Recap

- Choose from access patterns, consistency needs, volume and growth.
- Default to relational; add specialised stores for access patterns it serves badly, with a sync mechanism.
- Relational: normalise, index, then denormalise deliberately.
- Wide-column/key-value: one table per query, bounded partitions, clustering for order.
- Keep analytics off the OLTP primary.
- Every extra store is a consistency boundary and an operational cost.

---

**Next: [Lesson 15, Indexes](15-indexes.md)**
