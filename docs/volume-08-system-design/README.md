# Volume VIII: System Design

**Goal:** Apply everything from Volumes I-VII to design complete production systems.

---

## How This Volume Works

Every system design in this volume explicitly references concepts from previous volumes. This is not a collection of cookie-cutter designs — it is proof that you can compose the principles learned into novel architectures.

Each design follows a structured approach:
1. Requirements and constraints
2. High-level architecture (ASCII diagram)
3. Deep dives referencing specific volume/chapter concepts
4. Data model and storage decisions
5. Scaling plan and bottleneck analysis
6. Failure scenarios and mitigations
7. Interview walkthrough (how to present in 45 minutes)

---

## Chapters

| # | System | Key Volumes Referenced |
|---|--------|----------------------|
| 1 | [Video Streaming Platform (DRM)](ch01-video-streaming.md) | I (indexes), III (CDN cache), IV (events), VI (CDN, multi-region) |
| 2 | [Distributed Examination Platform](ch02-exam-platform.md) | I (transactions), II (consistency), III (stampede), IV (Celery), V (API) |
| 3 | [Ride-Sharing Platform](ch03-ride-sharing.md) | II (consensus), III (hot keys), IV (events), VI (geosharding) |
| 4 | [Payment System](ch04-payment-system.md) | I (ACID), II (saga, idempotency, outbox), IV (events), VII (SLO) |
| 5 | [Messaging Platform](ch05-messaging-platform.md) | II (ordering), IV (Kafka), V (WebSocket), VI (partitioning) |
| 6 | [Notification Platform](ch06-notification-platform.md) | IV (queues, DLQ), V (SSE), VI (scale), VII (SLO) |
| 7 | [Social Network Feed](ch07-social-feed.md) | I (indexes), III (fan-out cache), IV (events), VI (sharding) |
| 8 | [Collaborative Editor](ch08-collaborative-editor.md) | II (CRDT), V (WebSocket), VI (multi-region) |
| 9 | [AI Recommendation Engine](ch09-recommendation-engine.md) | I (data store), IV (stream processing), VI (serving layer) |
| 10 | [URL Shortener](ch10-url-shortener.md) | I (NoSQL), II (ID generation), III (cache), VI (sharding) |
