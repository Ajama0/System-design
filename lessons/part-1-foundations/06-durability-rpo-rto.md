# Lesson 6: Durability, RPO and RTO

> ← [Lesson 5, Consistency models](05-consistency-models.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 7, Networking essentials](../part-2-building-blocks/07-networking.md) →

## What you'll learn

- What "durable" really means, and the chain of events between "commit" and "safe"
- RPO and RTO, and how to choose them per data type
- The layers of protection, from fsync to cross-region backups, and which failure each covers
- Why replication isn't backup, and how logical errors are recovered
- How durability trades against latency and cost, and how to state it as an NFR

---

## Why it matters

Availability is "can I use it now?". Durability is "will my data still exist?". A system that's briefly down loses some goodwill. A system that silently loses acknowledged orders, payments or photos loses trust, money and sometimes legal standing.

Interviewers probe durability with simple questions ("what if the primary dies?", "what if someone drops a table?") whose good answers require knowing exactly when a write becomes safe.

---

## The concept

### When is a write durable?

Follow a write from the application to safety:

```mermaid
flowchart LR
    A["App sends COMMIT"] --> M["DB changes pages in memory"]
    M --> W["WAL record written"]
    W --> F["fsync: WAL on local disk"]
    F --> R["WAL streamed to replica"]
    R --> RF["Replica flushes WAL"]
    RF --> B["Later: backups and archived WAL"]
```

At each stage, the write survives a bigger failure:

| The write has reached... | Survives |
|---|---|
| Memory only | Nothing: a crash loses it |
| WAL fsynced on the primary | A process or OS crash |
| WAL flushed on a replica in another AZ | Loss of the primary's disk, machine or AZ |
| Archived WAL / backup in another region | Loss of the region |
| Point-in-time backup history | Logical errors (bad migration, accidental delete) |

**"Durable" means the system only says "committed" after the write is at the stage your requirements demand.** That's the definition you give in an interview.

### RPO and RTO

- **RPO (Recovery Point Objective):** how much recent data you may lose, measured in time. RPO = 0: no acknowledged write is lost. RPO = 5 minutes: the last 5 minutes may be lost in a disaster.
- **RTO (Recovery Time Objective):** how long recovery may take. RTO is about availability; RPO is about durability.

```text
            last good backup/replica point        disaster          recovered
time  ──────────────●──────────────────────────────✖────────────────────●──────
                    └────────── RPO (data lost) ───┘└──── RTO (downtime) ┘
```

They're set per data type, from business impact, and they drive the architecture:

| RPO / RTO | Typical design |
|---|---|
| RPO hours, RTO hours | Nightly backups, restore when needed |
| RPO minutes, RTO < 1 hour | Continuous WAL archiving, point-in-time recovery, warm standby |
| RPO seconds, RTO minutes | Async replication to a standby (possibly another region) with automated failover |
| RPO 0, RTO minutes | Synchronous or quorum replication across AZs, automated failover |
| RPO 0 across regions | Synchronous cross-region replication or a globally consistent database: expensive in latency |

### The layers of protection

| Failure | Protection | Notes |
|---|---|---|
| Process or machine crash | WAL with fsync before acknowledging | Turning off fsync or `synchronous_commit` trades this away for speed |
| Disk failure | Replicate before acknowledging | Async replication leaves a window |
| AZ outage | Replicas in different AZs | Same-AZ replicas share power, network, cooling |
| Region loss | Cross-region replication or backups | Async in practice, so RPO > 0 unless you pay the latency |
| Logical error | Backups, point-in-time recovery, delayed replicas, soft deletes | **Replication copies the error instantly** |
| Ransomware, malicious deletion | Immutable backups (object lock), separate accounts | Attackers target backups too |
| Silent corruption (bit rot, bugs) | Checksums (Postgres data checksums, S3 integrity), periodic verification | Corruption can also replicate |

### Replication is not backup

Replication makes copies of the **current** state. If someone runs `DELETE FROM orders` without a `WHERE`, every replica deletes them within milliseconds. Recovery requires **history**:

- **Point-in-time recovery (PITR):** a base backup plus continuously archived WAL lets you restore to any moment, e.g. one second before the bad migration. Managed databases (RDS, Aurora, Cloud SQL) provide this with a retention window.
- **Delayed replica:** a replica that deliberately applies WAL an hour behind, giving a window to stop it before the mistake lands.
- **Soft deletes and audit tables:** make some mistakes reversible at the application level.
- **Event logs as source of truth:** with event sourcing or Kafka retention, state can be rebuilt by replaying.

Typical PITR recovery: restore into a **new** instance at the moment before the error, then copy back only the lost data, rather than rolling the whole production database back and losing everything since.

### Durability of different stores

| Store | Durability model |
|---|---|
| Postgres / MySQL | WAL + fsync; replication sync or async; PITR |
| Aurora and similar | Writes acknowledged after a quorum of storage copies across AZs |
| S3 / object storage | Designed for eleven nines per object; copies across multiple AZs; versioning and object lock for logical protection |
| Kafka | Durable once on `min.insync.replicas` brokers with `acks=all`; retention-limited unless compacted or tiered |
| Redis | Optional: RDB snapshots or AOF (commonly fsync every second); async replication |
| Caches, CDNs | Not durable by design |

### Choosing durability per data type

| Data | RPO | Design |
|---|---|---|
| Payments, ledger, orders | 0 | Sync/quorum replication across AZs, PITR, immutable backups, reconciliation |
| User-generated content (posts, photos) | ~0 | Database with replica in another AZ; blobs in S3 with versioning |
| Messages | ~0 | Quorum writes (Cassandra `LOCAL_QUORUM`) or Kafka `acks=all` |
| Sessions, caches | n/a | Rebuildable; loss means re-login or a cache miss |
| Metrics, logs | Seconds to minutes | Batching acceptable; small loss tolerable |
| Analytics events | Minutes | Buffered; may be reprocessed from source |

---

## Worked example: "what happens when the primary dies?"

**Setup:** Postgres primary in AZ-a, synchronous standby in AZ-b, async read replica in AZ-c, WAL archived to S3, PITR retention 14 days.

