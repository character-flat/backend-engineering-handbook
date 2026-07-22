# Chapter 1: Video Streaming Platform (DRM)

---

**Volume:** VIII — System Design
**References:** Vol I (Ch 3-5: indexes), Vol III (Ch 7: CDN, Ch 9: hot keys), Vol IV (Ch 1: events), Vol VI (Ch 2: CDN, Ch 9: multi-region)

---

## Requirements

- 50M users, 5M concurrent viewers at peak
- Content catalog: 100K titles, metadata + multiple quality streams
- DRM: license validation on every play start (must be <100ms)
- Adaptive bitrate streaming (240p to 4K)
- Resume playback (track position)
- Recommendations (personalized homepage)

---

## High-Level Architecture

```
  Client (Smart TV / Browser / Mobile)
       │
       ▼
  ┌──────────────────────────────────────────────────────────┐
  │ CDN Edge (Cloudflare/Fastly)                              │
  │ - Video segments cached at 200+ PoPs (Vol VI, Ch 2)       │
  │ - 95%+ cache hit rate for popular content                 │
  │ - Origin shielding prevents thundering herd               │
  └─────────────────────────────────┬────────────────────────┘
                                    │ (cache miss)
                                    ▼
  ┌──────────────────────────────────────────────────────────┐
  │ API Gateway (Vol V, Ch 8)                                 │
  │ - Auth (JWT), Rate Limiting, Routing                     │
  └────────┬──────────────┬──────────────┬──────────────────┘
           │              │              │
           ▼              ▼              ▼
  ┌────────────┐  ┌────────────┐  ┌─────────────────┐
  │ Catalog    │  │ DRM/License│  │ Playback       │
  │ Service    │  │ Service    │  │ Service        │
  │            │  │            │  │                │
  │ Metadata,  │  │ License    │  │ Position       │
  │ search,    │  │ validation │  │ tracking,      │
  │ recs       │  │ <100ms     │  │ resume         │
  └─────┬──────┘  └─────┬──────┘  └──────┬─────────┘
        │               │                │
        ▼               ▼                ▼
  ┌──────────┐  ┌──────────────┐  ┌───────────┐
  │ Postgres │  │ Redis Cache  │  │ Redis     │
  │ + Search │  │ (licenses)   │  │ (positions)│
  │ (Elastic)│  │ Vol III,Ch 1 │  │ write-    │
  └──────────┘  └──────────────┘  │ behind    │
                                   └───────────┘
```

---

## Key Design Decisions

### DRM License Validation (<100ms)

References: Vol III, Ch 1 (cache-aside), Vol III, Ch 7 (hot key)

```
  Play request → Check Redis cache for license
  HIT (95%): Return license (0.5ms) ✓
  MISS (5%): Query license DB → cache → return (15ms)
  
  Hot content (new release): millions of requests for same content license
  → L1 in-process cache (Vol III, Ch 9) + Redis → near-zero DB load
```

### Video Storage and Delivery

- Videos stored in S3/GCS (object storage) in multiple quality levels
- **Adaptive Bitrate Streaming (HLS/DASH)**: Video split into 2-10 second segments
- CDN caches segments at edge (Vol VI, Ch 2). Popular content: 99%+ cache hit.
- Origin shielding prevents all-PoP cache miss → origin (Vol III, Ch 7 / Vol VI, Ch 2)

### Playback Position (Write-Behind Cache)

References: Vol III, Ch 8 (write-behind)

```
  Every 5 seconds: client sends position update
  → Write to Redis (fast) → flush to DB every 30 seconds (write-behind)
  
  If Redis crashes: lose max 30 seconds of position data (acceptable for "resume")
```

### Event-Driven Analytics

References: Vol IV, Ch 1 (event streams), Ch 10 (stream processing)

```
  Play/pause/seek/buffer events → Kafka topic
  → Stream processor computes: watch time, engagement, drop-off points
  → Feeds recommendation engine (Ch 9)
```

---

## Scaling

- CDN absorbs 95%+ of video bandwidth (petabytes/day)
- Catalog service: read replicas + Elasticsearch (Vol I, Ch 14)
- DRM: Redis Cluster (Vol III, Ch 9) with L1 in-process cache
- Playback: Redis Cluster with write-behind to DB
- Multi-region (Vol VI, Ch 9): CDN is inherently multi-region. Services replicated per region.

---

## Interview Presentation (5 minutes)

"I'd design this in three layers: CDN for video delivery (handles 95%+ traffic), a license/DRM service backed by Redis (sub-ms validation), and Kafka for event-driven analytics. The key insight is that video delivery is a caching problem — CDN edge servers eliminate origin load. DRM validation is a hot-key caching problem — in-process L1 cache handles viral content. Playback position is a write-behind problem — fast Redis writes, async DB flush. I'd scale with multi-region CDN and Redis Cluster, using consistent hashing for the license cache."
