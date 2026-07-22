# Chapter 3: Ride-Sharing Platform

---

**Volume:** VIII — System Design
**References:** Vol II (Ch 4: Raft/leader election, Ch 10: idempotency), Vol III (Ch 9: hot keys), Vol IV (Ch 1: events), Vol VI (Ch 4: geosharding, Ch 9: multi-region)

---

## Requirements

- 10M rides/day, 1M concurrent active rides
- Match riders to nearest available drivers (<5 seconds)
- Real-time location tracking (drivers report every 2 seconds)
- Fare calculation and payment processing
- ETA estimation

---

## High-Level Architecture

```
  ┌──────────────┐    ┌──────────────┐
  │ Rider App    │    │ Driver App   │
  └──────┬───────┘    └──────┬───────┘
         │                   │ (location every 2s)
         ▼                   ▼
  ┌──────────────────────────────────────────┐
  │ API Gateway + Location Ingestion         │
  └────────┬──────────────────┬──────────────┘
           │                  │
           ▼                  ▼
  ┌────────────────┐  ┌─────────────────────┐
  │ Ride Matching  │  │ Location Service     │
  │ Service        │  │ (geospatial index)   │
  │                │  │                     │
  │ FOR UPDATE     │  │ Redis GEO or        │
  │ SKIP LOCKED    │  │ geospatial DB       │
  │ (Vol I, Ch 10) │  │                     │
  └────────────────┘  └─────────────────────┘
           │
           ▼
  ┌──────────────────────────────────────────┐
  │ Kafka: "rides.matched" → Payment, ETA,   │
  │        Notification, Analytics            │
  └──────────────────────────────────────────┘
```

---

## Key Design Decisions

### Driver Matching (Avoid Double-Assignment)

References: Vol I, Ch 10 (SELECT FOR UPDATE SKIP LOCKED)

```sql
-- Atomic driver claim (no two rides get same driver)
BEGIN;
SELECT driver_id FROM available_drivers
WHERE ST_DWithin(location, rider_location, 5000)  -- 5km radius
ORDER BY ST_Distance(location, rider_location)
LIMIT 1
FOR UPDATE SKIP LOCKED;  -- Skip already-locked drivers

UPDATE drivers SET status = 'ASSIGNED' WHERE driver_id = ?;
INSERT INTO rides (rider_id, driver_id, ...) VALUES (...);
COMMIT;
```

`SKIP LOCKED` ensures concurrent ride requests don't block each other — they each grab a different driver.

### Location Tracking (1M drivers × update every 2s = 500K writes/sec)

```
  Driver → Location Service → Redis GEOADD (geo index)
  
  GEOADD drivers:active <longitude> <latitude> <driver_id>
  
  Matching query: GEORADIUS drivers:active <lng> <lat> 5 km COUNT 10
  → Returns 10 nearest drivers within 5km
  
  Geoshard by city/region (Vol VI, Ch 4):
  Different Redis clusters for NYC, SF, London
  Reduces per-cluster write rate
```

### Fare Calculation + Payment

References: Vol II, Ch 8 (saga), Vol II, Ch 10 (idempotency)

```
  Ride completed → Saga:
  T1: Calculate fare (distance × rate + surge)
  T2: Charge rider (payment service, idempotency key = ride_id)
  T3: Credit driver wallet
  T4: Send receipt (email/push)
  
  If T2 fails: retry with same idempotency key (no double charge)
  If T3 fails: retry (driver credit is retriable, not compensatable)
```

---

## Interview Presentation (5 minutes)

"The critical path is ride matching: find nearest available driver and atomically assign them without double-booking. I'd use Redis GEO for the spatial index (GEORADIUS for nearest drivers) and PostgreSQL with FOR UPDATE SKIP LOCKED for atomic claim. Location updates (500K/sec) go to Redis GEO, geosharded by city. Fare/payment uses the Saga pattern with idempotency keys to prevent double-charges. Events flow through Kafka for ETA, analytics, and notifications. Multi-region deployment per city/country for data locality."
