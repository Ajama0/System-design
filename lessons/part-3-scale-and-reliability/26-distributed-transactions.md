# Lesson 26: Transactions across services: 2PC, sagas and the outbox

> ← [Lesson 25, Concurrency control and contention](25-concurrency-control.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 27, Idempotency and delivery semantics](27-idempotency.md) →

## What you'll learn

- Why multi-service operations lose atomicity, and the failure cases you must design for
- Two-phase commit: how it works, why it blocks, and where it's still used
- Sagas: orchestration versus choreography, compensations, and the isolation problems sagas create
- The dual-write problem and its fixes: transactional outbox, CDC, and the listen-to-yourself pattern
- How to design idempotent, retryable steps and handle "unknown" outcomes

---

## Why it matters

Inside one database, `BEGIN ... COMMIT` gives you all-or-nothing. As soon as a business operation spans services or stores (create the order, charge the card, reserve stock, send a confirmation), that guarantee is gone. Every step can succeed or fail independently, the network can fail after a step succeeds, and the process can crash halfway.

"Place an order across order, payment and inventory services" is a classic senior question. Interviewers want to hear why distributed transactions are hard, why 2PC is usually avoided, how sagas and compensations work, and how events are published reliably.

---

## The concept

### What goes wrong without a plan

```text
1. Order service: create order        ✓
2. Payment service: charge card       ✓
3. Inventory service: reserve stock   ✗ out of stock
→ The customer was charged for an order that can't be fulfilled.
```

And subtler cases:
- Step 2 times out: did the charge happen or not? (**unknown outcome**)
- The order service commits, then crashes before telling anyone (**dual write**).
- A retry of step 2 charges twice (**non-idempotent step**).

### Two-phase commit (2PC)

A coordinator makes several participants commit atomically:

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Participant A
    participant B as Participant B
    C->>A: PREPARE
    C->>B: PREPARE
    A-->>C: YES (locks held, ready to commit)
    B-->>C: YES (locks held, ready to commit)
    C->>C: write COMMIT decision to log
    C->>A: COMMIT
    C->>B: COMMIT
```

- **Phase 1 (prepare):** each participant does the work, makes it durable, holds its locks, and votes yes or no.
- **Phase 2 (commit/abort):** if all vote yes, the coordinator logs "commit" and tells everyone; otherwise abort.

**Why it's usually avoided across microservices:**
- **Blocking:** a participant that voted yes must hold its locks until it hears the decision. If the coordinator crashes after prepare, participants are stuck ("in doubt") until it recovers.
- **Availability:** the operation needs every participant up at once; availability multiplies down.
- **Latency:** two round trips plus durable logging on every participant.
- **Coupling and support:** every participant must support the protocol (XA); many modern stores and brokers don't, and HTTP services certainly don't.

Where it's fine: within one database system across shards or partitions (distributed SQL uses consensus-replicated 2PC internally), and between XA-capable resources in a single, tightly managed application. Kafka's transactions use a similar internal protocol for atomic writes across partitions.

### Sagas

A saga splits the operation into a sequence of **local transactions**, each in one service. Each step publishes an event or replies to a command that triggers the next. If a step fails, the saga runs **compensating transactions** for the steps already completed, in reverse order.

```mermaid
flowchart LR
    O["1. Create order<br/>(PENDING)"] --> P["2. Authorise payment"]
    P --> S["3. Reserve stock"]
    S --> C["4. Confirm order"]
    S -.->|"fails"| RP["Compensate 2:<br/>void authorisation"]
    RP -.-> CO["Compensate 1:<br/>cancel order"]
