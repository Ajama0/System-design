# Lesson 29: Observability

> ← [Lesson 28, Unique ID generation](../part-3-scale-and-reliability/28-unique-ids.md) · [Course index](../README.md) · [Part 4: Running It in Production](./README.md) · [Lesson 30, Security](30-security.md) →

## What you'll learn

- Metrics, logs, traces and profiles: what each answers and when to reach for it
- What to measure: RED, USE, golden signals, business and queue metrics
- SLO-based alerting with burn rates, and how to avoid alert fatigue
- Distributed tracing across HTTP and Kafka, sampling strategies, and correlation IDs
- Cardinality, cost, and the operational practices (dashboards, runbooks, incident reviews) that make observability useful

---

## Why it matters

You can't run, debug, or prove an SLO for a system you can't see. In interviews, senior candidates say how they'd **know** the design is working and how they'd **find the cause** when it isn't, without being asked. In practice, observability is what turns a two-hour outage into a ten-minute one: the difference between "something is slow" and "p99 on the pricing call from the checkout service in eu-west-1 doubled after the 14:02 deploy".

---

## The concept

### Monitoring vs observability

- **Monitoring** answers known questions: is CPU high? is the error rate above 1%?
- **Observability** lets you answer questions you didn't anticipate, by exploring rich telemetry: why are only Android users in Germany seeing slow checkouts since 14:02?

You need both: dashboards and alerts for known failure modes, and high-quality, correlated telemetry for the unknown ones.

### The signals

| Signal | Answers | Strengths | Weaknesses | Tools |
|---|---|---|---|---|
| **Metrics** | Is something wrong? How much? Trends? | Cheap, aggregatable, great for alerts | Low detail; cardinality limits | Prometheus, Micrometer, CloudWatch, Datadog |
| **Logs** | What exactly happened in this request? | Full detail, context | Expensive at volume; hard to aggregate | Structured JSON → ELK/OpenSearch, Loki |
| **Traces** | Where did the time go across services? | Causality across hops | Sampling needed; instrumentation effort | OpenTelemetry, Jaeger, Tempo, X-Ray |
| **Profiles** | Which code is burning CPU or allocating memory? | Code-level root cause | Specialised tooling | JFR, async-profiler, continuous profilers |
| **Events** | What changed? (deploys, config, flags, scaling) | Correlating cause and effect | Often forgotten | Deploy markers, audit logs |

The magic is **correlation**: an alert on a metric → a dashboard showing which endpoint → an exemplar trace for a slow request → the logs for that trace ID → the profile or the deploy that changed it.

### What to measure

**RED, for every service and endpoint:**
- **R**ate: requests per second
- **E**rrors: failed requests per second (by type)
- **D**uration: latency as histograms (p50, p95, p99)

**USE, for every resource:**
- **U**tilisation: % busy (CPU, connection pool in use, disk)
- **S**aturation: queued work (thread pool queue, pool wait time, run-queue length, consumer lag)
- **E**rrors: resource errors (connection failures, disk errors)

