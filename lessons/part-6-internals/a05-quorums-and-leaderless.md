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

## Defend it

> "With replication factor 3 and LOCAL_QUORUM reads and writes, every read overlaps the latest acknowledged write in the region, and we tolerate one replica down. I wouldn't call it linearizable, because concurrent writes are resolved by timestamp, so for a uniqueness constraint like usernames I'd use a lightweight transaction or keep that in Postgres."

---

**Next: [A6, Consistent hashing and rebalancing](a06-consistent-hashing.md)**
