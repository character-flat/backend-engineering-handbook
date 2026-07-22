# Chapter 6: Notification Platform

---

**Volume:** VIII — System Design
**References:** Vol IV (Ch 5: RabbitMQ routing, Ch 6: Celery, Ch 8: DLQ), Vol V (Ch 7: SSE), Vol VI (Ch 8: autoscaling), Vol VII (Ch 6: SLO)

---

## Requirements

- 1B notifications/day (push, email, SMS, in-app)
- Multi-channel: user preferences determine which channels
- Rate limiting: max 5 notifications/hour per user
- Priority: critical (password reset) > marketing
- Delivery tracking and analytics
- Template management

---

## Key Design Decisions

### Architecture

```
  Notification Request (from any service)
       │
       ▼
  ┌──────────────────────────────────────────────────┐
  │ Notification Service                              │
  │ - Resolve user preferences (channels, quiet hours)│
  │ - Rate limiting check (Vol V, Ch 6)              │
  │ - Priority routing                                │
  └────────┬──────────────────────────────────────────┘
           │ (fan-out per channel)
           ├──→ RabbitMQ: queue.push (high priority)
           ├──→ RabbitMQ: queue.email (normal priority)
           ├──→ RabbitMQ: queue.sms (rate-limited)
           └──→ Redis Pub/Sub: in-app (real-time via SSE)
  
  Workers (Celery):
  ├── Push workers (FCM/APNs) — gevent pool, concurrency=100
  ├── Email workers (SMTP/SES) — gevent pool, concurrency=50
  ├── SMS workers (Twilio) — rate-limited at 100/min per number
  └── Autoscaled by queue depth (KEDA, Vol VI, Ch 8)
```

### Deduplication and DLQ

References: Vol IV, Ch 8 (DLQ), Vol II, Ch 10 (idempotency)

```
  Each notification has a unique notification_id (idempotency key)
  → Prevents duplicate delivery if upstream retries
  
  Permanently failed notifications (invalid token, bounced email):
  → Move to DLQ after 3 retries
  → Alert ops team. Update user preferences (remove invalid channel).
```

---

## Interview Presentation (5 minutes)

"A notification platform is fundamentally a fan-out and routing problem. Requests come in with a user_id and template. The service resolves preferences (which channels?), applies rate limiting, and fans out to channel-specific queues (RabbitMQ with priority). Celery workers process each channel with appropriate concurrency (I/O-bound → gevent). KEDA autoscales workers based on queue depth. DLQ handles permanently failed deliveries. In-app notifications use SSE for real-time push. The SLO is delivery latency: 99% of push notifications delivered <30 seconds."
