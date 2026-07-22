# Chapter 5: Dashboards and Alerting

---

**Volume:** VII — Observability
**Reviewed On:** July 2026

---

## Problem Statement

Your system has 500 metrics. You create 200 alerts. The on-call engineer's phone buzzes 40 times per shift. Most are false positives or non-actionable. They start ignoring alerts. A real outage goes unnoticed for 20 minutes. This is **alert fatigue**.

---

## Internal Mechanism

### Dashboard Design Principles

**The Four Golden Signals dashboard** (one per service):
```
  ┌─────────────────────────────────────────────────────┐
  │ Grading Service — Production                        │
  ├──────────────────────┬──────────────────────────────┤
  │ Request Rate (req/s) │ Error Rate (%)               │
  │ [graph: 500 req/s]   │ [graph: 0.1%]               │
  ├──────────────────────┼──────────────────────────────┤
  │ Latency P99 (ms)     │ Saturation (queue depth)     │
  │ [graph: 150ms]       │ [graph: 45 messages]         │
  └──────────────────────┴──────────────────────────────┘
```

### Alerting Rules

**Good alert**: actionable, urgent, indicates user impact.
**Bad alert**: informational, non-urgent, or not actionable by the on-call.

**Alert on symptoms (user-facing), not causes:**
- ✓ "Error rate > 1% for 5 minutes" (symptom — users affected)
- ✗ "CPU > 80%" (cause — might not affect users, might auto-scale)

**Severity levels:**
- **Critical (page):** User-facing impact right now. Needs human in <5 min.
- **Warning (ticket):** Degradation that needs attention within hours/days.
- **Info (log):** Notable but not actionable. Don't page.

### Reducing Alert Fatigue

1. **Alert on SLO burn rate** (Ch 7), not raw metrics
2. **Aggregate**: alert on "5 pods unhealthy" not "pod X unhealthy" (might be transient)
3. **Inhibit**: if database is down, suppress all alerts from services that depend on it
4. **Deduplicate**: group related alerts into one notification
5. **Route**: different teams get different alerts (DB alerts → DBA, not frontend team)

---

## Revision Box

- Dashboard: Four Golden Signals per service (rate, errors, latency, saturation)
- Alert on **symptoms** (error rate, latency) not causes (CPU, memory)
- Every alert must be **actionable** — if you can't act on it, delete it
- Severity: critical (page), warning (ticket), info (log only)
- Reduce fatigue: SLO-based alerting, aggregation, inhibition, deduplication
- Grafana + Prometheus + AlertManager = the standard open-source stack

**Next: [SLI, SLO, and SLA →](ch06-slo.md)**
