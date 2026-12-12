# A6: Consistent hashing and rebalancing

> ← [A5, Quorums and leaderless replication](a05-quorums-and-leaderless.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A7, Kafka internals](a07-kafka-internals.md) →

## Why interviewers ask

"What happens when you add a shard?" is the standard follow-up to any sharding answer.

## The problem with hash mod N

`shard = hash(key) % N` spreads keys evenly, but changing N changes the result for most keys. Going from N to N+1 shards moves about N/(N+1) of the data: 4 to 5 shards moves around 80%.

We hash first, rather than using the raw key, because raw keys are rarely uniform (patterned IDs, strings, clustered values). A good hash makes similar keys land in unrelated places.

## Consistent hashing

1. Map the hash space onto a **ring** (e.g. 0 to 2³² − 1).
2. Hash each node's name to a position on the ring.
3. Hash each key, and walk clockwise to the first node: that node owns the key.

Adding a node only takes over the keys between it and its predecessor, about **1/N** of the data, all from one neighbour. Removing a node hands its keys to the next node clockwise.

**Virtual nodes** fix two flaws: uneven gaps between few nodes, and all moved load landing on one neighbour. Each physical node is placed at many points (100 to 256). The load averages out, a new node takes small slices from many nodes, and bigger machines can take more virtual nodes.

**Replication on the ring:** store each key on the next R distinct physical nodes clockwise.

```java
public final class ConsistentHashRing {
    private final NavigableMap<Long, String> ring = new TreeMap<>();
    private final int virtualNodes;

    public ConsistentHashRing(int virtualNodes) { this.virtualNodes = virtualNodes; }

    public void addNode(String node) {
        for (int i = 0; i < virtualNodes; i++) ring.put(hash(node + "#" + i), node);
    }

    public void removeNode(String node) {
        for (int i = 0; i < virtualNodes; i++) ring.remove(hash(node + "#" + i));
    }

    public String nodeFor(String key) {
        if (ring.isEmpty()) throw new IllegalStateException("no nodes");
        Map.Entry<Long, String> e = ring.ceilingEntry(hash(key));     // first node clockwise
        return (e != null ? e : ring.firstEntry()).getValue();          // wrap around
    }

    private static long hash(String s) {
        try {
            byte[] d = MessageDigest.getInstance("MD5").digest(s.getBytes(StandardCharsets.UTF_8));
            return ((long) (d[3] & 0xFF) << 24) | ((d[2] & 0xFF) << 16) | ((d[1] & 0xFF) << 8) | (d[0] & 0xFF);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

## Fixed logical shards (the other standard answer)

Hash into a fixed number of slots that never changes, and map slots to machines:

```
logical_shard  = hash(key) % 1024         ← never changes
physical_node  = shard_map[logical_shard] ← small table, in etcd/ZooKeeper, cached by routers
```

- A logical shard is just a label, not a machine. Start with all 1,024 on one or two databases.
- Adding a machine means moving some whole logical shards and updating the map.
- Choose a count well above the number of machines you'll ever need, but not so high that per-shard overhead matters (if each logical shard is a schema or database).
- Used by Redis Cluster (16,384 slots), Citus, Vitess and Instagram's Postgres sharding.

## How data actually moves

Neither scheme moves data by itself. A rebalancer runs this per shard or range:

1. Add the empty node; decide which ranges or shards it takes.
2. **Bulk copy** a snapshot while the old owner keeps serving.
3. **Stream changes** made during the copy (logical replication, CDC).
4. **Cut over:** pause writes for that shard briefly, apply the final changes, update the map, resume.
5. **Clean up** the old copy.

Cassandra's version is **bootstrapping**: a new node streams its token ranges from existing replicas while writes for those ranges go to both old and new owners, then old nodes run `nodetool cleanup`.

## How Postgres handles it

Plain Postgres doesn't shard across machines. Native partitioning splits tables within one instance. Cross-machine sharding is done by the application (logical shards plus a shard map), by Citus (a distribution column hashed into a fixed number of shards, with an online shard rebalancer), or by managed distributed Postgres services.

## Defend it

> "Plain hash mod N would remap about 80% of keys when going from 4 to 5 shards. I'd hash into 1,024 fixed logical shards mapped to physical Postgres nodes, so adding a node means moving a few shards with copy, catch-up and a brief cutover, then updating the map. Consistent hashing with virtual nodes achieves the same for Cassandra-style stores, moving only about 1/N of the keys."

---

**Next: [A7, Kafka internals](a07-kafka-internals.md)**
