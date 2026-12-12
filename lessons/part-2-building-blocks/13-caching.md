# Lesson 13: Caching

> ← [Lesson 12, CDNs](12-cdns.md) · [Course index](../README.md) · [Part 2: Building Blocks](./README.md) · [Lesson 14, Choosing and modelling a database](14-choosing-a-database.md) →

## Why it matters

Caching is usually the first and cheapest scaling move in read-heavy systems. It cuts latency and database load, but it introduces staleness and some notorious failure modes.

## Where caches live

```mermaid
flowchart LR
    B["Browser cache"] --> CDN["CDN"] --> GW["Gateway"] --> APP["App + in-process cache<br/>(Caffeine)"] --> R["Distributed cache<br/>(Redis)"] --> DB["Database<br/>(buffer pool)"]
```

Each layer protects the one behind it.

## Read and write patterns

| Pattern | How | Pros | Cons |
|---|---|---|---|
| **Cache-aside** (lazy loading) | App reads cache; on a miss reads the DB and populates the cache; on write updates the DB and **deletes** the key | Simple, only caches what's read, survives cache loss | First read is a miss; stale window between write and delete |
| Read-through | The cache itself loads from the DB on a miss | Cleaner app code | Needs cache support for loaders |
| Write-through | Write to cache and DB together | Cache always fresh | Slower writes; caches data that may never be read |
| Write-behind (write-back) | Write to the cache, flush to the DB later | Very fast writes, batching | Data loss if the cache dies; only for counters and similar |

Why delete rather than update on write? Two concurrent writers can update the cache in the opposite order to the database, leaving the older value cached. Deleting means the next read loads the truth.

## Eviction and expiry

- **TTL:** always set one, as a safety net for missed invalidations.
- **Eviction policy** when memory is full: LRU (recency), LFU (frequency, better for skewed popularity), or random.
- **Jitter TTLs** (e.g. 300 s ± 10%) so keys written together don't expire together.

## The failure modes interviewers ask about

| Problem | What happens | Fix |
|---|---|---|
| **Cache stampede** (thundering herd) | A hot key expires; thousands of requests miss at once and hit the DB | Single-flight: one request rebuilds while others wait or get stale data; early probabilistic refresh; jittered TTLs |
| **Hot key** | One key gets enormous traffic, overloading one Redis node | In-process cache for the hottest keys; replicate the key across nodes (`key#1..N`) and read a random copy |
| **Cache penetration** | Requests for keys that don't exist always miss and hit the DB (often malicious) | Cache negative results briefly; Bloom filter of existing keys |
| **Cold start** | After a deploy or flush, the DB takes full load | Warm popular keys before taking traffic; ramp traffic gradually |
| **Inconsistency** | Cache and DB disagree | Delete-on-write, TTLs, or update the cache from change data capture (CDC) events |

## In Spring Boot

Cache-aside with Redis using Spring's cache abstraction:

```java
@Configuration
@EnableCaching
class CacheConfig {
    @Bean
    RedisCacheManager cacheManager(RedisConnectionFactory cf) {
        RedisCacheConfiguration defaults = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new GenericJackson2JsonRedisSerializer()));
        return RedisCacheManager.builder(cf).cacheDefaults(defaults).build();
    }
}

@Service
class ProductService {
    @Cacheable(cacheNames = "products", key = "#id", sync = true)   // sync = one loader per key per instance
    public ProductDto get(long id) {
        return repository.findById(id).map(ProductDto::from).orElseThrow();
    }

    @CacheEvict(cacheNames = "products", key = "#id")
    @Transactional
    public ProductDto update(long id, ProductUpdate update) { ... }
}
```

`sync = true` only prevents a stampede within one instance. Across a fleet, use a short Redis lock (`SET key value NX PX 5000`) so one instance rebuilds, or serve the stale value while one refreshes.

Note that `@CacheEvict` runs when the method returns, which can be before the transaction commits. Under concurrency, another request can repopulate the cache from the old committed row. For strict correctness, evict after commit (`@TransactionalEventListener(phase = AFTER_COMMIT)`) or drive eviction from CDC.

## Defend it

> "Cache-aside in Redis for product and metadata reads, with a 10-minute jittered TTL and delete-on-write after commit. With a 90% hit ratio, the database sees a tenth of the read load. For hot keys I add an in-process Caffeine layer with a short TTL, and rebuilds are single-flight to avoid stampedes. Redis is never the source of truth: if it's lost, we rebuild from the database."

## Common mistakes

- No TTL.
- Updating the cache on write (race) instead of deleting it.
- Evicting before the transaction commits.
- Treating the cache as durable.
- Caching without measuring the hit ratio. A low hit ratio adds latency and cost for nothing.

## Check yourself

<details>
<summary>1. Why does caching come before sharding when scaling a read-heavy system?</summary>

Caching removes reads from the primary, which is usually the bottleneck in read-heavy systems, at a fraction of the cost and complexity of sharding. It doesn't help writes or storage, so if those are still the bottleneck after caching, then you shard.
</details>

<details>
<summary>2. A popular product's cache entry expires and the database CPU spikes to 100%. What happened, and what are two fixes?</summary>

A cache stampede: many concurrent misses all queried the database. Fixes: single-flight rebuilds (a lock so only one request loads the value while others wait or serve stale data), and refreshing popular keys before they expire, plus TTL jitter.
</details>

---

**Next: [Lesson 14, Choosing and modelling a database](14-choosing-a-database.md)**