```

**Compensations are semantic, not rollbacks:** you can't un-send an email or un-charge a card, but you can send a correction or issue a refund. Design each step with its compensation:

| Step | Compensation |
|---|---|
| Create order (PENDING) | Mark order CANCELLED |
| Authorise payment | Void the authorisation (or refund if captured) |
| Reserve stock | Release the reservation |
| Send confirmation email | Send a cancellation email |

**Ordering steps to reduce compensation pain:**
- Put steps that are **likely to fail** or **easy to undo** early (reserve stock before charging).
- Put steps that **can't be undone** last (shipping, sending to a third party). After the "point of no return" (the **pivot** step), the saga only moves forward, retrying until success.
- Prefer **authorise then capture** for payments: an authorisation is cheaply voided; a capture needs a refund.

### Orchestration vs choreography

**Choreography:** each service listens for events and reacts.

```text
OrderCreated → Payment service authorises → PaymentAuthorised → Inventory reserves → StockReserved → Order service confirms
```

- Loosely coupled, no central component.
- The flow is implicit, spread across services: hard to see, change and debug; risk of cyclic dependencies; compensation logic is scattered.

**Orchestration:** a saga orchestrator (a service, or a workflow engine like Temporal, Camunda, AWS Step Functions) sends commands to each service and tracks state.

```text
Orchestrator: ReserveStock → wait → AuthorisePayment → wait → ConfirmOrder
On failure:   ReleaseStock / VoidPayment / CancelOrder
```

- The flow is explicit and in one place; easy to add timeouts, retries and compensations; a clear audit trail.
- The orchestrator is a component to run and keep highly available; risk of putting too much business logic in it.

**Senior default:** choreography for simple, short flows with few steps; orchestration for anything with more than three or four steps, timeouts, or complex compensation. Workflow engines are attractive because they persist state durably and resume after crashes.

### Sagas lack isolation

A saga's intermediate states are **visible** to other requests: an order can be "paid but not yet confirmed", stock can be "reserved" for an order that will be cancelled. Anomalies to design for:

- **Dirty reads:** another process reads an intermediate value that will be compensated.
- **Lost updates:** a compensation overwrites a change made by another saga in between.

Countermeasures:
- **Semantic locks:** status fields like `PENDING`, `RESERVED` that other operations respect ("can't ship a pending order").
- **Commutative updates:** design changes so order doesn't matter (`available = available + 1`).
- **Re-reading values** before acting, and version checks.
- **Designing the UI around pending states** ("Order received, confirming payment").

### The dual-write problem

A service must change its database **and** publish an event. Two separate writes can't be atomic:

| Order | Failure | Result |
|---|---|---|
| DB commit, then publish | Crash or broker down after commit | Event lost: downstream never knows |
| Publish, then DB commit | Commit fails after publish | Phantom event for something that didn't happen |

### The transactional outbox

Write the event into an **outbox table in the same database transaction** as the business change. A separate relay reads the outbox and publishes to the broker, marking rows as sent.

```mermaid
flowchart LR
    S["Order service"] -->|"one local transaction"| DB[("orders + outbox")]
    R["Relay<br/>(poller or CDC)"] --> DB
    R -->|"publish, retry until acked"| K["Kafka"]
    K --> C1["Payment service<br/>(idempotent)"]
    K --> C2["Inventory service<br/>(idempotent)"]
