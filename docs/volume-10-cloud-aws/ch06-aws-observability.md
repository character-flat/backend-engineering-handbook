# Chapter 6: AWS Observability & Security

---

**Volume:** X — AWS & Cloud Infrastructure
**Reviewed On:** July 2026

---

## Observability Mapping

| Handbook Concept (Vol VII) | AWS Service |
|---------------------------|-------------|
| Metrics (Ch 2) | **CloudWatch Metrics** (custom + built-in) |
| Logging (Ch 1) | **CloudWatch Logs** + Log Insights |
| Distributed Tracing (Ch 3) | **AWS X-Ray** |
| Dashboards (Ch 5) | **CloudWatch Dashboards** |
| Alerting (Ch 5) | **CloudWatch Alarms** → SNS → PagerDuty |
| OpenTelemetry (Ch 4) | **AWS Distro for OpenTelemetry** (ADOT) |

## CloudWatch

```
  Metrics: CPU, memory, request count, latency — auto-collected for AWS services.
  Custom Metrics: push your app metrics (error rate, queue depth).
  
  Logs: centralized log storage. Log Insights = SQL-like query on logs.
  
  Alarms: threshold-based alerting.
  Example: "If 5xx error rate > 1% for 5 min → alarm → SNS → PagerDuty page"
  
  Dashboards: visualize metrics. Alternative: Grafana (via Amazon Managed Grafana).
```

## Security Services

| Service | Purpose | Handbook Link |
|---------|---------|---------------|
| **IAM** | Identity, roles, policies (who can do what) | Vol V, Ch 5 (auth) |
| **KMS** | Key management, encryption at rest | Encrypt EBS, S3, RDS |
| **Secrets Manager** | Rotate DB passwords, API keys | Never hardcode secrets |
| **WAF** | Web Application Firewall (L7 filtering) | Block SQL injection, XSS, bots |
| **Shield** | DDoS protection (Standard = free, Advanced = managed) | Vol V, Ch 6 (rate limiting) |
| **Security Hub** | Centralized security findings | Aggregates from GuardDuty, Inspector |
| **GuardDuty** | Threat detection (ML-based anomaly on CloudTrail/VPC flow) | Detect unauthorized access |

## IAM Best Practices

```
  1. Never use root account for operations (MFA + lock away)
  2. Principle of least privilege (only grant what's needed)
  3. Use IAM Roles (not access keys) for services
  4. Use IAM Identity Center (SSO) for human users
  5. Service-linked roles for AWS services
  6. Regularly audit with IAM Access Analyzer
```

---

## Revision Box

- **CloudWatch**: metrics + logs + alarms + dashboards. The default AWS observability stack.
- **X-Ray**: distributed tracing (spans, traces). Integrates with Lambda, ECS, API Gateway.
- **IAM**: identity management. Roles > access keys. Least privilege. MFA on root.
- **KMS**: managed encryption keys. Use for S3, EBS, RDS encryption at rest.
- **Secrets Manager**: auto-rotate credentials. Never hardcode passwords.
- **WAF**: L7 firewall. Block SQLi, XSS, rate limit by IP. Attach to ALB, CloudFront, API Gateway.
- For production observability: CloudWatch + X-Ray (or ADOT → Grafana/Prometheus for open-source stack).
