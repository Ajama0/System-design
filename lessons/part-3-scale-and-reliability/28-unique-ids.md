# Lesson 28: Unique ID generation

> ← [Lesson 27, Idempotency and delivery semantics](27-idempotency.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 29, Observability](../part-4-production/29-observability.md) →

## Why it matters

Sharded databases can't rely on a single auto-increment sequence. IDs also leak information (sequential IDs reveal volume and are enumerable) and affect index performance.

## Options

| Option | Size | Sortable by time | Coordination | Notes |
|---|---|---|---|---|
| Auto-increment | 64-bit | Yes | Single database | Fine until you shard; enumerable |
| UUID v4 | 128-bit | No | None | Random inserts fragment B-tree indexes |
| **UUID v7** | 128-bit | Yes (ms timestamp prefix) | None | Time-ordered, index-friendly. A good modern default |
| **Snowflake-style** | 64-bit | Roughly | Worker IDs assigned once | 41-bit timestamp, 10-bit worker, 12-bit sequence: 4,096 IDs per ms per worker |
| Ticket server / range allocation | 64-bit | Yes | Fetch ranges occasionally | Each server reserves a block of IDs |
| Random short codes / KGS | 6 to 22 chars | No | Unique constraint or pre-generation | For short URLs; unguessable |

Snowflake depends on clocks: if a machine's clock moves backwards, it must wait or refuse to issue IDs, or it risks duplicates.

## In Spring Boot (plain Java)

A minimal Snowflake generator:

```java
public final class SnowflakeIdGenerator {
    private static final long EPOCH = 1735689600000L;      // 2025-01-01T00:00:00Z
    private static final int WORKER_BITS = 10, SEQUENCE_BITS = 12;
    private static final long MAX_SEQUENCE = (1L << SEQUENCE_BITS) - 1;

    private final long workerId;
    private long lastTimestamp = -1L;
    private long sequence = 0L;

    public SnowflakeIdGenerator(long workerId) {
        if (workerId < 0 || workerId >= (1L << WORKER_BITS)) throw new IllegalArgumentException("workerId");
        this.workerId = workerId;
    }

    public synchronized long nextId() {
        long now = System.currentTimeMillis();
        if (now < lastTimestamp) {
            throw new IllegalStateException("Clock moved backwards by " + (lastTimestamp - now) + " ms");
        }
        if (now == lastTimestamp) {
            sequence = (sequence + 1) & MAX_SEQUENCE;
            if (sequence == 0) {                              // 4,096 IDs used this millisecond: wait for the next
                while ((now = System.currentTimeMillis()) <= lastTimestamp) { Thread.onSpinWait(); }
            }
        } else {
            sequence = 0;
        }
        lastTimestamp = now;
        return ((now - EPOCH) << (WORKER_BITS + SEQUENCE_BITS)) | (workerId << SEQUENCE_BITS) | sequence;
    }
}
```

Worker IDs must be unique per running instance: assign them from configuration, a database lease, or ZooKeeper/etcd.

## Going deeper

### Requirements to clarify

Before choosing, ask:
- **Uniqueness scope:** per table, per shard, globally?
- **Size:** 64-bit (fits a `bigint`, compact indexes) or 128-bit acceptable?
- **Ordering:** must IDs sort by creation time? (Helps B-tree locality and cursor pagination.)
- **Exposure:** are IDs public? Then they must not leak volume or be enumerable.
- **Generation:** at the database, in the application, or offline (no coordination)?
- **Throughput:** IDs per second, per node.

### UUID versions

| Version | Content | Ordered? | Notes |
|---|---|---|---|
| v4 | 122 random bits | No | Universally unique, no coordination; random inserts fragment B-trees |
| **v7** | 48-bit Unix ms timestamp + random bits | Yes (by ms) | Standardised in RFC 9562 (2024); index-friendly; leaks creation time |
| v1 / v6 | Timestamp + node (MAC) | v6 yes | Older, leaks hardware identity |

UUIDv7 is a strong modern default when 128 bits is acceptable: no coordination, time-ordered inserts. Postgres 18 adds a built-in `uuidv7()` function; in Java, libraries such as `java-uuid-generator` create v7 UUIDs.

### Snowflake in detail

```text
| 1 bit unused | 41 bits: ms since custom epoch | 10 bits: worker ID | 12 bits: sequence |
  41 bits of ms ≈ 69 years · 1,024 workers · 4,096 IDs per ms per worker
```

- **Throughput:** up to ~4 million IDs per second per worker.
- **Roughly time-ordered** across workers (ordered by ms, not strictly by event order).
- **Worker ID assignment:** from config, a database lease, ZooKeeper/etcd, or derived from a Kubernetes StatefulSet ordinal. Two workers with the same ID will generate duplicates.
- **Clock going backwards** (NTP correction): refuse to generate (or wait) until time catches up; alert on it.
- **Variants:** Instagram's IDs put the **logical shard** in the middle bits, so the ID tells you where the row lives; Sonyflake trades sequence bits for a longer lifetime.

