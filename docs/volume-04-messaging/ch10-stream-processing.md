# Chapter 10: Stream Processing Fundamentals

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026
**Key Technologies:** Apache Flink, Kafka Streams, Redpanda Data Transforms

---

## Problem Statement

Your examination platform publishes grade events to Kafka. You need to:

1. Compute **average score per exam** in real time (for the admin dashboard)
2. Detect **cheating patterns** (same answers submitted within 2 seconds from different students)
3. Generate **leaderboards** updated every 30 seconds

These are not simple consume-and-store operations. They require **stateful computation** over unbounded event streams: aggregations, windows, joins, and pattern detection.

---

## Internal Mechanism

### Stream vs. Batch Processing

| | Batch Processing | Stream Processing |
|---|---|---|
| Input | Bounded (files, tables) | Unbounded (continuous stream) |
| Processing | Run → complete → output | Run continuously, emit results |
| Latency | Minutes to hours | Milliseconds to seconds |
| State | Recompute from scratch | Incremental (maintain state) |
| Example | Daily report generation | Real-time dashboard |

### Windowing

Events are unbounded. To aggregate, you need to define **windows** — finite subsets of the stream:

**Tumbling window:** Fixed-size, non-overlapping.
```
  Events: [e1, e2, e3, e4, e5, e6, e7, e8, ...]
  Window (30s):  [e1,e2,e3] | [e4,e5,e6] | [e7,e8,...] |
  
  Each event belongs to exactly one window.
  Output: one result per window.
```

**Sliding window:** Fixed-size, overlapping (slides by a step).
```
  Window (60s, slide 30s):
  [e1,e2,e3,e4] | [e3,e4,e5,e6] | [e5,e6,e7,e8] |
  
  Events can belong to multiple windows.
  Output: one result per slide step.
```

**Session window:** Dynamic size, defined by inactivity gap.
```
  Events: [e1,e2,e3] ---5min gap--- [e4,e5] ---5min gap--- [e6]
  Sessions: [e1,e2,e3] | [e4,e5] | [e6]
  
  A session closes when no events arrive for the gap duration.
```

### Stateful Processing

Stream processors maintain **state** (counters, aggregates, lookup tables) that persists across events:

```
  Event: {exam_id: 1042, student_id: 7891, score: 85}
  
  State (per exam_id):
  {
    exam_id: 1042,
    count: 4521,
    sum_scores: 345678,
    avg: 76.4
  }
  
  After processing: count=4522, sum=345763, avg=76.4 (updated incrementally)
```

### Technology Choices

**Kafka Streams:** Library (not a service). Runs inside your application. Good for moderate complexity.

**Apache Flink:** Distributed stream processing engine. Handles complex event processing, exactly-once, large state. The industry standard for serious stream processing.

**Redpanda Data Transforms:** WASM-based transforms inside the broker. Simple transformations without external infrastructure.

**Celery/worker approach:** Not true stream processing — task-at-a-time processing. No windowing, no state. Fine for simple consumption, insufficient for aggregations or pattern detection.

---

## Production Example

**Exam Cheating Detection with Flink:**

```sql
-- Flink SQL: detect same answers within 2 seconds
SELECT a.student_id, b.student_id, a.exam_id, a.question_id
FROM exam_responses a, exam_responses b
WHERE a.exam_id = b.exam_id
  AND a.question_id = b.question_id
  AND a.selected_option = b.selected_option
  AND a.student_id != b.student_id
  AND ABS(TIMESTAMPDIFF(SECOND, a.submitted_at, b.submitted_at)) <= 2
```

---

## Revision Box

- **Stream processing**: continuous computation over unbounded event streams
- **Windowing**: tumbling (fixed, non-overlapping), sliding (overlapping), session (gap-based)
- **Stateful processing**: maintain aggregates/counters incrementally across events
- **Flink**: distributed engine for complex stream processing, exactly-once, large state
- **Kafka Streams**: library approach (embedded in app), moderate complexity
- Stream processing ≠ consuming tasks one-at-a-time (Celery); it's about continuous computation

---

## Connections

Stream processing computes over events. But what if events ARE your source of truth? What if instead of storing the current state (a table), you store the sequence of events that produced it? This is **Event Sourcing** — and when combined with separate read models, it becomes **CQRS**.

**Next: [Event Sourcing and CQRS →](ch11-event-sourcing-cqrs.md)**
