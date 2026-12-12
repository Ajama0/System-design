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

## Defend it

> "Driver locations are high-volume and ephemeral, so only the latest position per driver lives in an in-memory geo index sharded by city, with a TTL for stale drivers, and history streams to Kafka. Matching queries nearby cells, ranks by ETA, and assigns with an atomic claim on the driver so two riders can't get the same driver. The trip record is the only thing written durably on the hot path."

---

## Where to go from here

1. Pick a design from Part B and do it yourself on a whiteboard, timed, before reading it.
2. For each box you draw, answer the three questions from [Lesson 34](../part-5-putting-it-together/34-checklist-and-pushbacks.md): which requirement, what cost, what happens on failure.
3. When the interviewer asks "why?", go one level down into Part A.

---

**You've finished the course.** Go back to the [course index](../README.md) and redo the classic designs on a whiteboard, timed.
