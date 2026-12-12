# Lesson 4: CAP and PACELC

> ← [Lesson 3, Back-of-the-envelope estimation](03-estimation.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 5, Consistency models](05-consistency-models.md) →

## Why it matters

Every replicated store makes a choice about what happens when replicas can't talk to each other, and about the price of keeping them in sync when they can. You need to explain that choice for each piece of data.

## The concept

**CAP:** during a **network partition**, a distributed system must choose between:
- **Consistency (C):** every read sees the latest write (linearizability). Nodes that can't confirm they're current refuse to answer.
- **Availability (A):** every request to a non-failed node gets a non-error response, possibly stale.

Partition tolerance is not optional. Networks fail, and from one node's point of view "the other node is dead" and "the link is down" look identical. So the real choice is **CP or AP**, and only for the duration of a partition.

```mermaid
flowchart LR
    subgraph Majority["Majority side"]
        N1["Node 1"]
        N2["Node 2"]
        N3["Node 3"]
    end
    subgraph Minority["Minority side"]
        N4["Node 4"]
        N5["Node 5"]
    end
    Majority -.-x|"partition"| Minority
```

- **CP:** nodes 1 to 3 keep serving (they hold a quorum), nodes 4 and 5 reject requests. Used by etcd, ZooKeeper, Spanner, and databases with quorum writes.
- **AP:** all five nodes keep serving. Both sides may accept writes and diverge, then reconcile after the partition heals. Used by Cassandra and DynamoDB (default reads), and by DNS.

**PACELC** adds the normal case: **if Partition, choose A or C; Else, choose Latency or Consistency.** Even with a healthy network, strong consistency means waiting for replicas or a quorum to acknowledge, which costs latency, especially across regions. This is the trade-off you feel every day.

| System | PACELC |
|---|---|
| Cassandra, DynamoDB (defaults) | PA/EL: available and low latency, eventually consistent |
| Spanner | PC/EC: consistent everywhere, pays latency |
| Postgres primary with sync replica | PC/EC for writes |
| Postgres with async read replicas | Reads from replicas are effectively EL |

## The choice is per operation

- Payments, inventory decrements, seat booking, unique usernames, leader election: **CP**. Stale or conflicting data causes real damage.
- Feeds, likes, view counts, product catalogue, presence: **AP**. Being up matters more than being current.

Many stores let you choose per request: DynamoDB `ConsistentRead`, Cassandra consistency levels (`ONE`, `QUORUM`, `ALL`).

## Defend it

> "During a partition, booking must be CP: the minority side rejects reservations rather than risk double-selling. Browsing can be AP and served from caches. In normal operation the trade-off is latency versus consistency: quorum writes for bookings add a few milliseconds within a region, which is fine, but I wouldn't make them cross-region synchronous."

## Common mistakes

- "We pick two of three." P is mandatory; the choice is C or A during a partition.
- Confusing CAP's C (linearizability) with ACID's C (constraints hold).
- Calling a single-node database "CA". It just isn't distributed.
- Labelling a whole system CP or AP instead of each operation.
- Thinking CP means low availability. The majority side keeps working.

## Check yourself

<details>
<summary>1. A 5-node CP cluster splits 3 and 2. What do clients on each side see?</summary>

Clients connected to the 3-node side read and write normally because that side holds a majority. Clients on the 2-node side get errors or timeouts for operations that need a quorum, until the partition heals or they are routed to the majority side.
</details>

<details>
<summary>2. Why is PACELC more relevant day to day than CAP?</summary>

Partitions are rare, but every strongly consistent write pays the latency of waiting for replicas, all the time. PACELC captures that ongoing latency versus consistency trade-off.
</details>

<details>
<summary>3. Can a system need both strong consistency and 99.99% availability?</summary>

Yes. With replicas across three AZs, quorum writes and automatic leader election, the moments when the minority side rejects requests are rare and last seconds, which fits a four-nines budget. The real cost is write latency.
</details>

---

**Next: [Lesson 5, Consistency models](05-consistency-models.md)**
