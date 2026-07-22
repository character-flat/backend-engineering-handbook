# Chapter 6: Celery and Distributed Task Queues

---

**Volume:** IV — Messaging & Stream Processing
**Reviewed On:** July 2026
**Latest Stable Version:** Celery 5.4.x (2026)
**Common Production Versions:** Celery 5.x
**Official Documentation:** [Celery Docs](https://docs.celeryq.dev/en/stable/)
**Primary References:**
- [Celery Best Practices](https://docs.celeryq.dev/en/stable/userguide/tasks.html)
- [Celery with Django](https://docs.celeryq.dev/en/stable/django/first-steps-with-django.html)

---

## Problem Statement

Your examination platform (Python/Django) needs to:

1. Grade exams asynchronously (CPU-intensive, 30s per exam)
2. Send email notifications (I/O-bound, depends on external SMTP)
3. Generate PDF certificates (CPU-intensive, 10s per certificate)
4. Sync results to university LMS (network call, may timeout)
5. Retry failed operations with exponential backoff

You could write a Kafka consumer or a RabbitMQ consumer from scratch. But in a Python ecosystem, **Celery** provides all of this out of the box: task definition, worker management, retries, scheduling, result tracking, and monitoring.

---

## Internal Mechanism

### Architecture

```
  ┌──────────────┐     ┌───────────────┐     ┌──────────────────┐
  │ Web App      │     │ Message Broker │     │ Celery Workers   │
  │ (Django/     │────→│ (RabbitMQ or  │────→│ (process tasks)  │
  │  Flask/      │     │  Redis)        │     │                  │
  │  FastAPI)    │     │               │     │  Worker 1        │
  │              │     │ [task queue]   │     │  Worker 2        │
  │ .delay()     │     │               │     │  Worker 3        │
  └──────────────┘     └───────────────┘     └──────┬───────────┘
                                                     │
                                              ┌──────▼───────────┐
                                              │ Result Backend   │
                                              │ (Redis/DB/None)  │
                                              │ Store task       │
                                              │ results/status   │
                                              └──────────────────┘
```

**Components:**
- **Client (producer)**: Your web application. Calls `task.delay()` to enqueue work.
- **Broker**: RabbitMQ or Redis. Holds the task messages until workers fetch them.
- **Worker**: A Celery process that pulls tasks from the broker and executes them.
- **Result Backend**: Optional storage for task results (Redis, database, or none for fire-and-forget).

### Defining and Calling Tasks

```python
# tasks.py
from celery import Celery

app = Celery('exam_platform', broker='amqp://rabbitmq:5672')

@app.task(bind=True, max_retries=3, default_retry_delay=60)
def grade_exam(self, submission_id):
    """Grade a student's exam submission."""
    try:
        submission = get_submission(submission_id)
        score = compute_grade(submission)
        save_grade(submission_id, score)
        return {'submission_id': submission_id, 'score': score}
    except GradingServiceError as exc:
        # Retry with exponential backoff
        raise self.retry(exc=exc, countdown=2 ** self.request.retries * 60)

@app.task(rate_limit='100/m')  # Max 100 emails per minute
def send_notification_email(student_id, exam_id, score):
    """Send grade notification email."""
    student = get_student(student_id)
    send_email(student.email, f"Your score: {score}")

@app.task(queue='pdf_generation')  # Route to specific queue
def generate_certificate(student_id, exam_id):
    """Generate PDF certificate for passing students."""
    pdf = render_certificate(student_id, exam_id)
    upload_to_s3(pdf)
```

```python
# views.py (Django/Flask)
from tasks import grade_exam, send_notification_email

def submit_exam(request, exam_id):
    submission = save_submission(request.data)
    
    # Dispatch async tasks
    grade_exam.delay(submission.id)  # Fire-and-forget
    
    # Chain: grade → notify → certificate
    from celery import chain
    workflow = chain(
        grade_exam.s(submission.id),
        send_notification_email.s(submission.student_id, exam_id),
        generate_certificate.s(submission.student_id, exam_id)
    )
    workflow.apply_async()
    
    return Response({'status': 'submitted'}, status=202)
```

### Task Routing

Route different tasks to different queues (processed by different workers):

```python
# celery_config.py
app.conf.task_routes = {
    'tasks.grade_exam': {'queue': 'grading'},
    'tasks.send_notification_email': {'queue': 'notifications'},
    'tasks.generate_certificate': {'queue': 'pdf_generation'},
}

# Start workers for specific queues:
# celery -A tasks worker --queues=grading --concurrency=4
# celery -A tasks worker --queues=notifications --concurrency=20
# celery -A tasks worker --queues=pdf_generation --concurrency=2
```

**Why separate queues?**
- Grading is CPU-bound: 4 workers (matches CPU cores)
- Notifications are I/O-bound: 20 workers (waiting on SMTP)
- PDF generation is memory-intensive: 2 workers (limited RAM)

This is a **bulkhead** (Volume II, Ch 12) implemented via queue routing.

### Retry Strategies

```python
@app.task(bind=True, max_retries=5, autoretry_for=(ConnectionError, TimeoutError))
def sync_to_lms(self, student_id, grade_data):
    """Sync grade to university LMS. Retries on network failure."""
    try:
        response = lms_client.post('/grades', json=grade_data, timeout=10)
        response.raise_for_status()
    except (ConnectionError, TimeoutError) as exc:
        # Exponential backoff: 1min, 2min, 4min, 8min, 16min
        raise self.retry(exc=exc, countdown=60 * (2 ** self.request.retries))
```

**Retry behaviors:**
- `max_retries`: Total retry attempts
- `countdown`: Seconds before retry (supports exponential backoff)
- `autoretry_for`: Exception types that trigger automatic retry
- `retry_backoff`: Built-in exponential backoff (Celery 4.1+)
- `retry_jitter`: Add randomness to prevent thundering herd (Volume III, Ch 5)

### Task Workflows (Canvas)

Celery provides primitives for complex workflows:

```python
from celery import chain, group, chord

# Chain: sequential execution
# grade → notify → certificate
chain(grade_exam.s(sub_id), notify.s(), certificate.s())()

# Group: parallel execution
# Grade 100 exams in parallel
group(grade_exam.s(sub_id) for sub_id in submission_ids)()

# Chord: parallel tasks + callback when all complete
# Grade all exams, then update leaderboard
chord(
    group(grade_exam.s(sub_id) for sub_id in submission_ids),
    update_leaderboard.si(exam_id)
)()
```

### Broker Choice: RabbitMQ vs. Redis

| | RabbitMQ (recommended) | Redis |
|---|---|---|
| Durability | Quorum queues (Raft) | AOF/RDB (weaker) |
| Routing | Full AMQP (exchanges, bindings) | Basic (list-based) |
| Priority queues | ✓ Native | ✗ Not supported |
| Message TTL | ✓ Per-message | Limited |
| Cluster HA | Quorum queues | Redis Cluster (not designed for queuing) |
| Simplicity | Needs RabbitMQ setup | Often already deployed for caching |
| Performance | Higher latency | Lower latency |

**Production recommendation:** RabbitMQ for serious task queue deployments. Redis for development/small scale or when you already have Redis and don't want another service.

### Monitoring: Flower

```bash
# Celery Flower — real-time web monitor
celery -A tasks flower --port=5555

# Shows:
# - Active/completed/failed tasks
# - Worker status and resource usage
# - Task execution times
# - Queue lengths
# - Retry history
```

---

## Production Example

**Examination Platform: Complete Celery Architecture**

```
  Django Web ──→ RabbitMQ ──→ Workers
  
  Queues:
  ├── grading (4 workers, 1 per core, prefork pool)
  │     grade_exam, regrade_exam
  │
  ├── notifications (20 workers, gevent pool for I/O)
  │     send_email, send_sms, send_push
  │
  ├── pdf (2 workers, prefork pool, high memory)
  │     generate_certificate, generate_transcript
  │
  ├── sync (10 workers, gevent pool)
  │     sync_to_lms, webhook_delivery
  │
  └── scheduled (Celery Beat)
        cleanup_expired_sessions (every hour)
        generate_daily_report (daily at 2am)
        retry_failed_webhooks (every 5 minutes)
  
  Result Backend: Redis (for tasks that need return values)
  Dead Letter: Failed tasks → DLQ after max retries (Ch 8)
  Monitoring: Flower + Prometheus metrics exporter
```

---

## Failure Story

A team ran Celery workers with `--concurrency=50` using the default prefork (multiprocessing) pool. Each worker spawned 50 processes. On a 4-core machine, this meant 50 processes fighting for 4 CPUs. Context switching ate 40% of CPU. Grading that should take 30s took 120s.

**Root cause:** Prefork pool is for CPU-bound work. 50 processes on 4 cores = extreme oversubscription.

**Fix:**
- Grading workers: `--concurrency=4 --pool=prefork` (CPU-bound, match core count)
- Notification workers: `--concurrency=100 --pool=gevent` (I/O-bound, green threads)
- PDF workers: `--concurrency=2 --pool=prefork` (CPU + memory intensive)

**Rule of thumb:**
- CPU-bound tasks: `concurrency = CPU cores` with prefork pool
- I/O-bound tasks: `concurrency = 10-100×` with gevent/eventlet pool

---

## Common Mistakes

**Mistake 1: Passing large objects in task arguments.**

```python
# WRONG — serializing 10MB of data through the broker
grade_exam.delay(large_submission_object)

# RIGHT — pass an ID, fetch inside the task
grade_exam.delay(submission_id)
```

Task arguments are serialized (JSON/pickle) and stored in the broker. Large payloads slow the broker and waste memory. Always pass IDs and fetch data inside the task.

**Mistake 2: Not making tasks idempotent.**

Tasks can be executed more than once (broker redelivery, worker crash mid-task, explicit retry). If `grade_exam` is called twice for the same submission, it should produce the same result — not grade twice and average.

```python
@app.task(bind=True)
def grade_exam(self, submission_id):
    # Idempotency check
    if Grade.objects.filter(submission_id=submission_id).exists():
        return  # Already graded, skip
    # ... grade logic
```

**Mistake 3: Ignoring task visibility timeout.**

If a task takes longer than the broker's visibility timeout (RabbitMQ `consumer_timeout`, default 30 min in RabbitMQ 3.12+), the broker assumes the consumer died and redelivers the message. Now the task runs twice concurrently.

Set `task_time_limit` in Celery AND ensure broker timeout > task duration.

**Mistake 4: Using the result backend for everything.**

Storing results in Redis for every fire-and-forget task wastes memory. Set `ignore_result=True` for tasks where you don't need the return value.

```python
@app.task(ignore_result=True)
def send_notification_email(student_id, message):
    # Fire and forget — no need to store result
    send_email(...)
```

**Mistake 5: Not handling broker connection failures.**

If RabbitMQ is briefly unavailable, `task.delay()` throws `ConnectionError`. Handle it:

```python
try:
    grade_exam.delay(submission_id)
except ConnectionError:
    # Fallback: save to a local retry table, process later
    FailedTaskQueue.objects.create(task='grade_exam', args=[submission_id])
```

---

## Interview Translation

**Question: "How would you design an async task processing system?"**

**Principal answer:** "I'd use Celery with RabbitMQ for a Python/Django stack. The architecture separates concerns via task routing: CPU-bound tasks (grading) get prefork workers sized to CPU cores, I/O-bound tasks (notifications, webhooks) get gevent workers with high concurrency. Task arguments are IDs, not data (fetch inside the task). All tasks are idempotent — critical because at-least-once delivery means duplicates are possible. I'd use Celery canvas (chains, chords) for multi-step workflows, with explicit retry strategies including exponential backoff and jitter. The result backend (Redis) is used only for tasks that need return values; fire-and-forget tasks set `ignore_result=True`. Monitoring via Flower + Prometheus tracks queue depth (backpressure indicator), task latency, and failure rate. Dead letter routing handles permanently failing tasks. For alternatives at larger scale or polyglot environments, I'd consider Temporal for complex workflows or direct Kafka consumer groups if the workload is event-stream-oriented rather than task-oriented."

---

## Summary Diagram

```
  Celery Architecture
  
  ┌─────────────────────────────────────────────────────────────┐
  │                     Web Application                         │
  │  grade_exam.delay(sub_id)                                   │
  │  chain(grade, notify, cert).apply_async()                   │
  └────────────────────────────┬────────────────────────────────┘
                               │ serialize + publish
                               ▼
  ┌─────────────────────────────────────────────────────────────┐
  │              Message Broker (RabbitMQ)                       │
  │                                                             │
  │  Queue: grading        [task1, task2, task3]                 │
  │  Queue: notifications  [task4, task5]                        │
  │  Queue: pdf            [task6]                               │
  │  Queue: DLQ            [failed_task7]                        │
  └──────┬──────────────┬──────────────────┬────────────────────┘
         │              │                  │
         ▼              ▼                  ▼
  ┌────────────┐ ┌────────────┐    ┌────────────┐
  │ Workers    │ │ Workers    │    │ Workers    │
  │ (grading)  │ │ (notify)   │    │ (pdf)      │
  │ prefork×4  │ │ gevent×100 │    │ prefork×2  │
  │ CPU-bound  │ │ I/O-bound  │    │ memory     │
  └──────┬─────┘ └────────────┘    └────────────┘
         │
         ▼
  ┌─────────────────┐
  │ Result Backend  │
  │ (Redis)         │
  │ {task_id: result}│
  └─────────────────┘
```

---

## Revision Box

- **Celery**: Python distributed task queue. Broker (RabbitMQ/Redis) + Workers + optional Result Backend.
- `task.delay(args)` = enqueue. Workers pull and execute.
- **Task routing**: different queues for different task types (bulkhead pattern)
- **Pools**: prefork (CPU-bound, concurrency = cores), gevent/eventlet (I/O-bound, high concurrency)
- **Pass IDs, not objects** in task arguments (small serialized payloads)
- **All tasks must be idempotent** (at-least-once delivery = possible duplicates)
- **Retry**: exponential backoff + jitter, `max_retries`, `autoretry_for`
- **Canvas**: chain (sequential), group (parallel), chord (parallel + callback)
- **Result backend**: Redis for tasks needing return values; `ignore_result=True` for fire-and-forget
- **Monitoring**: Flower (web UI), Prometheus exporter, queue depth alerts
- Broker recommendation: RabbitMQ (quorum queues) for production, Redis for dev/simple cases

---

## Connections

Both Kafka and RabbitMQ/Celery handle the happy path well. But what about messages that permanently fail to process? A malformed event that crashes every consumer. A task that always times out. If you retry forever, it blocks the queue. If you discard it, you lose data. The answer is the **Dead Letter Queue**.

**Next: [NATS and JetStream →](ch07-nats-jetstream.md)**
