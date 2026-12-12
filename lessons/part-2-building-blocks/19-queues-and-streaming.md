# Lesson 19: Queues and event streaming

> ← [Lesson 18, Object storage](18-object-storage.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 20, Search, time-series and other specialised stores](20-specialised-stores.md) →

## What you'll learn

- Why asynchronous messaging is used, and what it costs
- Queues versus logs (SQS/RabbitMQ versus Kafka/Kinesis), and pub/sub versus point-to-point
- Kafka's model: partitions, keys, consumer groups, offsets, and how ordering and parallelism interact
- Delivery semantics (at-most-once, at-least-once, effectively-once) and how to achieve them
- Retries, dead-letter queues, poison messages, backpressure, and schema evolution
- Event design: events versus commands, fat versus thin events, and the patterns built on them

---

## Why it matters

Asynchronous messaging is in almost every senior design: it decouples services, absorbs traffic spikes, moves slow work off the request path, and lets several consumers react to the same event. It also introduces the hardest problems in distributed systems: duplicates, ordering, partial failure, and eventual consistency between services.

Interviewers push here because the difference between "we'll use Kafka" and a correct design is large: keys, partitions, delivery semantics, idempotent consumers, DLQs and lag monitoring.

---

## The concept

### Why go asynchronous

| Benefit | Example |
|---|---|
| Decoupling | The order service doesn't need email, analytics and shipping to be up |
| Spike absorption | A flash sale queues work instead of overloading downstream services |
| Latency | The user gets "order received" while invoices and emails happen later |
| Fan-out | One `OrderPlaced` event feeds shipping, billing, analytics and search |
| Replay | Rebuild a read model or fix a bug by reprocessing history (with a log) |
| Load levelling | Consumers process at a steady rate regardless of input bursts |

The costs: eventual consistency between services, duplicates, ordering constraints, harder debugging and tracing, and more infrastructure.

### Point-to-point vs pub/sub

- **Point-to-point (work queue):** each message is processed by **one** consumer out of many competing consumers. Used for distributing tasks.
- **Pub/sub:** each message is delivered to **every subscriber** (each subscriber group gets its own copy). Used for events many services care about.

### Queues vs logs

| | Message queue (SQS, RabbitMQ) | Distributed log (Kafka, Kinesis, Pulsar) |
|---|---|---|
| Storage | Message deleted once acknowledged | Append-only log retained for a period (or forever, compacted) |
| Consumers | Competing consumers on one queue; fan-out via exchanges or SNS | Many consumer groups, each reading the whole log independently |
| Position | Broker tracks per-message state | Consumer tracks its **offset** |
| Replay | No | Yes: rewind offsets |
| Ordering | Best effort; FIFO variants exist with throughput limits | Strict within a partition |
| Per-message features | Delays, visibility timeouts, priorities, per-message acks | Mostly batch-oriented; per-message routing is limited |
| Throughput | High | Very high (sequential disk I/O, batching) |
| Typical use | Background jobs, task distribution, simple integrations | Event-driven architecture, CDC, streaming, multiple consumers, audit |

Rule of thumb: **a queue for tasks, a log for events.** If you need replay, multiple independent consumers, or per-key ordering at high throughput, use a log.

### Kafka's model

```mermaid
flowchart LR
    P1["Producer"] -->|"key = orderId"| T
    subgraph T["Topic: orders (6 partitions, RF=3)"]
        P0["P0"]
        PA["P1"]
        PB["P2"]
        PC["P3"]
        PD["P4"]
        PE["P5"]
    end
    P0 --> C1["shipping-1"]
    PA --> C1
    PB --> C2["shipping-2"]
    PC --> C2
    PD --> C3["shipping-3"]
    PE --> C3
    T --> AN["analytics group<br/>(reads all partitions independently)"]
```

- A **topic** is split into **partitions**; each partition is an ordered, append-only log replicated across brokers.
- The producer picks the partition from the **key**: `hash(key) % partitions`. Same key, same partition, so events for one entity are ordered.
- A **consumer group** shares the partitions among its members: each partition is read by exactly one consumer in the group. Different groups read independently.
- Consumers **commit offsets** to record progress. On restart they resume from the last committed offset.

