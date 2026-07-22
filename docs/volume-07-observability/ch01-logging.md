# Chapter 1: Structured Logging

---

**Volume:** VII — Observability
**Reviewed On:** July 2026

---

## Problem Statement

Your grading service logs: `Error processing submission`. Which submission? Which exam? Which user? When? What error? On which server? This log is useless for debugging.

---

## Internal Mechanism

### Structured vs. Unstructured

```
  Unstructured:
  2026-07-23 14:30:05 ERROR Error processing submission for user

  Structured (JSON):
  {
    "timestamp": "2026-07-23T14:30:05.123Z",
    "level": "ERROR",
    "service": "grading-service",
    "instance": "grading-7f8b9c-abc12",
    "trace_id": "4bf92f3577b34da6",
    "span_id": "00f067aa0ba902b7",
    "message": "Failed to compute grade",
    "submission_id": "sub_839271",
    "exam_id": 1042,
    "student_id": 7891,
    "error": "DivisionByZero",
    "stack_trace": "..."
  }
```

Structured logs are **queryable**: `WHERE submission_id = "sub_839271" AND level = "ERROR"`.

### Correlation IDs (Request IDs)

Every request gets a unique ID that propagates through all services:

```
  Browser → API Gateway (generates request_id: "req_abc123")
           → Exam Service (logs with request_id: "req_abc123")
           → Grading Service (logs with request_id: "req_abc123")
           → Notification Service (logs with request_id: "req_abc123")
  
  To debug: search all logs for request_id = "req_abc123"
  See the entire journey of one request across all services.
```

### Log Levels

| Level | Use | Example |
|-------|-----|---------|
| DEBUG | Development diagnostics | "Entering function X with params Y" |
| INFO | Normal operations | "Exam 1042 submission received" |
| WARN | Degraded but operational | "Retry 2/3 to grading service" |
| ERROR | Operation failed | "Failed to save grade: DB timeout" |
| FATAL | System cannot continue | "Cannot connect to database on startup" |

**Production rule:** INFO and above. DEBUG only when actively diagnosing an issue (and only for that specific service/module).

### Log Pipeline

```
  Application → stdout (structured JSON)
       │
       ▼
  Log collector (Fluentd/Fluent Bit/Vector)
       │
       ▼
  Log storage (Elasticsearch/Loki/CloudWatch Logs)
       │
       ▼
  Visualization (Kibana/Grafana)
```

---

## Revision Box

- **Structured logs** (JSON): queryable, parseable, include context
- **Correlation ID** (request_id/trace_id): follows a request across all services
- Always include: timestamp, level, service, instance, trace_id, relevant entity IDs
- Never log: passwords, tokens, PII (or mask them)
- Log to **stdout** in containers; let the platform handle collection
- Production levels: INFO and above. DEBUG = temporary for active investigation.

**Next: [Metrics →](ch02-metrics.md)**
