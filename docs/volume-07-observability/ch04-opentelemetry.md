# Chapter 4: OpenTelemetry

---

**Volume:** VII — Observability
**Reviewed On:** July 2026
**Official Documentation:** [opentelemetry.io/docs](https://opentelemetry.io/docs/)

---

## What Is OpenTelemetry?

**OpenTelemetry (OTel)** is the CNCF standard for instrumentation. It provides a single, vendor-neutral SDK for logs, metrics, and traces. Instrument once, export to any backend (Prometheus, Jaeger, Datadog, Grafana Cloud).

### Architecture

```
  Application (instrumented with OTel SDK)
       │
       │ OTLP (OpenTelemetry Protocol)
       ▼
  OTel Collector (receives, processes, exports)
       │
       ├── Export traces → Jaeger/Tempo
       ├── Export metrics → Prometheus
       └── Export logs → Loki/Elasticsearch
```

### Why OTel Matters

- **Vendor-neutral**: Switch from Datadog to Grafana without re-instrumenting code
- **Unified**: One SDK for traces + metrics + logs (correlated via trace_id)
- **Auto-instrumentation**: Libraries for HTTP, DB, gRPC that add spans automatically
- **Industry standard**: Supported by every major observability vendor

### Key Components

- **SDK**: Language-specific library (Python, Go, Java, Node.js) for creating telemetry
- **Collector**: Standalone binary that receives, processes, and exports telemetry
- **OTLP**: Wire protocol for transmitting telemetry data
- **Semantic Conventions**: Standard attribute names (`http.method`, `db.system`, `rpc.service`)

---

## Revision Box

- **OpenTelemetry**: CNCF standard for vendor-neutral observability instrumentation
- Unified SDK for **logs + metrics + traces** — all correlated
- **Collector**: receive → process (filter, sample, enrich) → export to any backend
- **OTLP**: standard wire protocol. **Semantic conventions**: standard attribute names.
- Auto-instrumentation: add spans to HTTP/DB/gRPC without code changes
- Instrument with OTel → free to choose/change backend without re-instrumentation

**Next: [Dashboards and Alerting →](ch05-alerting.md)**
