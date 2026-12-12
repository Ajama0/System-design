# Lesson 4: CAP and PACELC

> ← [Lesson 3, Back-of-the-envelope estimation](03-estimation.md) · [Course index](../README.md) · [Part 1: Foundations](./README.md) · [Lesson 5, Consistency models](05-consistency-models.md) →

## What you'll learn

- What a network partition really is, including the partial and "slow node" kinds
- What CAP actually says, why partition tolerance isn't optional, and what CP and AP systems do during a split
- PACELC: the latency versus consistency trade-off you pay every day, not just during failures
- How real databases expose these choices per request, and how to choose per operation
- The limits of CAP, so you don't overstate it

---

## Why it matters

Every replicated datastore makes a decision about what happens when its replicas can't agree, and about the price of keeping them in sync when they can. Interviewers use CAP to check whether you can reason about that decision for **each piece of data** in your design, instead of labelling the whole system with a buzzword.

The senior version of this answer is not "we chose AP". It's: "bookings are CP because double-selling is worse than a rejected request; browsing is AP and cached; and within a region the quorum write costs a few milliseconds, which is why I wouldn't make it synchronous across regions."

---

## The concept

### What a partition is

A **network partition** is when some nodes can't communicate with others. It's not exotic: a switch fails, a cable is cut, a cloud AZ link degrades, a firewall rule changes, a security group is misconfigured.

Partitions come in several shapes:

- **Full split:** nodes form two groups that can't talk at all.
- **Partial:** A can talk to B and C, but B can't talk to C.
- **Asymmetric:** A can send to B, but B's replies don't reach A.
- **Slow node:** a GC pause, an overloaded host or a congested link makes a node unresponsive for seconds. To its peers, it's indistinguishable from a partition.

The key insight: **a node can't tell "the other node is dead" from "the network to it is broken" from "it's just slow".** It only knows it hasn't heard back within a timeout.

### What CAP says

In a distributed system that replicates data, when a partition happens you must choose:

- **Consistency (C):** every read returns the most recent write or an error. Formally, *linearizability*: the system behaves as if there were a single copy of the data.
- **Availability (A):** every request received by a non-failed node gets a non-error response, without the guarantee that it reflects the latest write.

**Partition tolerance (P)** isn't a choice. Partitions will happen, so a distributed system must decide how to behave during them. "Giving up P" just means your system behaves unpredictably when the network fails. The real choice is **CP or AP, during a partition.**

### The two-node walkthrough

Two replicas of an account balance, London and Dublin, both at £100. The link between them breaks.

```mermaid
sequenceDiagram
    participant U1 as User (London)
    participant L as Replica London
    participant D as Replica Dublin
    participant U2 as User (Dublin)
    Note over L,D: Link between replicas is cut
    U1->>L: withdraw £100
    L-->>U1: OK (balance £0)
    U2->>D: read balance
    Note over D: Can't reach London.<br/>Answer £100 (AP) or refuse (CP)?
```

Dublin has exactly two options:
1. **Answer £100.** It's available, but the answer is stale. If it also accepts a withdrawal, the account has paid out £200 from £100, and someone must reconcile later. That's **AP**.
2. **Refuse** (error or timeout) until it can confirm it has the latest data. It's consistent but unavailable. That's **CP**.

There's no third option: the information Dublin needs is on the other side of a broken link.

### What CP systems do during a partition

CP systems are usually built on a **leader with a majority quorum** (Raft, Paxos, ZAB):

```mermaid
flowchart LR
    subgraph Majority["Majority side: keeps working"]
        N1["Node 1 (leader)"]
        N2["Node 2"]
        N3["Node 3"]
    end
    subgraph Minority["Minority side: rejects"]
        N4["Node 4"]
        N5["Node 5"]
    end
    Majority -.-x|"partition"| Minority
```

- The side with a majority (3 of 5) keeps a leader and serves reads and writes normally.
- The minority side (2 of 5) can't form a quorum, so it rejects writes and linearizable reads. Clients connected there see errors until they're routed to the majority or the partition heals.
- If the old leader is on the minority side, it steps down once it can't reach a majority, and the majority elects a new one.

So **CP doesn't mean "down"**. It means the minority side refuses. Examples: etcd, ZooKeeper, Consul, Spanner, CockroachDB, a Postgres primary with synchronous replication, Kafka with `acks=all` and `min.insync.replicas` (writes are refused if too few replicas are in sync).

### What AP systems do during a partition

- Every reachable node keeps accepting reads and often writes.
- Replicas on different sides **diverge**.
- When the partition heals, they **reconcile**: last-write-wins by timestamp, version vectors that keep conflicting versions, or CRDTs that merge automatically (see [A10](../part-6-internals/a10-crdts.md)).
- Mechanisms like **hinted handoff** (another node holds writes for an unreachable replica) and **read repair** (fix stale replicas during reads) speed convergence.