**The four golden signals** (from Google's SRE book): latency, traffic, errors, saturation. Essentially RED plus saturation.

**Business metrics:** orders per minute, payment success rate, sign-ups, messages delivered. Often the first and clearest sign that something is wrong, and the one leadership cares about.

**Queue and async metrics:** consumer lag, age of the oldest unprocessed message, DLQ size, outbox backlog, end-to-end latency from event creation to processing.

**Dependency metrics:** per downstream: call rate, errors, latency, circuit breaker state, bulkhead rejections, retry counts.

### SLIs, SLOs and alerting

Alert on **symptoms users feel**, not on causes:

| Page on (symptoms) | Dashboard only (causes) |
|---|---|
| Checkout SLO burn rate high | CPU at 85% |
| Consumer lag growing for 10+ minutes on a critical topic | One pod restarted |
| Payment success rate dropped below baseline | GC pause frequency up |
| Error budget will exhaust in < 2 days | Disk 70% full (ticket, not page) |

**Burn-rate alerting** ([Lesson 2](../part-1-foundations/02-availability-and-slos.md)): page when the error budget is being consumed much faster than sustainable (e.g. 14× over an hour), ticket when it's slowly leaking. This catches real problems quickly without paging on blips.

**Good alerts are:** actionable (someone can do something now), urgent (it can't wait until morning), linked to a runbook, and rare. Every page that doesn't need action trains people to ignore pages.

### Distributed tracing

A **trace** is the tree of **spans** for one request across services. Each span has a name, start and end time, attributes (HTTP route, status, DB statement type) and a parent.

```mermaid
flowchart TD
    A["GET /checkout (gateway) 820 ms"] --> B["checkout-service 800 ms"]
    B --> C["pricing-service 40 ms"]
    B --> D["inventory-service 60 ms"]
    B --> E["payment-service 650 ms"]
    E --> F["PSP HTTP call 610 ms"]
    B --> G["Kafka publish OrderPlaced 5 ms"]
    G -.-> H["shipping consumer (linked span) 30 ms"]
```

- **Context propagation:** the trace ID and parent span ID travel in headers (W3C `traceparent`) on HTTP and gRPC, and in **message headers** for Kafka, so async flows stay connected.
- **OpenTelemetry** is the vendor-neutral standard for instrumentation and export.
- **Sampling:**
  - **Head-based:** decide at the start (e.g. keep 10%). Cheap, but may drop the interesting slow or failed requests.
  - **Tail-based:** buffer spans in a collector and keep traces that were slow, errored, or match rules. Better signal, more infrastructure.
  - Common mix: low head sampling plus tail sampling for errors and high latency.
- **Exemplars** link a metric data point (a slow bucket in a latency histogram) to an example trace ID.

### Logs that help

- **Structured** (JSON), with consistent fields: timestamp, level, service, environment, trace ID, span ID, user or tenant (where privacy allows), and an event name.
- **Correlation:** every log line includes the trace ID, so you can pull all logs for one request across services.
- **Levels and volume:** debug logging off in production by default; sample noisy info logs; never log in tight loops.
- **Privacy and security:** never log secrets, tokens, full card numbers or passwords; mask personal data.
- **Retention:** hot for days, cheaper storage for weeks, archive for compliance.

### Cardinality and cost

Every unique combination of metric labels is a separate time series. Labels like `user_id`, `order_id` or raw URLs with IDs create millions of series and can take down your metrics backend.

- Use bounded labels: route templates (`/orders/{id}`), status class, region, service.
- Put high-cardinality detail in logs and traces, not metric labels.
- Watch the bill: telemetry can rival the cost of the system it observes. Sample, aggregate, and set retention deliberately.

### Practices

- **Dashboards per service** following the same layout (RED, USE, dependencies, business), plus one per critical user journey.
- **Runbooks** linked from alerts: what it means, how to check, how to mitigate.
- **Deploy and config markers** on dashboards, because most incidents follow a change.
- **Synthetic monitoring:** probes that exercise key journeys from outside, catching failures your internal metrics miss.
- **Real-user monitoring** for client-side latency and errors.
- **Blameless postmortems** with action items, including observability gaps found during the incident.

---

## Worked example: "checkout is slow" at 14:10

1. **Alert:** checkout SLO burn rate 12× over the last hour (latency SLI: 99% of checkouts under 1 s).
2. **Dashboard:** checkout p99 jumped from 600 ms to 2.4 s at 14:02; error rate flat; a deploy marker for `payment-service` at 14:01.
3. **Exemplar trace** from the slow bucket: `payment-service` span 1.9 s, mostly in a database span `SELECT ... FROM payment_methods`.
4. **Logs** for that trace ID: the new code path loads all saved payment methods with a query lacking a `LIMIT`; `EXPLAIN` shows a sequential scan for large customers.
5. **Mitigation:** roll back the deploy (automated rollback should have triggered: why didn't it? An action item: canary analysis didn't include p99 for large customers).
6. **Fix:** add the index and limit; add a dashboard panel for payment-method query latency.

Ten minutes from alert to mitigation because the signals were correlated.

---

## Trade-offs

| Choice | Gain | Cost |
|---|---|---|
| More metrics and labels | Detail | Cardinality, cost |
| Full tracing | Every request visible | Overhead, storage cost |
| Tail sampling | Keeps interesting traces | Collector infrastructure, memory |
| Verbose logs | Easier debugging | Cost, noise, privacy risk |
| Symptom alerts only | Fewer false pages | Need good dashboards for diagnosis |

---

## In Spring Boot

**Actuator, Prometheus, tracing and log correlation:**

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, prometheus
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true             # aggregatable latency histograms
    tags:
      service: checkout
      region: ${REGION:local}
  tracing:
    sampling:
      probability: 0.1                         # head sampling; keep errors/slow via tail sampling in the collector
  otlp:
    tracing:
      endpoint: http://otel-collector:4318/v1/traces
logging:
  structured:
    format:
      console: ecs                             # JSON logs (Spring Boot 3.4+)
  pattern:
    correlation: "[${spring.application.name:},%X{traceId:-},%X{spanId:-}] "
```

**Business and dependency metrics:**

```java
@Service
class CheckoutService {
    private final Timer checkoutTimer;
    private final MeterRegistry registry;

    CheckoutService(MeterRegistry registry) {
        this.registry = registry;
        this.checkoutTimer = Timer.builder("checkout.duration")
                .description("End-to-end checkout time")
                .publishPercentileHistogram()
                .register(registry);
    }

    public Receipt checkout(Cart cart) {
        return checkoutTimer.record(() -> {
            try {
                Receipt r = doCheckout(cart);
                registry.counter("checkout.completed", "payment_method", cart.paymentType()).increment();
                return r;
            } catch (PaymentDeclinedException e) {
                registry.counter("checkout.declined", "reason", e.reasonCode()).increment();   // bounded set of reasons
                throw e;
            }
        });
    }
}
```

**Kafka trace propagation:** with Spring Kafka and Micrometer Tracing, enable observation so the trace context travels in record headers:

```java
@Bean
ConcurrentKafkaListenerContainerFactory<String, Object> kafkaListenerContainerFactory(ConsumerFactory<String, Object> cf) {
    var factory = new ConcurrentKafkaListenerContainerFactory<String, Object>();
    factory.setConsumerFactory(cf);
    factory.getContainerProperties().setObservationEnabled(true);   // consumer spans linked to producer spans
    return factory;
}

@Bean
KafkaTemplate<String, Object> kafkaTemplate(ProducerFactory<String, Object> pf) {
    var template = new KafkaTemplate<>(pf);
    template.setObservationEnabled(true);                           // injects traceparent into headers
    return template;
}
```

---

## Failure modes

| Failure | Effect | Fix |
|---|---|---|
| Alert fatigue | Real pages ignored | Symptom-based, burn-rate alerts; delete noisy alerts |
| Cardinality explosion | Metrics backend falls over; huge bill | Bounded labels; IDs in logs/traces only |
| Async flows invisible | Can't trace through Kafka | Propagate context in message headers |
| Averages on dashboards | Tail problems hidden | Histograms and percentiles |
| Missing deploy markers | Slow root-cause analysis | Annotate dashboards with changes |
| Secrets in logs | Security incident | Masking, reviews, log scanning |
| Monitoring depends on the failing system | Blind during outages | Monitoring in a separate failure domain; external probes |

---

## At scale: what changes

- Telemetry pipelines (OpenTelemetry collectors, Kafka for logs) become systems in their own right, with their own capacity planning.
- Tail sampling and aggregation are necessary to control cost.
- SLOs per journey, region and tenant; error budget policies across teams.
- Automated canary analysis compares new and old versions' metrics before promoting a deploy.

---

## The follow-up ladder

1. **"How would you know this design is working?"** → RED metrics per service with latency histograms, SLOs on the key journeys, and burn-rate alerts.
2. **"An alert fires. How do you find the cause?"** → Dashboard to find the endpoint and the change; an exemplar trace to find the slow span; logs for that trace ID for the details.
3. **"How do you trace through Kafka?"** → Propagate the W3C trace context in message headers; consumer spans link to producer spans.
4. **"Doesn't tracing everything cost a fortune?"** → Head-sample a small percentage and tail-sample all errors and slow requests in the collector.

---

## Defend it

> "Each service exports RED metrics with latency histograms, structured JSON logs carrying trace IDs, and OpenTelemetry traces propagated across HTTP and Kafka headers. We page on SLO burn rate for the critical journeys and on consumer lag and payment success rate, not on CPU; cause-level signals like pool saturation live on dashboards for diagnosis, with deploy markers. Traces are head-sampled at 10% with tail sampling for errors and slow requests, and high-cardinality details stay out of metric labels."

---

## Common mistakes

- Alerting on causes instead of user-facing symptoms.
- Averages instead of percentiles.
- High-cardinality labels.
- No trace context through queues.
- Logs without trace IDs.
- Monitoring hosted in the same failure domain as the system.

---

## Check yourself

<details>
<summary>1. Why alert on SLO burn rate instead of a fixed error-rate threshold?</summary>

Burn rate ties alerts to user impact and the error budget: fast burns page quickly, slow leaks raise tickets, and short blips that don't threaten the SLO don't page anyone.
</details>

<details>
<summary>2. A developer adds a `user_id` label to a request counter. What happens?</summary>

Every user creates a new time series: millions of series, exploding memory and cost in the metrics backend. Put user IDs in logs and traces instead.
</details>

<details>
<summary>3. Head-based sampling at 1% misses most failing requests. How do you fix it without tracing everything?</summary>

Tail-based sampling in a collector: buffer spans for each trace and keep all traces with errors or high latency, plus a small random sample of the rest.
</details>

<details>
<summary>4. Checkout is slow, but every service's dashboard looks normal. What could be going on?</summary>

The slowness may be outside per-service views: network or load balancer issues, client-side problems, a dependency without metrics, or one tenant or region averaged away. Synthetic probes, real-user monitoring and traces of slow requests reveal it.
</details>

<details>
<summary>5. What belongs on a page, and what belongs in a ticket?</summary>

Pages: urgent, user-impacting, actionable now (fast SLO burn, stuck critical queue). Tickets: real but slow problems (disk filling over weeks, slow budget burn, a flaky non-critical job).
</details>

---

## Recap

- Metrics tell you something's wrong, traces where, logs what, profiles which code; correlate them with trace IDs and exemplars.
- Measure RED per service, USE per resource, business and queue metrics, and dependencies.
- Page on symptoms and SLO burn rate; keep causes on dashboards; link runbooks.
- Propagate trace context everywhere, including Kafka; sample smartly.
- Control cardinality and cost; keep monitoring outside the failure domain.

---

**Next: [Lesson 30, Security](30-security.md)**
