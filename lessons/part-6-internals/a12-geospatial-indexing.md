# A12: Geospatial indexing

> ← [A11, Probabilistic data structures](a11-probabilistic-structures.md) · [Course index](../README.md) · [Part 6: Internals](./README.md) · [A13, Search internals](a13-search-internals.md) →

## Why interviewers ask

"Find drivers within 2 km", "restaurants near me" and "friends nearby" all need a spatial index. A B-tree on latitude alone doesn't work for two-dimensional proximity.

## Approaches

| Approach | How | Strengths | Weaknesses |
|---|---|---|---|
| **Geohash** | Interleave latitude and longitude bits, encode as base32. Shared prefix ≈ nearby | Works with ordinary string/B-tree indexes and Redis | Edge effects: nearby points can have different prefixes, so query the cell and its 8 neighbours |
| **Quadtree** | Recursively split a region into 4 until each cell has ≤ N points | Adapts to density (cities get small cells) | In-memory structure, rebalancing with moving points |
| **S2 / H3** | Hierarchical cells on a sphere (S2: squares; H3: hexagons, from Uber) | Uniform cells, good neighbour queries, global | More complex libraries |
| R-tree (PostGIS GiST) | Bounding-box tree | Arbitrary shapes, polygons, exact queries | Expensive for very high update rates |

## Static vs moving points

- **Static** (restaurants, shops): PostGIS, Elasticsearch geo queries, or geohash in a normal index. Updates are rare.
- **Moving** (drivers sending a location every few seconds): very high write rates on ephemeral data. Keep current locations **in memory**: Redis `GEOADD`/`GEOSEARCH` (geohash in a sorted set) or an in-memory cell index (H3) sharded by region, with a TTL so stale drivers disappear. Persist the location history asynchronously if needed.

## What it means for your design

- Size the cell to the search radius; query the cell plus neighbours.
- Shard spatial data by region or cell, and watch for hot cells (city centres, airports).
- Combine the spatial filter with other filters (driver available, vehicle type) carefully: filter by location first, then by attributes.

## Defend it

> "Driver locations update every 4 seconds, so they live in Redis using GEOADD, sharded by city, with a TTL so drivers who stop reporting drop out. Matching queries GEOSEARCH within a radius, then filters by availability. Location history goes to Kafka and a time-series store asynchronously, so it never slows the hot path."

---

**Next: [A13, Search internals](a13-search-internals.md)**