Examples: Cassandra and DynamoDB with default settings, Riak, DNS, CDNs, most caches. The original Amazon Dynamo paper famously chose AP for the shopping cart: being able to add to the cart mattered more than occasional anomalies (a deleted item reappearing after a merge).

### PACELC: the trade-off you pay every day

CAP only covers partitions, which are rare. **PACELC** adds the normal case:

```text
If there's a Partition:  choose Availability or Consistency
Else (normal operation): choose Latency or Consistency
```

Even with a perfect network, strong consistency means **waiting**: for a quorum of replicas to acknowledge a write, or for a read to check with the leader. Within one region that's a millisecond or two; across regions it's tens to hundreds of milliseconds per write. That's the trade-off you feel on every request.

| System | PACELC | What it means |
|---|---|---|
| Cassandra, DynamoDB (defaults) | PA/EL | Available and low latency; eventually consistent by default |
| Spanner, CockroachDB | PC/EC | Consistent always; pays latency (cross-region writes are slow) |
| MongoDB (majority writes and reads) | PC/EC | Consistent, waits for majorities |
| Postgres primary + async replicas | Writes PC; replica reads are effectively EL | Replica reads are fast but may be stale |
| Postgres primary + sync replica | PC/EC for writes | Each commit waits for the replica |

### Real systems are configurable

Most databases let you choose **per request**, which is how you implement per-operation decisions:

| System | Knob |
|---|---|
| DynamoDB | `ConsistentRead=true` for strongly consistent reads (more cost and latency) |
| Cassandra | Consistency level per query: `ONE`, `LOCAL_QUORUM`, `QUORUM`, `ALL` |
| MongoDB | `writeConcern` and `readConcern` per operation |
| Postgres | Read from the primary or a replica; `synchronous_commit` per transaction |
| Kafka | Producer `acks`, topic `min.insync.replicas` |

### Choosing per operation

| Operation | Choice | Why |
|---|---|---|
| Payment, balance changes | CP | Acting on stale data loses money |
| Seat or stock reservation | CP | Double-selling is worse than a retry |
| Unique username / email registration | CP | Two users can't own the same name |
| Leader election, distributed locks | CP | Two leaders cause corruption |
| Feed, timeline, recommendations | AP | Showing slightly old content is fine |
| Likes, views, counters | AP | Approximate and late is fine |
| Shopping cart (Dynamo style) | AP with merge | Never block "add to cart" |
| Product catalogue browsing | AP (cached) | Final price and stock are checked at checkout |

---

## Worked example: an e-commerce site across two regions

**Requirement:** customers in Europe and the US; checkout must never oversell; browsing must be fast and always up.

- **Catalogue and search:** AP. Replicated to both regions, served from local replicas, caches and the CDN. During a transatlantic partition, both regions keep serving slightly stale data.
- **Inventory reservation:** CP. Each SKU's stock has one home region (single writer). A reservation from the other region makes a cross-region call (~80 ms) or, during a partition, is rejected or queued as "pending confirmation".
- **Cart:** AP per region with merge on conflict, because blocking add-to-cart loses sales.
- **Orders and payments:** CP in the customer's home region with a synchronous replica in a second AZ.

This is the shape interviewers want: **different choices for different data, each justified by the cost of being wrong.**

---

## Trade-offs

| CP | AP |
|---|---|
| Correct, simple to reason about | Always responds, low latency |
| Minority side rejects during partitions | Stale reads, conflicting writes |
| Write latency for quorum or leader round trips | Conflict resolution and reconciliation logic |
| Needs leader election and fencing | Needs idempotent, mergeable operations |

---

## In Spring Boot

Per-query consistency with Spring Data Cassandra:

```java
public interface TimelineRepository extends CassandraRepository<TimelineEntry, TimelineKey> {

    @Consistency(DefaultConsistencyLevel.LOCAL_ONE)       // fast, possibly stale: fine for timelines
    List<TimelineEntry> findByUserId(UUID userId, Limit limit);
}

public interface UsernameRepository extends CassandraRepository<UsernameClaim, String> {

    @Consistency(DefaultConsistencyLevel.LOCAL_QUORUM)    // reads overlap the latest write in this region
    Optional<UsernameClaim> findByUsername(String username);
}
```

For true uniqueness in Cassandra you'd use a lightweight transaction (`INSERT ... IF NOT EXISTS`, which runs Paxos), or keep the uniqueness check in Postgres. Quorum reads alone don't make concurrent inserts linearizable.

---

## The limits of CAP

Seniors know CAP is a starting point, not the whole story:

- It only describes behaviour **during** a partition. PACELC covers the rest.
- Its definitions are strict: C is linearizability, A means *every* non-failed node answers. Real systems sit between: quorum reads, read-your-writes, causal consistency.
- It says nothing about latency, durability or partial failures (slow nodes).
- Many systems are neither pure CP nor pure AP; they're configurable per request.
- "CA" only describes a non-distributed system. A single Postgres node isn't "CA", it just isn't partitionable. Add replicas and you're choosing again.

---

## Failure modes

