# Chapter 9: Multi-Region Systems

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026

---

## Problem Statement

Your examination platform serves students in India, US, and Europe. A single-region deployment in US-East means 200ms latency for Indian students. During peak exam times, this 200ms adds to page load, API calls, and real-time features — degrading the experience.

Additionally, a single-region failure means total downtime globally.

---

## Internal Mechanism

### Deployment Models

**Active-Passive (Warm Standby):**
```
  US-East (Active): Serves ALL traffic. Primary database.
  EU-West (Passive): Read replicas. Receives replicated data. 
                     Promotes to active only on US-East failure.
  
  Failover time: minutes (DNS switch + promotion)
  Cost: lower (passive region is minimal infrastructure)
  Consistency: simple (single writer)
```

**Active-Active (Multi-Primary):**
```
  US-East (Active): Serves US traffic. Local writes.
  EU-West (Active): Serves EU traffic. Local writes.
  Asia (Active): Serves Asia traffic. Local writes.
  
  All regions accept writes. Cross-region replication (async or sync).
  Conflict resolution needed (last-writer-wins, CRDTs, or application-level).
  
  Failover time: seconds (traffic already local)
  Cost: highest (full infrastructure in each region)
  Consistency: complex (multi-writer conflicts)
```

### Data Locality

Route data to the region where it's used most:

```
  Indian student's data → Asia database (primary for that student)
  US professor's data → US database (primary for that professor)
  
  Cross-region reads: allowed (from replica)
  Cross-region writes: routed to the data's primary region
  
  This is "geo-sharding" — shard by geographic affinity.
```

### Global Load Balancing

```
  GeoDNS or Anycast:
  
  Student in Mumbai → resolves exam.platform.com → 103.x.x.x (Asia PoP)
  Student in NYC    → resolves exam.platform.com → 54.x.x.x (US PoP)
  
  Cloud provider GSLB (Global Server Load Balancing):
  - AWS Route 53 (latency-based routing)
  - GCP Cloud Load Balancing (global anycast)
  - Cloudflare (anycast + Workers)
```

### Consistency in Multi-Region

The CAP theorem (Volume II, Ch 2) applies directly:

- **Synchronous replication** across regions: strong consistency, but writes wait for cross-region RTT (~100-200ms). Use for financial data.
- **Asynchronous replication**: low latency writes, eventual consistency. Use for most data. Accept ~1-5s staleness cross-region.
- **CRDTs**: conflict-free data types that merge automatically. Use for counters, sets. No coordination needed.

**Google Spanner approach:** Synchronized clocks (TrueTime) + distributed transactions. Strong consistency globally. Highest complexity and cost.

---

## Revision Box

- **Active-Passive**: single writer, warm standby, simple consistency, longer failover
- **Active-Active**: multiple writers, local latency, complex consistency, instant failover
- **Geo-sharding**: route data to region where it's primarily used
- **GeoDNS/Anycast**: route users to nearest region automatically
- **Async replication** across regions for most data (accept 1-5s staleness)
- **Sync replication** for financial/critical data (accept 100-200ms write latency)
- Multi-region is the final scaling lever — only needed for global latency or DR requirements

---

## Connections

This concludes Volume VI. You can now scale systems from a single server to a global multi-region deployment. Volume VII addresses: once you've built this complex system, how do you know it's working? How do you detect failures before users do? This is **Observability**.

**Next Volume: [Observability →](../volume-07-observability/README.md)**
