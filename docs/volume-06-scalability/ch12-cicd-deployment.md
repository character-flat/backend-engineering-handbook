# Chapter 12: CI/CD and Deployment Strategies

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Key Technologies:** GitHub Actions, GitLab CI, Jenkins, ArgoCD, Spinnaker

---

## Problem Statement

Your exam platform has 12 microservices. You deploy by SSH-ing into servers and running `git pull`. One engineer deploys a broken grading service. Students get wrong scores for 45 minutes before anyone notices. Rolling back means SSH-ing again and checking out the previous commit. Manual, error-prone, slow.

CI/CD automates building, testing, and deploying — making deployments fast, safe, and repeatable.

---

## Internal Mechanism

### CI/CD Pipeline

```
  Code Push → Build → Test → Package → Deploy → Monitor
  
  ┌──────┐   ┌───────┐   ┌──────┐   ┌─────────┐   ┌────────┐   ┌─────────┐
  │ Push │──→│ Build │──→│ Test │──→│ Package │──→│ Deploy │──→│ Monitor │
  │ (git)│   │(compile│   │(unit,│   │(Docker  │   │(K8s,   │   │(metrics,│
  │      │   │ lint)  │   │ integ│   │ image)  │   │ ECS)   │   │ alerts) │
  └──────┘   └───────┘   └──────┘   └─────────┘   └────────┘   └─────────┘
                                                       │
                                                  ┌────┴────┐
                                                  │Rollback │ (if metrics degrade)
                                                  └─────────┘
```

**CI (Continuous Integration):** Automatically build and test on every code push. Catch bugs before merge.

**CD (Continuous Delivery):** Automatically package and prepare for deployment. Human clicks "deploy."

**CD (Continuous Deployment):** Automatically deploy to production. No human in the loop (requires excellent test coverage).

### Deployment Strategies

**1. Rolling Update (Kubernetes default):**
```
  Replace pods one at a time. No downtime.
  
  Before: [v1] [v1] [v1] [v1]
  Step 1:  [v2] [v1] [v1] [v1]  ← 1 pod updated
  Step 2:  [v2] [v2] [v1] [v1]
  Step 3:  [v2] [v2] [v2] [v1]
  Step 4:  [v2] [v2] [v2] [v2]  ← complete
  
  Rollback: reverse the process (or kubectl rollout undo)
  Risk: v1 and v2 coexist during rollout (must be backward-compatible)
```

**2. Blue-Green Deployment:**
```
  Two identical environments. Switch traffic atomically.
  
  Blue (current, live):  [v1] [v1] [v1] [v1]  ← serving traffic
  Green (new, standby):  [v2] [v2] [v2] [v2]  ← tested, ready
  
  Cutover: switch LB/DNS from Blue → Green (instant)
  Rollback: switch back to Blue (instant)
  
  Pros: instant rollback, no mixed versions
  Cons: 2× infrastructure cost during deployment
```

**3. Canary Deployment:**
```
  Route a small % of traffic to the new version. Monitor. Expand if healthy.
  
  v1: [pod] [pod] [pod] [pod] [pod] [pod] [pod] [pod] [pod]  ← 90%
  v2: [pod]                                                     ← 10% (canary)
  
  Monitor canary: error rate, latency, business metrics
  If healthy: 10% → 25% → 50% → 100%
  If unhealthy: kill canary → 100% stays on v1
  
  Pros: minimal blast radius, data-driven rollout
  Cons: complex traffic splitting, need good observability (Vol VII)
```

**4. Feature Flags (runtime, not deployment):**
```python
  if feature_flags.is_enabled("new_grading_algorithm", user_id=7891):
      grade = new_algorithm(submission)
  else:
      grade = old_algorithm(submission)
  
  # Toggle without deploy. Target specific users/groups.
  # Tools: LaunchDarkly, Unleash, Flagsmith, or custom Redis-backed flags
```

Feature flags decouple deployment from release. Deploy dark (code in production but flag off) → enable gradually → kill switch if broken.

### Deployment Decision

| Strategy | Downtime | Rollback Speed | Cost | Complexity | Use Case |
|----------|----------|---------------|------|-----------|----------|
| Rolling | None | Slow (re-roll) | Low | Low | Default for K8s |
| Blue-Green | None | Instant | High (2×) | Medium | Critical services |
| Canary | None | Fast (kill canary) | Low | High | High-traffic services |
| Feature Flag | None | Instant (toggle) | Low | Medium | Gradual feature rollout |

### GitOps

Infrastructure and deployment defined in Git. Pull-request-based changes:

```
  Developer pushes manifest change → PR review → merge
  → ArgoCD detects change → syncs to Kubernetes cluster
  → Automatic deployment. Git is the source of truth.
  
  Rollback = revert the Git commit.
```

---

## Revision Box

- **CI**: build + test on every push. **CD**: automatically deploy (or prepare to deploy)
- **Rolling update**: replace instances one-by-one. Default. Requires backward compatibility.
- **Blue-Green**: two environments, instant switchover. Expensive but safest rollback.
- **Canary**: route small % to new version, expand if healthy. Best for high-traffic.
- **Feature flags**: toggle features at runtime without deploying. Decouple deploy from release.
- **GitOps**: Git = source of truth for infra + deploys. ArgoCD/Flux syncs to cluster.
- Every deployment needs: automated tests, rollback plan, monitoring (Vol VII)

**Next: [Internet Infrastructure →](ch11-internet-infrastructure.md)**
