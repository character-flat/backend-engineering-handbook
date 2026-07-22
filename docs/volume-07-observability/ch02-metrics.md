# Chapter 2: Metrics

---

**Volume:** VII — Observability
**Reviewed On:** July 2026
**Key Technologies:** Prometheus, Grafana, Datadog, CloudWatch

---

## Internal Mechanism

### Metric Types

**Counter:** Monotonically increasing. Only goes up (resets on restart).
```
  http_requests_total{method="POST", endpoint="/submissions", status="201"} = 45692
  
  Use: Request count, error count, bytes transferred.
  Query: rate(http_requests_total[5m]) → requests/second
```

**Gauge:** Can go up or down. Current value.
```
  active_connections{service="grading"} = 142
  queue_depth{queue="grading_tasks"} = 5023
  
  Use: Queue depth, active connections, temperature, memory usage.
```

**Histogram:** Samples values into configurable buckets. Computes percentiles.
```
  http_request_duration_seconds_bucket{le="0.1"} = 40000    ← <100ms
  http_request_duration_seconds_bucket{le="0.5"} = 48000    ← <500ms
  http_request_duration_seconds_bucket{le="1.0"} = 49500    ← <1s
  http_request_duration_seconds_bucket{le="+Inf"} = 50000   ← all
  
  Use: Latency distribution, request sizes.
  Query: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```

### RED Method (Request-oriented)

For every service, track:
- **R**ate: requests/second
- **E**rrors: errors/second (or error rate %)
- **D**uration: latency percentiles (P50, P95, P99)

### USE Method (Resource-oriented)

For every resource (CPU, memory, disk, network), track:
- **U**tilization: % of capacity used
- **S**aturation: queue depth / work waiting
- **E**rrors: error count

### The Four Golden Signals (Google SRE)

1. **Latency**: time to serve a request (P50, P95, P99)
2. **Traffic**: requests/second
3. **Errors**: error rate
4. **Saturation**: how "full" is the service (queue depth, CPU, memory)

### Prometheus Architecture

```
  Services expose /metrics endpoint (pull model)
       │
  Prometheus scrapes every 15s
       │
  Stores time-series data (TSDB)
       │
  Grafana queries Prometheus → dashboards
  AlertManager evaluates rules → sends alerts (PagerDuty, Slack)
```

---

## Revision Box

- **Counter**: monotonic (rate/total). **Gauge**: current value. **Histogram**: distribution/percentiles.
- **RED method**: Rate, Errors, Duration — for every service
- **USE method**: Utilization, Saturation, Errors — for every resource
- **Four Golden Signals**: Latency, Traffic, Errors, Saturation
- Prometheus: pull-based scraping, TSDB storage, PromQL queries
- Always track P99 latency (not just average — averages hide outliers)
- Label cardinality: don't create a metric per user_id (explodes storage)

**Next: [Distributed Tracing →](ch03-tracing.md)**
