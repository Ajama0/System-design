# A5: Quorums and leaderless replication

> ← [A4, Consensus and Raft](a04-consensus-and-raft.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A6, Consistent hashing and rebalancing](a06-consistent-hashing.md) →

## Why interviewers ask

Cassandra and DynamoDB-style systems use quorums instead of a single leader. "What does QUORUM mean, and is it strongly consistent?" is a common follow-up.

## N, W and R

- **N:** number of replicas for each key (e.g. 3).
- **W:** replicas that must acknowledge a write.
- **R:** replicas that must respond to a read.

If **R + W > N**, every read set overlaps every write set, so at least one replica in a read has the latest acknowledged write. With N = 3, W = 2 and R = 2, you tolerate one replica being down for both reads and writes.

| Setting | Behaviour |
|---|---|
| W = N, R = 1 | Fast reads, writes fail if any replica is down |
| W = 1, R = N | Fast writes, slow and fragile reads |
| W = R = majority | Balanced, the usual choice |
| W = 1, R = 1 | Fast and available, eventually consistent |

## Keeping replicas in sync without a leader

- **Read repair:** a read that sees replicas disagree returns the newest value and updates the stale ones.
- **Anti-entropy:** background comparison using **Merkle trees** (hash trees over key ranges), so only differing ranges are transferred.
- **Hinted handoff:** if a replica is down, another node stores the write with a "hint" and forwards it when the replica returns.
- **Sloppy quorum:** during failures, writes count acknowledgements from nodes outside the key's usual replica set. Better availability, but R + W > N no longer guarantees overlap.

## Is R + W > N strongly consistent?

Not fully. Edge cases break linearizability: concurrent writes resolved by last-write-wins with skewed clocks, sloppy quorums, a write that succeeded on fewer than W replicas (reported as failed but still visible later), and read repair races. It gives a strong *probability* of reading recent data, not a linearizability guarantee. For true linearizability you need consensus (lightweight transactions in Cassandra use Paxos).

## What it means for your design

- Tune consistency per query: `QUORUM` for important reads and writes, `ONE` for best-effort ones.
- Use `LOCAL_QUORUM` in multi-region Cassandra so requests don't wait on other regions.
- Concurrent writes to the same key need a resolution strategy (see A10).

## Going deeper

### A write and a read, step by step (N = 3, W = 2, R = 2)

```mermaid
sequenceDiagram
    participant C as Client
    participant Co as Coordinator node
    participant A as Replica A
    participant B as Replica B
    participant D as Replica C (slow)
    C->>Co: write k = v2 (timestamp t2)
    Co->>A: write
    Co->>B: write
    Co->>D: write
    A-->>Co: ack
    B-->>Co: ack
    Co-->>C: success (2 of 3)
    Note over D: still has v1
    C->>Co: read k
    Co->>B: read
    Co->>D: read
    B-->>Co: v2 (t2)
    D-->>Co: v1 (t1)
    Co-->>C: v2 (newest)
    Co->>D: read repair: write v2
```

- Any node can coordinate; it forwards to the N replicas that own the key on the ring.
- The write succeeds once W replicas acknowledge; the read waits for R and returns the newest version.
- Overlap (R + W > N) means at least one of the R replicas has the latest acknowledged write.

### Consistency levels in Cassandra

| Level | Meaning |
|---|---|
| `ONE`, `TWO`, `THREE` | That many replicas |
| `QUORUM` | Majority of all replicas across datacentres |
| `LOCAL_QUORUM` | Majority within the local datacentre (common in multi-region) |
| `EACH_QUORUM` | Majority in every datacentre (writes) |
| `ALL` | Every replica: no tolerance for failures |
| `LOCAL_ONE` | One replica in the local datacentre |
| `SERIAL` / `LOCAL_SERIAL` | Lightweight transactions (Paxos) for compare-and-set |

`LOCAL_QUORUM` reads and writes give quorum overlap within a region without waiting on other regions.

### Conflict resolution

