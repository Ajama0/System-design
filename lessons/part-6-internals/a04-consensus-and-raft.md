# A4: Consensus and Raft

> ← [A3, Replication internals and failover](a03-replication-internals.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A5, Quorums and leaderless replication](a05-quorums-and-leaderless.md) →

## Why interviewers ask

Leader election, distributed locks, configuration stores, Kafka's metadata (KRaft) and strongly consistent databases all rely on consensus. You should be able to explain how a cluster agrees despite failures.

## The problem

Several nodes must agree on a sequence of values (a replicated log) even if some crash and messages are delayed. The core rule is the **majority quorum**: with 2f + 1 nodes, the cluster tolerates f failures. That's why clusters have 3 or 5 nodes: 3 tolerate 1 failure, 5 tolerate 2. Adding a fourth node doesn't increase fault tolerance.

## Raft in three parts

**1. Leader election**
- Nodes are followers, candidates or the leader. Time is divided into numbered **terms**.
- The leader sends heartbeats. A follower that hears nothing for a randomised election timeout becomes a candidate, increments the term and asks for votes.
- A node votes for at most one candidate per term, and only for a candidate whose log is at least as up to date as its own.
- A candidate with a majority becomes leader. Randomised timeouts make split votes rare.

**2. Log replication**
- Clients send writes to the leader, which appends them to its log and sends them to followers.
- Once a **majority** has stored an entry, it's **committed**, and the leader applies it and replies to the client.
- Followers apply committed entries in the same order, so every node's state machine ends up identical.

**3. Safety**
- A committed entry is on a majority, and any new leader needs votes from a majority, so the two groups overlap: every new leader has every committed entry.
- A stale leader (from an older term) is rejected as soon as it sees a higher term.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: write x=5
    L->>F1: AppendEntries(term 3, x=5)
    L->>F2: AppendEntries(term 3, x=5)
    F1-->>L: ok
    Note over L: majority (leader + F1) has it: committed
    L-->>C: success
    F2-->>L: ok (late is fine)
