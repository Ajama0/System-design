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

## Defend it

> "Storing 36 PB a year of originals in the hot tier is the biggest cost, so originals move to infrequent-access storage after 30 days and to archive after a year, while the resized versions stay hot. Serving through the CDN cuts egress and origin load. Compute is stateless and autoscaled, and batch processing runs on spot instances."

## Common mistakes

- Never mentioning cost.
- Ignoring egress and cross-region transfer.
- Keeping all data in the most expensive tier forever.

---

**Next: [Lesson 34, The HLD checklist and the pushback bank](../part-5-putting-it-together/34-checklist-and-pushbacks.md)**