### Database-generated IDs at scale

- **Sequences / auto-increment** are simple and compact, but one database is the coordinator.
- **Multi-master offsets:** server A generates odd IDs, server B even (`auto_increment_increment`). Works for a fixed small number of servers.
- **Ticket server / range allocation:** a central table hands out blocks (`UPDATE ranges SET next = next + 1000 RETURNING next`); each app server issues IDs locally from its block. Few round trips, compact IDs, roughly ordered. A crash wastes the unused part of a block (harmless).

### Public identifiers

Internal IDs and public IDs can differ:
- **Sequential IDs leak** business volume and allow enumeration (`/invoices/1001`, `/invoices/1002`...).
- Expose **random or opaque IDs** (UUIDs, random short codes) and keep compact sequential or Snowflake IDs internally if you want them.
- Short, human-friendly codes (URL shorteners, booking references): random base62 or base32 (no ambiguous characters), length chosen from the keyspace needed, uniqueness via a constraint or a key generation service.
- Obfuscating a sequential ID with a reversible keyed permutation hides patterns but isn't a security boundary for sensitive data.

### Comparison

| Option | Size | Ordered | Coordination | Leaks | Typical use |
|---|---|---|---|---|---|
| Sequence | 64-bit | Yes | Central DB | Volume, enumerable | Single-DB systems |
| UUIDv4 | 128-bit | No | None | Nothing | Public IDs, low write rates |
| UUIDv7 | 128-bit | Yes | None | Creation time | Modern default for distributed writes |
| Snowflake | 64-bit | Roughly | Worker IDs | Time, worker | High-throughput sharded systems |
| Range allocation | 64-bit | Roughly | Occasional | Volume | Compact IDs without per-insert coordination |
| Random short code | 6–22 chars | No | Unique constraint / KGS | Nothing | URLs, booking refs |

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Duplicate worker IDs | Duplicate Snowflake IDs | Lease-based assignment, startup checks |
| Clock moves backwards | Duplicates or stalls | Refuse/wait and alert; monotonic safeguards |
| UUIDv4 primary keys on a write-heavy table | Index bloat, page splits, poor cache locality | UUIDv7 or Snowflake |
| Public sequential IDs | Enumeration, volume leaks | Opaque public IDs |
| Relying on a central sequence after sharding | Bottleneck or duplicates across shards | Global ID scheme |

## The follow-up ladder

1. **"How do you generate order IDs across shards?"** → Snowflake-style 64-bit IDs, or UUIDv7 if 128 bits is fine.
2. **"Why not UUIDv4?"** → Random inserts scatter across the B-tree, causing page splits and poor cache locality on a write-heavy table; time-ordered IDs append near the right edge.
3. **"How are worker IDs assigned?"** → Leased from etcd at startup, so two instances can't hold the same ID.
4. **"Can customers see these IDs?"** → They reveal creation time and roughly our volume, so public-facing references use random codes.

---

## Defend it

> "Orders are sharded, so I need globally unique IDs without a central sequence. I'd use UUID v7, or Snowflake-style 64-bit IDs if I want compact keys: both are roughly time-ordered, so B-tree inserts stay at the right edge of the index. Public-facing identifiers like short links use random codes so they can't be enumerated."

## Common mistakes

- UUID v4 primary keys on huge, write-heavy B-tree tables without considering fragmentation.
- Exposing sequential IDs publicly.
- Snowflake with duplicated worker IDs, or ignoring clock skew.

---

## Check yourself

<details>
<summary>1. Why are time-ordered IDs better for B-tree indexes than random ones?</summary>

New IDs are always near the largest existing values, so inserts go to the right-most leaf pages, which stay in cache. Random IDs insert all over the tree, causing page splits, fragmentation and more I/O.
</details>

<details>
<summary>2. What happens to a Snowflake generator if NTP moves the clock back by 50 ms?</summary>

It could regenerate timestamps it already used and produce duplicates. A safe generator refuses to issue IDs (or waits) until the clock passes the last timestamp, and alerts.
</details>

<details>
<summary>3. Why might you use two IDs for one entity?</summary>

A compact, time-ordered internal ID for storage and joins, and a random, opaque public ID (or short code) that doesn't leak volume or allow enumeration.
</details>

<details>
<summary>4. How many IDs per second can one Snowflake worker produce, and what limits it?</summary>

Up to 4,096 per millisecond (~4 million per second), limited by the 12-bit sequence; when exhausted it waits for the next millisecond.
</details>

---

## Recap

- Clarify scope, size, ordering, exposure and throughput before choosing.
- UUIDv7 is a strong default; Snowflake when you want compact 64-bit IDs at high throughput.
- Time-ordered IDs keep B-tree inserts local; random IDs fragment indexes.
- Handle worker ID assignment and clock skew explicitly.
- Keep public identifiers opaque; use random short codes for human-facing references.

---

**Next: [Lesson 29, Observability](../part-4-production/29-observability.md)**
