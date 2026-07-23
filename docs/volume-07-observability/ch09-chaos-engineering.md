# Chapter 9: Chaos Engineering

## Why Break Things on Purpose

Production systems fail in unexpected ways. Network partitions, disk failures, memory leaks, cascading timeouts — these don't happen during load tests. Chaos engineering is the discipline of proactively injecting failures to discover weaknesses *before* they become incidents.

Netflix pioneered this with Chaos Monkey in 2011. The insight: if you don't test your failure modes, your first test is a real outage at 3 AM.

> "The best way to avoid failure is to fail constantly." — Netflix engineering

---

## Principles of Chaos Engineering

The Principles of Chaos Engineering (principlesofchaos.org) define a rigorous approach:

### 1. Define Steady State

Before breaking anything, define what "normal" looks like using business metrics:
- Order success rate > 99.5%
- API P99 latency < 200ms
- Error rate < 0.1%

**Use SLIs (Volume VII, Chapter 6) as your steady-state definition.** If you don't have SLOs, you're not ready for chaos engineering — you can't tell if an experiment caused harm.

### 2. Hypothesize That Steady State Will Continue

Form a specific hypothesis: "If we kill 1 of 3 API servers, the load balancer will redistribute traffic and our error rate will stay below 0.1%."

If you're not sure what will happen, that's exactly why you need the experiment.

### 3. Vary Real-World Events

Inject realistic failures:
- Server/container crashes
- Network latency/packet loss
- Dependency timeouts
- Disk full
- Clock skew
- DNS failures
- Resource exhaustion (CPU, memory, file descriptors)

### 4. Run in Production

Staging environments don't have real traffic patterns, real data volumes, or real dependency interactions. Chaos experiments are most valuable in production — but start small.

### 5. Minimize Blast Radius

- Start with a single host or small percentage of traffic
- Have automated rollback (kill switch)
- Run during business hours when the team is available
- Increase scope gradually as confidence grows

---

## Chaos Experiment Design

Every experiment follows a structured template:

```
EXPERIMENT: Database Primary Failover
─────────────────────────────────────
HYPOTHESIS:    If the database primary fails, Aurora will failover 
               to a read replica within 30s, and our error rate 
               will stay below 1% during the transition.

STEADY STATE:  Order API error rate < 0.1%, P99 < 200ms
BLAST RADIUS:  Single Aurora cluster (non-peak hours, weekday)
INJECTION:     Force Aurora failover via AWS API (reboot with failover)
DURATION:      Observe for 10 minutes post-failover
ABORT WHEN:    Error rate > 5% for > 60 seconds

METRICS TO WATCH:
  - API error rate (by endpoint)
  - Database connection errors
  - Failover detection time
  - Application reconnection time
  - Order completion rate

RESULTS:       [Filled after experiment]
ACTION ITEMS:  [Filled after experiment]
```

---

## Categories of Failure Injection

### Infrastructure Failures

| Failure | How to Inject | What You Learn |
|---------|--------------|----------------|
| Server crash | Kill container/VM | Does LB detect and reroute? |
| AZ outage | Block traffic to one AZ | Is the system truly multi-AZ? |
| Disk full | Fill disk to 100% | Do logs/data handle gracefully? |
| CPU saturation | Stress-ng burn CPU | Does autoscaling trigger? |
| Memory pressure | Allocate until OOM | Are limits and OOM handlers correct? |

### Network Failures

| Failure | How to Inject | What You Learn |
|---------|--------------|----------------|
| Latency spike | tc netem add 500ms delay | Do timeouts and circuit breakers fire? |
| Packet loss | tc netem 10% loss | Does retry + idempotency work? |
| DNS failure | Block DNS resolution | Is DNS cached? Do services degrade gracefully? |
| Partition | iptables drop between services | Does the system handle split-brain? |
| Bandwidth throttle | tc rate limit to 1Mbps | Degraded performance behavior |

### Application Failures

