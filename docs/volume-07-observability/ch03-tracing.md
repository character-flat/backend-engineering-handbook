# Chapter 3: Distributed Tracing

---

**Volume:** VII — Observability
**Reviewed On:** July 2026

---

## Problem Statement

A student's exam submission takes 5 seconds instead of 200ms. The request passes through API Gateway → Exam Service → Grading Service → Database. Which service is slow? Logs show each service took "normal" time individually. But the total is 5 seconds. Where's the gap?

**Distributed tracing** shows the entire request journey with timing at each step.

---

## Internal Mechanism

### Traces and Spans

```
  Trace: one end-to-end request
  ├── Span: API Gateway (50ms)
  │   └── Span: Exam Service (120ms)
  │       ├── Span: DB query (15ms)
  │       └── Span: Grading Service call (4800ms) ← THE BOTTLENECK
  │           ├── Span: ML model inference (4750ms) ← ROOT CAUSE
  │           └── Span: Save grade (50ms)
  └── Total: 5020ms
```

Each **span** records:
- Operation name
- Service name
- Start time and duration
- Parent span ID (creates the tree)
- Tags/attributes (exam_id, student_id, error)
- Status (OK, ERROR)

### Context Propagation

The trace ID must travel with the request across service boundaries:

```
  HTTP header: traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
                            ──  ────────────────────────────────  ────────────────  ──
                            ver       trace-id                     parent-span-id   flags
  
  Each service:
  1. Extracts trace context from incoming request
  2. Creates a child span (new span-id, same trace-id)
  3. Propagates trace context to outgoing requests
```

### Sampling

Tracing every request at high traffic is expensive. **Sampling** reduces volume:

- **Head-based sampling**: Decide at request start (e.g., sample 1% of requests)
- **Tail-based sampling**: Collect all spans, decide after completion (keep errors, slow requests)

Production: 1-10% sampling for normal traffic. 100% for errors and slow requests.

### Tools

| Tool | Type | Notes |
|------|------|-------|
| Jaeger | Open source | CNCF graduated, popular |
| Zipkin | Open source | Earlier standard |
| Tempo (Grafana) | Open source | Integrates with Grafana stack |
| Datadog APM | Commercial | All-in-one observability |
| AWS X-Ray | Managed | AWS-native tracing |

---

## Revision Box

- **Trace**: one end-to-end request across services. **Span**: one operation within a trace.
- **Context propagation**: trace-id travels in HTTP headers (`traceparent` — W3C standard)
- Traces show WHERE time is spent across services — logs can't do this
- **Sampling**: 1-10% normal, 100% for errors/slow requests (tail-based preferred)
- Combine with logs (correlation via trace_id) and metrics for full observability

**Next: [OpenTelemetry →](ch04-opentelemetry.md)**