**Consequences:**
- **Ordering is per partition only.** Choose the key as the entity whose events must stay ordered (order ID, account ID), and choose the narrowest such key to avoid hot partitions.
- **Parallelism is capped by partitions:** with 6 partitions, a seventh consumer in the group sits idle.
- **Adding partitions remaps keys** (new modulus), which breaks per-key ordering during the transition. Over-provision partitions up front.
- **Rebalancing:** when consumers join or leave, partitions move; in-flight work can be redelivered.

Internals (ISR, `acks`, idempotent producers, transactions) are in [A7](../part-6-internals/a07-kafka-internals.md).

### Delivery semantics

| Semantics | How it happens | Risk |
|---|---|---|
| **At most once** | Commit the offset (or ack) before processing | A crash loses the message |
| **At least once** | Process, then commit | A crash after processing but before commit redelivers it |
| **Exactly once** | Kafka transactions for read-process-write *within Kafka* | Doesn't cover external side effects |
| **Effectively once** | At-least-once + **idempotent consumer** | The standard answer for real systems |

Duplicates are unavoidable in practice: producer retries, consumer crashes, rebalances, and redelivery after visibility timeouts. So **design every consumer to be idempotent**:
- a processed-message table with a unique constraint on the event ID, written in the same transaction as the side effect
- natural idempotency (`UPDATE ... SET status = 'SHIPPED' WHERE status = 'PAID'`)
- upserts keyed by a business ID
- idempotency keys passed to external APIs

### Retries, DLQs and poison messages

A **poison message** always fails (bad data, a bug). Without handling, it blocks a partition forever or loops endlessly.

```mermaid
flowchart LR
    T["orders"] --> C["Consumer"]
    C -->|"transient error"| R1["orders-retry-1s"]
    R1 --> C
    C -->|"still failing"| R2["orders-retry-30s"]
    R2 --> C
    C -->|"exhausted / permanent error"| DLQ["orders-dlq"]
    DLQ --> OPS["Alert + inspect + replay tool"]
```

- **Classify errors:** transient (timeouts, 503s) are retried; permanent (validation failures, deserialisation errors) go straight to the DLQ.
- **Backoff:** retry topics with increasing delays, or in-place retries with backoff.
- **DLQ:** keep the original message, error, stack trace, attempt count and timestamps. Alert on DLQ growth. Provide a tool to replay DLQ messages after a fix.
- **Ordering caveat:** moving one message to a retry topic while the next message for the same key is processed **breaks per-key ordering**. If order matters, retry in place (blocking that partition, with a limit) or park all later messages for that key until the failed one is resolved.

### Backpressure and lag

Consumers pull at their own pace, so a slow consumer builds **lag** (the distance between the latest offset and the committed offset) instead of crashing. Lag is your primary health signal:
- alert on lag growth and on the age of the oldest unprocessed message
- autoscale consumers on lag (up to the partition count)
- remember a queue only absorbs spikes: if input is permanently faster than processing, lag grows forever

### Event design

**Events vs commands:**
- **Event:** a fact that happened, named in the past tense (`OrderPlaced`). The producer doesn't know or care who listens.
- **Command:** a request for something to happen (`ChargePayment`). Directed at one handler, which may reject it.

**Fat vs thin events:**
- **Thin (notification):** `{ "orderId": 123 }`. Consumers call back for details. Small, always fresh, but creates load and coupling on the producer's API.
- **Fat (event-carried state):** the full order in the event. Consumers are self-sufficient and replay works offline, but schemas are bigger and must evolve carefully.

**Every event should carry:** a unique event ID (for idempotency), the entity ID (the key), an event type and schema version, a timestamp, and a correlation/trace ID.

**Schema evolution:** use a schema registry (Avro or Protobuf) with compatibility checks; make only backward-compatible changes (add optional fields); create a new event type or topic for breaking changes and dual-publish during migration.

### Patterns built on messaging

- **Transactional outbox:** write the event to an outbox table in the same transaction as the data change; relay it to the broker. Solves the dual-write problem ([Lesson 26](../part-3-scale-and-reliability/26-distributed-transactions.md)).
- **Change data capture (CDC):** stream the database's change log (Debezium) into Kafka to feed caches, search and warehouses.
- **Sagas:** multi-step business processes across services driven by events or commands.
- **Event sourcing:** the event log *is* the source of truth, and current state is derived by replaying it. Powerful for audit-heavy domains; complex for everything else.
- **CQRS:** separate write models from read models, with read models built from events.

---

## Worked example: order processing

