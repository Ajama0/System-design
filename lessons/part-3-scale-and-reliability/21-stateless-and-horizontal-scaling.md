# Lesson 21: Stateless services and horizontal scaling

> ← [Lesson 20, Search, time-series and other specialised stores](../part-2-building-blocks/20-specialised-stores.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 22, Resilience: timeouts, retries, circuit breakers, bulkheads](22-resilience-patterns.md) →

## Why it matters

Horizontal scaling (more instances behind a load balancer) is how almost every system scales its compute. It only works if any instance can serve any request.

## The concept

**Vertical scaling** (a bigger machine) is simple and often the right first step, but it has a ceiling and a single point of failure. **Horizontal scaling** adds instances, which requires services to be **stateless**:

- No user session in local memory: put sessions in Redis or use self-contained tokens (JWT).
- No files on local disk: use object storage.
- No in-memory state that must survive: use a database, cache or queue.
- Local caches are fine as long as losing them is harmless.

**Autoscaling** adds and removes instances based on a signal: CPU, request rate, queue depth or consumer lag. Scale-out is fast; plan for the cold start (JVM warm-up, cache warm-up). Scale on the metric that actually reflects saturation: for Kafka consumers that's lag, not CPU.

Stateful components (databases, brokers, WebSocket gateways) scale differently: replication, partitioning and connection-aware load balancing.

## Defend it

> "The API tier is stateless: sessions are JWTs, files go to S3, and anything durable lives in Postgres or Redis. That lets it autoscale behind the load balancer on request rate, with a minimum of three instances across AZs. Consumers autoscale on Kafka lag, capped by partition count."

## Common mistakes

- Scaling a stateless tier while the database is the real bottleneck.
- Autoscaling consumers beyond the partition count (extra consumers sit idle).
- In-memory sessions with sticky load balancing.

---

**Next: [Lesson 22, Resilience: timeouts, retries, circuit breakers, bulkheads](22-resilience-patterns.md)**