```

- Either both the order and its event are committed, or neither.
- The relay retries until the broker acknowledges, so delivery is **at least once**; consumers deduplicate by event ID.
- **Relay options:** a poller (`SELECT ... FOR UPDATE SKIP LOCKED` on unsent rows), or **CDC** (Debezium reading the outbox table from the WAL, which preserves commit order and avoids polling).
- Ordering: publish with the aggregate ID as the Kafka key so events for one order stay ordered.
- Clean up sent rows (or partition the outbox by time and drop old partitions).

**Alternatives:**
- **CDC on the business tables directly:** no outbox table, but you publish database-shaped changes rather than designed events.
- **Listen to yourself:** publish the event first, and have the service update its own database by consuming its own event. Works, but the service's own reads are eventually consistent.
- **Event sourcing:** the event log is the source of truth, so there's no dual write by construction.

### Designing steps that survive retries

Every saga step and compensation will be **retried** (timeouts, crashes, redelivery), so each must be:
- **Idempotent:** keyed by saga ID and step, with deduplication.
- **Retryable** with backoff, distinguishing transient from permanent failures.
- **Able to handle unknown outcomes:** if "authorise payment" times out, don't assume failure. Query the payment provider by idempotency key, or wait for its webhook, before deciding to compensate.
- **Able to handle out-of-order and late messages:** a "payment authorised" arriving after the saga already timed out and compensated must be handled (void it).

---

## Worked example: place an order

**Services:** Order, Inventory, Payment, Shipping. Orchestrated with a workflow engine (or an orchestrator service persisting saga state).

1. Order service creates order `PENDING` and starts the saga (outbox event `OrderCreated`).
2. Orchestrator → Inventory: `ReserveStock(orderId, items)`. Inventory uses a conditional update; replies `Reserved` or `OutOfStock`.
   - `OutOfStock` → compensate: cancel order. Done.
3. Orchestrator → Payment: `AuthorisePayment(orderId, amount, idempotencyKey = orderId)`.
   - Declined → compensate: release stock, cancel order.
   - Timeout → query the PSP by idempotency key; if still unknown, wait for the webhook up to a deadline, then void defensively.
4. Orchestrator → Order: `ConfirmOrder`. Order becomes `CONFIRMED` (outbox → `OrderConfirmed`). **Pivot:** from here we only move forward.
5. Orchestrator → Payment: `Capture`; Shipping: `CreateShipment`. Retried until success; failures alert humans rather than compensating.

Each service publishes via the outbox and deduplicates incoming commands by `(orderId, step)`. The UI shows "Confirming your order" during steps 2 to 4, which usually take under a second.

---

## Trade-offs

| Approach | Gain | Cost |
|---|---|---|
| 2PC | Atomicity, isolation | Blocking, availability, latency, limited support |
| Saga (choreography) | Loose coupling, no central component | Implicit flow, scattered compensation, hard debugging |
| Saga (orchestration) | Explicit flow, easy timeouts and compensations | Orchestrator to operate; risk of centralised logic |
| Outbox (poller) | Simple, atomic with business data | Polling load, relay to run |
| Outbox (CDC) | Commit-ordered, no polling | Debezium/Kafka Connect infrastructure |
| Event sourcing | No dual writes, full history | Complex modelling, projections, schema evolution |

---

## In Spring Boot

**Outbox write in the same transaction:**

```java
@Entity
@Table(name = "outbox")
class OutboxEvent {
    @Id UUID id = UUID.randomUUID();      // the event ID consumers deduplicate on
    String aggregateType;
    String aggregateId;                   // Kafka key: keeps one order's events ordered
    String type;
    @JdbcTypeCode(SqlTypes.JSON) @Column(columnDefinition = "jsonb") String payload;
    Instant createdAt = Instant.now();
    Instant publishedAt;
}

