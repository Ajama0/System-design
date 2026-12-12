# Lesson 20: Search, time-series and other specialised stores

> ← [Lesson 19, Queues and event streaming](19-queues-and-streaming.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 21, Stateless services and horizontal scaling](../part-3-scale-and-reliability/21-stateless-and-horizontal-scaling.md) →

## Why it matters

Some access patterns are badly served by a general database: full-text search, high-volume metrics, geospatial queries, approximate counting. Knowing the right store, and how to keep it in sync, is expected at senior level.

## Full-text search

A search engine (Elasticsearch, OpenSearch) builds an **inverted index**: for each term, the list of documents containing it. That makes "find documents containing these words, ranked by relevance" fast, which `LIKE '%term%'` cannot do at scale.

**Keeping it in sync** is the design question:

```mermaid
flowchart LR
    APP["Service"] --> DB["Postgres<br/>source of truth"]
    DB -->|"WAL via CDC (Debezium)"| K["Kafka"]
    K --> IDX["Indexer"] --> ES["Elasticsearch"]
    Q["Search API"] --> ES
```

- **Never dual-write** from the app (DB then search): one write can fail and they drift.
- Use **CDC** (change data capture from the WAL) or the outbox pattern, so every committed change reaches the index exactly in order, eventually.
- The index is eventually consistent and rebuildable from the database.

Postgres full-text search (`tsvector`, GIN index) is good enough for many products. Reach for Elasticsearch when you need relevance tuning, fuzzy matching, facets or large scale.

## Time-series

Metrics and events are append-heavy, queried by time range, and aggregated. Time-series stores (Prometheus, TimescaleDB, InfluxDB) give compression, downsampling (keep per-second data for a week, per-hour for a year) and retention policies.

## Geospatial

"Drivers within 2 km" needs a spatial index: PostGIS, Redis `GEOSEARCH`, or geohash/quadtree/H3 cells. The internals are in [A12, Geospatial indexing](../part-6-internals/a12-geospatial-indexing.md).

## Other tools worth naming

- **Redis data structures:** sorted sets for leaderboards and top-K, HyperLogLog for unique counts, streams, bitmaps.
- **Graph databases** for deep relationship traversal.
- **Columnar warehouses** (BigQuery, Snowflake, ClickHouse, Redshift) for analytics, separate from OLTP.
- **Vector databases** (or `pgvector`) for similarity search over embeddings.

## Going deeper

### The pattern: source of truth plus read models

Specialised stores are almost always **read models**: derived, eventually consistent, rebuildable views of data whose source of truth is elsewhere.

```mermaid
flowchart LR
    APP["Services"] --> DB[("Postgres<br/>source of truth")]
    DB -->|"CDC (Debezium)"| K["Kafka"]
    K --> ES["OpenSearch<br/>search"]
    K --> CH["ClickHouse / warehouse<br/>analytics"]
    K --> R["Redis<br/>leaderboards, counters"]
    K --> V["Vector index<br/>semantic search"]
```

Rules for every read model:
- **Fed by CDC or an outbox**, never by dual writes from the application.
- **Idempotent, ordered updates** (key the stream by entity ID; apply only if the version is newer).
- **Rebuildable** from the source: you can replay or reindex into a new copy and switch over.
- **Lag is monitored and surfaced** in the product where it matters ("may take a moment to appear").

### Search: when Postgres is enough, and when it isn't

| Need | Postgres | Elasticsearch / OpenSearch |
|---|---|---|
| Keyword search over modest data | `tsvector` + GIN index | Overkill |
| Fuzzy matching, typo tolerance | `pg_trgm` trigram indexes (basic) | Built in |
| Relevance tuning, boosting, synonyms | Limited | Rich |
| Facets and aggregations over results | Possible, slower | Built in, fast |
| Very large corpora, high query rates | Hard | Designed for it (sharded, replicated) |
| Transactional consistency with your data | Yes (same database) | No (eventually consistent) |

Starting with Postgres search avoids a second system; move to a search engine when relevance, scale or features demand it. Internals are in [A13](../part-6-internals/a13-search-internals.md).

**Reindexing safely:** create a new index, backfill from the source (or replay the stream), switch an **alias** to the new index atomically, then delete the old one. Mapping changes require this, because existing fields can't be re-analysed in place.

### Time-series

- Data: (timestamp, series identifiers/labels, value), append-heavy, queried by time range, aggregated.
- Stores compress heavily (delta encoding, columnar), **downsample** (keep raw data for days, minute rollups for months), and apply retention per tier.
- Choices: Prometheus (metrics scraping, short-term), Thanos/Mimir/VictoriaMetrics (long-term Prometheus), TimescaleDB (Postgres extension: SQL plus hypertables), InfluxDB, ClickHouse for events.
- Watch **cardinality**: every unique label combination is a series.

### Analytics (OLAP)

