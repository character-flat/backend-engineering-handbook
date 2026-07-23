# Volume V: API & Service Design

**Goal:** Design interfaces that survive evolution, handle scale, and remain secure.

---

## Why This Volume Comes Fifth

Volumes I-IV taught you how data flows: databases store it, distributed systems replicate it, caches speed it up, messaging moves it asynchronously. But clients need a synchronous interface. That interface is the API — and a badly designed API creates technical debt that lasts years.

---

## Chapters

| # | Chapter | Key Concepts |
|---|---------|-------------|
| 1 | [REST API Design](ch01-rest-design.md) | Resource modeling, HTTP semantics, idempotency |
| 2 | [gRPC, GraphQL & Protocol Buffers](ch02-grpc.md) | Binary protocols, GraphQL, streaming, service definition |
| 3 | [API Versioning](ch03-versioning.md) | URL, header, content negotiation, breaking changes |
| 4 | [Pagination](ch04-pagination.md) | Cursor vs offset, keyset pagination at scale |
| 5 | [Authentication and Authorization](ch05-auth.md) | OAuth 2.0, JWT, RBAC, ABAC, API keys |
| 6 | [Rate Limiting](ch06-rate-limiting.md) | Token bucket, sliding window, distributed limiting |
| 7 | [Real-Time: WebSockets, SSE, Long Polling](ch07-realtime.md) | Bidirectional, server-push, connection management |
| 8 | [API Gateways](ch08-api-gateways.md) | Routing, cross-cutting concerns, BFF pattern |
| 9 | [OpenAPI & API Specifications](ch09-openapi.md) | Spec-first vs code-first, code generation, contract testing, governance |

---

## Primary References

- [Google API Design Guide](https://cloud.google.com/apis/design)
- [gRPC Documentation](https://grpc.io/docs/)
- [RFC 6749 — OAuth 2.0](https://tools.ietf.org/html/rfc6749)
- [RFC 9110 — HTTP Semantics](https://httpwg.org/specs/rfc9110.html)
