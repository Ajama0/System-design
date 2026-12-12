# Lesson 31: Multi-region and disaster recovery

> ← [Lesson 30, Security](30-security.md) · [Course index](../README.md) · [Part 4: Running It in Production](./README.md) · [Lesson 32, Deployments, migrations and evolving a system](32-deployments-and-migrations.md) →

## Why it matters

Multi-region is how you survive a region outage and serve global users with low latency. It's also one of the most expensive and complex decisions in system design, so seniors justify it rather than reach for it by default.

## Deployment models

| Model | How it works | RTO / RPO | Cost and complexity |
|---|---|---|---|
| Backup and restore | Backups copied to another region | Hours / hours | Lowest |
| Pilot light / warm standby | Data replicated; minimal or scaled-down services in the second region | Minutes to an hour / seconds to minutes | Medium |
| **Active-passive** | One region serves; the other has a full replica ready for failover | Minutes / seconds (async replication) | High |
| **Active-active** | All regions serve reads and writes | Near zero / near zero for local writes | Highest: write conflicts, global routing |

## The hard part: data

- **Read-local, write-global:** writes go to one home region, reads served everywhere from replicas. Simple and consistent, with higher write latency for distant users.
- **Partition by geography or user:** each user has a home region where their data is written (data residency friendly). Cross-region interactions are the hard cases.
- **Multi-leader writes:** every region accepts writes, so you need conflict resolution (last-write-wins, CRDTs, application merge logic) or a globally consistent database (Spanner, CockroachDB) that pays cross-region latency on writes.

## Routing and failover

- GeoDNS or anycast sends users to the nearest healthy region.
- Failover must be **tested** regularly (game days). An untested failover plan usually fails.
- Beware of failing over into a region that can't absorb the load: keep capacity headroom.
- Avoid split brain: a region must not keep accepting writes for data another region now owns.

## Defend it

> "Within a region we're multi-AZ, which covers the common failures. For region loss, an active-passive setup with async database replication gives an RTO of minutes and an RPO of seconds, which matches the business tolerance. I wouldn't go active-active unless we needed low write latency globally, because that forces either conflict resolution or a globally consistent database with cross-region write latency."

## Common mistakes

- Proposing active-active without addressing write conflicts.
- Forgetting data residency laws (EU data staying in the EU).
- Never testing failover.
- Synchronous cross-region calls in the request path.

---

**Next: [Lesson 32, Deployments, migrations and evolving a system](32-deployments-and-migrations.md)**
