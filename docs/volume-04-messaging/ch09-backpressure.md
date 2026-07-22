# Chapter 9: Backpressure and Flow Control

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026

---

## Problem Statement

50,000 students submit their exams in the last 5 minutes. The grading service processes 100 exams/minute. Queue depth: 50,000. Time to drain: 8+ hours. Meanwhile, the RabbitMQ node runs out of memory holding 50,000 messages. Broker crashes. ALL messaging stops — not just grading.

---

## Internal Mechanism

### What Is Backpressure?

**Backpressure** is a mechanism that slows down producers when consumers cannot keep up. Without it, the buffer (queue/broker) grows unbounded until something crashes.

```
  Without backpressure:
  Producer (1000/s) → [Queue: growing...] → Consumer (100/s)
  Queue grows at 900/s. After 10 minutes: 540,000 messages queued.
  Broker OOM → crash → all queues lost.
  
  With backpressure:
  Producer (1000/s) → [Queue: at limit] → Consumer (100/s)
  Queue hits limit → producer blocked/rejected → producer slows down.
  System stays stable at consumer's pace.
```

### Backpressure Mechanisms by Platform

**RabbitMQ — Memory and Disk Alarms:**

```
  When memory > 40% (default) or disk < 50MB:
  - RabbitMQ blocks all publishers (TCP backpressure)
  - Consumers continue draining
  - Once below threshold, publishers unblocked
  
  channel.basic_qos(prefetch_count=10)
  → Consumer only holds 10 messages. If it's slow, broker stops sending more.
  → Implicitly limits queue drain rate to consumer's capacity.
```

**Kafka — Consumer Lag:**

Kafka doesn't apply backpressure to producers. The log grows until retention or disk is full. Backpressure is measured, not applied:

```
  Consumer lag = latest offset - consumer's committed offset
  
  If lag grows continuously: consumer can't keep up.
  Solutions:
  1. Add more consumers (up to partition count)
  2. Increase partition count (allows more parallelism)
  3. Optimize consumer processing
  4. Accept higher latency (batch processing)
  
  Monitor: kafka.consumer.lag (Prometheus metric)
  Alert: if lag > threshold (e.g., > 100,000 messages)
```

**Celery — Queue Length Monitoring:**

```python
# Check queue depth (RabbitMQ backend)
from celery.app.control import Inspect
inspect = app.control.inspect()
queue_lengths = inspect.active_queues()

# Rate limiting at task level
@app.task(rate_limit='100/m')  # Max 100 invocations per minute
def send_email(student_id):
    ...
```

### Strategies for Handling Overload

**1. Reject/shed:** Return 429 to producers when queue is full (Volume II, Ch 12)

**2. Buffer with bounded queues:** Set max queue length; reject or drop oldest when full

```python
# RabbitMQ: max queue length
channel.queue_declare(queue='grading', arguments={
    'x-max-length': 10000,              # Max messages
    'x-overflow': 'reject-publish'      # Reject new messages when full
    # Alternative: 'x-overflow': 'drop-head'  # Drop oldest messages
})
```

**3. Scale consumers dynamically:** Auto-scale workers based on queue depth (KEDA in Kubernetes)

**4. Batch processing:** Instead of processing one-at-a-time, batch N messages and process together

---

## Revision Box

- **Backpressure**: mechanism to slow producers when consumers can't keep up
- Without backpressure: unbounded buffer growth → broker OOM → total failure
- RabbitMQ: memory/disk alarms block publishers; `prefetch_count` limits consumer buffer
- Kafka: no producer backpressure; monitor consumer lag, scale consumers
- Celery: `rate_limit` on tasks; monitor queue depth
- Strategies: reject (shed load), bounded queues, auto-scale consumers, batch processing
- **Consumer lag** is the key metric: if growing, consumers need help

---

## Connections

We've covered the messaging infrastructure: brokers, queues, streams, failure handling. But what about processing the stream of events itself? Computing aggregates, detecting patterns, joining streams? This is **stream processing** — computing over unbounded data in real time.

**Next: [Stream Processing Fundamentals →](ch10-stream-processing.md)**
