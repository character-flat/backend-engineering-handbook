# Chapter 10: Monoliths vs Microservices and Disaster Recovery

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Primary References:**
- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [AWS Well-Architected — Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/)
- [Sam Newman — Building Microservices](https://www.oreilly.com/library/view/building-microservices-2nd/9781492034018/)

---

## Monolith vs Microservices

### When to Use a Monolith

```
  Start here. Always.
  
  Monolith → proven product-market fit → pain points emerge → extract microservices
  
  NOT:
  Day 1 → 47 microservices → 3 engineers → operational disaster
```

**Monolith advantages:**
- Simple to develop, test, deploy (one codebase, one deploy)
- No network overhead between components (in-process calls)
- ACID transactions across all data (single database)
- Easy debugging (one process, one log stream)

**Monolith disadvantages (at scale):**
- One bug can bring down everything
- Scaling means scaling everything (even the parts that don't need it)
- Deployment = all-or-nothing (long release cycles)
- Technology lock-in (one language, one framework)

### When to Extract Microservices

Extract when you have **organizational pain**, not just technical curiosity:

- Teams step on each other (merge conflicts, coordinated deploys)
- Different components have different scaling needs (CPU-heavy grading vs I/O-heavy notifications)
- Parts need different release cadences (exam engine: slow/stable vs admin dashboard: fast/iterative)
- You have >20 engineers on the same codebase

### The Modular Monolith (Middle Ground)

```
  One deployable. But internally organized as modules with clear boundaries:
  
  ┌─────────────────────────────────────────────────┐
  │ Monolith Process                                 │
  │                                                 │
  │  ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
  │  │ Exam     │ │ Grading  │ │ Notification │   │
  │  │ Module   │ │ Module   │ │ Module       │   │
  │  │          │ │          │ │              │   │
  │  │ Own DB   │ │ Own DB   │ │ Own DB       │   │
  │  │ schema   │ │ schema   │ │ schema       │   │
  │  └──────────┘ └──────────┘ └──────────────┘   │
  │                                                 │
  │  Modules communicate via well-defined interfaces │
  │  NOT direct database access across modules       │
  └─────────────────────────────────────────────────┘
  
  When a module becomes a bottleneck → extract to a service.
  Only extract what hurts. Keep the rest as a monolith.
```

---

## Disaster Recovery (DR)

### Key Metrics

**RTO (Recovery Time Objective):** Maximum acceptable downtime.
- "We must be back online within 1 hour."

**RPO (Recovery Point Objective):** Maximum acceptable data loss.
- "We can afford to lose at most 5 minutes of data."

```
  ← Data Loss (RPO) → ← Downtime (RTO) →
  ─────────────────────|──────────────────|────────
  Last backup      Disaster           Recovery
                   occurs             complete
```

### DR Strategies (cheapest to most resilient)

| Strategy | RTO | RPO | Cost | Description |
|----------|-----|-----|------|-------------|
| **Backup & Restore** | Hours | Hours-Days | $ | Restore from backup after disaster |
| **Pilot Light** | 10-30 min | Minutes | $$ | Minimal core running; scale up on disaster |
| **Warm Standby** | Minutes | Seconds-Minutes | $$$ | Scaled-down copy running; scale up on failover |
| **Multi-Site Active-Active** | Seconds | Near-zero | $$$$ | Full copy in each region (Vol VI, Ch 9) |

### Production DR Checklist

```
  □ Database: automated backups + point-in-time recovery (Vol I, Ch 13)
  □ Cross-region replication for critical data
  □ Runbook: step-by-step recovery procedure (tested quarterly)
  □ DNS failover (Route53 health checks → automatic reroute)
  □ Secrets/config: replicated to DR region
  □ DR drill: simulate disaster quarterly, measure actual RTO/RPO
  □ Immutable infrastructure: can recreate from IaC (Terraform)
```

---

## Revision Box

- **Start monolith**, extract microservices only for organizational/scaling pain
- **Modular monolith**: monolith with clear internal module boundaries — best middle ground
- Extract when: teams conflict, components scale differently, release cadences differ
- **RTO**: max downtime. **RPO**: max data loss. Define both before designing DR.
- **DR strategies**: Backup (cheapest, slowest) → Active-Active (most expensive, fastest)
- Test DR quarterly — an untested DR plan is not a plan
- Microservices add: network complexity, distributed transactions, operational overhead

---

## Connections

This concludes Volume VI. You can now scale from a single monolith to globally distributed microservices with disaster recovery.

Volume VII addresses: once you've built this complex system, how do you know it's working?

**Next Volume: [Observability →](../volume-07-observability/README.md)**
