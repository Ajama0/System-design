# A3: Replication internals and failover

> ← [A2, Transactions, isolation levels and MVCC](a02-transactions-and-mvcc.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A4, Consensus and Raft](a04-consensus-and-raft.md) →

## Why interviewers ask

"What happens to writes when the primary dies?" separates people who've configured replication from people who've only drawn it.

## How WAL replication works (Postgres)

```mermaid
sequenceDiagram
    participant C as Client
    participant P as Primary
    participant R as Replica
    C->>P: COMMIT
    P->>P: append WAL record, fsync
    P->>R: stream WAL (walsender → walreceiver)
    Note over P,R: async: primary replies before this arrives<br/>sync: primary waits for the replica's ack
    P-->>C: committed
    R->>R: write to its own WAL, replay into its data files
```

- Disk is the permanent home of the data; RAM (the buffer pool) is a cache of hot pages.
- The primary streams WAL records to each replica, which writes them to **its own WAL** and **replays** them. A replica is a primary in permanent crash recovery.
- Each replica has its own full copy on disk and its own RAM cache.
- `synchronous_commit` decides when the client hears "committed": after the local flush, after a replica has received the WAL, flushed it, or applied it.
- **Physical replication** copies the byte-level WAL (an exact replica). **Logical replication** decodes it into row changes, which lets you replicate selected tables, upgrade versions, or feed CDC tools like Debezium.

## Failover, step by step

1. **Detect** the failure (missed heartbeats over a timeout). Too short: false failovers during a GC pause or blip. Too long: more downtime.
2. **Choose** the replica with the highest replayed WAL position (least data loss).
3. **Promote** it. It finishes replaying what it received and starts a new **timeline**.
4. **Redirect** clients (DNS, virtual IP, proxy, or service discovery).
5. **Fence** the old primary.

With async replication, commits the old primary acknowledged but never streamed are **gone**:

```
Old primary WAL:  [1][2][3][4][5][6]   ← 5 and 6 acknowledged, never streamed
Replica WAL:      [1][2][3][4]         ← promoted
                           └─[7'][8']  ← new history
```

If the old primary comes back, its history has diverged, so it must be rewound (`pg_rewind`) or rebuilt from a new base backup.

## Split brain and fencing

If the old primary was only partitioned, not dead, it may still accept writes. Prevent it with:
- **Quorum-based leadership:** a leader must hold a lease from a majority (etcd, as Patroni does).
- **Fencing:** cut the old primary off (STONITH: "shoot the other node in the head"), or reject its writes with fencing tokens.
- The old primary **demoting itself** when it loses contact with the quorum.

## What it means for your design

- RPO = 0 requires synchronous (or quorum) replication to at least one replica.
- Expect a few seconds to tens of seconds of write unavailability during failover. Clients need retries with backoff, and idempotent writes.
- Managed services like Aurora avoid some of this by writing to a shared, multi-AZ storage layer.

## Defend it

> "Async replication means a failover can lose the last acknowledged commits, because a replica only has the WAL it received. For payments I'd configure synchronous replication to one replica in another AZ, so at least one copy has every acknowledged write, and use Patroni with an etcd lease so only one node can be primary, fencing the old one."

---

**Next: [A4, Consensus and Raft](a04-consensus-and-raft.md)**
