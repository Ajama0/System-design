# Lesson 2: Availability, SLIs, SLOs and error budgets

> ← [Lesson 1, Latency, throughput and percentiles](01-latency-and-percentiles.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 3, Back-of-the-envelope estimation](03-estimation.md) →

## What you'll learn

- How availability is defined and measured (SLIs), targeted (SLOs) and contracted (SLAs)
- Error budgets and burn-rate alerting, and how they turn reliability into an engineering policy
- The maths of serial dependencies, redundancy and correlated failure
- What actually changes in the architecture at each extra nine
- Senior techniques: static stability, blast-radius reduction with cells, graceful degradation

---

## Why it matters

"99.99%" is a commitment that dictates architecture. Each extra nine is roughly ten times harder, and the main thing that changes between nines is **how fast you must detect and recover**, which decides whether humans can be in the loop at all.

It's also where seniors stand out: a mid-level answer says "we'll make it highly available"; a senior answer says which journeys need which target, what the dependency maths allows, what the error budget policy is, and how the system degrades when parts of it fail.

---

## The concept

### SLI, SLO, SLA

- **SLI (service level indicator):** a measurement of good behaviour. Usually a ratio:

  ```text
  availability SLI = good requests / valid requests
  good = non-5xx response AND latency under the threshold (e.g. 500 ms)
  ```

  Defining "good" carefully matters. A response that takes 20 seconds is a failure to the user even if it returned 200. Client errors (4xx) are usually excluded because they're the caller's fault, except 429s you caused.

- **SLO (objective):** the target for the SLI over a window: "99.9% of feed requests are good over 30 days".
- **SLA (agreement):** a contract with consequences (credits, refunds). Always looser than the SLO, so you have room to react before it's breached.

### Time-based versus request-based

| | Time-based | Request-based |
|---|---|---|
| Formula | uptime / total time | good requests / total requests |
| Sees partial outages? | Poorly ("up" or "down") | Yes: 5% of requests failing counts as 5% |
| Weighs by traffic? | No: an outage at 3 a.m. counts the same as one at peak | Yes |
| Typical use | Simple uptime checks, SLAs | Modern SLOs |

Prefer request-based SLIs for user-facing services.

### The nines

| Availability | Per year | Per month | Per week |
|---|---|---|---|
| 99% | ~3.65 days | ~7.3 hours | ~1.7 hours |
| 99.9% | ~8.8 hours | ~43 minutes | ~10 minutes |
| 99.95% | ~4.4 hours | ~22 minutes | ~5 minutes |
| 99.99% | ~52 minutes | ~4.3 minutes | ~1 minute |
| 99.999% | ~5 minutes | ~26 seconds | ~6 seconds |

Shortcut: **99.9% ≈ 43 minutes a month**; divide by 10 for each extra nine.

### MTBF and MTTR

```text
availability ≈ MTBF / (MTBF + MTTR)
MTBF = mean time between failures, MTTR = mean time to recovery
```

You can raise availability by failing less often (better testing, redundancy) or **recovering faster** (detection, automated failover, fast rollback). Recovery time is usually the bigger lever, because failures are inevitable and recovery is something you can engineer.

MTTR breaks down into: time to detect + time to diagnose + time to mitigate. At four nines, every one of these must be measured in seconds to a few minutes, so mitigation must be automatic (failover, rollback, traffic shifting) and diagnosis can happen afterwards.

### Dependency maths

**Serial (hard) dependencies multiply:**

```text
Your service: 99.99%
Calls auth (99.95%) and profile (99.9%) synchronously on every request
Best case: 0.9999 × 0.9995 × 0.999 ≈ 99.84%
```

You can't be more available than your critical path. Every hard dependency drags you down.

**Independent redundancy compounds:**

```text
Two replicas, each 99% available, either can serve:
P(both down) = 0.01 × 0.01 = 0.0001 → 99.99%
Three replicas → 99.9999%
```

