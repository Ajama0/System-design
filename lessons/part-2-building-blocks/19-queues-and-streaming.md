# Lesson 19: Queues and event streaming

> ← [Lesson 18, Object storage](18-object-storage.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 20, Search, time-series and other specialised stores](20-specialised-stores.md) →

## Why it matters

Asynchronous messaging decouples services, absorbs spikes and moves slow work off the request path. It also introduces delivery semantics, ordering and duplicate handling, which interviewers probe hard.

## Queue vs log

| | Message queue (SQS, RabbitMQ) | Event log (Kafka, Kinesis) |
|---|---|---|
| Model | Each message consumed and deleted | Append-only log retained for a period; consumers track offsets |
| Consumers | Competing consumers share work | Many independent consumer groups each read everything |
| Replay | No | Yes, rewind offsets |
| Ordering | Best effort (FIFO queues available, with limits) | Ordered within a partition |
| Good for | Task distribution, jobs, work queues | Event-driven architecture, streams, CDC, multiple downstream consumers |

## Kafka in one picture

```mermaid
flowchart LR
    P["Producer"] -->|"key = orderId"| T
    subgraph T["Topic: orders (6 partitions)"]
        P0["P0"]
        P1["P1"]
        P2["P2"]
        P3["P3"]
        P4["P4"]
        P5["P5"]
    end
    P0 --> CA["Consumer A"]
    P1 --> CA
    P2 --> CB["Consumer B"]
    P3 --> CB
    P4 --> CC["Consumer C"]
    P5 --> CC
```

- A topic is split into **partitions**. Order is guaranteed only within a partition.
- The **message key** picks the partition (`hash(key) % partitions`), so all events for one order or customer stay ordered.
- In a **consumer group**, each partition is read by exactly one consumer, so parallelism is capped by the partition count.
- Partitions are replicated across brokers; `acks=all` with `min.insync.replicas=2` makes writes durable.

## Delivery semantics

| Semantics | Meaning | How |
|---|---|---|
| At most once | May lose, never duplicates | Commit the offset before processing |
| **At least once** | Never loses, may duplicate | Commit after processing. **The default you design for** |
| Exactly once | Effectively once | Kafka transactions for read-process-write within Kafka; otherwise at-least-once plus **idempotent consumers** |

"Exactly once" across external systems (a database, an email provider) is achieved by making the consumer idempotent, not by the broker alone.

## Failures and poison messages

- Retry transient failures with backoff.
- After N attempts, send the message to a **dead-letter queue/topic** with the error, and alert.
- If per-key ordering matters, sending one event to a retry topic while processing the next one breaks the order. Either block the partition and retry in place, or park all later events for that key.

## Trade-offs

| Gain | Cost |
|---|---|
| Decoupling, spike absorption, independent scaling | Eventual consistency between producer and consumer |
| Retry and replay | Duplicates (so idempotency everywhere) |
| Multiple consumers from one stream | Operational complexity, schema evolution, harder debugging |

## In Spring Boot

Producer with a key (for ordering) and an idempotent producer config; consumer that commits after processing:

```yaml
spring:
  kafka:
    producer:
      acks: all
      properties:
        enable.idempotence: true          # retries can't duplicate or reorder within a partition
    consumer:
      enable-auto-commit: false
      properties:
        isolation.level: read_committed
    listener:
      ack-mode: record                    # commit each record's offset after the listener returns
```

```java
@Service
class OrderEvents {
    private final KafkaTemplate<String, OrderPlaced> kafka;

    OrderEvents(KafkaTemplate<String, OrderPlaced> kafka) { this.kafka = kafka; }

    void publish(OrderPlaced event) {
        kafka.send("orders", event.orderId(), event);   // key = orderId keeps this order's events in sequence
    }
}

@Component
class ShippingListener {
    @RetryableTopic(attempts = "4", backoff = @Backoff(delay = 1000, multiplier = 2.0))
    @KafkaListener(topics = "orders", groupId = "shipping")
    void on(OrderPlaced event) {
        shippingService.createShipmentIfAbsent(event.orderId(), event);   // idempotent: safe on redelivery
    }

    @DltHandler
    void dead(OrderPlaced event) { alerting.deadLetter("orders", event.orderId()); }
}
```

`@RetryableTopic` uses separate retry topics, which **does not preserve per-key ordering** during retries. Use it when ordering doesn't matter; otherwise use blocking retries with a `DefaultErrorHandler`.

## Defend it

> "Order events go to Kafka keyed by order ID, so each order's events stay ordered while different orders process in parallel. Producers use acks=all and idempotence. Consumers are at-least-once with idempotent handlers, so redelivery after a rebalance is harmless. Failing events retry with backoff and land in a DLQ with alerting. I'd provision partitions for future throughput, since adding partitions later remaps keys."

## Common mistakes

- Assuming "exactly once" means no duplicates reach your database.
- Expecting global ordering across partitions.
- Fanning records out to a thread pool inside a consumer, which breaks ordering.
- Adding partitions to a keyed topic without considering that keys move.
- No DLQ, so a poison message blocks a partition forever.

## Check yourself

<details>
<summary>1. How do you keep events for the same customer ordered while scaling consumers?</summary>

Key messages by customer ID so they land in one partition, and scale with a consumer group where each partition has one consumer. Order holds per customer, parallelism comes from many partitions. Over-provision partitions, use idempotent producers, and don't parallelise within a partition except per key.
</details>

<details>
<summary>2. A consumer processes a message, writes to the database, then crashes before committing the offset. What happens and how do you make it safe?</summary>

After restart or rebalance the message is redelivered and processed again. Make the handler idempotent, for example a unique constraint on an event ID in a processed-events table written in the same transaction as the business change.
</details>

---

**Next: [Lesson 20, Search, time-series and other specialised stores](20-specialised-stores.md)**
