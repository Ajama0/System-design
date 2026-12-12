# Lesson 32: Deployments, migrations and evolving a system

> ← [Lesson 31, Multi-region and disaster recovery](31-multi-region-and-dr.md) · [Course index](../README.md) · [Part 4: Running It in Production](./README.md) · [Lesson 33, Cost and capacity planning](33-cost-and-capacity.md) →

## Why it matters

Systems change continuously. Most outages are caused by changes, so seniors design for safe change: deploys, schema migrations and backward compatibility.

## Deployment strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| Rolling | Replace instances a few at a time | Simple, no extra capacity | Old and new versions run side by side |
| Blue-green | Switch traffic from the old environment to a full new one | Instant rollback | Double capacity during the switch |
| **Canary** | Send a small percentage of traffic to the new version, watch metrics, expand | Limits blast radius, data-driven | Needs good metrics and automation |
| Feature flags | Ship code dark, enable per user or percentage | Decouples deploy from release, instant kill switch | Flag debt; needs cleanup |

Because old and new versions coexist during a rollout, **every change must be backward compatible**, including API contracts, event schemas and database schemas.

## Zero-downtime schema changes: expand and contract

Renaming a column in one step breaks the old version still running. Instead:

1. **Expand:** add the new column (nullable), deploy code that writes both old and new.
2. **Backfill:** copy existing data in batches.
3. **Switch reads** to the new column.
4. **Contract:** stop writing the old column, then drop it in a later release.

Also: build indexes `CONCURRENTLY`, avoid long-running locks on hot tables, and make migrations small and reversible.

## Event and API evolution

- Use a schema registry (Avro or Protobuf) with compatibility rules for Kafka events.
- Only additive changes in a version; consumers ignore unknown fields.
- Version or create a new topic for breaking changes, and dual-publish during migration.

## Migrating systems (the strangler fig)

To replace a legacy system: put a facade in front, move one capability at a time to the new system, shadow traffic to compare results, then cut over and retire the old path.

## Defend it

> "Deploys are canaried: 5% of traffic, automatic rollback on error-rate or latency regressions, then progressive rollout. Schema changes follow expand and contract so old and new versions can run together, and risky features ship behind flags so we can turn them off without a deploy."

## Common mistakes

- Breaking schema changes in a single deploy.
- No automatic rollback criteria.
- Feature flags that are never removed.
- Changing an event schema without considering existing consumers.

---

**Next: [Lesson 33, Cost and capacity planning](33-cost-and-capacity.md)**
