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

## Defend it

> "Postgres stays the source of truth. A Debezium connector streams committed changes from the WAL into Kafka, and an indexer updates Elasticsearch, so search is eventually consistent by a second or two and fully rebuildable. I wouldn't dual-write from the service, since a partial failure would leave the index permanently wrong."

## Common mistakes

- Using the search engine as the primary database.
- Dual writes to the database and the index.
- Running analytics queries on the OLTP primary.

---

**Next: [Lesson 21, Stateless services and horizontal scaling](../part-3-scale-and-reliability/21-stateless-and-horizontal-scaling.md)**
