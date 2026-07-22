# Chapter 6: SLI, SLO, and SLA

---

**Volume:** VII — Observability
**Reviewed On:** July 2026
**Primary References:** Google SRE Book, Chapters 4-5

---

## Internal Mechanism

### Definitions

**SLI (Service Level Indicator):** A quantitative measure of service behavior.
```
  Availability SLI: (successful requests / total requests) × 100
  Latency SLI: proportion of requests faster than 200ms
  Throughput SLI: requests processed per second
```

**SLO (Service Level Objective):** Target value for an SLI. Internal commitment.
```
  "99.9% of requests succeed" (availability SLO)
  "95% of requests complete in < 200ms" (latency SLO)
```

**SLA (Service Level Agreement):** Contractual promise with consequences (refund/credits).
```
  "99.95% monthly uptime or customer receives 10% credit"
  SLA < SLO (give yourself margin)
```

### The Nines

| SLO | Downtime/month | Downtime/year |
|-----|---------------|---------------|
| 99% | 7.3 hours | 3.65 days |
| 99.9% | 43 minutes | 8.76 hours |
| 99.95% | 22 minutes | 4.38 hours |
| 99.99% | 4.3 minutes | 52.6 minutes |
| 99.999% | 26 seconds | 5.26 minutes |

### Choosing SLOs

1. Measure current performance (what are you already delivering?)
2. Understand user expectations (what do they need?)
3. Set SLO between current performance and user needs
4. Too high SLO = no room for innovation/maintenance
5. Too low SLO = users unhappy

**Rule:** Start with 99.9% availability and 200ms P99 latency. Adjust based on data.

### Measuring SLOs

```promql
# Prometheus: availability SLI
sum(rate(http_requests_total{status!~"5.."}[30d])) 
/ 
sum(rate(http_requests_total[30d]))

# If result > 0.999 → SLO met ✓
# If result < 0.999 → SLO violated ✗ → error budget consumed
```

---

## Revision Box

- **SLI**: metric (what you measure). **SLO**: target (what you aim for). **SLA**: contract (what you promise).
- SLO should be < SLA (internal buffer). SLI should meet SLO.
- "Nines": 99.9% = 43 min downtime/month. 99.99% = 4.3 min/month.
- Start at 99.9% availability, 200ms P99 latency. Adjust with data.
- SLOs drive **engineering priorities**: if SLO is fine, ship features. If burned, fix reliability.

**Next: [Error Budgets →](ch07-error-budgets.md)**