| Failure | How to Inject | What You Learn |
|---------|--------------|----------------|
| Dependency down | Block traffic to dependency | Does circuit breaker activate? |
| Slow dependency | Inject 5s delay on responses | Do timeouts propagate correctly? |
| Error responses | Return 500 from dependency | Does retry/fallback logic work? |
| Memory leak | Gradual allocation in test code | Does monitoring catch it? OOM behavior? |
| Clock skew | Adjust system clock ±5 min | Do time-dependent operations handle it? |

---

## Chaos Engineering Tools

### Chaos Monkey (Netflix)
- Randomly terminates VM instances in production
- Tests: does the service survive instance loss?
- Part of the Simian Army (Latency Monkey, Chaos Kong for region outages)

### Litmus Chaos (CNCF, Kubernetes-native)
```yaml
apiVersion: litmuschaos.io/v1alpha1
kind: ChaosEngine
metadata:
  name: order-service-chaos
spec:
  appinfo:
    appns: production
    applabel: app=order-service
  chaosServiceAccount: litmus-admin
  experiments:
    - name: pod-delete
      spec:
        components:
          env:
            - name: TOTAL_CHAOS_DURATION
              value: '30'
            - name: CHAOS_INTERVAL
              value: '10'
            - name: FORCE
              value: 'false'
```

### AWS Fault Injection Simulator (FIS)
```json
{
  "description": "Test Aurora failover",
  "targets": {
    "myDBCluster": {
      "resourceType": "aws:rds:cluster",
      "resourceArns": ["arn:aws:rds:us-east-1:123456:cluster:orders-db"],
      "selectionMode": "ALL"
    }
  },
  "actions": {
    "failoverDB": {
      "actionId": "aws:rds:failover-db-cluster",
      "targets": { "Clusters": "myDBCluster" }
    }
  },
  "stopConditions": [
    {
      "source": "aws:cloudwatch:alarm",
      "value": "arn:aws:cloudwatch:...:alarm:HighErrorRate"
    }
  ]
}
```

### Gremlin
- Commercial SaaS platform for chaos engineering
- GUI-based experiment design
- Built-in safety: automatic rollback, blast radius controls
- Attacks: resource (CPU, memory, disk), network (latency, loss, DNS), state (process kill, time travel)

### tc netem (Linux, manual)
```bash
# Add 200ms latency to eth0
tc qdisc add dev eth0 root netem delay 200ms 50ms

# Add 5% packet loss
tc qdisc change dev eth0 root netem loss 5%

# Remove chaos
tc qdisc del dev eth0 root netem
```

---

## Chaos Engineering Maturity Model

### Level 0: No Chaos Practice
- Failures are discovered in production incidents
- No proactive testing of failure modes

### Level 1: Manual Game Days
- Quarterly "game day" exercises
- Manual failure injection (kill a pod, block a port)
- Team watches dashboards and responds
- Document findings and action items

### Level 2: Automated Experiments
- Scheduled chaos experiments in CI/CD or cron
- Automated steady-state verification
- Automated abort on safety thresholds
- Experiment results tracked and reviewed

### Level 3: Continuous Chaos
- Chaos experiments run continuously in production
- Integrated into deployment pipeline (deploy → chaos verify → promote)
- New services must pass chaos certification before launch
- Culture: engineers expect and welcome controlled failures

### Level 4: Advanced Chaos
- Multi-fault experiments (network + disk + dependency simultaneously)
- Region-level chaos (simulate AZ/region outage)
- Chaos in the data plane (corrupt data, schema mismatches)
- Game theory: red team vs blue team exercises

---

## Implementing Chaos: A Practical Roadmap

### Step 1: Prerequisites (Before Any Chaos)
```
✓ Observability in place (logs, metrics, traces — Volume VII)
✓ SLOs defined (what does "healthy" mean? — Volume VII, Ch 6)
✓ Alerting working (will you know when things break? — Volume VII, Ch 5)
✓ Runbooks exist (how to respond — Volume VII, Ch 8)
✓ Circuit breakers implemented (Volume II, Ch 11)
✓ Team on-board (chaos is opt-in, not surprise)
```

