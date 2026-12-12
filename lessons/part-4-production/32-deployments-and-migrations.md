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

## Going deeper

### Why changes cause most outages

Most production incidents follow a change: code, configuration, infrastructure, feature flags, data migrations, dependency upgrades. Safe change is therefore a core reliability practice, and seniors design for it:
- **Small changes, often:** small diffs are easier to verify and roll back.
- **Progressive exposure:** limit how many users see a change before it's proven.
- **Fast, automatic rollback:** measured in minutes, triggered by metrics.
- **Backward compatibility:** old and new versions always coexist during a rollout.

### Canary analysis

```mermaid
flowchart LR
    D["Deploy v2 to 1 instance / 1%"] --> M{"Compare v2 vs v1:<br/>errors, p99, business metrics"}
    M -->|"healthy for N minutes"| E["Expand: 10% → 50% → 100%<br/>(per AZ / per region)"]
    M -->|"regression"| R["Automatic rollback"]
    E --> M
```

- Compare canary against the **current baseline at the same time** (not yesterday), so traffic patterns don't mislead.
- Watch errors, latency percentiles, saturation, and **business metrics** (checkout success, sign-ups): some bugs only show there.
- Roll out region by region and cell by cell, so a bad change never reaches everyone at once.
- Bake time matters: some failures (memory leaks, daily jobs) take hours to appear.

### Feature flags

- **Release flags:** ship dark, enable gradually, kill instantly.
- **Experiment flags:** A/B tests.
- **Ops flags / kill switches:** disable an expensive feature under load.
- **Permission flags:** enable for specific customers.

Practices: flags evaluated locally from a cached configuration (not a remote call per request), defaults that are safe if the flag service is down, owners and expiry dates, and regular cleanup (stale flags are technical debt and a source of bugs).

### Expand and contract, worked through

Renaming `orders.customer_ref` to `orders.customer_id`:

| Step | Schema | Code | Safe to roll back? |
|---|---|---|---|
| 1. Expand | Add nullable `customer_id` | v1 unchanged | Yes |
| 2. Dual write | | v2 writes both columns, reads the old | Yes |
| 3. Backfill | Copy old → new in batches (e.g. 10,000 rows per transaction, throttled) | | Yes |
| 4. Switch reads | Add constraints / indexes on the new column (`CONCURRENTLY`) | v3 reads the new column, still writes both | Yes |
| 5. Stop old writes | | v4 writes only the new column | Yes, to v3 |
| 6. Contract | Drop the old column (later release) | | Only by restoring the column |

Each step is a separate deploy, and at every point the running versions work with the current schema.

**Dangerous operations on large Postgres tables:**
- Adding a column with a volatile default, changing column types, adding `NOT NULL` without a validated constraint, or adding a foreign key can rewrite or scan the table under a strong lock.
- Safer patterns: add constraints as `NOT VALID` then `VALIDATE CONSTRAINT` separately; create indexes `CONCURRENTLY`; set `lock_timeout` so a migration fails fast instead of queueing behind a long transaction and blocking everyone.

### Backward-compatible APIs and events

- APIs: additive changes only within a version; deprecate with telemetry on usage.
- Events: schema registry with compatibility checks (backward compatibility so new consumers read old events, forward compatibility so old consumers ignore new fields).
- **Deploy order:** consumers that understand a new field before producers send it; readers of a new column before writers depend on it.

### Large migrations between systems

**Strangler fig:** put a facade in front of the legacy system and move capabilities one at a time.

**Data migration pattern:**
1. **Dual write** (or CDC from old to new) so the new store stays current.
2. **Backfill** historical data.
3. **Shadow reads:** read from both, serve the old, compare results, and log mismatches.
4. **Switch reads** gradually (by percentage or cohort) once mismatches are near zero.
5. **Stop writing the old store**, keep it read-only for a while, then decommission.

**Shadow traffic:** mirror real requests to a new service without returning its responses, to test performance and correctness safely.

### Rollback vs roll forward

- **Rollback** is the default for code: fast and well-tested.
- Some changes **can't be rolled back** (destructive migrations, data transformations, external side effects). For those: feature-flag the behaviour, make the migration reversible or delayed (contract later), and plan a roll-forward fix.

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Breaking schema change in one deploy | Old instances crash mid-rollout | Expand and contract |
| Migration takes a table lock | Writes blocked, outage | `CONCURRENTLY`, `NOT VALID` constraints, `lock_timeout` |
| Global deploy | Bad change hits everyone | Canaries, cells, region-by-region |
| Canary metrics miss the bug | Bad release promoted | Business metrics, longer bake time |
| Flag service outage | Features behave unpredictably | Local cached evaluation, safe defaults |
| Backfill overloads the database | User-facing latency spikes | Throttled batches, off-peak runs |

## At scale: what changes

- Deployment pipelines with automated canary analysis and policy gates per service.
- Hundreds of deploys a day across teams, which only works with strong compatibility discipline.
- Migrations become projects with dual-run periods, reconciliation reports and explicit decommission steps.

## The follow-up ladder

1. **"How do you deploy safely?"** → Canary to a small slice, automatic comparison against the baseline, progressive rollout region by region, automatic rollback.
2. **"How do you rename a column with zero downtime?"** → Expand and contract: add the new column, dual-write, backfill, switch reads, stop old writes, then drop.
3. **"What about a migration that locks a huge table?"** → Use concurrent index builds, `NOT VALID` constraints validated separately, and a lock timeout so it fails fast rather than blocking traffic.
4. **"How would you move this data to a new database?"** → CDC into the new store, backfill, shadow reads with comparison, switch reads gradually, then retire the old one.

---

## Defend it

> "Deploys are canaried: 5% of traffic, automatic rollback on error-rate or latency regressions, then progressive rollout. Schema changes follow expand and contract so old and new versions can run together, and risky features ship behind flags so we can turn them off without a deploy."

## Common mistakes

- Breaking schema changes in a single deploy.
- No automatic rollback criteria.
- Feature flags that are never removed.
- Changing an event schema without considering existing consumers.

---

## Check yourself

<details>
<summary>1. Why must every change be backward compatible during a rolling deploy?</summary>

Old and new versions run side by side, sharing the same database, caches and queues. If either can't handle what the other writes, requests fail during the rollout.
</details>

<details>
<summary>2. Why set a `lock_timeout` on migrations?</summary>

A DDL statement waiting for a lock queues behind long transactions, and every query behind it then queues too, causing an outage. A short lock timeout makes the migration fail fast so you can retry later.
</details>

<details>
<summary>3. What are shadow reads, and why use them in a data migration?</summary>

Reading from both the old and new stores, serving the old result and comparing them. Mismatches reveal migration bugs before users depend on the new store.
</details>

<details>
<summary>4. Why compare a canary to the current baseline rather than to historical data?</summary>

Traffic, data and dependencies change over time; comparing against instances running the old version at the same moment isolates the effect of the change.
</details>

---

## Recap

- Most outages follow changes: ship small, expose progressively, roll back automatically.
- Canary against a live baseline, including business metrics; roll out by cell and region.
- Feature flags decouple deploy from release; evaluate locally and clean them up.
- Expand and contract for schema changes; avoid long locks with concurrent and two-phase operations.
- Migrate systems with dual writes or CDC, backfill, shadow reads and gradual cutover.

---

**Next: [Lesson 33, Cost and capacity planning](33-cost-and-capacity.md)**
