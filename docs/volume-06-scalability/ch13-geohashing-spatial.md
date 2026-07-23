# Chapter 13: Geohashing and Spatial Indexing

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Primary References:**
- Niemeyer, G. (2008). Geohash encoding.
- [Redis GEO commands](https://redis.io/docs/latest/commands/?group=geo)
- [PostGIS](https://postgis.net/)

---

## Problem Statement

Your ride-sharing platform needs: "Find the 10 nearest drivers to rider at (37.7749, -122.4194)." With 1M active drivers, you can't compute distance to every driver for every request.

---

## Internal Mechanism

### Geohashing

Encodes latitude/longitude into a short string by recursively bisecting the world:

```
  San Francisco (37.7749, -122.4194) → geohash: "9q8yyk"
  
  Precision levels:
  "9"       → 5000km × 5000km (continent)
  "9q"      → 1250km × 1250km
  "9q8"     → 156km × 156km
  "9q8y"    → 39km × 19km
  "9q8yy"   → 4.9km × 4.9km (neighborhood) ← useful for "nearby"
  "9q8yyk"  → 1.2km × 0.6km (street level)
  
  Key property: nearby locations share a common prefix.
  Finding "nearby" = finding keys with the same prefix (database index scan).
```

**Production use:**
```sql
  -- Store driver geohash in a column, index it
  CREATE INDEX idx_geohash ON drivers (geohash);
  
  -- Find nearby: all drivers with the same 5-char prefix
  SELECT * FROM drivers 
  WHERE geohash LIKE '9q8yy%' AND status = 'available';
  
  -- Or with Redis GEO:
  GEOADD drivers:active -122.4194 37.7749 driver_42
  GEORADIUS drivers:active -122.4194 37.7749 5 km COUNT 10 ASC
```

**Geohash edge problem:** Two locations near a geohash boundary have different prefixes. Fix: query the target cell + all 8 neighboring cells.

### Quadtrees

Tree where each node divides 2D space into 4 quadrants. Subdivide only when a cell has too many points:

```
  ┌─────────────┬─────────────┐
  │             │      •      │
  │     NW      │     NE      │
  │             │   •    •    │
  ├─────────────┼──────┬──────┤
  │      •      │  •   │     │
  │     SW      │ SE-NW│SE-NE│  ← subdivided (too many points)
  │             │      │  •  │
  └─────────────┴──────┴──────┘
  
  Threshold: 100 points per cell.
  Dense areas (Manhattan) → many subdivisions, small cells.
  Sparse areas (Wyoming) → fewer subdivisions, large cells.
```

**Query: "Find drivers within 5km of rider":**
1. Start at root, find which quadrant contains the rider
2. Descend to the leaf node containing the rider's location
3. Check all points in that node + neighboring nodes
4. Filter by exact distance (Haversine formula)

**Quadtree vs Geohash:**

| | Geohash | Quadtree |
|---|---------|----------|
| Storage | String in any DB | In-memory tree |
| Query | Prefix match (DB index) | Tree traversal |
| Dynamic updates | Just UPDATE the hash | Rebuild/rebalance subtree |
| Resolution | Fixed grid sizes | Adaptive to density |
| Best for | Persistent storage, simple queries | Real-time in-memory spatial index |

**Production recommendation:** Geohash for database storage + Redis GEO for real-time queries. Quadtrees for in-memory spatial indexes in custom services (Uber uses quadtrees for ride matching, Vol VIII Ch 3).

---

## Revision Box

- **Geohash**: encodes lat/lng to string. Nearby locations share prefix. Use for DB queries.
- **Quadtree**: divides 2D space recursively. Adaptive density. Use for in-memory spatial index.
- **Redis GEO**: GEOADD + GEORADIUS — production-ready spatial queries, O(log n).
- **PostGIS**: PostgreSQL extension for advanced spatial queries (ST_DWithin, ST_Distance).
- **Edge problem**: geohash cells have boundaries. Query target + 8 neighboring cells.
- Used by: Uber (quadtrees), DoorDash (geohash), Google Maps (S2 cells)
