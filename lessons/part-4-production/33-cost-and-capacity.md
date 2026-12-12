# Lesson 33: Cost and capacity planning

> ← [Lesson 32, Deployments, migrations and evolving a system](32-deployments-and-migrations.md) · [Course index](../README.md) · [Part 4: Running It in Production](./README.md) · [Lesson 34, The HLD checklist and the pushback bank](../part-5-putting-it-together/34-checklist-and-pushbacks.md) →

## Why it matters

At senior level, cost is a design dimension. Two designs that both meet the SLOs can differ in cost by 10 times. Interviewers like candidates who notice that.

## Where the money goes

- **Compute:** over-provisioning for peaks, idle headroom for low latency.
- **Storage:** database storage is several times more expensive per GB than object storage, and every replica, standby and backup multiplies it.
- **Data transfer:** egress to the internet and cross-region traffic are often the surprise bill. CDN-to-origin traffic from S3 is cheaper or free.
- **Managed services:** convenient, but per-request pricing (serverless, DynamoDB on-demand) can be expensive at a steady high volume.

## Levers

- Cache and CDN to cut compute and egress.
- Storage tiering and lifecycle rules for blobs.
- Compression for text, logs and events.
- Autoscaling and spot or preemptible instances for batch and stateless work.
- Right-size retention: logs, metrics and Kafka topics don't need to be kept forever.
- Choose the cheaper consistency or durability level where the data allows it.

## Capacity planning

1. Measure the current load and resource use per request.
2. Forecast growth (organic, launches, seasonal peaks).
3. Load-test to find the real limit of each component and the first bottleneck.
4. Keep headroom (e.g. run at 50 to 60% at peak) and plan the next scaling step before you need it.

## Going deeper

### A cost model you can do in an interview

Rough monthly cost, using round prices (state them as assumptions; real prices vary by provider, region and discounts):

```text
Image service: 100 TB/day of originals, 10 GB/s average egress

Storage (originals, after 1 year ≈ 36 PB)
  all in standard storage at ~$0.02/GB-month       ≈ $720,000/month
  tiered: 30 days standard (3 PB), rest infrequent access (~$0.0125) and archive
                                                    → a fraction of that

Egress: 10 GB/s × 2.6M s/month ≈ 26 PB/month
  from origin directly at ~$0.05/GB                ≈ $1.3M/month
  via CDN with 95% hit ratio: origin egress drops 20×; CDN rates are lower at volume

Compute: stateless API at ~100 instances            ≈ tens of thousands $/month
```

Conclusions you can say out loud: **storage tiering and CDN offload dominate the bill; compute is a rounding error.** That's a senior insight that changes design priorities.

### Where costs hide

| Hidden cost | Why it surprises | Mitigation |
|---|---|---|
| Cross-AZ traffic | Billed per GB in each direction; chatty services across AZs add up | Zone-aware routing for heavy internal traffic |
| Cross-region replication | Every byte replicated is billed | Replicate only what DR or latency requires |
| NAT gateway processing | Outbound traffic from private subnets billed per GB | VPC endpoints for S3 and other managed services |
| Logs and metrics | Telemetry volume grows with traffic; cardinality explodes | Sampling, retention tiers, bounded labels |
| Idle headroom | Capacity reserved for peaks and failover | Autoscaling, but keep what static stability needs |
| Per-request services | Serverless and on-demand pricing great at low volume, expensive at steady high volume | Provisioned capacity or self-managed at scale |
| Backups and snapshots | Retained forever by default | Lifecycle policies |
| Over-provisioned databases | Sized for a peak years ago | Right-size with metrics |

### Levers

- **Architecture:** cache and CDN (less compute and egress), async batching, compression, right storage class, data retention.
- **Purchasing:** reserved instances / savings plans for steady baselines, spot instances for stateless and batch work.
- **Efficiency:** right-size instances (CPU and memory utilisation), autoscale down at night, newer instance generations (often cheaper per unit of work), ARM-based instances.
- **Product decisions:** retention policies, image sizes served, video bitrates, how long free-tier data is kept.

### Capacity planning, step by step