**Requirements:** an order triggers payment capture, shipping, an email and analytics; 2,000 orders/s at peak; no order may be shipped twice or lost.

1. **Order service** commits the order and an `OrderPlaced` outbox row in one transaction; a relay publishes to `orders` keyed by `orderId`.
2. **Topic:** 48 partitions (peak 2,000/s, one shipping consumer handles ~100/s; 20 needed, over-provisioned for growth and catch-up), replication factor 3, `min.insync.replicas=2`; producer `acks=all`, idempotence on.
3. **Shipping (group `shipping`):** creates the shipment with `INSERT ... ON CONFLICT (order_id) DO NOTHING`, so redelivery can't ship twice. Commits offsets after the database commit.
4. **Email (group `email`):** records sent `(event_id)` in a processed table before calling the email provider with an idempotency key.
5. **Analytics (group `analytics`):** batches into the warehouse; duplicates removed by event ID in the warehouse.
6. **Failures:** transient errors retry in place with backoff (shipping needs per-order ordering); permanent errors go to `orders-dlq` with alerting.
7. **Monitoring:** lag per group, DLQ size, end-to-end latency from `OrderPlaced` to shipment created.

---

## Trade-offs

| Gain | Cost |
|---|---|
| Decoupling and independent scaling | Eventual consistency between services |
| Spike absorption | Lag and delayed processing |
| Multiple consumers, replay (log) | Retention storage, schema governance |
| Per-key ordering at scale | Partition planning; hot keys |
| Reliability with retries | Duplicates, so idempotency everywhere |
| Async user experience | UI must show pending states |

---

## In Spring Boot

**Producer and consumer configuration:**

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true
        linger.ms: 5                       # small batching delay for throughput
    consumer:
      group-id: shipping
      enable-auto-commit: false
      auto-offset-reset: earliest
      properties:
        isolation.level: read_committed
        max.poll.records: 200
    listener:
      ack-mode: record
      concurrency: 6                       # consumers in this instance (each owns whole partitions)
```

**Idempotent consumer with blocking retries (keeps per-key order) and a DLQ:**

```java
@Configuration
class KafkaErrorConfig {
    @Bean
    DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
        var recoverer = new DeadLetterPublishingRecoverer(template,
                (record, ex) -> new TopicPartition(record.topic() + "-dlq", record.partition()));
        var backoff = new ExponentialBackOffWithMaxRetries(5);
        backoff.setInitialInterval(500);
        backoff.setMultiplier(2.0);
        var handler = new DefaultErrorHandler(recoverer, backoff);
        handler.addNotRetryableExceptions(InvalidOrderException.class, DeserializationException.class);
        return handler;
    }
}

@Component
class ShippingListener {
    private final ProcessedEvents processed;
    private final ShipmentRepository shipments;

    ShippingListener(ProcessedEvents processed, ShipmentRepository shipments) {
        this.processed = processed;
        this.shipments = shipments;
    }

