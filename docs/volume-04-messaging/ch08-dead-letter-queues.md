# Chapter 8: Dead Letter Queues and Poison Messages

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026

---

## Problem Statement

A student submits an exam with a corrupted attachment (invalid UTF-8 in the response field). The grading task deserializes the payload, crashes, and is redelivered. It crashes again. And again. This "poison message" blocks the entire queue — no subsequent messages can be processed because this one keeps failing and being retried.

---

## Internal Mechanism

### What Is a Dead Letter Queue?

A **Dead Letter Queue (DLQ)** is a separate queue where messages are sent after they exhaust their retry budget. Instead of blocking the main queue forever or being silently dropped, they go to a holding area for inspection and manual resolution.

```
  Main Queue: [msg1, msg2(poison), msg3, msg4]
  
  Without DLQ:
  msg2 fails → retry → fails → retry → fails → retry forever
  msg3, msg4 never processed (stuck behind msg2)
  
  With DLQ (after 3 retries):
  msg2 fails 3 times → moved to DLQ
  Main Queue processes msg3, msg4 normally
  
  DLQ: [msg2] ← inspect later, fix, and replay
```

### Implementation by Platform

**RabbitMQ — Dead Letter Exchange (DLX):**

```python
# Declare main queue with DLX configuration
channel.queue_declare(
    queue='grading_tasks',
    arguments={
        'x-dead-letter-exchange': 'dlx.grading',      # DLX exchange name
        'x-dead-letter-routing-key': 'dlq.grading',  # Routing key for DLQ
        'x-message-ttl': 300000,                      # Optional: TTL (5 min)
    }
)

# Declare the DLQ
channel.queue_declare(queue='dlq.grading')
channel.queue_bind(queue='dlq.grading', exchange='dlx.grading', routing_key='dlq.grading')

# Consumer NACKs with requeue=False → message goes to DLX → DLQ
channel.basic_nack(delivery_tag=tag, requeue=False)
```

**Kafka — Retry + DLQ Topics:**

Kafka has no native DLQ. Implement with retry topics:

```python
# Kafka consumer with retry/DLQ pattern
def consume():
    for message in consumer:
        try:
            process(message)
        except RetriableError:
            retry_count = get_retry_count(message)
            if retry_count < 3:
                # Publish to retry topic with delay
                producer.send(f"exam.submissions.retry.{retry_count + 1}", message)
            else:
                # Exhausted retries → DLQ
                producer.send("exam.submissions.dlq", message)
        except PermanentError:
            # Immediately to DLQ (no retry)
            producer.send("exam.submissions.dlq", message)
```

**Celery — Task Failure Handling:**

```python
@app.task(bind=True, max_retries=3)
def grade_exam(self, submission_id):
    try:
        process(submission_id)
    except Exception as exc:
        if self.request.retries >= self.max_retries:
            # Move to DLQ (custom implementation)
            dead_letter_task.delay(
                task_name='grade_exam',
                args=[submission_id],
                exception=str(exc)
            )
            return  # Don't retry further
        raise self.retry(exc=exc)
```

### Poison Message Detection

A message is "poison" if it will NEVER succeed regardless of retries:
- Malformed payload (deserialization fails)
- References a deleted entity (submission_id doesn't exist)
- Triggers a bug in consumer code (division by zero)

**Detection strategy:** If a message fails with the same exception type 3 times, it's likely poison. Move to DLQ immediately.

### DLQ Processing

DLQ messages need human (or automated) intervention:

1. **Alerting:** Monitor DLQ depth. Alert if > 0 (for critical queues) or > threshold.
2. **Inspection:** Dashboard showing DLQ messages with error details.
3. **Resolution:** Fix the bug or data issue, then replay the message from DLQ.
4. **Expiration:** DLQ messages should have their own TTL (e.g., 30 days). Alert before expiry.

---

## Production Example

**Payment Platform: 3-Stage Retry + DLQ**

```
  Topic: payment.process
  
  Failure → retry.1 (delay 1 min) → retry.2 (delay 5 min) → retry.3 (delay 30 min) → DLQ
  
  Each retry topic has a delay (Kafka doesn't support native delay; use a scheduled consumer or header-based delay).
  After 3 retries spanning ~36 minutes: move to DLQ.
  
  DLQ consumers: alert on-call, create Jira ticket, store for manual review.
```

---

## Revision Box

- **DLQ**: holding area for messages that exhaust retries — prevents queue blocking
- **Poison messages**: will never succeed regardless of retries (bad data, bugs)
- RabbitMQ: native Dead Letter Exchange (DLX) + routing to DLQ
- Kafka: no native DLQ; implement with retry topics + DLQ topic
- Celery: custom DLQ handler after `max_retries` exceeded
- Always **alert on DLQ depth** > 0 for critical queues
- DLQ messages need: inspection, root-cause fix, and replay mechanism
- Separate retriable errors (network timeout) from permanent errors (bad data)

---

## Connections

DLQs handle messages that fail. But what about a more systemic problem: the producer sends faster than the consumer can process? The queue grows unbounded. Memory fills. The broker crashes. This is the **backpressure** problem.

**Next: [Backpressure and Flow Control →](ch09-backpressure.md)**
