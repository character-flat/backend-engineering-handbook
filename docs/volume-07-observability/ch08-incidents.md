# Chapter 8: Incident Response and Postmortems

---

**Volume:** VII — Observability
**Reviewed On:** July 2026
**Primary References:** Google SRE Book, Chapter 15; PagerDuty Incident Response Guide

---

## Internal Mechanism

### Incident Lifecycle

```
  Detection → Triage → Mitigation → Resolution → Postmortem
       │          │          │            │            │
    Alert     Severity   Stop the     Fix root     Document
    fires     assessed   bleeding     cause        & improve
```

### Severity Levels

| Severity | Impact | Response | Example |
|----------|--------|----------|---------|
| SEV-1 | Total outage, data loss, security breach | All hands, war room, exec notification | Database down, data leak |
| SEV-2 | Major feature broken, significant user impact | On-call + backup, dedicated channel | Payment processing failed |
| SEV-3 | Minor feature degraded, limited impact | On-call investigates, normal hours | Slow PDF generation |
| SEV-4 | Cosmetic, no user impact | Ticket for next sprint | Dashboard typo |

### Incident Roles

- **Incident Commander (IC)**: Coordinates response. Doesn't debug — delegates.
- **Tech Lead**: Directs technical investigation and mitigation.
- **Communications**: Updates stakeholders, status page, customers.
- **Scribe**: Documents timeline, decisions, actions in real time.

### Mitigation Before Root Cause

```
  WRONG: Spend 2 hours debugging while users are affected
  RIGHT: Mitigate first (rollback, failover, scale up), then debug at leisure
  
  Mitigation options (fastest to slowest):
  1. Rollback the last deploy (< 2 min)
  2. Toggle feature flag off (< 1 min)
  3. Failover to standby (< 5 min)
  4. Scale up capacity (< 10 min)
  5. Apply hotfix (30+ min)
```

### Blameless Postmortem

**Purpose:** Learn and prevent recurrence. NOT assign blame.

**Template:**
```
  Title: Grading Service Outage — July 23, 2026
  Duration: 14:30 - 15:05 UTC (35 minutes)
  Impact: 12,000 students could not submit exams
  Severity: SEV-2
  
  Summary: A database migration removed an index that was required by the 
  grading query. Query time went from 5ms to 30s, causing timeouts.
  
  Timeline:
  14:30 - Alert: grading_service error rate > 5%
  14:32 - On-call acknowledges, begins investigation
  14:38 - Identified: DB query timeout. EXPLAIN shows full table scan.
  14:42 - Mitigation: Rolled back migration (index restored)
  14:45 - Error rate dropping
  15:05 - Fully recovered. All queued submissions processed.
  
  Root Cause: Migration script dropped index idx_exam_question 
  without verifying query dependencies.
  
  Action Items:
  1. [P0] Add index dependency check to migration CI pipeline
  2. [P1] Add EXPLAIN-based regression test for critical queries
  3. [P2] Create runbook for "grading service slow" alert
  
  Lessons Learned:
  - Database migrations need query-impact analysis before approval
  - Rollback was fast because we use reversible migrations
```

**Blameless culture:** "The migration script was wrong" not "John wrote a bad migration." Focus on **systems** that allowed the failure, not individuals who triggered it.

---

## Revision Box

- **Incident lifecycle**: Detect → Triage → Mitigate → Resolve → Postmortem
- **Mitigate FIRST** (rollback, feature flag, failover) — debug later
- **Severity levels**: SEV-1 (total outage) to SEV-4 (cosmetic). Response scales with severity.
- **Roles**: IC (coordinates), Tech Lead (debugs), Comms (updates), Scribe (documents)
- **Blameless postmortems**: focus on systemic improvements, not individual blame
- Action items must be **tracked to completion** — a postmortem without follow-through is useless
- Every SEV-1/SEV-2 gets a postmortem within 48 hours

---

## Connections

This concludes Volume VII. You now have the tools to observe, measure, alert on, and learn from your production systems.

Volume VIII applies EVERYTHING from Volumes I-VII to design complete production systems from scratch: video platforms, payment systems, ride-sharing, and more.

**Next Volume: [System Design →](../volume-08-system-design/README.md)**
