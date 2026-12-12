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

## Defend it

> "Orders are sharded, so I need globally unique IDs without a central sequence. I'd use UUID v7, or Snowflake-style 64-bit IDs if I want compact keys: both are roughly time-ordered, so B-tree inserts stay at the right edge of the index. Public-facing identifiers like short links use random codes so they can't be enumerated."

## Common mistakes

- UUID v4 primary keys on huge, write-heavy B-tree tables without considering fragmentation.
- Exposing sequential IDs publicly.
- Snowflake with duplicated worker IDs, or ignoring clock skew.

---

**Next: [Lesson 29, Observability](../part-4-production/29-observability.md)**
