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

## Going deeper

### Two kinds of clocks on every machine

| | Wall clock (time of day) | Monotonic clock |
|---|---|---|
| Java | `System.currentTimeMillis()`, `Instant.now()` | `System.nanoTime()` |
| Meaning | Calendar time, comparable across machines (roughly) | Elapsed time since an arbitrary point, this machine only |
| Can go backwards? | **Yes** (NTP corrections, leap seconds, manual changes) | No |
| Use for | Timestamps shown to users, records, expiry dates | Timeouts, durations, rate limiting, measuring latency |

Measuring a duration with wall-clock time can give negative or huge values when NTP adjusts the clock.

### How wrong can clocks be?

- NTP typically keeps servers within a few milliseconds of each other in a datacentre, worse across the internet.
- A misconfigured or isolated node can drift by seconds or more.
- VMs can pause (live migration, host contention) and resume with a jump.
- Cloud providers offer precise time services (e.g. AWS Time Sync, GCP's) that improve accuracy, but you should still design as if clocks disagree.

### Lamport clocks in action

Each process keeps a counter:
1. Increment before each local event.
2. Attach the counter to every message sent.
3. On receive: `counter = max(local, received) + 1`.

```text
P1:  a(1) ───send(2)──────────────────────────▶
P2:          b(1)    receive: max(1,2)+1 = c(3)   d(4)
```

If event X happened before Y (causally), then `L(X) < L(Y)`. The converse doesn't hold: `L(X) < L(Y)` doesn't mean X caused Y. Lamport timestamps (with a node ID tiebreak) give a **total order** consistent with causality, useful for ordering events deterministically.

### Vector clocks in action

Each node keeps a vector of counters, one per node. Compare two vectors:
- `V1 ≤ V2` element-wise: V1 happened before V2.
- Neither ≤ the other: **concurrent**, i.e. a conflict.

```text
Replica A writes:   [A:1, B:0]
Replica B writes:   [A:0, B:1]     ← concurrent with A's write: keep both (siblings) or merge
A merges and writes: [A:2, B:1]    ← supersedes both
```

That's how Dynamo-style stores detect conflicts instead of silently discarding one write. The cost: vectors grow with the number of writers, so systems prune them or use variants (dotted version vectors).

### Hybrid logical clocks (HLC)

An HLC timestamp is (physical time, logical counter):
- Stays close to wall-clock time (useful for humans and for "as of" queries).
- Never goes backwards and respects causality (like Lamport clocks).
- Used by CockroachDB, YugabyteDB and MongoDB to order transactions without specialised hardware, combined with a maximum clock offset assumption.

### Spanner's TrueTime

TrueTime returns an **interval** [earliest, latest] guaranteed to contain the real time, using GPS and atomic clocks in each datacentre. A transaction picks a commit timestamp and **waits out the uncertainty** (commit wait, a few milliseconds) before making it visible, so timestamps order transactions globally (external consistency). It's an elegant answer to "clocks lie": make the error bounded and explicit.

### Where time bites in system design

| Problem | Why | Better approach |
|---|---|---|
| Last-write-wins across replicas | Skewed clocks pick the wrong winner, silently dropping data | Versions, vector clocks, CRDTs, single writer |
| Ordering chat messages by timestamp | Client and server clocks disagree | Per-conversation sequence numbers from one writer |
| Lock lease expiry | A paused holder outlives its lease | Fencing tokens |
| Snowflake IDs | Clock going backwards duplicates IDs | Refuse/wait on backwards clock |
| Token expiry (JWT) | Small skew between issuer and validator | Allow a small leeway (e.g. 30 to 60 s) |
| Distributed rate limiting | Gateways' clocks disagree | Use one clock (the store's) |
| Event-time stream processing | Events arrive late and out of order | Event time with watermarks and allowed lateness |
| Cron schedules across time zones and DST | Local time jumps | Schedule in UTC; handle DST explicitly |

### Event time vs processing time

Stream processing distinguishes:
- **Event time:** when the event happened (set by the producer).
- **Processing time:** when the system processes it.

Mobile clients send events late (offline), so windows based on processing time are wrong. Stream processors (Flink, Kafka Streams) use event time with **watermarks** ("we believe we've seen all events up to time T") and **allowed lateness** for stragglers.

## The follow-up ladder

1. **"How do you order messages in a chat?"** → A per-conversation sequence number assigned by the single writer for that conversation, not by timestamps.
2. **"Why not timestamps?"** → Clocks on clients and servers disagree by milliseconds to seconds, and can go backwards, so timestamp order isn't causal order.
3. **"Two devices edit the same profile offline. Who wins?"** → Not last-write-wins on wall clocks; version numbers detect the conflict, and we merge per field or ask the user.
4. **"How does Spanner get global ordering?"** → TrueTime bounds clock uncertainty, and commits wait out that uncertainty so timestamp order matches real-time order.

---

## Defend it

> "I wouldn't order messages by client or server wall-clock time, since clocks skew. Each conversation's messages get a sequence number from the partition that owns the conversation, so ordering is defined by one writer. Where concurrent updates are possible, like profile edits from two devices, I'd use a version number with optimistic concurrency rather than last-write-wins."

---

## Check yourself

<details>
<summary>1. Why measure timeouts with `System.nanoTime()` rather than `System.currentTimeMillis()`?</summary>

`nanoTime` is monotonic and never goes backwards; wall-clock time can jump (NTP corrections), producing negative or wildly wrong durations.
</details>

<details>
<summary>2. What can a vector clock tell you that a Lamport clock can't?</summary>

Whether two events are concurrent. Lamport timestamps order events consistently with causality, but a smaller timestamp doesn't prove causation; vector clocks detect concurrency explicitly.
</details>

<details>
<summary>3. Why do stream processors use watermarks?</summary>

Events arrive out of order and late. A watermark estimates that all events up to a certain event time have arrived, so a window can be closed and emitted, with allowed lateness for stragglers.
</details>

<details>
<summary>4. Why do JWT validators allow a small clock skew leeway?</summary>

The issuer's and validator's clocks differ slightly, so a freshly issued token could look "not yet valid" or just-expired tokens could be rejected unfairly. A small leeway absorbs normal skew.
</details>

---

## Recap

- Wall clocks can jump; use monotonic clocks for durations.
- Clock skew makes timestamps unreliable for ordering and conflict resolution.
- Lamport clocks give causal-consistent total order; vector clocks detect concurrency; HLCs combine both with physical time; TrueTime bounds uncertainty.
- Prefer single-writer sequence numbers, versions or CRDTs over last-write-wins.
- Use event time with watermarks in stream processing.

---

**Next: [A10, Conflict resolution and CRDTs](a10-crdts.md)**
