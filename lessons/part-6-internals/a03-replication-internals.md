# A3: Replication internals and failover

> ← [A2, Transactions, isolation levels and MVCC](a02-transactions-and-mvcc.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A4, Consensus and Raft](a04-consensus-and-raft.md) →

## What you'll learn

- How Postgres streaming replication works process by process: WAL, walsender, walreceiver, replay
- Replication slots, hot standby feedback, and the trade-offs they introduce
- Exactly what each `synchronous_commit` level waits for
- Failover mechanics: timelines, lost writes, `pg_rewind`, and failover managers like Patroni
- Split brain and fencing: leases, STONITH and fencing tokens
- Logical replication and CDC, and how other systems (MySQL, Aurora, Kafka) solve the same problem

---

## Why interviewers ask

"What happens to writes when the primary dies?" separates people who've drawn a replica from people who understand one. The honest answer depends on the replication mode, the failover procedure and the fencing strategy, and a senior engineer can walk through it write by write.

---

## How streaming replication works

### The WAL is the replication stream

Every change in Postgres is first recorded in the **write-ahead log** (WAL): a sequential, append-only record of physical changes to data pages. The WAL exists for crash recovery; replication reuses it.

- Disk holds the data files and the WAL; RAM (shared buffers) caches hot pages.
- On commit, the WAL record is flushed (fsync) before the client hears "committed". Data pages are written later at checkpoints.
- A **replica** is a server that continuously replays another server's WAL: effectively a primary in permanent crash recovery.

### The processes

```mermaid
sequenceDiagram
    participant C as Client
    participant B as Backend (primary)
    participant WS as walsender (primary)
    participant WR as walreceiver (replica)
    participant SU as startup / replay (replica)
    C->>B: COMMIT
    B->>B: write WAL, fsync
    B->>WS: new WAL available
    WS->>WR: stream WAL records (TCP)
    WR->>WR: write + fsync to replica's own WAL
    WR-->>WS: feedback: written / flushed / applied positions
    SU->>SU: replay WAL into replica's data pages
    B-->>C: committed (when depends on synchronous_commit)
```

- **walsender** (one per replica) on the primary reads WAL and streams it.
- **walreceiver** on the replica writes it to the replica's own WAL and reports back three positions: **write**, **flush** and **apply** (replay) LSNs.
- The **startup process** replays WAL into the replica's data files. Replicas can serve read-only queries meanwhile (**hot standby**).
- Positions are **LSNs** (log sequence numbers): byte offsets into the WAL stream. Lag is the difference between the primary's current LSN and each replica's positions.

### Replication slots

If a replica disconnects, the primary might delete WAL it hasn't streamed yet (after checkpoints). A **replication slot** makes the primary retain WAL until the slot's consumer confirms it.

- Prevents a replica (or a CDC tool) from falling irrecoverably behind.
- **Danger:** an abandoned slot makes the primary keep WAL forever, filling the disk and, for logical slots, holding back vacuum. Monitor slot lag and set `max_slot_wal_keep_size` as a safety limit.

### Conflicts on hot standbys

A long query on a replica may need row versions that the replayed WAL wants to remove (because vacuum on the primary cleaned them). Options:
- **Cancel the query** after `max_standby_streaming_delay` (default 30 s): replay keeps up, long queries fail.
- **Delay replay** longer: queries succeed, lag grows.
- **`hot_standby_feedback = on`:** the replica tells the primary which versions it still needs, so vacuum on the primary keeps them. Queries and replay coexist, but long replica queries cause **bloat on the primary**.

Rule of thumb: separate replicas for user-facing reads (low lag) and for long analytics (tolerant of lag), or send analytics to a warehouse.

## What `synchronous_commit` waits for

With `synchronous_standby_names` configured (e.g. `ANY 1 (s1, s2)`):

| `synchronous_commit` | Client hears "committed" after... | Survives |
|---|---|---|
| `off` | WAL written to the OS, not yet flushed (flushed shortly after) | Nothing guaranteed; a crash can lose the last fraction of a second |
| `local` | Local WAL flush | Primary crash, not primary loss |
| `remote_write` | Standby received it and wrote it to its OS (not flushed) | Primary loss, unless the standby's OS also crashes |
| `on` (default with sync standbys) | Standby flushed WAL to disk | Loss of the primary machine |
| `remote_apply` | Standby applied it (visible to queries there) | Same as `on`, plus read-your-writes on that standby |

