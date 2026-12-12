# Lesson 31: Multi-region and disaster recovery

> ← [Lesson 30, Security](30-security.md) · [Course index](../README.md) · [Part 4: Running It in Production](./README.md) · [Lesson 32, Deployments, migrations and evolving a system](32-deployments-and-migrations.md) →

## What you'll learn

- Why go multi-region (and why not to), and how to tell which reason applies
- The deployment spectrum from backup-and-restore to active-active, with RTO, RPO and cost for each
- The hard part: data. Single home region, per-entity home regions, multi-leader with conflict resolution, and globally consistent databases
- Global traffic routing, failover, and avoiding split brain between regions
- Disaster recovery practice: runbooks, game days, and data residency

---

## Why it matters

Multi-region is how you survive the loss of a cloud region and serve global users with low latency. It's also one of the most expensive and complex decisions in system design: it roughly doubles infrastructure, forces hard consistency trade-offs, and adds failure modes of its own. Seniors justify it from requirements (RTO, RPO, latency, residency) and choose the simplest model that meets them, instead of drawing "active-active" by reflex.

---

## The concept

### Why go multi-region

| Driver | Question to ask | Typical answer |
|---|---|---|
| **Disaster recovery** | What happens if a whole region is down for hours? | Need an RTO/RPO the business accepts |
| **Latency** | Where are users, and what latency do they need? | Reads near users; writes may tolerate distance |
| **Data residency** | Must EU data stay in the EU? | Partition users by region |
| **Availability targets** | Is 99.99%+ required for critical journeys? | Region-level redundancy may be needed |
| **Scale** | Has one region hit capacity limits? | Rare; usually not the first reason |

**Multi-AZ first.** Most outages are instance, AZ or deploy failures, which multi-AZ within one region handles at a fraction of the cost and complexity. Region-wide outages are rarer but long when they happen.

### The deployment spectrum

| Model | How it works | RTO | RPO | Cost |
|---|---|---|---|---|
| **Backup and restore** | Backups copied to another region; rebuild on disaster | Hours to a day | Hours (last backup) | Lowest |
| **Pilot light** | Data replicated continuously; core infrastructure defined but mostly off | Tens of minutes to hours | Seconds to minutes | Low |
| **Warm standby** | Scaled-down full stack running in the second region | Minutes | Seconds to minutes | Medium |
| **Active-passive (hot standby)** | Full-size stack ready; traffic only in the primary region | Minutes | Seconds (async) | High |
| **Active-active** | All regions serve live traffic | Near zero (shift traffic) | Near zero for local writes, depends on data model | Highest |

RPO depends on **replication**: async cross-region replication (the common case) means losing the last seconds of writes if the primary region disappears; synchronous cross-region replication avoids that at the cost of tens of milliseconds per write.

### The hard part: data

Stateless services are easy to run in many regions. Data isn't. Four patterns, from simplest to hardest:

**1. Single home region for writes (read-local, write-global)**

```mermaid
flowchart LR
    subgraph EU["eu-west (primary)"]
        AE["App"] --> PE[("Primary DB")]
    end
    subgraph US["us-east"]
        AU["App"] --> RU[("Read replica")]
    end
    PE -->|"async replication"| RU
    AU -->|"writes (cross-region)"| PE
```

