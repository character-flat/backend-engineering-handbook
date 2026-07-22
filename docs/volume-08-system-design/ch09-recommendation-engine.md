# Chapter 9: AI Recommendation Engine

---

**Volume:** VIII — System Design
**References:** Vol I (Ch 5: indexes for feature retrieval), Vol IV (Ch 10: stream processing), Vol VI (Ch 1: load balancer, Ch 8: autoscaling)

---

## Requirements

- Personalized recommendations for 100M users
- Serve recommendations in <50ms (P99)
- Update based on real-time user behavior (watched, clicked, skipped)
- Cold start: recommend for new users with no history
- A/B testing framework for model evaluation

---

## Key Design Decisions

### Two-Phase Architecture

```
  Phase 1: OFFLINE (batch, hourly/daily)
  ─────────────────────────────────────
  User behavior data (Kafka → Data Lake)
       │
       ▼
  ML Training Pipeline (Spark/TensorFlow)
       │
       ▼
  Model artifacts → Model Registry → Deploy to serving layer
  Pre-computed user embeddings → Feature Store (Redis)
  
  
  Phase 2: ONLINE (real-time serving, <50ms)
  ─────────────────────────────────────────
  User request → Recommendation Service
       │
       ├── 1. Retrieve candidate items (ANN search, 5ms)
       │      User embedding → nearest item embeddings
       │
       ├── 2. Rank candidates (ML model inference, 20ms)
       │      Features: user history, item metadata, context
       │
       └── 3. Filter + business rules (5ms)
              Remove watched, apply diversity, freshness boost
       │
       ▼
  Return top 20 recommendations (total: <50ms)
```

### Feature Store (Real-Time + Batch)

```
  Batch features (updated hourly):
  - User genre preferences, watch history, demographics
  - Item popularity scores, content metadata
  → Stored in Redis (Vol III) for serving-time lookup
  
  Real-time features (updated per event):
  - "User just watched 3 action movies in a row" → boost action
  - Stream processing (Flink/Kafka Streams, Vol IV Ch 10):
    User events → compute real-time features → update Redis
  → Serving layer reads fresh features at request time
```

### Serving Layer

```
  Recommendation Service (stateless, horizontally scalable)
       │
       ├── ANN Index (FAISS/Milvus/Pinecone): approximate nearest neighbor
       │   Pre-computed item embeddings. Find 200 candidates in <5ms.
       │
       ├── Ranking Model (TensorFlow Serving / TorchServe)
       │   Score 200 candidates → top 20. GPU or optimized CPU inference.
       │
       └── Feature Store (Redis): user/item features for ranking
  
  Autoscaled by request rate (HPA, Vol VI Ch 8)
  GPU nodes for model inference, CPU nodes for retrieval
```

### A/B Testing

```
  User assigned to experiment group (deterministic hash of user_id)
  Group A: model v1 (baseline)
  Group B: model v2 (challenger)
  
  Metrics: click-through rate, watch time, retention
  After N days: promote winner, retire loser.
  
  Implemented via feature flags in the recommendation service.
```

---

## Interview Presentation (5 minutes)

"I'd design a two-phase system: offline training produces models and embeddings (stored in a feature store on Redis), and online serving retrieves candidates via ANN search (<5ms), ranks them with an ML model (<20ms), and applies business rules. Real-time features (what user just watched) are computed via Kafka Streams and updated in Redis, making recommendations responsive to recent behavior. The serving layer is stateless and autoscaled by request rate. A/B testing uses deterministic user bucketing to compare model versions on production traffic. Total serving latency budget: 50ms P99."

---

## Connections

This concludes Volume VIII and the entire Backend Engineering Handbook. You have traveled from SQL execution to B+ Trees, from MVCC to Raft consensus, from cache stampedes to event sourcing, from REST APIs to Kubernetes, from SLOs to system design.

Every concept in this handbook builds on what came before. Every system design in this chapter references the mechanisms you learned in Volumes I-VII.

The journey from SDE-1 to Principal Engineer is not about memorizing architectures. It is about understanding WHY each mechanism exists, WHEN it applies, and HOW it connects to everything else.

*"You now think in systems."*
