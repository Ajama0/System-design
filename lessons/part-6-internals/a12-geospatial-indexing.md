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

## Going deeper

### Geohash in detail

Encode latitude and longitude by repeatedly halving the ranges and interleaving the bits (longitude, latitude, longitude, ...), then base32-encode:

| Geohash length | Cell size (approx.) |
|---|---|
| 4 | 39 km × 20 km |
| 5 | 4.9 km × 4.9 km |
| 6 | 1.2 km × 0.6 km |
| 7 | 153 m × 153 m |
| 8 | 38 m × 19 m |

- Points sharing a longer prefix are usually close, so a **prefix query** on an ordinary index finds candidates in a cell.
- **Edge problem:** two points a metre apart across a cell boundary can have completely different prefixes. Always query the target cell **plus its 8 neighbours**, then filter by exact distance.
- Choose the precision so a cell is about the size of the search radius.

### Quadtrees

Recursively split a square region into four children until each leaf holds at most N points (say 100).

- Dense areas (city centres) get small cells; empty areas (oceans) stay large, so cells hold similar numbers of points.
- Nearest-neighbour search walks to the leaf containing the point and expands to neighbouring leaves.
- Built in memory; updates for moving points require removing and reinserting, and splitting/merging nodes. Good for mostly static data (businesses) or periodically rebuilt indexes.

### S2 and H3

- **S2 (Google):** projects the sphere onto a cube and subdivides each face with a Hilbert curve, giving 64-bit cell IDs at 30 levels. A region (a circle, a polygon) is covered by a set of cells; range queries on cell IDs find points.
- **H3 (Uber):** a hierarchy of hexagons. Hexagons have uniform neighbour distances (all six neighbours are equidistant), which suits movement, surge pricing and aggregation. `kRing(cell, k)` returns all cells within k steps.

Both handle the whole globe without the distortions of latitude/longitude grids near the poles.

### Search flow for "drivers within 2 km"

```mermaid
flowchart LR
    Q["Rider location"] --> C["Covering cells<br/>(cell + neighbours, or kRing)"]
    C --> L["Look up drivers in those cells<br/>(in-memory index / Redis GEO)"]
    L --> F["Filter: exact distance ≤ 2 km,<br/>available, vehicle type"]
    F --> R["Rank by ETA (road network), rating"]
    R --> E{"Enough candidates?"}
    E -->|"no"| X["Expand radius / k"] --> C
    E -->|"yes"| M["Offer to top candidates"]
```

- Straight-line distance is only a filter; **ETA on the road network** decides ranking (a driver across a river may be "close" but 15 minutes away).
- Expand the radius progressively in sparse areas.

### Moving objects at scale

- **Updates:** 500,000 location updates per second are writes of ephemeral state; keep only the latest position in memory (Redis GEO per city shard, or an in-memory cell → drivers map), with TTLs so silent drivers disappear.
- **Sharding:** by city or region; split very dense cities by cell ranges.
- **Hot cells:** airports, stadiums after events. Finer cells there, or dedicated handling.
- **History:** stream to Kafka for trip records, ETA models and analytics; never on the matching hot path.

### PostGIS for static data and complex shapes

- Geometry/geography types, GiST indexes (R-tree-like), `ST_DWithin` for radius queries, polygon containment (delivery zones, geofences), routing extensions (pgRouting).
- Ideal for restaurants, stores, zones and anything with shapes; not for half a million updates per second.

## The follow-up ladder

1. **"How do you find nearby restaurants?"** → PostGIS with a GiST index and `ST_DWithin`, or geohash prefixes with neighbour cells, then exact distance filtering.
2. **"Why the neighbouring cells?"** → Points near a cell boundary have different prefixes; querying only the target cell would miss them.
3. **"Drivers move every four seconds. Same approach?"** → No: the latest positions live in memory (Redis GEO or an H3 cell index) sharded by city with TTLs; history goes to Kafka asynchronously.
4. **"How do you rank candidates?"** → By ETA on the road network, not straight-line distance, then by rating and other signals.

---

## Defend it

> "Driver locations update every 4 seconds, so they live in Redis using GEOADD, sharded by city, with a TTL so drivers who stop reporting drop out. Matching queries GEOSEARCH within a radius, then filters by availability. Location history goes to Kafka and a time-series store asynchronously, so it never slows the hot path."

---

## Check yourself

<details>
<summary>1. Why does a geohash search query the 8 neighbouring cells?</summary>

Nearby points can sit on opposite sides of a cell boundary with different prefixes; searching only the target cell would miss them.
</details>

<details>
<summary>2. Why does Uber's H3 use hexagons?</summary>

Every hexagon's neighbours are equidistant from its centre, which makes distance rings, movement and aggregation (like surge pricing areas) more uniform than with squares.
</details>

<details>
<summary>3. Why is PostGIS a poor fit for live driver locations?</summary>

Hundreds of thousands of updates per second to an indexed table would overwhelm it with writes, WAL and index maintenance; the data is ephemeral, so an in-memory index with TTLs fits better.
</details>

---

## Recap

- Spatial queries need spatial indexes: geohash (with neighbours), quadtrees, S2/H3 cells, or R-trees (PostGIS).
- Pick cell size from the search radius; filter by exact distance, rank by road-network ETA.
- Static data: PostGIS or search engines. Moving data: in-memory cell indexes with TTLs, sharded by region.
- Watch hot cells; stream history off the hot path.

---

**Next: [A13, Search internals](a13-search-internals.md)**
