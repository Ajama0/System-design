# Lesson 14: Choosing and modelling a database

> ← [Lesson 13, Caching](13-caching.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 15, Indexes](15-indexes.md) →

## Why it matters

"Why Postgres and not DynamoDB?" is one of the most common pushbacks. The answer must come from your access patterns and requirements, not from preference.

## The decision

Start with a relational database unless something specific rules it out. Postgres handles far more than people expect, and gives you transactions, constraints, joins and flexible queries.

| Need | Strong fit |
|---|---|
| Transactions across rows, constraints, ad hoc queries, joins | **Relational** (Postgres, MySQL) |
| Simple key-based access at huge scale, predictable latency, managed scaling | **Key-value / wide-column** (DynamoDB, Cassandra) |
| Very high write throughput, time-ordered data, multi-region writes | **Wide-column** (Cassandra, ScyllaDB) |
| Flexible, nested documents read as a whole | **Document** (MongoDB, or Postgres `jsonb`) |
| Full-text search, relevance ranking | **Search engine** (Elasticsearch, OpenSearch) |
| Metrics, time-stamped events, downsampling | **Time-series** (TimescaleDB, Prometheus, InfluxDB) |
| Deep relationship traversal (friends of friends) | **Graph** (Neo4j), or adjacency lists if traversal is shallow |
| Hot data, counters, leaderboards, sessions | **In-memory** (Redis) |
| Large blobs | **Object storage** (S3) |

**Polyglot persistence** (several stores, each for its access pattern) is normal, but every extra store is more operations and more consistency boundaries. Justify each one.

## Modelling from access patterns

1. List the queries the system must answer, with their frequency and latency targets.
2. **Relational:** normalise first, then denormalise deliberately for hot reads (e.g. store `like_count` on the post).
3. **NoSQL (DynamoDB, Cassandra):** design the partition key and sort key *from the queries*. You can't join, so you store data the way you read it, often duplicated across tables.

Example (Cassandra-style) for "messages in a conversation, newest first":

```
PRIMARY KEY ((conversation_id), message_ts DESC, message_id)
```

The partition key keeps a conversation together; the clustering key orders messages within it.

## Trade-offs

| Relational | Wide-column / key-value |
|---|---|
| Rich queries, joins, transactions | Only the queries you designed for |
| Vertical scale first, then sharding is your problem | Built-in partitioning and replication |
| Strong consistency by default | Tunable, often eventual |
| Schema migrations needed | Schema per item is flexible, but data duplication is your problem |

## Defend it

> "I'd use Postgres for orders and payments because I need transactions, unique constraints and flexible queries, and the write volume fits one primary. For the message history, which is write-heavy, append-only and always read by conversation in time order, Cassandra with conversation_id as the partition key fits better and scales writes horizontally."

## Common mistakes

- Choosing NoSQL "because it scales" when the data is relational and small.
- Designing a DynamoDB or Cassandra table before listing the queries.
- Forgetting that Postgres `jsonb` covers many document-store use cases.
- Adding a new database for every feature.

---

**Next: [Lesson 15, Indexes](15-indexes.md)**
