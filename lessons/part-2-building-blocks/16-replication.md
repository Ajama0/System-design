# Lesson 16: Replication

> ← [Lesson 15, Indexes](15-indexes.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 17, Partitioning and sharding](17-partitioning-and-sharding.md) →

## What you'll learn

- Why we replicate, and the three topologies: single-leader, multi-leader and leaderless
- Synchronous, asynchronous and quorum replication, and what each means for latency, durability and failover
- Replication lag: where it comes from, how it shows up for users, and how to route reads around it
- How failover works, what can be lost, and how split brain is prevented
- How replication combines with sharding, caching and multi-region designs

---

## Why it matters

Replication is how you get read scaling, high availability and durability, all at once. But each replication mode makes different promises. Async replication gives fast writes and stale reads, and it can lose acknowledged data on failover. Synchronous replication protects data but adds latency to every commit. Multi-leader lets every region write, and creates conflicts. Leaderless stays up through failures, and needs conflict resolution.

A senior candidate chooses the mode per data type and can explain what happens, write by write, when the primary dies.

---

## The concept

### Why replicate

| Goal | How replication helps |
|---|---|
| Read scaling | Spread reads across replicas |
| High availability | A replica takes over when the leader fails |
| Durability | Copies on other machines and AZs survive hardware loss |
| Latency | Replicas close to users (other regions) |
| Isolation | Analytics or backups run on a replica, not the primary |

Replication does **not** scale storage (each replica holds a full copy) or writes in single-leader setups (one primary takes all writes).

### Topology 1: single leader (primary/replica)

```mermaid
flowchart LR
    APP["Application"] -->|"writes"| P[("Primary")]
    P -->|"WAL stream"| R1[("Replica AZ-b")]
    P -->|"WAL stream"| R2[("Replica AZ-c")]
    APP -->|"reads"| R1
    APP -->|"reads"| R2
```

- All writes go to one primary, which streams its change log (Postgres WAL, MySQL binlog) to replicas.
- No write conflicts: there's a single order of writes.
- The primary is the write bottleneck and a failover point.
- Used by Postgres, MySQL, MongoDB replica sets, Redis, and Kafka (per partition).

### Topology 2: multi-leader

Several nodes accept writes (typically one leader per region) and replicate to each other asynchronously.

- Local write latency in every region; survives a region's loss without failover.
- **Write conflicts:** two regions update the same row concurrently. Needs resolution: last-write-wins (loses data), application merge logic, CRDTs, or avoiding conflicts by giving each record a home region.
- Also appears in offline-first apps (each device is a leader) and collaborative editing.

### Topology 3: leaderless

Clients (or a coordinator node) write to several replicas directly and read from several, using quorums (Dynamo, Cassandra, Riak).

- No failover: any replica can accept writes, so a node failure is just a smaller quorum.
- Consistency is tunable per request (N, W, R). Repairs happen via read repair, hinted handoff and anti-entropy.
- Conflicting concurrent writes still need resolution. See [A5](../part-6-internals/a05-quorums-and-leaderless.md).

### Sync, async and quorum

| Mode | Primary replies after... | Write latency | Data loss on failover | Availability risk |
|---|---|---|---|---|
| **Async** | Its own WAL is durable | Lowest | The unreplicated tail is lost | None from replicas |
| **Sync (one replica)** | One replica confirms | + one round trip | None (if that replica is promoted) | Writes block if the sync replica is down |
| **Quorum / semi-sync** | Any K of N replicas confirm | + round trip to the K-th fastest | None (if a confirmed replica is promoted) | Tolerates N−K replica failures |
| **All replicas** | Every replica confirms | Slowest replica | None | Any replica failure blocks writes |

A common production setup: one synchronous standby (or a quorum of two standbys, any one of which must confirm) in another AZ for zero data loss, plus async replicas for reads.

Postgres also lets you choose the strength of "confirmed" (`synchronous_commit = remote_write | on | remote_apply`): received by the replica's OS, flushed to its disk, or applied and visible to queries there. `remote_apply` makes that replica's reads read-your-writes consistent, at extra latency.

### Replication lag

With async replication, replicas are behind the primary by some amount:

- normally milliseconds
- seconds or more under heavy write load, during large transactions or bulk updates, when a replica is CPU or I/O bound, or when long-running queries on the replica conflict with replay

How it shows up:
- **Stale reads:** a user doesn't see their own update (read-your-writes violation).
- **Going backwards:** consecutive reads hit replicas with different lag (monotonic reads violation).
- **Wrong decisions:** check-then-act logic reads stale data from a replica.