- All writes go to one region; other regions serve reads from async replicas and caches.
- Simple, consistent, no conflicts.
- Distant users pay cross-region latency on writes, and read-your-writes needs care (route the writer's reads to the primary briefly).
- On primary-region loss: promote the replica (losing the async tail) and redirect writes.

**2. Per-entity home regions (geo-partitioning)**

- Each user, tenant or account has a **home region** where its data is written (EU customers in the EU).
- Most requests touch only the user's own data, so they're local and strongly consistent.
- Cross-region interactions (a US user messaging an EU user) need explicit handling: route to the owner's region, or replicate asynchronously.
- Naturally supports **data residency**.
- On regional loss: that region's users are affected until failover (their data is replicated elsewhere for DR).

**3. Multi-leader with conflict resolution**

- Every region accepts writes to any record; replication is asynchronous in both directions.
- Concurrent writes to the same record **conflict**: last-write-wins (loses data, sensitive to clock skew), application merge rules, CRDTs, or keep siblings for the user to resolve.
- Good for data that merges naturally (counters, sets, carts, presence), dangerous for money and inventory.

**4. Globally consistent database (distributed SQL)**

- Spanner, CockroachDB, YugabyteDB: consensus-replicated ranges spread across regions, with serializable transactions.
- No conflicts and no manual failover.
- Every write that spans regions pays consensus latency (tens to hundreds of milliseconds). Placement policies (pinning a table's or row's leaders to a region) reduce it for local data.

**Mix them per data type:** a catalogue replicated everywhere (read-local), user accounts geo-partitioned, likes as CRDT counters, payments single-homed with synchronous replication within the home region.

### Routing traffic

- **GeoDNS / latency-based DNS** (Route 53, Cloud DNS): send users to the nearest healthy region. TTLs and resolver caching make failover take minutes for some users.
- **Anycast and global load balancers** (Cloudflare, Google Cloud's global LB, AWS Global Accelerator): one IP announced everywhere; faster failover without relying on DNS TTLs.
- **Sticky region per user:** keep a user in their home region to avoid read-your-writes problems and cross-region chatter.
- **Health checks** must test real functionality (a synthetic transaction), not just "the load balancer responds".

### Failover between regions

1. **Decide:** automatic or human-approved. Region failover is high impact (possible data loss with async replication, possible split brain), so many organisations keep a human in the loop for the data tier, with automation for traffic.
2. **Fence the old region's writers** so it can't keep accepting writes if it's only partitioned (revoke credentials, flip a global flag in a consensus store, block at the network).
3. **Promote replicas** in the new region (accepting the async RPO).
4. **Shift traffic** (DNS, global LB).
5. **Absorb the load:** the surviving region must have capacity, either pre-provisioned (static stability) or scalable in time, and autoscaling may be impaired during regional incidents.
6. **Fail back** later, carefully: resynchronise data written during the incident.

**Split brain across regions** is the most dangerous failure: both regions believing they're primary and accepting writes. Prevent it with a single source of truth for "who is primary" (a consensus store spanning three regions, or a manual switch), and fencing.

### Dependencies and blast radius

- **Hidden single-region dependencies** defeat multi-region designs: an identity provider, a secrets store, a CI/CD system, a third-party API, or a control-plane service that lives in one region.
- Keep regions **independent**: no synchronous cross-region calls on the request path, separate deploy waves per region, regional copies of configuration and secrets.
- Deploy **one region at a time** so a bad release can't take out every region at once.

### Data residency and compliance

- Laws (GDPR and others) or contracts may require data to stay in a jurisdiction.
- Geo-partitioning by user region is the usual answer; be careful with backups, logs, analytics pipelines and support tooling, which often copy data elsewhere.
- Encryption with region-specific keys (KMS per region) helps enforce boundaries.

### Disaster recovery as a practice

- **Runbooks** for region failover and failback, kept current.
- **Game days:** actually fail over (or simulate it) on a schedule. An untested DR plan is a hope.
- **Measure real RTO and RPO** during drills, and compare to targets.
- **Backups in another region and another account,** immutable, with tested restores.

---

## Worked example: a European fintech expanding to the US

**Requirements:** EU data stays in the EU, US data in the US; payments RPO 0 within the home region; region loss RTO under 1 hour; low latency for both user bases.

1. **Geo-partitioned users:** each account has a home region (eu-west or us-east) chosen at sign-up by residency.
2. **Within each region:** multi-AZ Postgres with synchronous standbys (RPO 0 for AZ loss), stateless services across three AZs.
3. **DR per region:** async replication of each region's data to a second region *in the same jurisdiction* (eu-west → eu-central, us-east → us-west), warm standby, RPO seconds, RTO under an hour, human-approved data failover.
4. **Global data:** the product catalogue and FX rates replicated everywhere, read-local.
5. **Cross-region payments** (EU user paying a US merchant): handled as a saga between regions with idempotent steps, not a distributed transaction.
6. **Routing:** global load balancer with the user's home region in their token; requests landing in the wrong region are forwarded.
7. **Independence:** separate identity provider deployments per region, regional secrets, region-by-region deploys, quarterly failover game days.

---

## Trade-offs

| Choice | Gain | Cost |
|---|---|---|
| Multi-AZ only | Covers most failures cheaply | No protection from region loss |
| Active-passive | Clear primary, simpler data | Idle capacity; failover RPO with async replication |
| Active-active | Low latency everywhere, fast traffic shifting | Data conflicts or consensus latency; highest cost |
| Geo-partitioning | Local consistency, residency | Cross-region interactions are complex |
| Distributed SQL | Global consistency without manual failover | Write latency, cost, operational expertise |

---

## In Spring Boot

Most multi-region work is infrastructure, but services need to be **region-aware**:

```yaml
app:
  region: ${REGION}                       # injected per deployment
  home-region-routing: true
spring:
  datasource:
    url: jdbc:postgresql://${DB_WRITER_ENDPOINT}/payments   # regional writer endpoint
```

```java
@Component
class HomeRegionFilter extends OncePerRequestFilter {
    @Value("${app.region}") String region;

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String home = currentUserHomeRegion(req);           // from a JWT claim
        if (home != null && !home.equals(region)) {
            // Data lives elsewhere: send the client to its home region rather than writing cross-region
            res.setStatus(HttpStatus.TEMPORARY_REDIRECT.value());
            res.setHeader("Location", regionalBaseUrl(home) + req.getRequestURI());
            return;
        }
        chain.doFilter(req, res);
    }
}
```

In practice the global load balancer or gateway usually does this routing, so requests rarely reach the wrong region; the service-level check is a safety net.

---

## Failure modes

| Failure | Cause | Mitigation |
|---|---|---|
| Failover doesn't work | Never tested; missing capacity or dependencies | Game days, static stability, dependency audits |
| Split brain | Two regions accept writes | Single authority for primary; fencing |
| Data loss on regional failover | Async replication tail | Accept and document RPO; sync for the most critical data within region pairs |
| Silent conflicts | Multi-leader with last-write-wins | CRDTs, merge logic, or single-writer per entity |
| Residency breach | Backups, logs or analytics copied abroad | Regional pipelines, per-region keys, audits |
| Global outage from one deploy | All regions deployed at once | Region-by-region rollouts |
| Hidden single-region dependency | IdP, secrets, CI/CD in one region | Regionalise critical dependencies |

---

## At scale: what changes

- Cell-based architectures inside each region limit blast radius further.
- Traffic engineering: shifting load between regions for capacity, cost or incidents becomes routine.
- Per-region SLOs and capacity plans; regions as independently operable units.
- Organisational maturity: on-call rotations and runbooks per region, regular DR exercises.

---

## The follow-up ladder

1. **"Do you need multi-region?"** → For disaster recovery, yes: the business accepts an hour of downtime and seconds of data loss for a region outage. Not for latency, since users are in one continent.
2. **"Active-active?"** → No: active-passive with a warm standby meets the RTO/RPO, without write conflicts or consensus latency.
3. **"What's lost if the primary region disappears?"** → The few seconds of writes not yet replicated asynchronously; payments within the region are synchronous across AZs, but cross-region replication is async.
4. **"How do you stop both regions accepting writes?"** → Primary status is held in one place, the old region is fenced before promotion, and data-tier failover needs a human approval.
5. **"How do you know it works?"** → Quarterly failover game days measuring the real RTO and RPO.

---

## Defend it

> "Within a region we're multi-AZ, which covers the common failures. For region loss, the business accepts an hour of downtime and a few seconds of data loss, so active-passive with async replication and a warm standby is enough; I wouldn't go active-active, because that forces either conflict resolution or a globally consistent database with cross-region write latency. If we later need EU and US residency, I'd geo-partition users by home region. Failover is rehearsed in game days, regions are deployed one at a time, and we audit for single-region dependencies like identity and secrets."

---

## Common mistakes

- Multi-region by default, before multi-AZ is solid.
- Active-active without a plan for write conflicts.
- Synchronous cross-region calls on the request path.
- Hidden single-region dependencies.
- Never testing failover.
- Forgetting residency in backups, logs and analytics.
- Deploying every region at once.

---

## Check yourself

<details>
<summary>1. What RPO do you get from async cross-region replication, and why?</summary>

Seconds (whatever the replication lag is at the moment of failure). Writes acknowledged in the primary region but not yet shipped are lost if the region disappears.
</details>

<details>
<summary>2. Why is geo-partitioning (home regions) often better than multi-leader for user data?</summary>

Each record has one writer region, so there are no write conflicts and requests are locally consistent, while users still get local latency. It also supports data residency.
</details>

<details>
<summary>3. Your multi-region failover test fails because nobody can log in. What's the likely cause?</summary>

A single-region dependency: the identity provider (or its database, or secrets) only runs in the failed region. Critical dependencies must be regionalised.
</details>

<details>
<summary>4. When is a distributed SQL database the right answer for multi-region?</summary>

When you need strongly consistent, transactional writes from multiple regions and can accept higher write latency and cost, rather than building conflict resolution or home-region routing yourself.
</details>

<details>
<summary>5. Why do many companies keep a human approval step for regional database failover?</summary>

It's high impact and partly irreversible: async replication means data loss, and a false failover risks split brain. Automation shifts traffic quickly, but promoting the data tier benefits from a human confirming the region is really gone.
</details>

---

## Recap

- Go multi-region for DR, latency or residency, after multi-AZ is solid.
- Choose from the spectrum (backup and restore → active-active) by RTO, RPO and cost.
- Data is the hard part: single home region, per-entity home regions, multi-leader with conflict resolution, or distributed SQL, chosen per data type.
- Route with GeoDNS or anycast; fence before promoting; ensure surviving regions can take the load.
- Eliminate hidden single-region dependencies, deploy region by region, and rehearse failover.

---

**Next: [Lesson 32, Deployments, migrations and evolving a system](32-deployments-and-migrations.md)**
