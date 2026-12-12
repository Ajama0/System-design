# Lesson 26: Transactions across services: 2PC, sagas and the outbox

> ← [Lesson 25, Concurrency control and contention](25-concurrency-control.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 27, Idempotency and delivery semantics](27-idempotency.md) →

## Why it matters

Once data lives in several services or stores, you lose single-database transactions. "Place an order, charge the card, reserve stock" across services is a classic senior question.

## Two-phase commit (2PC)

A coordinator asks every participant to **prepare** (promise they can commit), then tells them all to **commit**.

- Gives atomicity across resources.
- Participants hold locks while waiting; the coordinator is a single point of failure; a coordinator crash after prepare leaves participants blocked.
- Rarely used across microservices. Fine inside one database system or between XA-capable resources when you must.

## Sagas

A saga is a sequence of **local transactions**, each publishing an event or command that triggers the next. If a step fails, **compensating actions** undo the previous steps (refund the payment, release the stock).

```mermaid
flowchart LR
    O["Create order<br/>(PENDING)"] --> P["Charge payment"]
    P --> S["Reserve stock"]
    S --> C["Confirm order"]
    S -.->|"fails"| RP["Refund payment"]
    RP -.-> CO["Cancel order"]
```

- **Choreography:** each service reacts to events. Loosely coupled, but the flow is hard to see and debug.
- **Orchestration:** a coordinator (a saga orchestrator or workflow engine like Temporal) tells each service what to do and tracks state. Easier to reason about, which is usually the better choice for complex flows.

Sagas give **eventual** consistency, not isolation: other requests can see intermediate states (an order that's paid but not yet confirmed), so the domain must allow for that (status fields, pending states). Compensations must be idempotent and retryable.

## The dual-write problem and the transactional outbox

A service must update its database **and** publish an event. Doing both directly is unsafe: if the publish fails after the commit, or the process crashes between them, the two diverge.

**Outbox:** write the event into an `outbox` table **in the same database transaction** as the business change. A separate relay publishes outbox rows to Kafka and marks them sent (or a CDC tool like Debezium reads the outbox from the WAL).

```mermaid
flowchart LR
    S["Order service"] -->|"one transaction"| DB[("orders + outbox")]
    DB -->|"relay or CDC"| K["Kafka"]
    K --> C["Consumers<br/>(idempotent)"]
```

Delivery is at-least-once, so consumers must be idempotent.

## In Spring Boot

```java
@Entity
@Table(name = "outbox")
class OutboxEvent {
    @Id UUID id = UUID.randomUUID();
    String aggregateId;
    String type;
    @Column(columnDefinition = "jsonb") String payload;
    Instant createdAt = Instant.now();
    Instant publishedAt;
}

@Service
class OrderService {
    @Transactional
    public Order place(PlaceOrder cmd) {
        Order order = orders.save(Order.pending(cmd));
        outbox.save(OutboxEvent.of(order.getId(), "OrderPlaced", json(order)));   // same transaction
        return order;
    }
}

@Component
class OutboxRelay {
    @Scheduled(fixedDelay = 500)
    @Transactional
    public void publish() {
        // FOR UPDATE SKIP LOCKED lets several relay instances share the work without double-sending
        for (OutboxEvent e : outbox.lockNextBatch(100)) {
            kafka.send("orders", e.aggregateId, e.payload).join();   // wait for broker ack
            e.publishedAt = Instant.now();
        }
    }
}
```

If the relay crashes after sending but before marking a row published, the event is sent again, which is why consumers deduplicate by event ID.

## Defend it

> "Order, payment and inventory are separate services, so I'd use an orchestrated saga: create the order as pending, charge, reserve stock, confirm, with compensations (refund, cancel) if a step fails. Each service publishes its events through a transactional outbox, so a database change and its event can't diverge, and every consumer is idempotent because delivery is at-least-once. I'd avoid 2PC across services because of blocking and coordinator failure."

## Common mistakes

- Dual writes to the database and Kafka.
- Sagas without idempotent steps and compensations.
- Expecting saga isolation (intermediate states are visible).
- Reaching for 2PC across microservices.

---

**Next: [Lesson 27, Idempotency and delivery semantics](27-idempotency.md)**