How to handle it:
- Monitor lag per replica (bytes and seconds behind) and alert.
- Remove replicas that are too far behind from the read pool.
- Route reads that need freshness to the primary (or a replica that has replayed past the write's position).
- Pin a user's session to one replica.

Details in [Lesson 5](../part-1-foundations/05-consistency-models.md).

### Routing reads and writes

1. **Writes:** always the primary.
2. **Reads:** replicas by default, because most reads tolerate a little lag.
3. **Reads that need the latest data:** the primary.
   - read-your-writes right after a user's write
   - reads that a write decision depends on (do them in the same transaction on the primary, or use a conditional write)
   - reads after a failover, until replicas catch up
4. Keep the "must read from primary" list short, or you lose the benefit of replicas.

### Failover

```mermaid
sequenceDiagram
    participant M as Failover manager (e.g. Patroni + etcd)
    participant P as Primary (AZ-a)
    participant S as Sync standby (AZ-b)
    participant A as App / proxy
    P--xM: heartbeats stop
    M->>M: wait for timeout, confirm via quorum
    M->>S: promote (highest WAL position)
    M->>P: fence (revoke lease / stop / block)
    M->>A: update routing (DNS, VIP, proxy config)
    A->>S: writes resume
```

Steps and decisions:

1. **Detection:** missed heartbeats over a timeout. Too short causes false failovers during GC pauses or network blips; too long extends downtime. Typical: 10 to 30 seconds.
2. **Choose the new primary:** the replica with the most WAL received, to minimise loss. With synchronous replication, the sync standby has everything acknowledged.
3. **Promote** it.
4. **Fence the old primary** so it can't accept writes if it was only partitioned: lease expiry in a consensus store, cutting it off at the network or storage level, or shutting it down.
5. **Redirect clients:** DNS (slow, cached), a virtual IP, a proxy (PgBouncer, HAProxy), or a cluster-aware driver.
6. **Rebuild redundancy:** create a new replica; until then you're running with less protection.

**What gets lost with async replication:** commits acknowledged by the old primary that never reached the promoted replica. If the old primary comes back, its extra history conflicts with the new timeline and must be discarded (`pg_rewind`) or rebuilt.

**Split brain:** two nodes both believe they're primary and both accept writes, so data diverges. Prevented with majority-based leadership (only the side with a quorum can hold the leader lease), fencing tokens, and a primary that demotes itself when it loses contact with the quorum.

### Replication and other designs

- **With sharding:** each shard is its own replicated group (primary plus replicas). Writes go to the shard's primary; reads to its replicas.
- **With caching:** caches and replicas are both read-scaling layers. Cache invalidation should follow the primary's commits (CDC), not replica state.
- **Multi-region:** async cross-region replicas give local reads and disaster recovery; writes either go to a home region (single leader) or to local leaders with conflict resolution (multi-leader).
- **Logical replication / CDC:** decoding the change log into row-level events feeds search indexes, caches, warehouses and other services (Debezium reading the Postgres WAL).

---

## Worked example: payments database across three AZs

**Requirements:** RPO = 0, failover under a minute, read scaling for dashboards.

- Primary in AZ-a.
- Two standbys in AZ-b and AZ-c, with `synchronous_standby_names = 'ANY 1 (standby_b, standby_c)'`: each commit waits for either standby, so one standby failing doesn't block writes, and every acknowledged commit exists on at least two machines in two AZs.
- An async replica for dashboards and reports, removed from rotation when lag exceeds 5 seconds.
- Patroni with an etcd lease manages leadership; the old primary loses its lease and demotes itself if partitioned.
- Applications connect through a proxy that follows the current leader; writes retry with backoff and idempotency keys during the ~30-second failover.
- PITR backups for logical errors, because replication won't help there.

---

## Trade-offs

| Choice | Gain | Cost |
|---|---|---|
| Async replicas | Fast writes, cheap read scaling | Stale reads, data loss on failover |
| Sync / quorum standby | RPO = 0 | Commit latency; must avoid single sync replica blocking writes |
| More replicas | More read capacity, more availability | Cost, more replication traffic |
| Multi-leader | Local writes in every region | Conflicts and resolution logic |
| Leaderless | No failover, tunable consistency | Repair mechanisms, conflict resolution, complex semantics |

---

## In Spring Boot

Routing reads to replicas and writes to the primary:

```java
@Configuration
class DataSourceConfig {
    @Bean
    DataSource dataSource(@Qualifier("primary") DataSource primary,
                          @Qualifier("replica") DataSource replica) {
        var routing = new AbstractRoutingDataSource() {
            @Override
            protected Object determineCurrentLookupKey() {
                return TransactionSynchronizationManager.isCurrentTransactionReadOnly() ? "replica" : "primary";
            }
        };
        routing.setTargetDataSources(Map.of("primary", primary, "replica", replica));
        routing.setDefaultTargetDataSource(primary);
        routing.afterPropertiesSet();
        return new LazyConnectionDataSourceProxy(routing);   // decide when the connection is first used
    }
}

@Service
class ReportService {
    @Transactional(readOnly = true)         // replica
    public Report monthly(YearMonth month) { ... }
}

@Service
class PaymentService {
    @Transactional                          // primary, including the reads inside it
    public void capture(UUID paymentId) { ... }
}
```

Many managed databases (Aurora, RDS) also expose a **writer endpoint** and a **reader endpoint** that load-balances across replicas, which simplifies the configuration to two data sources.

---

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Primary dies (async) | Last commits lost; brief write outage | Sync/quorum standby for critical data; automated failover |
| Sync standby dies | Writes block (single sync replica) | `ANY 1` quorum of several standbys |
| False failover | Unnecessary disruption, possible split brain | Sensible timeouts, quorum-based detection, fencing |
| Split brain | Divergent data | Consensus-held leader lease, fencing tokens |
| Replica lag spike | Stale reads, user confusion | Lag monitoring, remove lagging replicas, primary for fresh reads |
| Replica conflicts with replay | Long replica queries cancelled or lag grows | Dedicated replica for long queries; tune conflict settings |
| Failover not tested | Fails when needed | Regular failover drills |

---

## At scale: what changes

- **More read replicas** hit diminishing returns: replication traffic grows and each replica still needs the full data size.
- **Write scaling** requires sharding: each shard gets its own replication group.
- **Multi-region:** cross-region async replicas for reads and DR; single-home-region writes per entity, or multi-leader with conflict resolution, or distributed SQL.
- **Operational automation** (Patroni, operators, managed services) becomes essential across many clusters.

---

## The follow-up ladder

1. **"How do you scale reads?"** → Read replicas behind a routing layer, plus caching.
2. **"What does a user see right after writing?"** → Possibly stale data from a lagging replica, so their reads go to the primary briefly (read-your-writes).
3. **"The primary dies. What's lost?"** → With async replication, the unreplicated tail of commits. For payments we use a quorum of synchronous standbys, so nothing acknowledged is lost.
4. **"What stops the old primary taking writes if it was only partitioned?"** → It loses its lease in etcd and demotes itself, and fencing blocks its writes; only the holder of the quorum lease can be primary.

---

## Defend it

> "Postgres primary with two standbys in other AZs. Commits wait for any one of them, so we lose no acknowledged writes on failover and one standby failing doesn't block writes. An async replica serves reports and is pulled from rotation if lag exceeds a few seconds. Reads go to replicas except read-your-writes and check-then-act flows. Patroni with an etcd lease handles failover in about 30 seconds and fences the old primary so we can't get split brain."

---

## Common mistakes

- "We have replicas, so reads are consistent."
- Ignoring data loss on async failover.
- Using replicas to solve storage growth or write throughput.
- A single synchronous replica, so its failure stops all writes.
- Reading from a replica then writing a decision on the primary.
- Never testing failover.

---

## Check yourself

<details>
<summary>1. Why does adding read replicas not help when the database is running out of disk?</summary>

Each replica holds a full copy of the data. Replicas scale reads and availability, not storage. Storage needs partitioning, archiving, moving blobs out, or sharding.
</details>

<details>
<summary>2. What's split brain and how is it prevented?</summary>

Two nodes both act as primary and accept writes, so data diverges. Prevent it with majority-based leadership (a leader needs a lease from a quorum), fencing that blocks the old leader's writes, and self-demotion when a leader loses contact with the quorum.
</details>

<details>
<summary>3. You have one synchronous standby. It crashes. What happens to writes, and how do you avoid it?</summary>

Commits wait for a standby that isn't there, so writes block. Use several standbys with a quorum rule (e.g. any one of two must confirm), so a single standby failure doesn't stall writes.
</details>

<details>
<summary>4. Why might a multi-leader design lose data even though every region acknowledged its write?</summary>

Concurrent writes to the same record in different regions conflict; if they're resolved by last-write-wins, one acknowledged write is silently discarded. Avoid it with per-record home regions, merge logic, or CRDTs.
</details>

<details>
<summary>5. A replica serving a 20-minute analytics query starts lagging badly. Why?</summary>

Replaying WAL can conflict with the long-running query (it needs old row versions the replay wants to remove), so replay pauses or the query is cancelled, depending on settings. Use a dedicated replica for long queries, or a warehouse.
</details>

<details>
<summary>6. What's the difference between `synchronous_commit = on` and `remote_apply` in Postgres?</summary>

`on` waits until the standby has flushed the WAL to disk (durable there). `remote_apply` also waits until it has applied the change, so reads on that standby immediately see the write. It's slower but gives read-your-writes on that replica.
</details>

---

## Recap

- Replicate for read scaling, availability, durability, latency and isolation, not for storage or single-leader write scaling.
- Single-leader is simple and conflict-free; multi-leader and leaderless trade conflicts for availability and locality.
- Async is fast but lags and can lose writes; sync or quorum standbys give RPO = 0 at a latency cost.
- Route writes to the primary, reads to replicas, fresh reads to the primary; monitor lag.
- Failover: detect, promote the most up-to-date replica, fence the old one, redirect clients, rebuild redundancy.

---

**Next: [Lesson 17, Partitioning and sharding](17-partitioning-and-sharding.md)**