**The catch is "independent".** Two replicas in the same rack, AZ, deployment pipeline or config share failure causes. Correlated failures are the main reason real systems don't reach their calculated nines:
- the same bad deploy rolled to every instance
- the same expired certificate or bad config everywhere
- a shared dependency (DNS, the auth service, a database) failing
- a region-wide control-plane problem
- a retry storm that overloads all replicas at once

That's why seniors talk about **blast radius**, not just redundancy.

### Raising availability: the toolbox

1. **Remove hard dependencies from the critical path.**
   - Validate JWTs locally instead of calling the auth service.
   - Make non-essential calls optional with fallbacks (recommendations, like counts).
   - Cache dependency results so a short outage is invisible.
   - Move work off the request path (queues).
2. **Redundancy across failure domains:** instances in three AZs, database replicas in other AZs, and, for the highest targets, other regions.
3. **Fast detection and automatic recovery:** health checks, automatic failover, auto-rollback of deploys on SLO regression.
4. **Graceful degradation:** serve stale cache, disable features, return partial pages, shed low-priority load.
5. **Limit blast radius:**
   - **Progressive delivery:** canaries, one AZ or cell at a time.
   - **Cell-based architecture:** split users into independent cells (full copies of the stack, each serving a subset). A bad deploy or poison request takes out one cell, not everyone.
   - **Shuffle sharding:** each customer is assigned a random small set of workers, so one noisy customer can only affect the few others that share exactly their set.
