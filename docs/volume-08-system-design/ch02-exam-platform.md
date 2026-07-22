# Chapter 2: Distributed Examination Platform

---

**Volume:** VIII — System Design
**References:** Vol I (Ch 9-10: transactions/locking), Vol II (Ch 1: consistency), Vol III (Ch 4: stampede), Vol IV (Ch 6: Celery), Vol V (Ch 1: API)

---

## Requirements

- 500K concurrent students, 5000 simultaneous exams
- Real-time answer saving (every 3 seconds)
- Strict exam timing (auto-submit at deadline)
- Anti-cheating: browser lockdown, proctoring integration
- Immediate grade display after submission
- Admin dashboard: live statistics per exam

---

## High-Level Architecture

```
  Student Browser
       │
       ▼
  ┌──────────────────────────────────────────────────────────────┐
  │ API Gateway (rate limit per student, auth via JWT)            │
  └────────┬───────────────────────────────┬─────────────────────┘
           │                               │
           ▼                               ▼
  ┌──────────────────┐           ┌─────────────────────────┐
  │ Exam Service     │           │ Response Service         │
  │ (exam lifecycle, │           │ (answer save/retrieve)   │
  │  timing, config) │           │                         │
  └────────┬─────────┘           └────────┬────────────────┘
           │                              │
           ▼                              ▼
  ┌──────────────┐              ┌──────────────────────────┐
  │ PostgreSQL   │              │ MySQL (sharded by exam_id)│
  │ (exams,      │              │ + Redis (hot exam cache)  │
  │  config)     │              │                          │
  └──────────────┘              └──────────────────────────┘
           │
           ▼ (on submission)
  ┌──────────────────────────────────────────────────────────────┐
  │ Kafka: "exam.submissions" → Celery workers (grading)         │
  │                            → Notification service (email)    │
  │                            → Analytics service (dashboard)   │
  └──────────────────────────────────────────────────────────────┘
```

---

## Key Design Decisions

### Answer Saving (3-second polling)

500K students × 1 save/3s = **167K writes/second**. Single DB cannot handle.

```
  Solution: Shard by exam_id (Vol VI, Ch 4)
  5000 active exams across 8 shards → ~20K writes/shard/sec (manageable)
  
  + Redis cache for in-flight answers (Vol III, Ch 8 — write-behind)
  Student saves → Redis SET (0.1ms) → background flush to DB every 10s
  On submit: ensure all answers are in DB before marking submitted
```

### Exam Deadline Enforcement

References: Vol II, Ch 1 (consistency)

```
  Requirement: exam ends at 14:30:00 UTC. No submissions after.
  
  Implementation:
  1. Server-authoritative time (never trust client clock)
  2. Last answer accepted: deadline + 5s grace (network latency)
  3. Auto-submit: Celery scheduled task fires at deadline per exam
  4. Idempotent: auto-submit checks "already submitted?" before acting (Vol II, Ch 10)
```

### Cache Stampede at Exam Start

References: Vol III, Ch 4 (stampede), Ch 6 (warming)

```
  50,000 students load exam at exactly 10:00:00
  → 50,000 cache misses for exam questions
  
  Prevention:
  1. Pre-warm cache 5 minutes before exam start (Vol III, Ch 6)
  2. Single-flight for cache population (Vol III, Ch 4)
  3. Never let question cache TTL expire during an active exam
```

### Grading Pipeline

References: Vol IV, Ch 6 (Celery)

```
  Submission → Kafka → Celery worker (grading queue)
  Worker: compute score, save to grades table
  Celery config: prefork pool, concurrency=4, max_retries=3
  DLQ for permanently failed grading (Vol IV, Ch 8)
```

---

## Interview Presentation (5 minutes)

"The core challenge is 167K writes/sec for answer saving. I'd shard by exam_id and use Redis write-behind for sub-ms saves. Exam timing is server-authoritative with Celery scheduled tasks for auto-submit. Cache warming before exam start prevents stampede. Grading is async via Kafka → Celery workers with DLQ for failures. The admin dashboard reads from a materialized view updated via Kafka consumer. I'd deploy in multiple AZs with Redis Sentinel for the hot cache layer."
