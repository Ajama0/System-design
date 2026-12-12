# Lesson 25: Concurrency control and contention

> ← [Lesson 24, Rate limiting](24-rate-limiting.md) · [Course index](../README.md) · [Part 3: Scale and Reliability Patterns](./README.md) · [Lesson 26, Transactions across services: 2PC, sagas and the outbox](26-distributed-transactions.md) →

## Why it matters

Locking is about **concurrent writes to the same data**, which is separate from replica consistency. Even an eventually consistent system can lose updates on its primary. High-contention problems (ticketing, inventory, counters) are interview favourites.

## The lost update

```
A reads stock = 1          B reads stock = 1
A writes stock = 0         B writes stock = 0     ← two sales, one item
```

## Options, lightest to heaviest

| Technique | How | Best for |
|---|---|---|
| **Atomic conditional update** | `UPDATE items SET stock = stock - 1 WHERE id = ? AND stock > 0` and check the row count | Counters, stock, seats. Usually the best answer |
| **Optimistic locking** | A `version` column; update only if the version is unchanged, otherwise retry | Low contention: edits to profiles, documents |
| **Pessimistic locking** | `SELECT ... FOR UPDATE` holds a row lock until commit | High contention where correctness matters; keep transactions tiny |
| **Unique constraints** | Let the database reject the second insert | "One booking per seat", "username taken" |
| **Remove the contention** | Redis `INCR`, sharded counters, batching, a single writer per key via Kafka | Very hot keys where slight staleness is fine |

Under high contention, optimistic locking turns into a retry storm, and pessimistic locks queue every request behind one row. The best designs reduce contention: reservations with expiry (hold a seat for 10 minutes), queues that serialise purchases for a hot item, or pre-split inventory.

## Distributed locks

Sometimes you need mutual exclusion across services (one instance runs a job). Options: database advisory locks, Redis `SET key token NX PX ttl`, or ZooKeeper/etcd leases.

The caveat seniors mention: a lock with a TTL can expire while the holder is paused (GC, network), so two holders can act at once. Protect the resource with a **fencing token**: an increasing number issued with each lock acquisition, which the resource checks and rejects if it's older than one it has seen. Where correctness matters, prefer a database constraint or a consensus-backed lock (etcd) over Redis.

## In Spring Boot

```java
// Atomic conditional update: no read-then-write race
@Modifying
@Query("update Inventory i set i.available = i.available - :qty where i.sku = :sku and i.available >= :qty")
int reserve(String sku, int qty);       // returns 0 if not enough stock

// Optimistic locking
@Entity
class Document {
    @Id Long id;
    @Version Long version;                // JPA adds "where version = ?" and throws on conflict
    String content;
}

// Pessimistic locking for a short critical section
@Lock(LockModeType.PESSIMISTIC_WRITE)
@QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "2000"))
@Query("select s from Seat s where s.id = :id")
Optional<Seat> lockSeat(long id);
```

## Defend it

> "Locking is about write contention, not replication. For stock I'd use a conditional UPDATE that decrements only if enough remains, which is atomic and lock-free from the app's point of view. Profile edits use optimistic locking because conflicts are rare. For a flash sale with extreme contention on one item, I'd put purchase requests on a queue keyed by item so one worker serialises them, and give users a reservation that expires."

## Common mistakes

- "Lock the database." Locks are row-level; table or database locks destroy throughput.
- Optimistic locking under heavy contention.
- Holding a pessimistic lock while calling another service.
- Trusting a Redis lock for correctness without fencing.

---

**Next: [Lesson 26, Transactions across services: 2PC, sagas and the outbox](26-distributed-transactions.md)**