```

## Where you see it

etcd (Kubernetes), Consul, ZooKeeper (ZAB, a similar protocol), Kafka KRaft (cluster metadata, replacing ZooKeeper), CockroachDB and TiDB (Raft per data range), Spanner (Paxos).

## What it means for your design

- Consensus is slow-ish (a majority round trip per write) and doesn't scale writes. Use it for **small, critical data**: leadership, locks, configuration, shard maps.
- A minority partition can't make progress, by design (CP).
- Spread nodes across three AZs so one AZ loss keeps a majority.

## Going deeper

### Why consensus is hard

- Messages can be delayed, reordered, duplicated or lost; nodes can crash and restart; clocks can't be trusted.
- The **FLP result** proves that no deterministic algorithm can guarantee consensus in a fully asynchronous system if even one node may crash. Practical protocols (Raft, Paxos) stay **safe** always and are **live** (make progress) when the network behaves reasonably, using timeouts and randomisation.

### Raft details that come up

**Terms and votes:**
- Each term has at most one leader. A node increments its term to start an election and votes for itself.
- A node grants at most one vote per term, and only to a candidate whose log is at least as up to date (higher last-entry term, or same term and at least as long).
- Any message with a higher term makes the receiver update its term and step down to follower.

**Log matching:**
- Each `AppendEntries` includes the index and term of the entry before the new ones; a follower rejects it if its log doesn't match there.
- The leader then backs up and resends earlier entries until the logs match, overwriting the follower's conflicting uncommitted entries. All logs converge to the leader's.

**Commit rule subtlety:** a leader only counts replicas for entries **from its own term** to decide commitment; earlier-term entries become committed indirectly once a current-term entry after them is committed. (This prevents a subtle case where an entry replicated to a majority could still be overwritten.)

**Linearizable reads:**
- Reading from a follower may be stale.
- Reading from the leader is only safe if it's still the leader: a deposed leader that doesn't know it yet could serve stale data.
- Solutions: **ReadIndex** (leader confirms leadership with a heartbeat round to a majority before serving the read) or **leader leases** (time-bounded leadership, relying on bounded clock drift). etcd offers linearizable reads (default) and faster serializable (possibly stale) reads.

**Membership changes:** adding or removing nodes safely uses joint consensus or one-node-at-a-time changes, so two disjoint majorities can never exist during the transition.

**Snapshots and log compaction:** the log can't grow forever; nodes snapshot their state machine and discard the log prefix. Slow or new followers receive the snapshot (`InstallSnapshot`) instead of the full log.

### Paxos, Multi-Paxos, ZAB

- **Paxos** solves consensus on a single value with proposers, acceptors and two phases (prepare/promise, accept/accepted). Correct but notoriously hard to understand and to extend to a log.
- **Multi-Paxos** runs Paxos for a sequence of values with a stable leader, effectively similar to Raft.
- **ZAB** (ZooKeeper Atomic Broadcast) is a leader-based protocol with similar guarantees.
- **Raft** was designed for understandability, with the same fault tolerance; most modern systems use it.

### Using consensus in designs

Consensus systems are for **coordination**, not bulk data:

| Use | Example |
|---|---|
| Leader election | Patroni (Postgres), Kafka controller (KRaft), schedulers |
| Distributed locks and leases | etcd leases, ZooKeeper ephemeral nodes (with fencing) |
| Configuration and service discovery | Kubernetes (etcd), Consul |
| Shard maps and metadata | Which node owns which shard |
| Strongly consistent data per range | CockroachDB, TiKV, Spanner (consensus per data range, many groups in parallel) |

Distributed SQL databases scale consensus by running **many Raft groups**, one per range of keys, so writes to different ranges proceed in parallel.

### Performance characteristics

- Every write needs a majority round trip and durable log writes: single-digit milliseconds within a region, tens to hundreds across regions.
- Throughput is limited by the leader; batching and pipelining help.
- Placing nodes across three AZs survives one AZ loss; across three regions survives a region loss at the cost of cross-region write latency.

## The follow-up ladder

1. **"How does etcd stay consistent?"** → Raft: the leader appends writes and commits them once a majority has them; any new leader must have every committed entry.
2. **"What happens if the leader is partitioned away?"** → The majority side elects a new leader with a higher term; the old leader can't commit anything without a majority and steps down when it sees the higher term.
3. **"Can a deposed leader serve a stale read?"** → It could if reads skipped a leadership check, so linearizable reads use ReadIndex or leases.
4. **"Why not store all your data in etcd?"** → Every write goes through one leader and a majority round trip, and the whole dataset is meant to fit in memory; it's for small coordination data.

---

## Defend it

> "The shard map and leader election live in etcd, which uses Raft: writes commit once a majority of the three nodes has them, and any new leader must have every committed entry. One AZ can fail and the cluster keeps working. I wouldn't put high-volume data in etcd; it's for small, critical coordination data."

## Check yourself

<details>
<summary>Why is a 4-node consensus cluster no more fault tolerant than a 3-node one?</summary>

A majority of 4 is 3, so it tolerates only 1 failure, the same as 3 nodes (majority 2). The extra node adds cost and slightly slower commits without adding tolerance. Odd sizes are used for that reason.
</details>

<details>
<summary>Why does Raft require a candidate's log to be at least as up to date as the voter's?</summary>

Committed entries are on a majority, and a candidate needs votes from a majority, so at least one voter has every committed entry. That voter refuses candidates with less complete logs, guaranteeing any elected leader has all committed entries.
</details>

<details>
<summary>How do distributed SQL databases get high write throughput from consensus?</summary>

They split data into many ranges, each its own Raft group with its own leader, so writes to different ranges are replicated in parallel across the cluster.
</details>

<details>
<summary>What does the FLP result mean in practice?</summary>

No consensus algorithm can guarantee progress in a fully asynchronous network with crash failures. Practical protocols always stay safe and rely on timeouts and randomisation to make progress when the network is reasonably behaved.
</details>

---

## Recap

- Consensus needs a majority quorum: 2f + 1 nodes tolerate f failures.
- Raft: terms, elections with up-to-date-log voting, log replication with matching checks, commit by majority (for current-term entries).
- Linearizable reads need a leadership check (ReadIndex or leases).
- Use consensus for coordination data, or shard it into many groups for databases.

---

**Next: [A5, Quorums and leaderless replication](a05-quorums-and-leaderless.md)**
