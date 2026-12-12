# Lesson 6: Durability, RPO and RTO

> ← [Lesson 5, Consistency models](05-consistency-models.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 7, Networking essentials](../part-2-building-blocks/07-networking.md) →

## Why it matters

Availability is "can I use it now". Durability is "will my data still exist". A system that stays up but silently loses acknowledged orders is worse than one that is briefly down.

## The concept

**Durable** means that once the system says a write succeeded, the write survives crashes, disk failures and the loss of a datacentre.

- **RPO (Recovery Point Objective):** how much recent data you may lose in a disaster, measured in time. RPO = 0 means no acknowledged write is ever lost.
- **RTO (Recovery Time Objective):** how long recovery may take. This is really an availability concern.

Each layer of protection covers a bigger failure:

| Failure | Protection |
|---|---|
| Process or machine crash | Write-ahead log, flushed to disk (fsync) before acknowledging |
| Disk dies | Replicate to another machine before acknowledging (sync or quorum replication) |
| AZ outage | Replicas in different AZs |
| Region loss | Cross-region replication or backups |
| Human or software error (bad migration, `DELETE` without `WHERE`) | Backups and point-in-time recovery. Replication doesn't help, because the mistake replicates too |
| Silent corruption | Checksums, periodic verification |

The rule: **only acknowledge a write after it's stored in more than one place.** With async replication, a primary dying before its WAL reaches a replica loses the last acknowledged writes on failover.

## Durability per data type

| Data | Requirement |
|---|---|
| Payments, orders, uploads, user content | RPO ≈ 0: sync or quorum replication, multi-AZ, backups |
| Messages, posts | High; loss is very visible |
| Caches | None needed; rebuild from the source of truth |
| Metrics, logs, counters | Losing seconds is often acceptable |

## Trade-offs

Higher durability costs write latency (fsync, waiting for a remote replica) and money (more copies). Object storage like S3 is designed for eleven nines of durability per object, already replicated across AZs, which is a big reason blobs belong there.

## Defend it

> "Acknowledged orders must never be lost, so RPO is zero for them. I'd only acknowledge after the write is in the WAL and replicated to a second AZ, keep point-in-time backups for mistakes replication would copy, and put files in S3. Caches and metrics don't get this treatment because they can be rebuilt or tolerate small loss."

## Common mistakes

- Saying "we have replicas" as the answer to every data-loss scenario. Replicas copy mistakes.
- Async replication with a claim of RPO = 0.
- Treating Redis as durable storage with default persistence settings.
- Never testing restores. An untested backup is a hope.

## Check yourself

<details>
<summary>1. A Postgres primary with async replicas dies. What happens to writes acknowledged in the last second?</summary>

Any writes whose WAL hadn't reached the replica are lost when the replica is promoted. The old primary's WAL is on the dead machine, and if it comes back its history has diverged, so it has to be rewound or rebuilt.
</details>

<details>
<summary>2. Someone runs a bad migration that deletes a column's data. Which protection helps?</summary>

Point-in-time recovery from backups, restoring to just before the migration (usually into a separate instance, then copying back the lost data). Replication does not help, because the deletion replicated immediately.
</details>

---

**Next: [Lesson 7, Networking essentials](../part-2-building-blocks/07-networking.md)**