    @KafkaListener(topics = "orders")
    @Transactional
    public void on(OrderPlaced event) {
        if (!processed.markIfNew(event.eventId())) {      // INSERT ... ON CONFLICT DO NOTHING, returns false if seen
            return;                                       // duplicate delivery: already handled
        }
        shipments.create(event.orderId(), event.address());
    }
}
```

The offset is committed after the listener returns, which is after the database transaction commits, so a crash in between causes a redelivery that the processed-events check absorbs.

---

## Failure modes

| Failure | Effect | Mitigation |
|---|---|---|
| Consumer crashes after processing, before commit | Duplicate processing | Idempotent consumers |
| Poison message | Partition stuck or infinite loop | Error classification, bounded retries, DLQ |
| Hot key | One partition lags, others idle | Narrower key, salting for non-ordered data |
| Rebalance storms | Repeated pauses and redeliveries | Cooperative rebalancing, static membership, bounded poll processing time |
| Producer `acks=1`, leader dies | Lost events | `acks=all`, `min.insync.replicas=2` |
| Dual write (DB then broker) | Lost or phantom events | Outbox or CDC |
| Breaking schema change | Consumers crash on deserialisation | Schema registry and compatibility rules |
| Lag grows forever | Processing slower than input | Scale consumers (up to partitions), optimise, add partitions with care |

---

## At scale: what changes

- **Partition planning** becomes capacity planning: thousands of partitions across clusters, and moving partitions between brokers.
- **Multiple clusters and regions:** replication between clusters (MirrorMaker 2, Confluent replicators), with careful offset translation.
- **Tiered storage** keeps long retention affordable.
- **Platform governance:** topic naming, ownership, schema registry, quotas per client.
- **Stream processing** (Kafka Streams, Flink) for joins, aggregations and windowing over streams.

---

## The follow-up ladder

1. **"Why Kafka here?"** → Several independent consumers need the same order events, ordered per order, with replay to rebuild read models.
2. **"How do you keep an order's events in order and still scale?"** → Key by order ID so each order's events share a partition; parallelism comes from 48 partitions across consumers.
3. **"A consumer crashes after writing the shipment but before committing the offset. What happens?"** → The event is redelivered; the consumer's processed-events check (a unique constraint in the same transaction) skips it.
4. **"One message always fails. Now what?"** → Permanent errors go straight to the DLQ; transient errors retry in place with backoff, because moving one to a retry topic would break per-order ordering. DLQ growth alerts on-call, and a replay tool reprocesses after the fix.
5. **"Traffic doubles. What changes?"** → Consumers scale up to the partition count; we provisioned 48 for this. Beyond that we'd add partitions in a planned migration, since that remaps keys.

---

## Defend it

> "Order events go through a transactional outbox to Kafka, keyed by order ID, so each order's events stay ordered while 48 partitions give parallelism. Producers use acks=all with idempotence and the topic has min.insync.replicas of 2, so an acknowledged event survives a broker loss. Consumers are at-least-once and idempotent, recording event IDs in the same transaction as their side effects. Transient failures retry in place with backoff to preserve ordering, permanent ones go to a DLQ with alerting, and we autoscale consumers on lag."

---

## Common mistakes

- Assuming "exactly once" means no duplicates reach your database.
- Expecting global ordering across partitions.
- Parallelising records from one partition in a thread pool, breaking order.
- Adding partitions to a keyed topic casually.
- No DLQ, or a DLQ nobody monitors.
- Dual writes instead of an outbox.
- Using a log when a simple queue would do, or the reverse.

---

## Check yourself

<details>
<summary>1. How do you keep events for the same customer ordered while scaling consumers?</summary>

Key by customer ID so their events share a partition; scale with a consumer group, where each partition has one consumer. Order holds per customer, parallelism comes from many partitions. Over-provision partitions and don't parallelise within a partition except per key.
</details>

<details>
<summary>2. A consumer processes a message, writes to the database, then crashes before committing the offset. What happens and how do you make it safe?</summary>

The message is redelivered after restart or rebalance. Make the handler idempotent, e.g. insert the event ID into a processed-events table with a unique constraint in the same transaction as the business change.
</details>

<details>
<summary>3. When would you choose SQS over Kafka?</summary>

For task distribution where each message is handled once by one worker, with per-message visibility timeouts, delays and simple operations, and where replay and multiple independent consumers aren't needed.
</details>

<details>
<summary>4. Your topic has 12 partitions and you scale the consumer group to 20 instances. What happens?</summary>

Only 12 consumers receive partitions; 8 sit idle. Parallelism within a group is capped by partition count.
</details>

<details>
<summary>5. Why can a retry topic break ordering, and what do you do if order matters?</summary>

The failed message moves to the retry topic while later messages for the same key continue on the main topic, so they're processed first. If ordering matters, retry in place with backoff (blocking that partition, bounded), or park all later messages for that key until the failure is resolved.
</details>

<details>
<summary>6. What's the difference between an event and a command, and why does it matter?</summary>

An event states a fact that happened and is broadcast to whoever cares; a command asks one handler to do something and can be rejected. Mixing them couples services: events let producers stay ignorant of consumers, while commands make the dependency explicit.
</details>

---

## Recap

- Async messaging buys decoupling, spike absorption and fan-out, at the cost of eventual consistency and duplicates.
- Queues for tasks, logs for events; logs give replay, multiple consumer groups and per-key ordering.
- Kafka: key by the entity that needs ordering; partitions cap parallelism; adding partitions remaps keys.
- Design for at-least-once with idempotent consumers; "exactly once" doesn't cover external side effects.
- Classify errors, retry with backoff, DLQ with alerting, and protect per-key ordering during retries.
- Monitor lag; use the outbox and CDC to publish reliably; evolve schemas compatibly.

---

**Next: [Lesson 20, Search, time-series and other specialised stores](20-specialised-stores.md)**
