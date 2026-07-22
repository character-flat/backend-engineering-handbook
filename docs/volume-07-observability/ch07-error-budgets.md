# Chapter 7: Error Budgets

---

**Volume:** VII — Observability
**Reviewed On:** July 2026

---

## Internal Mechanism

### What Is an Error Budget?

If your SLO is 99.9% availability over 30 days:
- Allowed "error" time: 0.1% of 30 days = **43 minutes**
- This 43 minutes is your **error budget**

You can "spend" it on: deployments, experiments, maintenance, incidents.

```
  Month starts: Budget = 43 minutes
  
  Day 5: Deploy causes 5 minutes of elevated errors → Budget remaining: 38 min
  Day 12: Dependency outage → 10 minutes impact → Budget remaining: 28 min
  Day 20: Still 28 minutes remaining → safe to deploy new features
  
  If budget hits 0: FREEZE deployments. Focus on reliability until budget replenishes.
```

### Burn Rate Alerting

Instead of alerting when SLO is violated (too late), alert on the **rate** at which budget is being consumed:

```
  Budget: 43 minutes over 30 days
  Normal burn rate: 1x (consuming budget at expected pace)
  
  Alert at 14.4x burn rate (1-hour window):
  "At this rate, you'll exhaust your monthly budget in 2 hours"
  → Page the on-call immediately
  
  Alert at 6x burn rate (6-hour window):
  "At this rate, you'll exhaust your monthly budget in 5 days"
  → Create a ticket, investigate soon
```

### Decision Framework

| Budget Status | Action |
|--------------|--------|
| Budget > 50% remaining | Ship features freely, experiment |
| Budget 20-50% remaining | Proceed cautiously, limit risky deploys |
| Budget < 20% remaining | Reliability-only work, no new features |
| Budget exhausted | Deployment freeze until budget replenishes |

### Why Error Budgets Work

- Aligns **product** (wants features) and **reliability** (wants stability)
- Makes the tradeoff explicit and data-driven
- Gives permission to take calculated risks (deploy during budget surplus)
- Gives authority to slow down (freeze during budget deficit)
- Removes "who's right" arguments — the budget decides

---

## Revision Box

- **Error budget** = 100% - SLO. For 99.9% SLO: 0.1% = 43 min/month of allowed failures.
- Budget is "spent" by incidents, bad deploys, maintenance windows.
- **Burn rate alerting**: alert on rate of budget consumption, not raw error rate.
- Budget > 50% → ship freely. Budget < 20% → reliability work only. Budget = 0 → freeze.
- Error budgets align product and engineering around a shared reliability target.

**Next: [Incident Response and Postmortems →](ch08-incidents.md)**