1. **Measure demand drivers:** requests per user, data per upload, growth rate.
2. **Measure cost per unit of work:** CPU-seconds per request, bytes per message, IOPS per query.
3. **Find each component's limit** with load tests: the first bottleneck and the point where latency degrades.
4. **Forecast:** organic growth plus known events (launches, seasonal peaks), with a safety margin.
5. **Plan headroom:** run at 50 to 70% at peak, plus the capacity to lose an AZ.
6. **Plan the next step** for each component before it's needed: the next instance size, the next shard, the next cluster.
7. **Review regularly:** forecasts drift, and capacity incidents are usually predictable in hindsight.

### Load testing

- Production-like data volume and distribution (skew, big tenants).
- Realistic traffic mix and open-model load generation (fixed arrival rate) to avoid coordinated omission.
- Test past capacity to see how the system fails and recovers, not just the peak number.
- Include dependencies or realistic stubs with their latency profiles.

### Unit economics

Senior engineers connect cost to the business: **cost per order, per active user, per GB served**. Tracking unit cost over time shows whether efficiency improves as you grow, and makes trade-offs concrete ("multi-region active-active adds £0.002 per order").

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| No cost visibility | Surprise bills, no ownership | Tagging, per-team cost dashboards, budgets and alerts |
| Capacity planned on averages | Outages at peak | Plan for peaks plus failure headroom |
| Autoscaling without caps | Runaway cost, overloaded dependencies | Caps and alerts |
| Logs at debug level in production | Huge logging bill | Level discipline, sampling |
| Data kept forever | Linear cost growth | Retention and tiering policies |

## The follow-up ladder

1. **"What's the biggest cost in this design?"** → Storage and egress for media, not compute.
2. **"How do you reduce it?"** → Lifecycle tiering for originals, serving resized versions, a CDN to cut origin egress, and compression.
3. **"How much headroom do you keep?"** → Enough to run at 50 to 70% at peak and lose an AZ without scaling.
4. **"How do you know when you'll run out?"** → Forecast growth against load-tested limits per component, and plan the next scaling step ahead of time.

---

## Defend it

> "Storing 36 PB a year of originals in the hot tier is the biggest cost, so originals move to infrequent-access storage after 30 days and to archive after a year, while the resized versions stay hot. Serving through the CDN cuts egress and origin load. Compute is stateless and autoscaled, and batch processing runs on spot instances."

## Common mistakes

- Never mentioning cost.
- Ignoring egress and cross-region transfer.
- Keeping all data in the most expensive tier forever.

---

## Check yourself

<details>
<summary>1. In a media-heavy system, why is compute often a small part of the bill?</summary>

Storage (petabytes accumulating) and egress (serving bytes to users) scale with data volume and traffic, while compute only handles metadata and orchestration. Tiering and CDN offload matter more than instance tuning.
</details>

<details>
<summary>2. Name three hidden cloud costs.</summary>

Cross-AZ and cross-region data transfer, NAT gateway processing, and telemetry (logs, metrics, traces). Backups retained forever and idle provisioned capacity are others.
</details>

<details>
<summary>3. Why load-test beyond expected peak?</summary>

To learn the real limit and the first bottleneck, and to see how the system fails and recovers under overload, which decides whether a traffic spike is a slowdown or an outage.
</details>

<details>
<summary>4. What is unit economics in system design?</summary>

Cost per unit of business value (per order, user, GB served). It shows whether efficiency improves with scale and makes architecture trade-offs comparable in business terms.
</details>

---

## Recap

- Estimate cost like capacity: storage, egress, compute, telemetry; say which dominates.
- Hidden costs: cross-AZ/region transfer, NAT, logs, idle capacity, unmanaged retention.
- Levers: caching and CDN, tiering, retention, right-sizing, reserved and spot capacity.
- Capacity planning: measure, load-test past peak, forecast, keep headroom, plan the next step.
- Track unit economics to connect architecture to business cost.

---

**Next: [Lesson 34, The HLD checklist and the pushback bank](../part-5-putting-it-together/34-checklist-and-pushbacks.md)**