Concurrent writes to the same key on different replicas must be resolved:
- **Last-write-wins (Cassandra's default):** per-cell timestamps; the highest wins. Simple, but concurrent updates are silently lost and clock skew can pick the "wrong" winner.
- **Version vectors (Dynamo, Riak):** detect concurrency and keep **siblings** for the application to merge.
- **CRDTs:** merge automatically and correctly for supported types ([A10](a10-crdts.md)).
- **Lightweight transactions (Paxos):** `INSERT ... IF NOT EXISTS`, `UPDATE ... IF col = x` for linearizable compare-and-set, at several round trips' cost.

### Repair mechanisms compared

| Mechanism | When | What it fixes |
|---|---|---|
| Hinted handoff | During a replica's short outage | Writes it missed while down (within a hint window) |
| Read repair | On reads that see disagreement | Keys that are read |
| Anti-entropy repair (Merkle trees) | Scheduled (`nodetool repair`) | Everything, including rarely read keys |

Run regular full repairs, especially before tombstones expire (`gc_grace_seconds`): a replica that missed a delete and wasn't repaired in time can **resurrect** deleted data ("zombie" data).

### Sloppy quorums

If too few of a key's home replicas are reachable, a sloppy quorum accepts writes on other nodes (with hints) to stay available. Durability is preserved, but the R + W > N overlap no longer holds until hints are handed back, so reads may miss the latest write.

### Where leaderless fits

- **Good:** high write availability, multi-datacentre deployments, no failover events, simple key-based access at scale (messages, events, time-series, user activity).
- **Poor:** invariants needing linearizability (uniqueness, balances), complex queries, workloads with heavy concurrent updates to the same keys.

## The follow-up ladder

1. **"Is QUORUM consistency strong?"** → It ensures read sets overlap write sets, so you usually see the latest write, but concurrent writes with last-write-wins and sloppy quorums break linearizability.
2. **"How do replicas catch up after an outage?"** → Hinted handoff for short outages, read repair on reads, and scheduled Merkle-tree repairs for everything else.
3. **"What's the risk if repairs don't run?"** → Deleted data can resurrect once tombstones are purged on replicas that saw the delete but not on one that missed it.
4. **"How would you enforce unique usernames?"** → A lightweight transaction (`IF NOT EXISTS`), or keep that table in a strongly consistent store.

---

## Defend it

> "With replication factor 3 and LOCAL_QUORUM reads and writes, every read overlaps the latest acknowledged write in the region, and we tolerate one replica down. I wouldn't call it linearizable, because concurrent writes are resolved by timestamp, so for a uniqueness constraint like usernames I'd use a lightweight transaction or keep that in Postgres."

---

## Check yourself

<details>
<summary>1. With N = 3, which (W, R) combinations guarantee overlap, and which is usually chosen?</summary>

Any with R + W > 3: (2, 2), (3, 1), (1, 3). (2, 2) is the usual balance: both reads and writes tolerate one replica down.
</details>

<details>
<summary>2. How can deleted data come back in Cassandra?</summary>

If a replica missed a delete and repairs didn't run before the tombstone's grace period expired, other replicas purge the tombstone during compaction, and the old value on the out-of-date replica spreads back via repair or reads.
</details>

<details>
<summary>3. Why use LOCAL_QUORUM in a multi-region cluster?</summary>

It gives quorum overlap within the local region without waiting for cross-region replicas, keeping latency low while other regions receive the writes asynchronously.
</details>

---

## Recap

- Leaderless stores write to N replicas and wait for W, read from R; R + W > N gives overlap.
- Conflicts resolve by last-write-wins, version vectors with siblings, CRDTs, or Paxos-based lightweight transactions.
- Hinted handoff, read repair and scheduled Merkle-tree repair keep replicas converged; repairs prevent zombie data.
- Great for available, write-heavy, key-based workloads; not for linearizable invariants.

---

**Next: [A6, Consistent hashing and rebalancing](a06-consistent-hashing.md)**
