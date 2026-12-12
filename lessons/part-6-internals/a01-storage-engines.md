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

## Going deeper

### B-tree write path in detail (Postgres)

1. Find the target page via the index (usually cached in shared buffers).
2. Write the change to the WAL buffer; on commit, flush the WAL (group commit batches many transactions' flushes together).
3. Modify the page in memory (it becomes "dirty").
4. At a **checkpoint**, dirty pages are written to the data files.
5. The first change to a page after a checkpoint writes the **full page image** to the WAL (protection against torn pages), which is a major source of WAL volume and write amplification.

Indexes are separate B-trees: an insert into a table with five indexes updates six structures.

### LSM write and read paths in detail

**Write:** append to the commit log (sequential) → insert into the memtable (sorted, in memory) → acknowledge. When the memtable fills, it's frozen and flushed as an immutable **SSTable** (sorted string table) with a sparse index and a **Bloom filter**.

**Read for key K:**
1. Check the memtable (and any frozen memtables).
2. For each SSTable, newest first: check its Bloom filter. If "definitely not here", skip it. Otherwise use the sparse index to find the block, read it, and check.
3. The first version found (newest) wins; a tombstone means "deleted".

**Compaction** merges SSTables, keeping the newest version of each key and dropping overwritten values and expired tombstones.

| Compaction strategy | How | Good for | Cost |
|---|---|---|---|
| **Size-tiered** (STCS) | Merge SSTables of similar size | Write-heavy workloads | Reads may check many SSTables; needs lots of temporary disk space |
| **Leveled** (LCS) | Levels with non-overlapping key ranges, each ~10× bigger | Read-heavy, update-heavy workloads | More write amplification |
| **Time-window** (TWCS) | Compact within time windows, never across | Time-series with TTLs | Bad if data arrives out of time order |

### The three amplifications

- **Write amplification:** bytes written to disk ÷ bytes written by the application. B-trees: page rewrites, full-page images, index updates. LSMs: rewriting data during compaction (often 10× or more with leveled compaction).
- **Read amplification:** disk reads per logical read. B-trees: low and predictable. LSMs: potentially several SSTables, mitigated by Bloom filters and caching.
- **Space amplification:** disk used ÷ live data. B-trees: page slack, bloat (Postgres). LSMs: obsolete versions until compaction, temporary space during compaction.

You can't minimise all three; every engine picks a trade-off (the "RUM conjecture": read, update, memory/space).

### Where you meet each engine

| Engine | Examples |
|---|---|
| B-tree (heap + B-tree indexes) | Postgres, Oracle |
| B-tree (clustered index) | MySQL InnoDB, SQL Server |
| LSM | Cassandra, ScyllaDB, RocksDB (used inside CockroachDB, TiKV, Kafka Streams state stores, many others), HBase, Bigtable, LevelDB |
| Log-structured append-only | Kafka (pure log, no key lookups), Bitcask |
| Columnar | ClickHouse, Parquet files, warehouse engines (OLAP) |

### Clustered vs heap tables

- **InnoDB** stores rows inside the primary key's B-tree (clustered): primary key lookups are one traversal, but secondary indexes store the primary key, so a secondary lookup is two traversals. Random primary keys (UUIDv4) fragment the table itself.
- **Postgres** stores rows in an unordered heap; every index (including the primary key) points to heap locations. MVCC updates create new heap tuples, which is why HOT updates and vacuum matter.

## The follow-up ladder

1. **"Why is Cassandra fast at writes?"** → Writes are a sequential commit-log append plus an in-memory insert; no page is read or rewritten on the write path.
2. **"So why not use it for everything?"** → Reads may consult several SSTables, compaction competes for I/O, deletes create tombstones, and there are no joins or flexible queries.
3. **"How do reads stay fast?"** → Bloom filters skip SSTables that can't contain the key, sparse indexes find blocks, and caches hold hot data; leveled compaction bounds the number of files per read.
4. **"What would you pick for time-series with TTLs?"** → An LSM store with time-window compaction, so whole expired SSTables are dropped instead of accumulating tombstones.

---

## Defend it

> "Message writes are append-only at very high volume, so an LSM-based store like Cassandra suits them: writes are sequential appends to a commit log and memtable, and compaction happens in the background. The trade-off is less predictable read latency, which is fine because we read a conversation's recent messages from one partition."

## Check yourself

<details>
<summary>Why are deletes expensive in an LSM tree?</summary>

SSTables are immutable, so a delete is written as a tombstone. Reads must skip tombstones until compaction removes them, and compaction can't drop a tombstone until it's sure no older copy of the value exists on any replica. Many deletes mean slow reads and heavy compaction.
</details>

<details>
<summary>What does a Bloom filter do for an LSM read?</summary>

It tells the engine, cheaply and in memory, that a key is definitely not in an SSTable, so most SSTables can be skipped without disk reads. False positives cost one unnecessary read; there are no false negatives.
</details>

<details>
<summary>Why does leveled compaction increase write amplification but help reads?</summary>

It continuously rewrites data to keep each level's key ranges non-overlapping, which costs extra writes, but a read then checks at most one SSTable per level.
</details>

<details>
<summary>Why do random UUIDv4 primary keys hurt InnoDB more than Postgres?</summary>

InnoDB clusters rows by primary key, so random keys scatter inserts across the table itself (page splits, fragmentation). In Postgres only the primary key index suffers, since rows live in an unordered heap.
</details>

---

## Recap

- B-trees update pages in place (plus WAL), giving predictable reads; LSMs append and compact, giving fast writes.
- LSM reads use memtables, Bloom filters and sparse indexes; compaction strategy trades write, read and space amplification.
- Deletes in LSMs are tombstones; model time-series with TTLs and time-window compaction.
- Know clustered vs heap storage and why key choice matters for each.

---

**Next: [A2, Transactions, isolation levels and MVCC](a02-transactions-and-mvcc.md)**