| Failure | What happens | Mitigation |
|---|---|---|
| Split brain in a CP system | Two leaders accept writes after a partition | Majority quorums, leader leases, fencing tokens |
| Unbounded divergence in an AP system | Long partition creates many conflicts | CRDTs or mergeable data, conflict monitoring, alerting on replication lag |
| Lost updates under last-write-wins | Clock skew picks the wrong winner | Version vectors, CRDTs, single-writer ownership |
| False "partition" from a GC pause | Leader is deposed; old leader resumes and writes | Fencing tokens; leaders check their lease before acting |
| Minority-side clients see errors | Expected CP behaviour | Client retries with backoff, route to healthy nodes, degrade gracefully |

---

## At scale: what changes

- **Multi-region** makes PACELC dominant: cross-region consensus costs tens to hundreds of milliseconds per write. Most designs keep strongly consistent data single-homed per region or per entity.
- **More replicas** don't improve CP availability beyond majority loss: 5 nodes tolerate 2 failures, 7 tolerate 3, but writes get slower.
- **Global products** use per-entity home regions (each user or account owns a region) to get CP locally without global consensus on every write.

---

## The follow-up ladder

1. **"Is your booking system CP or AP?"** → CP for reservations, AP for browsing.
2. **"What does the user see during a partition?"** → Clients on the minority side get a retryable error for reservations; browsing keeps working from replicas and cache.
3. **"Doesn't that hurt availability?"** → Partitions are rare and short, and the majority side keeps working, so it fits within 99.99%. The cost we pay every day is quorum write latency, a few milliseconds within the region.
4. **"Why not make reservations AP and reconcile later?"** → Reconciliation would mean cancelling someone's confirmed ticket. The cost of that is higher than an occasional retry, so the business case points to CP.

---

## Defend it

> "During a partition, reservations are CP: the minority side rejects them rather than risk selling a seat twice, while the majority side keeps working. Browsing is AP and served from replicas and caches. Day to day the real trade-off is PACELC's latency versus consistency: quorum writes inside a region add a millisecond or two, which is fine, but I wouldn't make reservations synchronous across regions. Each event's inventory has a single home region instead."

---

## Common mistakes

- "We pick two of three." P is mandatory; the choice is C or A during a partition.
- Confusing CAP's C (linearizability) with ACID's C (constraints hold).
- Calling a single node "CA".
- Labelling the whole system CP or AP instead of each operation.
- Thinking CP means low availability.
- Thinking quorum reads plus quorum writes give full linearizability in Dynamo-style stores (concurrent writes and last-write-wins still break it).
- Ignoring PACELC, which is the trade-off you pay on every request.

---

## Check yourself

<details>
<summary>1. A 5-node CP cluster splits 3 and 2. What do clients on each side see?</summary>

Clients on the 3-node side read and write normally because that side holds a majority. Clients on the 2-node side get errors or timeouts for quorum operations until the partition heals or they're routed to the majority.
</details>

<details>
<summary>2. Why is PACELC more relevant day to day than CAP?</summary>

Partitions are rare, but every strongly consistent operation pays the latency of waiting for replicas, all the time. PACELC captures that ongoing latency versus consistency trade-off.
</details>

<details>
<summary>3. Can a system need both strong consistency and 99.99% availability?</summary>

Yes. With replicas across three AZs, quorum writes and automatic leader election, the moments when the minority side rejects requests are rare and short, which fits a four-nines budget. The real cost is write latency.
</details>

<details>
<summary>4. A Postgres primary has two async read replicas. Is the system CP or AP?</summary>

It depends on the operation. Writes go to one primary, so they're consistent, and if the primary is cut off, writes stop (CP-like). Reads from replicas keep working during issues but may be stale (AP-like, EL in PACELC). That's why you describe it per operation.
</details>

<details>
<summary>5. A GC pause freezes a leader for 15 seconds. A new leader is elected. The old leader wakes up and tries to write. What prevents corruption?</summary>

The old leader's term or lease is outdated: in Raft, followers reject messages from an older term. For external resources (like storage written by the leader), fencing tokens let the resource reject writes carrying an older token.
</details>

<details>
<summary>6. Why did Dynamo choose AP for shopping carts, and what was the cost?</summary>

Being unable to add to the cart loses sales, so availability mattered more. The cost: during partitions, cart versions can diverge and are merged, so occasionally a deleted item reappears. The business judged that acceptable.
</details>

---

## Recap

- A partition is any failure to communicate, including slow nodes; nodes can't tell the difference.
- During a partition, choose: refuse (CP) or answer possibly stale (AP). P isn't optional.
- CP systems use majority quorums: the majority side works, the minority refuses.
- AP systems keep serving, diverge, and reconcile with LWW, version vectors or CRDTs.
- PACELC: even without partitions, strong consistency costs latency, which matters more day to day.
- Decide per operation, and use per-request consistency knobs to implement it.

---

**Next: [Lesson 5, Consistency models](05-consistency-models.md)**