6. **Static stability:** the system keeps working when its control plane or a dependency is down, using what it already has. For example, pre-provision enough capacity in each AZ to absorb an AZ loss, instead of relying on autoscaling during the outage (the autoscaler might be the thing that's broken).

### What changes per nine

| Target | Architecture | Operations |
|---|---|---|
| 99% | Single instance plus backups | Business-hours fixes |
| 99.9% | Redundant instances, multi-AZ, database with failover | On-call humans can roll back in time |
| 99.99% | No single points of failure, automated failover, canary with auto-rollback, dependencies off the critical path | Recovery automated; humans diagnose afterwards |
| 99.999% | Multi-region active-active, cells, static stability, chaos testing | Mature SRE practice, game days, very slow change |

### Error budgets

```text
error budget = 1 − SLO
99.9% over 30 days → 0.1% of requests may fail ≈ 43 minutes of full outage
```

The budget is a **policy tool**:
- Budget remaining: ship features, take risks, run experiments.
- Budget exhausted: freeze risky releases, prioritise reliability work, only ship fixes.

It ends the argument between "ship faster" and "be more careful" with data both sides agreed to in advance.

### Burn-rate alerting

Alert on how fast you're **consuming** the budget, not on raw error rates:

```text
burn rate = observed error rate / allowed error rate
Allowed for 99.9%: 0.1%. Observed: 1.44% → burn rate 14.4
At burn rate 14.4, a 30-day budget is gone in about 2 days.
```

A common setup (from the Google SRE workbook):
- **Page** if the burn rate is above ~14 over 1 hour (and also over a short window like 5 minutes, so the alert stops quickly once fixed).
- **Page** if above ~6 over 6 hours.
- **Ticket** if above ~1 over 3 days.

This catches fast, severe outages quickly and slow leaks eventually, without paging on every blip.

### Choosing targets per journey

| Journey | Target | Reasoning |
|---|---|---|
| Checkout, payment, login | 99.99% | Direct revenue and trust |
| Browsing, search | 99.95 to 99.99% | Brings revenue in; cheap to make highly available with caches and CDN |
| Recommendations, reviews | 99.9% | Page works without them |
| Internal tools, batch reports | 99 to 99.5% | Low impact, delayed fixes acceptable |

Higher than needed is a real cost: more infrastructure, slower delivery (a tiny error budget), and no visible benefit. Users on mobile networks can't tell 99.99% from 99.999%.

### CAP availability is not this

CAP's "A" is a yes/no property during a network partition. NFR availability is a percentage over time covering every failure cause. A CP system (which rejects some requests during a partition) can still achieve 99.99%, because partitions are rare, short, and the majority side keeps serving.

---

## Worked example

**System:** an e-commerce checkout. Target 99.99%.

**First draft of the critical path:**

```text
Gateway → Checkout → Auth service → Cart → Pricing → Inventory → Payment → Order DB
          each 99.95% (assumed)
0.9995^7 ≈ 99.65%  → misses the target badly
```

**Redesign:**
1. Auth: validate JWTs at the gateway locally. *Removed from the path.*
2. Pricing: cached per SKU with a short TTL; stale price for seconds is acceptable, and the final price is recomputed at payment. *Soft dependency.*
3. Inventory: reserve asynchronously with compensation if it fails (saga). *Off the synchronous path; the order is accepted as pending.*
4. Cart and checkout: three instances per AZ across three AZs, sized so two AZs carry full load (static stability).
5. Order DB: synchronous replica in another AZ, automatic failover in under a minute.
6. Payment: unavoidable hard dependency on the PSP; mitigate with two providers and routing on failure.

```text
Hard path now: Gateway → Checkout → Payment → Order DB
0.9999 × 0.9999 × 0.9995 (PSP with failover, assumed) × 0.9999 ≈ 99.92%
```

Still short of 99.99% on paper, so the honest answer is: "the PSP caps us. With two providers and automatic routing, the effective PSP availability rises, and we'd measure it. Accepting orders as pending when payment is briefly unavailable, then charging asynchronously, would decouple us further, at the cost of some failed charges after the fact."

That last sentence is a trade-off conversation with the business, which is exactly what a senior raises.

---

## Trade-offs

| Gain | Cost |
|---|---|
| Multi-AZ redundancy | ~2 to 3× compute and storage, cross-AZ data transfer |
| Automated failover | Risk of false failovers; split-brain protection needed |
| Removing dependencies (caching, async) | Staleness, eventual consistency, more code |
| Cells | Operational complexity, routing layer, data placement |
| Higher SLO | Slower release velocity, more spend |

---

## In Spring Boot

Availability during deploys is often lost to abrupt shutdowns. Let in-flight requests finish and stop taking new ones first:

```yaml
server:
  shutdown: graceful                 # stop accepting, finish in-flight requests
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
management:
  endpoint:
    health:
      probes:
        enabled: true                # readiness flips to OUT_OF_SERVICE during shutdown
```

Combine with a load balancer deregistration delay and a pre-stop hook, so the instance is removed from rotation before it stops accepting requests. Many "mysterious 502s during deploys" disappear with this.

---

## Failure modes

| Failure | Typical cause | Mitigation |
|---|---|---|
| Whole-fleet outage | Bad deploy or config pushed everywhere | Canary, cells, automatic rollback, config validation |
| Cascading failure | Slow dependency, retry storms | Timeouts, circuit breakers, bulkheads, retry budgets |
| Failover doesn't work | Never tested; capacity missing in the other AZ/region | Game days, static stability |
| Hidden dependency | DNS, certificate, secrets store, a shared library service | Dependency mapping, caching credentials, expiry alerts |
| Thundering herd after recovery | All clients reconnect or retry at once | Jittered backoff, gradual traffic ramp |
| SLO met, users unhappy | SLI doesn't reflect user experience | Measure at the client or edge; include latency in "good" |

---

## At scale: what changes

- More services mean more dependencies, so dependency hygiene (fallbacks, async, caching) becomes the main lever.
- Bigger blast radius per incident pushes you towards cells and progressive rollouts.
- Per-tenant or per-region SLOs replace one global number.
- Error budgets become organisational policy across many teams.

---

## The follow-up ladder

1. **"How do you get 99.99%?"** → No single points of failure, multi-AZ, automated failover, canary deploys with auto-rollback, and hard dependencies off the critical path.
2. **"Your critical path has five dependencies at 99.95%. Is 99.99% possible?"** → Not as hard dependencies: 0.9995⁵ ≈ 99.75%. Remove them from the path (local JWT validation, caching, async with compensation) or make them redundant.
3. **"What breaks your redundancy assumptions?"** → Correlated failures: the same deploy, config, certificate or shared dependency everywhere. So limit blast radius with progressive delivery and cells.
4. **"How do you know you're meeting it?"** → A request-based SLI that counts slow responses as bad, measured at the edge, with multi-window burn-rate alerts and an error budget policy.

---

## Defend it

> "Checkout and login get 99.99%, which means multi-AZ with capacity to lose an AZ, automated database failover, and canary deploys that roll back automatically on SLO regression, because there's no time for a human to fix things within four minutes a month. I'd keep hard dependencies off that path: JWTs are validated locally and pricing is cached. Recommendations get 99.9% and the page renders without them. We alert on error-budget burn rate, not raw error counts."

---

## Common mistakes

- One availability number for the whole system.
- Ignoring the dependency maths.
- Counting replicas in one AZ, or behind one deploy pipeline, as independent.
- An SLI that counts a 20-second success as "good".
- Alerting on CPU instead of user-facing symptoms.
- Confusing CAP availability with uptime.
- Assuming failover works without testing it.

---

## Check yourself

<details>
<summary>1. Your service (99.99%) calls auth (99.95%) and profile (99.9%) synchronously on every request. What's your real availability, and how do you improve it?</summary>

At most 0.9999 × 0.9995 × 0.999 ≈ 99.84%. Validate tokens locally instead of calling auth, make the profile call optional with a fallback or cache, and the critical path shrinks to your own service.
</details>

<details>
<summary>2. Why does going from 99.9% to 99.99% usually mean removing humans from recovery?</summary>

99.99% allows about 4.3 minutes of failure a month. Paging someone, diagnosing and rolling back takes longer, so detection, failover and rollback must be automatic.
</details>

<details>
<summary>3. Your error rate is 0.5% for the last hour against a 99.9% SLO. Should you page someone?</summary>

The burn rate is 0.5 / 0.1 = 5. Over one hour that's below a typical fast-burn page threshold (~14), but if it continues for six hours it crosses the ~6 slow-burn threshold. It depends on duration: a multi-window burn-rate policy decides, rather than a fixed error-rate threshold.
</details>

<details>
<summary>4. You have three app instances in three AZs, autoscaling on CPU. An AZ fails. What could go wrong?</summary>

The remaining two instances suddenly get 50% more load each and may saturate before the autoscaler reacts, and the autoscaler or capacity in the remaining AZs might itself be impaired. Static stability means pre-provisioning so two AZs can carry full load without scaling.
</details>

<details>
<summary>5. What is a cell-based architecture, and what problem does it solve that redundancy doesn't?</summary>

The system is split into independent copies (cells), each serving a subset of users. Redundancy protects against random hardware failure, but a bad deploy, poison message or config error hits every redundant copy. Cells limit those correlated failures to one cell's users.
</details>

<details>
<summary>6. Why might your SLO dashboard say 99.99% while customers complain?</summary>

The SLI may not reflect their experience: measured server-side only (missing load balancer or network failures), counting slow responses as good, excluding some endpoints, or averaging away a single region's or tenant's outage.
</details>

---

## Recap

- SLIs measure good requests, SLOs set targets, SLAs are looser contracts.
- Each nine is ~10× harder; 99.9% ≈ 43 min/month, 99.99% ≈ 4.3 min/month.
- Availability ≈ MTBF / (MTBF + MTTR); recovery speed is usually the lever.
- Serial dependencies multiply down; independent redundancy multiplies up; correlated failures break the maths.
- Remove hard dependencies, add redundancy across failure domains, automate recovery, degrade gracefully, limit blast radius.
- Error budgets turn reliability into policy; alert on burn rate.
- Set targets per journey, from the cost of downtime.

---

**Next: [Lesson 3, Back-of-the-envelope estimation](03-estimation.md)**
