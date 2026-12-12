# B12: Ride sharing and proximity search

> ← [B11, Distributed job scheduler](b11-job-scheduler.md) · [Course index](../README.md) · [Part 7: Classic Designs](./README.md)

## Requirements

- **Functional:** riders request a ride; nearby available drivers are matched; drivers stream location; riders see the driver approaching; trip lifecycle and pricing.
- **Non-functional:** match in a few seconds; location updates every ~4 s from millions of drivers; a driver must not be assigned two rides at once (strong consistency on assignment); high availability per city.

## Estimates

```
Active drivers: 2M, location every 4 s → 500,000 updates/s
Ride requests: ~10,000/s at peak
Location data is ephemeral: only the latest position matters for matching
```

## High-level design

```mermaid
flowchart LR
    D["Driver app"] -->|"location every 4 s"| LS["Location service"]
    LS --> GEO["Geo index (Redis GEO / H3 cells)<br/>sharded by city"]
    LS --> K["Kafka: location history"]
    R["Rider app"] --> RS["Ride service"]
    RS --> MATCH["Matching service"]
    MATCH --> GEO
    MATCH --> DLOCK["Driver assignment<br/>(atomic claim)"]
    RS --> DB[("Trips DB")]
    RS -->|"WebSocket / push"| R
    RS -->|"offers"| D
```

## Deep dive 1: handling 500,000 location writes per second

- Keep only the **latest** location per driver, in memory: Redis `GEOADD` per city shard, or an in-memory H3 cell index. Writes overwrite; a TTL removes drivers who stop reporting.
- Never write every update to the primary database. Stream history to Kafka for analytics, ETA models and trip records.
- Shard by city or region: matching is local, and hot cities get more shards.

## Deep dive 2: matching without double assignment

