# Volume VIII: 30-Minute Revision

Speed-run every system design in Volume VIII. For each, know the core architecture, key data store choices, and the one thing that makes or breaks the design.

---

## Video Streaming Platform (Ch 1)
- **CDN absorbs 95%+ of bandwidth**. HLS/DASH adaptive bitrate streaming (2-10s segments).
- DRM license validation <100ms: Redis cache (95% hit) + L1 in-process cache for hot content.
- Playback position: write-behind cache (Redis → flush to DB every 30s). Acceptable 30s loss on crash.
- Events (play/pause/seek) → Kafka → stream processing → recommendations + analytics.

## Distributed Examination Platform (Ch 2)
- 500K students × 1 save/3s = **167K writes/sec**. Shard by exam_id + Redis write-behind.
- Server-authoritative time for deadlines. Auto-submit via Celery scheduled tasks (idempotent).
- Cache stampede at exam start: pre-warm 5 min before, single-flight cache population.
- Grading: async Kafka → Celery workers, DLQ for failed grading.

## Ride-Sharing Platform (Ch 3)
- Driver matching: **Redis GEO** (GEORADIUS for nearest) + PostgreSQL `FOR UPDATE SKIP LOCKED` (no double-booking).
- Location tracking: 1M drivers × 2s = 500K writes/sec. Redis GEOADD, geosharded by city.
- Fare/payment: Saga pattern (calc → charge → credit → receipt) with idempotency keys.

## Payment System (Ch 4)
- **Zero double-charges**: client-generated idempotency key on every request. Check-before-process.
- Event-sourced ledger: every state change is an immutable event. Balance derived from events.
- Transactional outbox: DB write + outbox insert in one TX → Debezium → Kafka → downstream.
- 99.99% SLO (4.3 min/month). PCI: PSP handles raw card data, you store tokens only.

## Messaging Platform (Ch 5)
- Ordering: Kafka partition key = conversation_id → strict per-conversation order.
- Delivery: online → WebSocket push. Offline → store + push notification on reconnect.
- WebSocket at scale: ~100K connections/server. Redis maps user_id → gateway_server_id.
- Storage sharded by conversation_id. Cursor-based pagination on message_id.

## Notification Platform (Ch 6)
- Fan-out by channel: RabbitMQ queues per channel (push/email/SMS). Celery workers with gevent pool.
- Rate limiting (5/hr/user), priority routing (critical > marketing), user preference resolution.
- KEDA autoscales workers by queue depth. DLQ after 3 retries. Dedup via notification_id.
- In-app notifications via SSE/WebSocket for real-time.

## Social Network Feed (Ch 7)
- **Hybrid fan-out**: write for regular users (push post_id to followers' Redis sorted sets), read for celebrities (>5K followers).
- Feed cache: Redis ZADD/ZREVRANGE per user. TTL 24h, rebuilt on miss.
- Posts sharded by user_id. Async fan-out pipeline via Kafka consumers.
- ML re-ranking: top 200 candidates → score → return top 50.

## Collaborative Editor (Ch 8)
- **CRDTs** preferred for new systems: conflict-free merge, no central coordinator, better offline support.
- OT (Operational Transform) used by Google Docs — requires central server for ordering.
- WebSocket delivers operations to co-editors in <100ms. Document server persists operations (event-sourced).
- Multi-region: local servers per region, async CRDT replication, guaranteed eventual convergence.

## AI Recommendation Engine (Ch 9)
- Two-phase: **offline** (batch ML training → model + embeddings → feature store on Redis) + **online** serving (<50ms P99).
- Online: ANN candidate retrieval (FAISS/Milvus, <5ms) → ML ranking (<20ms) → business rules filter.
- Real-time features: Kafka Streams → update Redis → serving reads fresh features.
- A/B testing: deterministic hash of user_id for experiment bucketing.

## URL Shortener (Ch 10)
- **100:1 read/write ratio**. 7-char base62 hash → 3.5T unique URLs.
- Hash generation: base62 counter (simple), MD5 truncation (deterministic), or **pre-generated key service** (KGS, best throughput).
- 302 redirect for analytics (every click hits server), 301 if minimal load preferred.
- NoSQL (DynamoDB/Cassandra) for key-value lookup. Redis cache ~35GB for 20% hot URLs.
