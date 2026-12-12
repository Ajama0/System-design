# A9: Time, clocks and ordering

> ← [A8, Redis internals](a08-redis-internals.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A10, Conflict resolution and CRDTs](a10-crdts.md) →

## Why interviewers ask

"Just use timestamps" is a classic trap. Clocks on different machines disagree, which breaks last-write-wins, Snowflake IDs, lock expiry and event ordering.

## Physical clocks lie

- Machine clocks drift and are corrected by NTP, which can make time **jump backwards**.
- Skew between machines is typically milliseconds, sometimes far more.
- Measure durations with a **monotonic clock** (`System.nanoTime()`), never with wall-clock time (`System.currentTimeMillis()`), which can go backwards.

## Logical clocks

- **Lamport clock:** a counter incremented on each event and on receiving a message (`max(local, received) + 1`). If A happened before B, A's timestamp is smaller. But a smaller timestamp doesn't prove A happened before B.
- **Vector clock:** one counter per node. Comparing two vectors tells you whether one event happened before another or whether they were **concurrent**. That's what lets a system detect conflicts instead of silently picking a winner. Used by Dynamo-style stores and some CRDTs.
- **Hybrid logical clocks (HLC):** physical time plus a logical counter, close to wall-clock time but still preserving causality. Used by CockroachDB, YugabyteDB and MongoDB.
- **Bounded uncertainty:** Spanner's TrueTime exposes clock uncertainty explicitly and waits it out before committing, which gives globally ordered transactions.

## What it means for your design

- **Last-write-wins on wall-clock timestamps silently drops writes** when clocks skew. Use it only where losing a concurrent update is acceptable (a "last seen" timestamp), or use version numbers, vector clocks or CRDTs.
- For ordering events, use a single sequencer per scope: a Kafka partition offset, a database sequence, or a per-entity version number.
- Lock leases and TTLs must tolerate pauses and skew: use fencing tokens.

## Defend it

> "I wouldn't order messages by client or server wall-clock time, since clocks skew. Each conversation's messages get a sequence number from the partition that owns the conversation, so ordering is defined by one writer. Where concurrent updates are possible, like profile edits from two devices, I'd use a version number with optimistic concurrency rather than last-write-wins."

---

**Next: [A10, Conflict resolution and CRDTs](a10-crdts.md)**
