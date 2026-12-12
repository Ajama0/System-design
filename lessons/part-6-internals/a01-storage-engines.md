# A1: Storage engines: B-trees vs LSM trees

> ← [Lesson 34, The HLD checklist and the pushback bank](../part-5-putting-it-together/34-checklist-and-pushbacks.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A2, Transactions, isolation levels and MVCC](a02-transactions-and-mvcc.md) →

## Why interviewers ask

"Why is Cassandra good at writes?" and "why are Postgres writes slower under heavy load?" both come down to the storage engine.

## B-trees (Postgres, MySQL InnoDB, most relational databases)

- Data and indexes are stored in fixed-size **pages** (8 KB in Postgres, 16 KB in InnoDB) organised as a balanced tree.
- A write finds the right page and **updates it in place** (or, in Postgres, writes a new row version into a page).
- Every change is first appended to the **write-ahead log (WAL)** and fsynced, so a crash can be recovered by replaying the log. Dirty pages are flushed to disk later at **checkpoints**.
- Reads are fast and predictable: O(log n) page reads, usually just a few, mostly from memory.
- Writes cause **random I/O** (pages scattered across the disk) and **page splits** as data grows.

## LSM trees (Cassandra, RocksDB, ScyllaDB, LevelDB, HBase)

```mermaid
flowchart LR
    W["Write"] --> WAL["Commit log<br/>(append)"]
    W --> MT["Memtable<br/>(sorted, in memory)"]
    MT -->|"flush when full"| L0["SSTable L0<br/>(immutable, sorted)"]
    L0 -->|"compaction"| L1["SSTables L1"]
    L1 -->|"compaction"| L2["SSTables L2 ..."]
    R["Read"] --> MT
    R --> BF["Bloom filters"] --> L0
```

- A write appends to a commit log and inserts into an in-memory sorted **memtable**. That's it: **sequential I/O only**, which is why writes are very fast.
- When the memtable is full it's flushed as an immutable, sorted file (**SSTable**).
- Background **compaction** merges SSTables, discarding overwritten and deleted values (deletes are written as **tombstones**).
- A read may check the memtable plus several SSTables. **Bloom filters** skip SSTables that definitely don't contain the key, and sparse indexes find the right block.

## The amplification trade-off

| | B-tree | LSM tree |
|---|---|---|
| Write amplification | High (page rewrites, WAL, full-page writes) | Moderate (rewritten during compaction) |
| Write throughput | Good | Excellent |
| Read latency | Low, predictable | Higher, more variable (multiple files) |
| Space | Fragmentation, page slack | Better compression, but temporary space during compaction |
| Range scans | Excellent | Good |
| Gotchas | Page splits, vacuum (Postgres) | Compaction stalls, tombstone build-up, read amplification |

## What it means for your design

- **Write-heavy, append-mostly data** (messages, events, metrics, IoT): LSM-based stores shine.
- **Read-heavy, transactional, relational data:** B-tree stores.
- Lots of deletes in Cassandra cause tombstone build-up and slow reads, so model data with TTLs or time-bucketed partitions instead of frequent deletes.

## Defend it

> "Message writes are append-only at very high volume, so an LSM-based store like Cassandra suits them: writes are sequential appends to a commit log and memtable, and compaction happens in the background. The trade-off is less predictable read latency, which is fine because we read a conversation's recent messages from one partition."

## Check yourself

<details>
<summary>Why are deletes expensive in an LSM tree?</summary>

SSTables are immutable, so a delete is written as a tombstone. Reads must skip tombstones until compaction removes them, and compaction can't drop a tombstone until it's sure no older copy of the value exists on any replica. Many deletes mean slow reads and heavy compaction.
</details>

---

**Next: [A2, Transactions, isolation levels and MVCC](a02-transactions-and-mvcc.md)**
