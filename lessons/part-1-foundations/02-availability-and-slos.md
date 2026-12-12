# Lesson 2: Availability, SLIs, SLOs and error budgets

> ← [Lesson 1, Latency, throughput and percentiles](01-latency-and-percentiles.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 3, Back-of-the-envelope estimation](03-estimation.md) →

## Why it matters

"99.99%" is a commitment that dictates architecture. Each extra nine is roughly 10 times harder, and the main thing that changes between nines is **how fast you must recover**, which determines whether humans can be in the loop at all.

## The concept

- **SLI (indicator):** what you measure. Usually the ratio of good requests to total requests, where "good" means a successful response within a latency threshold.
- **SLO (objective):** the internal target, e.g. 99.9% of requests good over 30 days.
- **SLA (agreement):** the external contract with penalties. It is always looser than the SLO.
- **Error budget:** `1 − SLO`. At 99.9%, you may fail 0.1% of requests, about 43 minutes a month. Budget left means ship faster. Budget spent means freeze risky changes and invest in reliability.

| Availability | Per year | Per month | What it requires |
|---|---|---|---|
| 99% | ~3.65 days | ~7.3 hours | One instance with backups |
| 99.9% | ~8.8 hours | ~43 min | Redundant instances, multi-AZ, a human can still roll back |
| 99.99% | ~52 min | ~4.3 min | Automated failover, safe deploys (canary, auto-rollback), no single point of failure |
| 99.999% | ~5 min | ~26 s | Multi-region active-active, cell-based architecture, rare outside payments, telecoms and core infrastructure |

## The maths you need

**Serial dependencies multiply.** Three hard dependencies at 99.9% each give at most `0.999³ ≈ 99.7%`. You cannot be more available than your critical path.

**Redundancy compounds.** Two independent replicas at 99% each give `1 − 0.01² = 99.99%`, because both must fail at once. The key word is *independent*: two replicas in the same rack or AZ share failures.

So you raise availability by:
1. **Removing hard dependencies from the critical path** (make them optional, cache their results, call them asynchronously).
2. **Adding independent redundancy** (multi-AZ, multi-region).
3. **Recovering faster** (detection plus automatic failover). Availability ≈ MTBF / (MTBF + MTTR), and MTTR is usually the lever you control.

## Choosing a target

Set it per user journey, from the cost of downtime:

- Checkout, payment, login: 99.99%
- Browsing and search: 99.95 to 99.99%, cheap to achieve with caches and a CDN
- Recommendations, reviews: 99.9%, the page degrades gracefully without them
- Internal tools and batch reports: 99 to 99.5%

Higher than you need is a real cost: more infrastructure, slower releases (a tiny error budget), and no visible benefit to users whose own Wi-Fi is less reliable.

## CAP availability is not this

CAP's "A" is a yes/no property during a network partition. NFR availability is a percentage over time, covering *all* failures. A CP system (which refuses some requests during a partition) can still achieve 99.99%, because partitions are rare and short and the majority side keeps serving.

## Defend it

> "Checkout and login get 99.99%, which means multi-AZ, automated failover and canary deploys with automatic rollback, because there is no time for a human to fix things within four minutes a month. Recommendations get 99.9%, and the page renders without them. I'd also keep hard dependencies off the checkout path, since availability multiplies across serial calls."

## Common mistakes

- One availability number for the whole system.
- Ignoring the dependency maths: a 99.99% service calling a 99.9% service synchronously is a 99.9% service.
- Counting replicas in the same AZ as independent.
- Confusing CAP availability with uptime.

## Check yourself

<details>
<summary>1. Your service is 99.99% and calls an auth service (99.95%) and a profile service (99.9%) synchronously on every request. What is your real availability, and how do you improve it?</summary>

At most `0.9999 × 0.9995 × 0.999 ≈ 99.84%`. Improve it by caching auth decisions (e.g. validating JWTs locally instead of calling the auth service), making the profile call optional with a fallback, or caching profile data.
</details>

<details>
<summary>2. Why does moving from 99.9% to 99.99% usually mean removing humans from recovery?</summary>

99.99% allows about 4.3 minutes of failure per month. Paging someone, diagnosing and rolling back takes longer than that, so detection, failover and rollback must be automatic.
</details>

<details>
<summary>3. What do you do when the error budget is exhausted halfway through the month?</summary>

Freeze risky releases, prioritise reliability work (the causes of the failures), and only ship fixes. The error budget turns the reliability-versus-velocity argument into a data-driven policy.
</details>

---

**Next: [Lesson 3, Back-of-the-envelope estimation](03-estimation.md)**