1. Query nearby available drivers (`GEOSEARCH` within a radius, or the rider's H3 cell plus neighbours), expanding the radius if too few.
2. Rank by ETA (road distance, not straight-line), rating and other signals.
3. Offer to the best driver with a short timeout. The assignment is an **atomic claim**: `SET driver:{id}:ride {rideId} NX EX 30` in Redis, or a conditional update `UPDATE drivers SET current_ride = ? WHERE id = ? AND current_ride IS NULL`. If the claim fails or the driver declines, move to the next candidate.
4. On accept, create the trip in the trips database (the durable record).

## Deep dive 3: real-time updates and resilience

- Rider and driver apps hold WebSockets (or use push) to receive offers and live location.
- City-level isolation (a cell-based architecture): a failure in one city's shard doesn't affect others.
- Surge pricing from supply and demand per cell, computed from the same location stream.

## Data model

```text
Driver location (Redis per city shard, TTL 30 s)
  GEOADD drivers:{city}:available lon lat driver_id
  HSET driver:{id} status AVAILABLE vehicle_type X last_seen ...

Driver assignment lock (Redis, TTL ≈ offer timeout)
  SET driver:{id}:offer {ride_id} NX EX 15

Trips (Postgres, sharded by city or rider)
  trip_id, rider_id, driver_id, status (REQUESTED → MATCHED → ARRIVING → IN_PROGRESS → COMPLETED / CANCELLED),
  pickup, dropoff, fare_estimate, surge_multiplier, timestamps

Location history (Kafka → object storage / time-series)
  driver_id, trip_id, lat, lon, speed, heading, timestamp
```

## Matching flow

```mermaid
sequenceDiagram
    participant R as Rider app
    participant RS as Ride service
    participant M as Matching
    participant G as Geo index
    participant D as Driver app
    R->>RS: request ride (pickup, type)
    RS->>RS: create trip REQUESTED (idempotency key)
    RS->>M: match(trip)
    M->>G: GEOSEARCH within 2 km, available, type
    G-->>M: candidates
    M->>M: rank by ETA (routing service)
    M->>G: SET driver:{best}:offer NX (claim)
    M->>D: offer (15 s to accept)
    D-->>M: accept
    M->>RS: trip MATCHED (conditional update)
    RS-->>R: driver assigned, live location stream
```

If the driver declines or the offer times out, the claim expires and matching moves to the next candidate.

## Surge pricing

- Compute supply (available drivers) and demand (open requests) per H3 cell every 30 to 60 seconds from the location and request streams.
- Multiplier from the ratio, smoothed over time and across neighbouring cells to avoid jitter.
- The rider sees and accepts the surge price before requesting; the fare quote is stored with the trip.

## Failure scenarios

| Scenario | Impact | Handling |
|---|---|---|
| Geo index node down | City can't match | Replicas and failover; locations repopulate within seconds from driver updates |
| Driver app offline mid-trip | Stale location | TTL marks driver stale; trip continues; reconcile on reconnect |
| Two riders matched to one driver | Double booking | Atomic claim on the driver, conditional trip update |
| Rider retries the request | Duplicate trips | Idempotency key on trip creation |
| Routing service slow | Ranking delayed | Fall back to straight-line distance with a timeout |
| Hot cell (stadium exit) | Many requests, few drivers | Batch matching per cell, queue riders, surge pricing |

## Scaling to 10×

- More city shards; split dense cities by cell ranges.
- Batch matching (every few seconds per area) optimises globally instead of greedily, improving efficiency at high demand.
- Location ingestion scales via Kafka partitions by driver; the geo index only holds the latest position.

## Interviewer follow-ups

1. **"How do you avoid assigning a driver twice?"** → An atomic claim (`SET NX` with TTL) on the driver before the offer, and a conditional update on the trip.
2. **"Why not store locations in Postgres?"** → 500,000 updates per second of ephemeral data; only the latest point matters for matching, so it lives in memory with a TTL.
3. **"Greedy or batch matching?"** → Greedy is simpler and fast; batching per area every few seconds gives better global matches in busy areas.
4. **"What if the routing service is down?"** → Rank by straight-line distance as a fallback, accepting worse ETAs temporarily.

---

## Defend it

> "Driver locations are high-volume and ephemeral, so only the latest position per driver lives in an in-memory geo index sharded by city, with a TTL for stale drivers, and history streams to Kafka. Matching queries nearby cells, ranks by ETA, and assigns with an atomic claim on the driver so two riders can't get the same driver. The trip record is the only thing written durably on the hot path."

---

## Check yourself

<details>
<summary>1. Why give the driver claim a TTL roughly equal to the offer timeout?</summary>

If the driver ignores the offer or the matching service crashes, the claim expires automatically and the driver becomes available again without manual cleanup.
</details>

<details>
<summary>2. Why rank candidates by ETA rather than distance?</summary>

Road networks, one-way streets, rivers and traffic make straight-line distance a poor predictor of pickup time.
</details>

<details>
<summary>3. Why smooth surge multipliers across time and neighbouring cells?</summary>

Raw supply/demand ratios per small cell fluctuate quickly, which would make prices jump unpredictably and push drivers between adjacent cells; smoothing gives stable, fairer prices.
</details>

---

## Recap

- Latest driver locations in an in-memory geo index sharded by city with TTLs; history streamed asynchronously.
- Match by nearby search, ETA ranking and an atomic driver claim with offer timeouts.
- Trips are the durable record with idempotent creation and conditional state transitions.
- Surge from supply/demand per cell, smoothed; batch matching at scale.

---

## Where to go from here

1. Pick a design from [Part 7](README.md) and do it yourself on a whiteboard, timed, before reading it.
2. For each box you draw, answer the three questions from [Lesson 34](../part-5-putting-it-together/34-checklist-and-pushbacks.md): which requirement, what cost, what happens on failure.
3. When the interviewer asks "why?", go one level down into [Part 6](../part-6-internals/README.md).

---

**You've finished the course.** Go back to the [course index](../README.md) and redo the classic designs on a whiteboard, timed.