You can set it **per transaction**: `SET LOCAL synchronous_commit = local` for low-value writes, `on` for payments. That's PACELC's latency/consistency knob in practice.

**Quorum commit:** `ANY 1 (s1, s2)` waits for whichever standby acknowledges first, so one standby failing doesn't block writes. `FIRST 1 (s1, s2)` prefers s1 and falls back to s2.

## Failover, in detail

### Timelines and lost writes

When a replica is promoted, it starts a new **timeline** (a new branch of WAL history). With async replication:

```text
Old primary WAL:   [1][2][3][4][5][6]       5, 6 acknowledged to clients, never streamed
Promoted replica:  [1][2][3][4]             becomes primary on timeline 2
                            └─[7'][8']      new writes
```

- Commits 5 and 6 are **lost** from the cluster's point of view.
- If the old primary restarts, its history diverges. It can't simply follow the new primary.
- **`pg_rewind`** rewinds the old primary's data directory to the divergence point (discarding 5 and 6) and lets it rejoin as a replica. Otherwise rebuild it from a fresh base backup.
- If 5 and 6 mattered, they can only be salvaged manually from the old WAL. In payments, reconciliation with external systems (the PSP) catches this.

With synchronous replication to the promoted standby, there's no lost tail: every acknowledged commit is already there.

### Failover managers

Postgres itself doesn't decide when to fail over. Tools do:

**Patroni** (common for self-managed Postgres):
- Each node runs a Patroni agent that stores cluster state in a **distributed configuration store** (etcd, Consul or ZooKeeper).
- The primary holds a **leader key with a TTL** and refreshes it continuously.
- If the primary can't refresh (dead or partitioned from the DCS), the key expires; replicas race to acquire it, preferring the most caught-up one (by LSN), and the winner promotes itself.
- A primary that loses contact with the DCS **demotes itself** before its key expires, so it stops accepting writes.
- Clients find the leader through a proxy (HAProxy/PgBouncer querying Patroni's REST API), DNS, or a cluster-aware driver (`targetServerType=primary` with multiple hosts in the JDBC URL).

**Managed services** (RDS Multi-AZ, Cloud SQL HA, Azure) do the same with a synchronous standby and DNS endpoint switching, typically in 30 to 120 seconds.

**Aurora** takes a different approach: compute nodes write log records to a shared, distributed storage layer that keeps six copies across three AZs and acknowledges on a 4-of-6 quorum. Replicas read the same storage, so failover promotes a replica without copying data and replica lag is usually milliseconds.

### Tuning detection

- Too-short timeouts promote during a GC pause or brief network blip, causing unnecessary failovers and possible data loss with async replication.
- Too-long timeouts extend downtime.
- Typical: TTL of 30 s, loop of 10 s. Tune with your RTO and your environment's normal hiccups.

## Split brain and fencing

**Split brain:** the old primary is alive but partitioned; a new primary is promoted; both accept writes; data diverges, often silently.

Defences, layered:

1. **Majority-based leadership:** only the node holding the leader lease in a quorum store (etcd across three AZs) may be primary. A partitioned node can't renew its lease.
2. **Self-demotion:** a primary that can't reach the quorum stops accepting writes before its lease could expire elsewhere.
3. **STONITH ("shoot the other node in the head"):** forcibly power off or isolate the old primary (cloud API, PDU, revoking its network or storage access) before promoting.
4. **Fencing tokens:** each promotion increments an epoch number; downstream systems reject writes carrying an older epoch. Raft terms and Kafka's controller/leader epochs work this way.
5. **Client routing tied to leadership:** clients only connect to whoever the authoritative store says is leader.

Clock-based leases alone are not enough: a primary paused longer than its lease (GC, VM freeze) may wake and write before noticing. That's why self-demotion checks plus fencing at the storage or downstream layer matter.

## Logical replication and CDC

**Physical replication** ships byte-level WAL; replicas are exact copies (same major version, whole cluster).

**Logical replication** decodes WAL into row-level changes (insert/update/delete per table) using **logical decoding** and an output plugin (`pgoutput`).

Uses:
- Replicating selected tables, or into a different Postgres major version (near-zero-downtime upgrades).
- **Change data capture:** Debezium reads a logical replication slot and publishes changes to Kafka, feeding caches, search indexes, warehouses and other services in commit order.
- The transactional outbox via CDC: Debezium streams the outbox table.

Caveats: DDL isn't replicated by logical replication; sequences need handling; logical slots must be monitored (they hold WAL and can hold back vacuum).

## The same problem elsewhere

| System | Mechanism |
|---|---|
| MySQL | Binlog replication; semi-synchronous replication waits for at least one replica to receive the event; GTIDs track positions; Group Replication adds Paxos-based consensus |
| MongoDB | Replica sets with an oplog; elections via a Raft-like protocol; `writeConcern: majority` for durability |
| Kafka | Per-partition leader with followers; ISR; `acks=all` + `min.insync.replicas`; leader epochs fence stale leaders |
| Redis | Async replication of the command stream; Sentinel or Cluster for failover; acknowledged writes can be lost |
| Cassandra | Leaderless; quorums, hinted handoff, read repair |

---

## What it means for your design

- RPO = 0 requires synchronous or quorum commit to a standby in another AZ; choose per transaction if needed.
- Expect a write outage during failover: clients need retries with backoff and idempotent writes.
- Split brain is prevented by quorum-held leadership plus fencing, not by timeouts alone.
- Monitor replication lag, slot retention and long replica queries; separate analytics from user-facing replicas.
- CDC from the WAL is the reliable way to feed other systems.

---

## In Spring Boot

Connecting through multiple hosts so the driver finds the current primary after failover:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://pg-a:5432,pg-b:5432,pg-c:5432/payments?targetServerType=primary&connectTimeout=3
    hikari:
      connection-timeout: 3000
      max-lifetime: 600000            # recycle connections so stale ones to a demoted node don't linger
```

Per-transaction durability choice:

```java
@Transactional
public void recordPageView(UUID pageId) {
    jdbc.execute("SET LOCAL synchronous_commit = local");   // low-value write: don't wait for the standby
    jdbc.update("insert into page_views(page_id, at) values (?, now())", pageId);
}
```

Payments transactions keep the cluster default (`on`), waiting for the synchronous standby.

---

## Defend it

> "Async replication means a replica only has the WAL it received, so failover can lose the last acknowledged commits, and the old primary has to be rewound when it returns. For payments I'd configure a quorum of two synchronous standbys in other AZs so any one must flush each commit, and set `synchronous_commit` lower per transaction for low-value writes. Patroni holds leadership as a lease in etcd, the old primary demotes itself when it loses the quorum, and fencing stops it writing, so we can't get split brain. Downstream systems are fed by Debezium from a logical slot, which we monitor so it can't fill the disk."

---

## Check yourself

<details>
<summary>1. What do the walreceiver's write, flush and apply positions mean?</summary>

Write: the replica received the WAL and handed it to its OS. Flush: it's durable on the replica's disk. Apply: the replica replayed it into its data files, so queries there can see it.
</details>

<details>
<summary>2. A forgotten logical replication slot exists. What happens over time?</summary>

The primary retains all WAL since the slot's position, filling the disk, and the slot can hold back vacuum, causing bloat. Monitor slots and set `max_slot_wal_keep_size`.
</details>

<details>
<summary>3. Why might enabling `hot_standby_feedback` hurt the primary?</summary>

The primary keeps row versions that long replica queries still need, so vacuum can't clean them, and tables and indexes bloat on the primary.
</details>

<details>
<summary>4. The old primary comes back after a failover with async replication. Why can't it simply rejoin as a replica?</summary>

It has WAL (the unstreamed commits) that the new primary's timeline doesn't contain, so their histories have diverged. It must be rewound with `pg_rewind` (discarding those commits) or rebuilt.
</details>

<details>
<summary>5. Why aren't lease timeouts alone enough to prevent split brain?</summary>

A primary paused longer than its lease (GC, VM freeze) may resume and write before realising it lost leadership. Self-demotion checks and fencing at the storage or downstream layer (epochs, STONITH) close that gap.
</details>

---

## Recap

- Replication ships the WAL; replicas write, flush and replay it, reporting LSN positions.
- Slots retain WAL for consumers but must be monitored; hot standby conflicts trade query cancellation, lag and primary bloat.
- `synchronous_commit` and quorum settings choose what "committed" means, even per transaction.
- Failover creates new timelines; async replication loses the unstreamed tail; `pg_rewind` repairs the old primary.
- Patroni-style managers hold leadership in a quorum store; fencing prevents split brain.
- Logical replication powers CDC and online upgrades.

---

**Next: [A4, Consensus and Raft](a04-consensus-and-raft.md)**
