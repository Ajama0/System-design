# Lesson 29: Observability

> ← [Lesson 28, Unique ID generation](../part-3-scale-and-reliability/28-unique-ids.md) · [Course index](../README.md) · [Part 4: Running It in Production](./README.md) · [Lesson 30, Security](30-security.md) →

## Why it matters

You can't run, debug or prove an SLO for a system you can't see. Senior candidates mention how they'd know the design is working and how they'd find the cause when it isn't.

## The three pillars (and one more)

| Signal | Answers | Tools |
|---|---|---|
| **Metrics** | Is something wrong? How much? | Prometheus, Micrometer, CloudWatch, Grafana |
| **Logs** | What exactly happened in this request? | Structured JSON logs, ELK/OpenSearch, Loki |
| **Traces** | Where did the time go across services? | OpenTelemetry, Jaeger, Tempo, X-Ray |
| Profiles | Which code is burning CPU or memory? | Continuous profilers, JFR |

**What to measure:**
- **RED** for services: Rate, Errors, Duration (as percentiles).
- **USE** for resources: Utilisation, Saturation, Errors (CPU, connection pools, disks).
- **The four golden signals:** latency, traffic, errors, saturation.
- **Business metrics:** orders per minute, payment success rate. Often the first sign of trouble.
- **Queue metrics:** consumer lag, DLQ size, age of the oldest message.

**Alert on symptoms, not causes:** page on SLO burn rate ("we're consuming the monthly error budget 10 times too fast"), not on "CPU at 80%". Cause-based metrics go on dashboards for diagnosis.

**Correlation:** propagate a trace ID through every hop (HTTP headers, Kafka headers) and include it in every log line, so one ID leads you from an alert to the exact failing request.

**Cardinality:** never put unbounded values (user IDs, request IDs) in metric labels. Each unique label combination is a separate time series.

## In Spring Boot

Spring Boot Actuator plus Micrometer gives metrics and tracing with little code:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus
  tracing:
    sampling:
      probability: 0.1          # sample 10% of traces; keep errors via tail sampling in the collector
logging:
  pattern:
    correlation: "[${spring.application.name:},%X{traceId:-},%X{spanId:-}] "
```

```java
@Service
class CheckoutService {
    private final Counter paymentsFailed;
    private final Timer checkoutTimer;

    CheckoutService(MeterRegistry registry) {
        this.paymentsFailed = Counter.builder("payments.failed").tag("provider", "stripe").register(registry);
        this.checkoutTimer = Timer.builder("checkout.duration").publishPercentileHistogram().register(registry);
    }

    public Receipt checkout(Cart cart) {
        return checkoutTimer.record(() -> doCheckout(cart));
    }
}
```

## Defend it

> "Each service exports RED metrics with latency histograms, structured logs with trace IDs, and OpenTelemetry traces across HTTP and Kafka. Alerts fire on SLO burn rate for the checkout journey and on consumer lag, not on CPU. Dashboards show saturation signals like connection pool usage for diagnosis."

## Common mistakes

- Alerting on every cause, leading to alert fatigue.
- Averages instead of percentiles.
- High-cardinality labels that explode the metrics backend.
- No trace context through queues, so async flows are invisible.

---

**Next: [Lesson 30, Security](30-security.md)**