1. The primary's host fails.
2. Every acknowledged commit is already on the synchronous standby (that's what synchronous means), so **RPO = 0**.
3. The failover manager (Patroni with an etcd lease, or the managed service) promotes the standby in AZ-b within ~30 seconds and fences the old primary.
4. The application reconnects (retries with backoff, idempotent writes), so **RTO ≈ 30 to 60 seconds**.
5. A new standby is built in another AZ; until then, the system runs with reduced redundancy, and an alert says so.

**Same question with only async replication:** the promoted replica may lack the last few hundred milliseconds of acknowledged commits. RPO > 0. If the old primary comes back, its extra history must be discarded (rewound) or salvaged manually.

**Follow-up: "someone ran a bad migration that nulled a column":** replicas are useless here. Restore a PITR copy to a new instance at the timestamp before the migration, extract the column values, and write them back to production.

---

## Trade-offs

| More durability | Costs |
|---|---|
| fsync on every commit | Write latency (mitigated by group commit) |
| Synchronous replica | A network round trip per commit; writes stall if the sync replica is unavailable (use quorum of several standbys to avoid this) |
| Cross-region synchronous | Tens of ms per commit; usually not worth it |
| More copies and longer backup retention | Storage cost |
| Immutable backups | Can't delete quickly (compliance vs. right-to-erasure tension) |

---

## In Spring Boot

Durability is mostly configuration below the application, but the application decides **when to tell the user "saved"**:

```java
@Service
class OrderService {
    @Transactional
    public OrderId place(PlaceOrder cmd) {
        Order order = orders.save(Order.pending(cmd));
        outbox.save(OutboxEvent.orderPlaced(order));   // event becomes durable with the order, atomically
        return order.getId();                          // returned only after COMMIT succeeds
    }
}
```

And for Kafka producers carrying important events:

```yaml
spring:
  kafka:
    producer:
      acks: all                         # leader waits for all in-sync replicas
      properties:
        enable.idempotence: true
# topic config: replication.factor=3, min.insync.replicas=2
```

Never acknowledge an upload, order or payment to the user before the write has reached durable storage. "Fire and forget" to a queue or cache before responding is how acknowledged data gets lost.

---

## Failure modes

| Failure | How data gets lost | Prevention |
|---|---|---|
| Async replica promoted | Unreplicated commits vanish | Sync/quorum replication for critical data |
| Cache treated as storage | Redis restarts with stale or no data | Source of truth in a durable store |
| Acknowledging before persisting | Crash between response and write | Respond only after commit |
| Backups never tested | Restore fails when needed | Scheduled restore drills, measure RTO |
| Backups in the same account/region | Region outage or attacker deletes both | Cross-region, cross-account, immutable copies |
| Retention too short | Bad data discovered after the backup window | Retention matched to how long errors go unnoticed |
| Kafka `acks=1` | Leader dies before followers copy | `acks=all`, `min.insync.replicas=2` |

---

## At scale: what changes

- Backups and restores of multi-TB databases take hours, so RTO pushes you towards smaller shards, incremental backups and restoring only what's needed.
- Cross-region durability becomes a regulatory as well as technical decision (data residency).
- Reconciliation jobs (comparing systems of record) become part of the durability story for money.

---

## The follow-up ladder

1. **"How do you make sure orders aren't lost?"** → They're committed to Postgres with a synchronous replica in another AZ before we respond.
2. **"What if the whole AZ fails?"** → The synchronous standby in another AZ has every acknowledged commit and is promoted automatically, so RPO is zero.
3. **"And if someone deletes orders by mistake?"** → Replication copies that instantly, so we rely on point-in-time recovery: restore to just before the mistake into a new instance and copy the rows back.
4. **"How do you know backups work?"** → Scheduled restore tests that measure actual RTO, with alerts if a backup or WAL archive falls behind.

---

## Defend it

> "Acknowledged orders must never be lost, so RPO is zero for them: we only respond after the commit is in the WAL and on a synchronous standby in another AZ. Point-in-time recovery with 14 days of WAL covers mistakes that replication would copy, and backups are immutable in a separate account. Photos are in S3 with versioning. Caches and metrics don't get this treatment, because they can be rebuilt or tolerate small loss."

---

## Common mistakes

- "We have replicas" as the answer to every data-loss question.
- Claiming RPO = 0 with async replication.
- Treating Redis as durable with default settings.
- Never testing restores.
- Acknowledging writes before they're durable.
- Confusing RTO and RPO.

---

## Check yourself

<details>
<summary>1. A Postgres primary with async replicas dies. What happens to writes acknowledged in the last second?</summary>

Any whose WAL hadn't reached the replica are lost when it's promoted. If the old primary returns, its history has diverged and must be rewound or rebuilt.
</details>

<details>
<summary>2. A bad migration deletes a column's data. Which protection helps?</summary>

Point-in-time recovery to just before the migration, into a separate instance, then copying back the lost data. Replication doesn't help: the deletion replicated immediately.
</details>

<details>
<summary>3. Why does a synchronous replica sometimes reduce availability, and how is that mitigated?</summary>

If the only synchronous replica is down or slow, every commit waits or blocks. Mitigate with several standbys and a quorum rule (e.g. any one of two must confirm), so one standby's failure doesn't stall writes.
</details>

<details>
<summary>4. What's the difference between RPO and RTO for a payments database, and what targets would you set?</summary>

RPO is how much data you can lose (target 0 for payments); RTO is how long recovery can take (minutes, matched to the checkout availability target). RPO = 0 drives synchronous replication; a short RTO drives automated failover.
</details>

<details>
<summary>5. Your Kafka topic has replication factor 3 but producers use acks=1. Is it durable?</summary>

Not fully. With acks=1, the leader acknowledges before followers copy the record; if the leader dies first, the record is lost. Use acks=all with min.insync.replicas=2.
</details>

---

## Recap

- A write is durable only once it's reached the stage your requirements demand: local fsync, another AZ, another region.
- RPO is data loss in time; RTO is downtime. Set both per data type.
- Layer protections: WAL, replication across AZs, cross-region copies, PITR, immutable backups, checksums.
- Replication isn't backup: logical errors need history.
- Never acknowledge before persisting; test restores.

---

**Next: [Lesson 7, Networking essentials](../part-2-building-blocks/07-networking.md)**