### Step 2: Start with Known Failures
Test scenarios you've already designed for:
- Kill one pod (K8s should reschedule)
- Failover database (replica promotion)
- Fill a cache node (eviction should work)

If these don't work, fix them before exploring unknown failures.

### Step 3: Graduate to Unknown Failures
Test scenarios you haven't explicitly designed for:
- What if DNS is slow (not down, just 2s response)?
- What if a dependency returns 200 with garbage data?
- What if the clock jumps forward 5 minutes?

### Step 4: Automate and Schedule
```yaml
# Example: weekly chaos schedule
Monday:    Pod deletion (random service, production)
Tuesday:   Network latency injection (100ms, between service pairs)
Wednesday: Dependency timeout simulation (one dependency, 5s)
Thursday:  No chaos (recovery buffer)
Friday:    Game day (larger experiment, team present)
```

---

## Game Days

A game day is a scheduled exercise where the team practices incident response using controlled chaos:

### Format (3-4 hours)

```
Hour 1: Briefing
  - Review steady-state metrics
  - Assign roles (IC, tech lead, comms, scribe)
  - Explain today's scenarios (or keep them secret for advanced teams)

Hour 2: Inject Failures
  - Run 2-3 escalating scenarios
  - Team responds as if it's a real incident
  - Facilitator observes and takes notes

Hour 3: Debrief
  - What broke that shouldn't have?
  - What worked well?
  - What was the detection time? (goal: <5 min)
  - Action items with owners and deadlines
```

### Example Scenarios

**Scenario 1 (Warm-up):** Kill 1 of 3 API pods
- Expected: LB reroutes, no user impact
- Watch: error spike duration, pod restart time

**Scenario 2 (Medium):** Add 500ms latency to database calls
- Expected: circuit breaker triggers after threshold, cached responses served
- Watch: does the timeout propagate? Do downstream services cascade?

**Scenario 3 (Advanced):** Simulate complete cache failure
- Expected: cache stampede protection activates, DB handles load with degraded latency
- Watch: does the system survive? What's the recovery time?

---

## Chaos Engineering Anti-Patterns

### 1. Chaos Without Observability
If you can't see what's happening, you can't learn from the experiment. Observability first, chaos second.

### 2. Starting Too Big
Don't start with "simulate a region outage." Start with "kill one pod." Build confidence and tooling before scaling up.

### 3. Chaos as Punishment
Chaos should be collaborative, not adversarial. The goal is learning, not proving someone's service is bad.

### 4. No Hypothesis
Running "random chaos" without a hypothesis is just breaking things. Always state what you expect to happen and why.

### 5. Ignoring Results
If an experiment reveals a weakness, fix it. Chaos engineering that doesn't lead to improvements is just theater.

---

## Interview Insight

**Q: What is chaos engineering and when would you introduce it?**

A: Chaos engineering is proactively injecting failures to discover weaknesses before they become incidents. Prerequisites: observability (SLIs, dashboards, alerts), circuit breakers, and runbooks must exist first. Start with known failure modes (pod kill, DB failover), verify they work, then graduate to unknown failures (slow DNS, garbage responses). Run in production because staging doesn't have real traffic patterns. Always define steady state, hypothesize, minimize blast radius, and have an abort condition.

**Q: How do you convince leadership to allow chaos in production?**

A: Frame it as risk reduction, not risk creation. Every chaos experiment reduces the probability of an uncontrolled outage. Start with read-only services, non-peak hours, and tiny blast radius. Show results: "We discovered our circuit breaker doesn't trigger — if this happened in a real incident, it would be a 30-minute outage." Gradually expand scope as confidence grows.

---

## Key Takeaways

1. **Chaos engineering = proactive failure testing**, not random destruction
2. **Prerequisites**: observability + SLOs + alerting + circuit breakers must exist first
3. **Every experiment needs**: hypothesis, steady-state definition, blast radius limit, abort condition
4. **Start small**: one pod → one service → one AZ → one region
5. **The value is in the findings**: every experiment should produce action items
6. **Game days** build muscle memory for real incidents
7. **Maturity progression**: manual game days → automated experiments → continuous chaos
