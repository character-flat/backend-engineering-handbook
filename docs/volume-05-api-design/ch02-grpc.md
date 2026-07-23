# Chapter 2: gRPC, GraphQL, and Protocol Buffers

---

**Volume:** V — API & Service Design
**Reviewed On:** July 2026

---

## Problem Statement

Your examination platform's grading service calls the ML scoring service 50,000 times per second. Each call sends a student's answers and receives a score. Using REST/JSON: ~500 bytes per request, ~200 bytes per response, 5ms serialization overhead. With gRPC/Protobuf: ~100 bytes per request, ~40 bytes per response, 0.5ms serialization. At 50K req/s, that's a 5× bandwidth reduction and 10× serialization speedup.

For internal service-to-service communication, gRPC is often the better choice.

---

## Internal Mechanism

### Protocol Buffers (Protobuf)

Binary serialization format. Schema-defined, strongly typed, backward-compatible:

```protobuf
// grading_service.proto
syntax = "proto3";

service GradingService {
  rpc GradeSubmission(GradeRequest) returns (GradeResponse);
  rpc StreamGrades(stream GradeRequest) returns (stream GradeResponse);
}

message GradeRequest {
  string submission_id = 1;
  int32 exam_id = 2;
  repeated Answer answers = 3;
}

message Answer {
  int32 question_id = 1;
  string selected_option = 2;
}

message GradeResponse {
  string submission_id = 1;
  int32 score = 2;
  float percentile = 3;
}
```

### gRPC Communication Patterns

| Pattern | Description | Use Case |
|---------|-------------|----------|
| Unary | Request → Response | Simple RPC (grade one exam) |
| Server streaming | Request → stream of responses | Real-time grade updates |
| Client streaming | Stream of requests → Response | Batch submission upload |
| Bidirectional streaming | Stream ↔ Stream | Live proctoring feed |

### REST vs. gRPC Decision

| | REST/JSON | gRPC/Protobuf |
|---|-----------|---------------|
| Client type | Browsers, external | Internal services |
| Payload size | Larger (text) | Smaller (binary, ~5-10×) |
| Schema | Optional (OpenAPI) | Required (proto files) |
| Streaming | Awkward (SSE/WebSocket) | Native (4 patterns) |
| Browser support | Native | Requires grpc-web proxy |
| Debugging | Easy (curl, browser) | Harder (need grpcurl) |
| Code generation | Optional | Required (protoc) |
| Evolution | Flexible (add fields) | Safe (field numbers) |

**Rule of thumb:** REST for external/public APIs. gRPC for internal service-to-service. GraphQL for flexible client-driven queries. All can coexist via API gateway.

---

## GraphQL

GraphQL (developed by Facebook, 2015) lets clients request **exactly the data they need** — no more, no less.

### Why GraphQL Exists

**REST problem — over-fetching and under-fetching:**
```
  GET /students/7891         → returns ALL 30 fields (you only need name + grade)
  GET /students/7891/exams   → separate request for exams
  GET /exams/1042/questions  → separate request for questions
  
  3 requests, most data wasted. Mobile apps suffer (bandwidth + latency).
```

**GraphQL solution — one request, exact data:**
```graphql
  query {
    student(id: 7891) {
      name
      grade
      exams {
        title
        score
        questions { text }
      }
    }
  }
  → ONE request. Only requested fields returned. Client controls the shape.
```

### When to Use GraphQL

| Use Case | GraphQL | REST |
|----------|---------|------|
| Mobile apps (bandwidth-sensitive) | ✓ Exact fields | Over-fetches |
| Multiple resource types in one view | ✓ One query | N+1 requests |
| Rapidly evolving frontend | ✓ Client decides data | API changes needed |
| Simple CRUD | Overkill | ✓ Simpler |
| Caching | Difficult (POST for queries) | ✓ HTTP caching built-in |
| File uploads | Awkward | ✓ Multipart native |
| Public API | Growing adoption | ✓ More universal |

### GraphQL Pitfalls

- **N+1 query problem:** Naive resolvers query the DB for each nested field. Fix: use DataLoader for batching.
- **No built-in caching:** Every request is POST → CDN/HTTP caching doesn't work. Need application-level cache.
- **Complexity shifts to server:** Resolvers, schema stitching, federation for microservices.
- **Authorization is harder:** Field-level permissions required (can't just protect endpoints).

### REST vs GraphQL vs gRPC Decision

```
  Browser/mobile, flexible queries, multiple resources → GraphQL
  Browser/mobile, simple CRUD, standard REST        → REST
  Service-to-service, high throughput, streaming     → gRPC
  Public API for third parties                       → REST (most universal)
```

---

## Revision Box

- **gRPC**: binary RPC framework over HTTP/2 with Protobuf serialization
- 5-10× smaller payloads, 10× faster serialization than JSON
- **4 patterns**: unary, server-stream, client-stream, bidirectional
- Schema-first (`.proto` files) with code generation for type safety
- REST for external/browser APIs; gRPC for internal service communication
- **Backward compatibility**: never reuse field numbers; add new fields with new numbers
- Use API gateway to expose gRPC services as REST to browsers

**Next: [API Versioning →](ch03-versioning.md)**
