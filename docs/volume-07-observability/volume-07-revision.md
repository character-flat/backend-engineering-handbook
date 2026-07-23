# Volume VII: 30-Minute Revision

Speed-run every concept in Volume VII. Use before interviews or when returning to this material after a break.

---

## Structured Logging (Ch 1)
- **JSON logs**: queryable, parseable, machine-readable. Always include timestamp, level, service, trace_id, entity IDs.
- **Correlation ID / request_id**: propagates across all services for end-to-end request tracing.
- Log levels: DEBUG (dev only), INFO (prod baseline), WARN, ERROR, FATAL.
- Log to **stdout** in containers; platform handles collection (Fluentd/Vector → Elasticsearch/Loki → Grafana).
- Never log passwords, tokens, PII.

## Metrics (Ch 2)
- **Counter** (monotonic, use `rate()`), **Gauge** (current value), **Histogram** (distribution/percentiles).
- **RED method** (per service): Rate, Errors, Duration.
- **USE method** (per resource): Utilization, Saturation, Errors.
- **Four Golden Signals** (Google SRE): Latency, Traffic, Errors, Saturation.
- Always track **P99** — averages hide outliers. Label cardinality trap: never per-user_id metrics.

## Distributed Tracing (Ch 3)
- **Trace** = one end-to-end request. **Span** = one operation (parent span ID → tree).
- Context propagation: `traceparent` W3C header carries trace-id + span-id across services.
- Shows **where** time is spent across services — logs alone can't reveal cross-service latency gaps.
- **Sampling**: head-based (decide at start, e.g. 1%) vs tail-based (decide after, keep errors/slow). Tail preferred.

## OpenTelemetry (Ch 4)
- CNCF standard for **vendor-neutral** instrumentation. One SDK for logs + metrics + traces, all correlated.
- **OTel Collector**: receive → process (filter/sample/enrich) → export to any backend.
- **OTLP** = wire protocol. **Semantic conventions** = standard attribute names (`http.method`, `db.system`).
- **Auto-instrumentation**: add spans to HTTP/DB/gRPC without code changes.
- Instrument once → switch backends (Datadog↔Grafana) without re-instrumenting.

## Dashboards & Alerting (Ch 5)
- Dashboard: Four Golden Signals per service (rate, errors, latency P99, saturation).
- Alert on **symptoms** (error rate, latency), not causes (CPU, memory). Every alert must be actionable.
- Severity: Critical (page, <5 min), Warning (ticket), Info (log only, never page).
- Reduce fatigue: SLO-based alerting, aggregation, inhibition, deduplication, routing by team.

## SLI, SLO, SLA (Ch 6)
- **SLI** = metric (what you measure). **SLO** = target (aim for). **SLA** = contract (promise with penalties).
- The Nines: 99.9% = 43 min downtime/month. 99.99% = 4.3 min/month.
- **SLO < SLA** (internal buffer). Start at 99.9% availability + 200ms P99 latency.
- SLOs drive priorities: SLO healthy → ship features. SLO burning → fix reliability.

## Error Budgets (Ch 7)
- Error budget = 100% − SLO. For 99.9%: 0.1% = **43 min/month** of allowed failures.
- **Burn rate alerting**: 14.4× → page, 6× → ticket. Not raw error rate.
- Budget > 50% → ship freely. < 20% → reliability-only. 0 → deployment freeze.
- Aligns product (features) and engineering (stability) around a shared, data-driven tradeoff.

## Incident Response & Postmortems (Ch 8)
- Lifecycle: Detect → Triage → **Mitigate** → Resolve → Postmortem. Mitigate FIRST (rollback, feature flag, failover).
- Severity: SEV-1 (total outage, all hands) to SEV-4 (cosmetic, next sprint).
- Roles: IC (coordinates), Tech Lead (debugs), Comms (stakeholders), Scribe (timeline).
- **Blameless postmortems**: focus on systemic improvements, not blame. Track action items to completion.
- Every SEV-1/SEV-2 gets a postmortem within 48 hours.

## Chaos Engineering (Ch 9)
- **Proactive failure testing** — inject failures to discover weaknesses before real incidents.
- Every experiment needs: **hypothesis**, **steady-state definition**, **blast radius limit**, **abort condition**.
- Start small: one pod → one service → one AZ → one region.
- **Prerequisites**: observability + SLOs + alerting + circuit breakers must exist first.
- **Tools**: Litmus Chaos (K8s), AWS FIS, Gremlin, tc netem (manual).
- **Game days**: scheduled exercises where team practices incident response with controlled chaos.
- Maturity: manual game days → automated experiments → continuous chaos.