@Service
class OrderService {
    @Transactional
    public Order place(PlaceOrder cmd) {
        Order order = orders.save(Order.pending(cmd));
        outbox.save(OutboxEvent.of("Order", order.getId().toString(), "OrderCreated", toJson(order)));
        return order;                     // both rows commit together, or neither does
    }
}
```

**Polling relay (several instances can run safely):**

```java
@Component
class OutboxRelay {
    @Scheduled(fixedDelay = 200)
    @Transactional
    public void publishBatch() {
        List<OutboxEvent> batch = outbox.lockUnpublished(100);   // FOR UPDATE SKIP LOCKED, ordered by created_at
        for (OutboxEvent e : batch) {
            kafka.send("orders", e.aggregateId, e.payload)
                 .get(5, TimeUnit.SECONDS);                       // wait for the broker's ack
            e.publishedAt = Instant.now();
        }
    }
}
```

(`get()` throws checked exceptions; wrap or declare them in real code. If the relay crashes after sending but before committing, the batch is re-sent, which is why consumers deduplicate.)

**Idempotent saga step on the consumer side:**

```java
@KafkaListener(topics = "inventory-commands")
@Transactional
public void on(ReserveStock cmd) {
    if (!processedCommands.markIfNew(cmd.sagaId(), "RESERVE")) return;   // duplicate: already handled
    boolean ok = inventory.reserve(cmd.items());                        // conditional updates
    outbox.save(OutboxEvent.of("Saga", cmd.sagaId(), ok ? "StockReserved" : "OutOfStock", toJson(cmd)));
}
```

---

## Failure modes

| Failure | Cause | Mitigation |
|---|---|---|
| Lost events | Dual write | Outbox or CDC |
| Double charges | Non-idempotent retries | Idempotency keys to the PSP; dedupe per step |
| Saga stuck halfway | Orchestrator crash, lost message | Durable saga state; timeouts per step; workflow engine |
| Wrong compensation on timeout | Treating "unknown" as "failed" | Query outcome by key; wait for webhooks; defensive void |
| Compensation fails | Downstream down | Retry compensations until success; alert; manual queue |
| Users see weird intermediate states | No isolation in sagas | Semantic locks (pending states), UI design |
| Relay lag | Outbox grows | Monitor outbox age; scale relay; CDC |

---

## At scale: what changes

- Workflow engines (Temporal, Step Functions) replace hand-built orchestrators, giving durable state, timers and retries as infrastructure.
- CDC-based outboxes become standard platform tooling.
- Reconciliation jobs (comparing order, payment and inventory records) catch the cases sagas miss.
- Observability needs saga-level tracing: one trace or correlation ID across every step and service.

---

## The follow-up ladder

1. **"How do you place an order across three services atomically?"** → I don't; I use a saga of local transactions with compensations.
2. **"Why not 2PC?"** → Participants hold locks while waiting for the coordinator, a coordinator crash leaves them blocked, every service must be up at once, and most of our stores and HTTP services don't support it.
3. **"How does each service publish its event reliably?"** → A transactional outbox: the event is written in the same transaction as the change, and a relay publishes it at least once.
4. **"The payment step times out. Do you compensate?"** → Not blindly: the outcome is unknown, so we query the PSP by idempotency key or wait for its webhook, and only void if it was authorised and we've decided to abort.
5. **"What do users see in the meantime?"** → A pending order; other operations respect that status (it can't ship), which is our substitute for isolation.

---

## Defend it

> "Order, payment and inventory are separate services, so I'd use an orchestrated saga: create the order as pending, reserve stock, authorise payment, then confirm, with compensations (release stock, void authorisation, cancel order) if a step fails before the pivot, and forward-only retries after it. Each service publishes through a transactional outbox so a database change and its event can't diverge, every step is idempotent because delivery is at least once, and a payment timeout is treated as unknown and resolved by querying the provider, not by guessing. I'd avoid 2PC because of blocking and coordinator failure."

---

## Common mistakes

- Dual writes to the database and the broker.
- Sagas with non-idempotent steps or no compensations.
- Treating timeouts as failures.
- Expecting isolation from sagas.
- Choreography for long, complex flows nobody can see end to end.
- Putting irreversible steps early.

---

## Check yourself

<details>
<summary>1. Why does 2PC block, and when does that hurt most?</summary>

After voting yes, a participant must hold its locks until it learns the decision. If the coordinator fails at that moment, participants stay blocked, holding locks that stall other transactions, until it recovers.
</details>

<details>
<summary>2. What's a compensating transaction, and why isn't it a rollback?</summary>

It's a new action that semantically undoes an earlier committed step (refund, release, cancel). The original step's effects were committed and possibly seen by others, so you can't erase them, only counteract them.
</details>

<details>
<summary>3. Explain the dual-write problem with one example.</summary>

A service commits an order then tries to publish `OrderCreated`; it crashes in between. The order exists but no downstream service ever hears about it. The outbox writes the event in the same transaction, so both happen or neither does.
</details>

<details>
<summary>4. Why should "reserve stock" usually come before "charge payment" in the saga?</summary>

Stock reservation is more likely to fail and cheaper to undo. Failing before charging avoids refunds. Irreversible or expensive steps go last.
</details>

<details>
<summary>5. When would you choose choreography over orchestration?</summary>

For short, simple flows with few steps and little compensation logic, where loose coupling matters more than central visibility. For longer flows with timeouts and compensation, orchestration is clearer.
</details>

<details>
<summary>6. The outbox relay publishes an event, then crashes before marking it sent. What happens?</summary>

The event is published again after restart. That's expected with at-least-once delivery; consumers deduplicate by event ID.
</details>

---

## Recap

- Multi-service operations lose atomicity; design for partial failure, unknown outcomes and retries.
- 2PC gives atomicity but blocks and couples; avoid it across services.
- Sagas: local transactions plus compensations; risky and irreversible steps ordered carefully around a pivot.
- Orchestration for complex flows, choreography for simple ones; sagas need semantic locks for isolation.
- The outbox (or CDC) solves dual writes; consumers must be idempotent.

---

**Next: [Lesson 27, Idempotency and delivery semantics](27-idempotency.md)**
