# Volume VII: Interview Cheat Sheet

Use this 5 minutes before walking into an observability / SRE interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| Logs vs metrics vs traces? | Logs: what happened (events). Metrics: how much (aggregates). Traces: where time was spent (request path). |
| What is a correlation ID? | Unique request_id propagated across all services. Links logs from different services for one request. |
| RED vs USE? | RED (per service): Rate, Errors, Duration. USE (per resource): Utilization, Saturation, Errors. |
| Four Golden Signals? | Latency, Traffic, Errors, Saturation (Google SRE). |
| What is OpenTelemetry? | CNCF standard: one SDK for logs + metrics + traces. Vendor-neutral. Instrument once, export anywhere. |
| SLI vs SLO vs SLA? | SLI = metric (measure). SLO = target (aim). SLA = contract (promise with penalties). |
| What is an error budget? | 100% − SLO. For 99.9%: 0.1% = 43 min/month allowed failures. Balances features vs reliability. |
| Burn rate alerting? | Alert on rate of budget consumption. 14.4× = page (budget gone in 1 hour). 6× = ticket. |
| Head vs tail sampling? | Head: decide at start (random %). Tail: decide after (keep errors/slow). Tail preferred for quality. |
| What is a blameless postmortem? | Focus on systemic improvements, not individual blame. "What failed" not "who failed." |
| P99 vs average latency? | Average hides outliers. P99 = 99% of requests are faster than this. Always track P99. |
| What is alert fatigue? | Too many non-actionable alerts → team ignores them → misses real incidents. |
| What is chaos engineering? | Proactively inject failures to discover weaknesses before real incidents. Requires observability + SLOs first. |
| Chaos experiment requirements? | Hypothesis, steady-state definition, blast radius limit, abort condition. Start small (one pod). |

---

## Three Pillars Quick Reference

```
            Logs              Metrics           Traces
Granularity Per event         Aggregated        Per request
Cardinality High (free text)  Low (labels)      Medium (spans)
Cost        Expensive at scale Cheap             Medium
Best For    Debugging         Alerting/trends   Latency diagnosis
Storage     ELK/Loki          Prometheus/TSDB   Jaeger/Tempo
```

---

## SLO Math

```
SLO        Error Budget    Monthly Downtime    Annual Downtime
99%        1%              7.3 hours           3.65 days
99.9%      0.1%            43 minutes          8.76 hours
99.95%     0.05%           21.6 minutes        4.38 hours
99.99%     0.01%           4.3 minutes         52.6 minutes
99.999%    0.001%          26 seconds           5.26 minutes

Burn rate = actual_error_rate / allowed_error_rate
14.4× burn rate = budget gone in 1 hour → page immediately
6× burn rate = budget gone in 4 hours → create ticket
```

---

## OTel Collector Pipeline

```
Receivers          Processors         Exporters
  ├─ OTLP            ├─ Batch           ├─ Jaeger (traces)
  ├─ Prometheus       ├─ Filter          ├─ Prometheus (metrics)
  ├─ Fluent           ├─ Sampling        ├─ Loki (logs)
  └─ StatsD           ├─ Attributes      ├─ Datadog
                      └─ Memory Limiter  └─ S3 (archive)
```

---

## Incident Response Lifecycle

```
1. DETECT     → Alert fires (automated) or user reports
2. TRIAGE     → Assign severity (SEV-1 to SEV-4), page on-call
3. MITIGATE   → Rollback, feature flag off, failover (STOP THE BLEEDING)
4. RESOLVE    → Root cause fix, deploy, verify
5. POSTMORTEM → Timeline, root cause, action items (within 48h for SEV-1/2)

Roles: IC (coordinates), Tech Lead (debugs), Comms (stakeholders), Scribe (timeline)
```

---

## Prometheus Query Patterns

```promql
# Error rate (RED)
rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])

# P99 latency
histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))

# Saturation (queue depth)
avg_over_time(queue_depth[5m])

# Burn rate (for SLO 99.9%)
1 - (rate(http_requests_total{status!~"5.."}[1h]) / rate(http_requests_total[1h])) 
  / 0.001   # 0.001 = error budget for 99.9%
```

---

## Principal-Level Keywords

- **Tail-based sampling** (not just "sample 1%")
- **Burn rate** (not just "error rate high")
- **Semantic conventions** (not just "add trace attributes")
- **Exemplars** (not just "link metrics to traces")
- **Log-based metrics** (not just "parse logs")
- **Error budget policy** (not just "deploy freeze")
- **Multi-window alerting** (not just "threshold alert")

---

## Common Traps

**Trap:** "We have logs, so we don't need traces."
**Answer:** Logs tell you what happened in each service. Traces show the path and timing across services. Without traces, you can't diagnose cross-service latency — you'd be grepping logs by timestamp.

**Trap:** "Alert on CPU > 80%."
**Answer:** Alert on symptoms (error rate, latency), not causes. High CPU with normal error rate = fine. Normal CPU with errors = problem. CPU is a signal for investigation, not paging.

**Trap:** "Five nines (99.999%) for everything."
**Answer:** 99.999% = 5 minutes/year downtime. Requires multi-region active-active, no maintenance windows, automated everything. Start at 99.9% and increase only where business justifies the cost.

**Trap:** "We do postmortems but nothing changes."
**Answer:** Track action items with owners and deadlines. If action items aren't completed, the postmortem process is theater. Review completion rate monthly.