- Columnar stores read only the columns a query needs and compress them well, making scans over billions of rows fast.
- Batch loads or micro-batches beat single-row inserts.
- Warehouses (BigQuery, Snowflake, Redshift) for business analytics; ClickHouse and Druid/Pinot for real-time, user-facing analytics dashboards.
- Keep OLTP and OLAP separate; feed analytics via CDC or event streams.

### Redis as a specialised store

| Structure | Use |
|---|---|
| Sorted set | Leaderboards, top-K, rate limiting windows, delayed jobs by timestamp |
| HyperLogLog | Approximate unique counts in ~12 KB |
| Bitmaps | Daily active flags per user ID, feature presence |
| Streams | Lightweight event logs with consumer groups |
| Geo | Nearby search (`GEOSEARCH`) |
| Hash | Compact objects, counters per field |

Remember Redis's durability model ([A8](../part-6-internals/a08-redis-internals.md)): great for derived or rebuildable data.

### Graph data

- Shallow relationships (followers, friends, a user's groups) fit adjacency tables in a relational database or wide-column store.
- Deep traversals (friends-of-friends-of-friends, fraud rings, recommendation paths) benefit from a graph database or a dedicated graph service with the graph in memory.
- Social networks often store the graph sharded by user in a key-value store and precompute what they need (e.g. follower lists for fan-out) rather than running ad hoc deep traversals.

### Vector search

- Embeddings (numeric vectors from ML models) enable semantic search and recommendations: find items with similar meaning.
- Approximate nearest neighbour indexes (HNSW, IVF) trade a little recall for big speedups.
- Options: `pgvector` (Postgres extension; simple, transactional), OpenSearch/Elasticsearch vector fields, dedicated vector databases.
- Often combined with keyword search (hybrid retrieval) and metadata filters.

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Dual writes to DB and index | Permanent drift | CDC or outbox |
| Out-of-order updates in the index | Old data overwrites new | Key by entity; version checks |
| Read model can't be rebuilt | Data loss on corruption, painful mapping changes | Replayable stream or full reindex path; alias switching |
| Analytics on the primary | User-facing latency spikes | Separate OLAP store |
| Metrics cardinality explosion | Time-series store overloaded | Bounded labels |
| Specialised store as source of truth | Lost data when it's rebuilt or fails | Keep the source of truth in the transactional store |

## At scale: what changes

- CDC pipelines become shared platform infrastructure with schemas and ownership.
- Multiple search clusters (per region, per use case) and dedicated indexing pipelines.
- Lambda/Kappa-style architectures: streaming for fresh approximate results, batch for exact recomputation.

## The follow-up ladder

1. **"How does search stay up to date?"** → Debezium streams committed changes from Postgres's WAL to Kafka, and an indexer applies them to OpenSearch.
2. **"Why not write to both from the service?"** → If one write fails, they diverge permanently; CDC follows commit order and can replay.
3. **"How stale is search?"** → Typically a second or two; we monitor pipeline lag and show the author their new item from the primary.
4. **"You need to change how a field is analysed. How?"** → Create a new index with the new mapping, backfill, switch the alias, delete the old index. No downtime.

---

## Defend it

> "Postgres stays the source of truth. A Debezium connector streams committed changes from the WAL into Kafka, and an indexer updates Elasticsearch, so search is eventually consistent by a second or two and fully rebuildable. I wouldn't dual-write from the service, since a partial failure would leave the index permanently wrong."

## Common mistakes

- Using the search engine as the primary database.
- Dual writes to the database and the index.
- Running analytics queries on the OLTP primary.

---

## Check yourself

<details>
<summary>1. Why should a search index be rebuildable from the source of truth?</summary>

Mapping changes, corruption, bugs in the indexer and cluster loss all happen. If you can replay or reindex from the database into a new index and switch an alias, recovery is routine instead of a data-loss event.
</details>

<details>
<summary>2. When is Postgres full-text search enough?</summary>

For modest data volumes and simple keyword search where transactional consistency with your data is valuable and you don't need advanced relevance tuning, fuzzy matching, facets or very high query rates.
</details>

<details>
<summary>3. What protects an index from out-of-order CDC events?</summary>

Keying the stream by entity ID (so one entity's changes are ordered in one partition) and applying updates only if their version or LSN is newer than what the index holds.
</details>

---

## Recap

- Specialised stores are read models: fed by CDC or an outbox, idempotent, ordered, rebuildable, with monitored lag.
- Start with Postgres search; move to a search engine for relevance, scale or features; reindex behind aliases.
- Time-series stores compress, downsample and retain by tier; watch cardinality.
- Keep analytics in columnar stores, off the OLTP primary.
- Redis structures, graph stores and vector indexes each serve specific access patterns.

---

**Next: [Lesson 21, Stateless services and horizontal scaling](../part-3-scale-and-reliability/21-stateless-and-horizontal-scaling.md)**
