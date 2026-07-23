# Volume V: 30-Minute Revision

Speed-run every concept in Volume V. Use before interviews or when returning to this material after a break.

---

## REST API Design (Ch 1)
- Resources are **nouns**, not verbs. HTTP methods provide CRUD semantics.
- GET/PUT/DELETE are **idempotent**. POST is not — use `Idempotency-Key` header for critical operations.
- Status codes: 201 Created, 202 Accepted (async), 409 Conflict, 429 Rate Limited.
- Response: `snake_case`, ISO 8601 UTC, wrap collections in `{"data": [...]}`. Never expose stack traces.
- Include `request_id` in every error response for debugging.

## gRPC, GraphQL & Protocol Buffers (Ch 2)
- **gRPC**: binary RPC over HTTP/2 + Protobuf. 5-10× smaller payloads, 10× faster serialization than JSON.
- 4 patterns: unary, server-streaming, client-streaming, bidirectional.
- **GraphQL**: client specifies fields → no over/under-fetching. Fix N+1 with DataLoader.
- GraphQL tradeoffs: no HTTP caching (POST), field-level auth complexity, query cost analysis needed.
- **Decision**: REST for external APIs, gRPC for internal service-to-service, GraphQL for flexible client-driven queries.
- **Protobuf**: never reuse field numbers. Add new fields with new numbers.

## API Versioning (Ch 3)
- **URL path versioning** (`/v1/`) is the production standard — explicit, cacheable, easy to route.
- Additive-only within a version. Breaking changes need a new major version.
- Sunset: announce 6 months ahead → `Sunset` header → monitor traffic → 410 Gone.

## Pagination (Ch 4)
- **Cursor-based** (keyset): `WHERE id > cursor ORDER BY id LIMIT N`. O(1) at any depth.
- **Offset**: degrades at depth (`OFFSET 10000` reads and discards 10K rows). Causes duplicates on insert.
- Cursor = opaque base64 token of last sort key. No jump-to-page. Use offset only for small admin datasets.

## Authentication & Authorization (Ch 5)
- **AuthN** (who): API keys (S2S), JWT (stateless, RS256), OAuth 2.0 (Auth Code for web, PKCE for mobile, Client Credentials for S2S).
- **AuthZ** (what): RBAC (role hierarchy), ABAC (attribute rules).
- JWT: short-lived access (15 min) + long-lived refresh (7 days). Never in `localStorage` (XSS).
- **SSO**: OIDC (modern, JWT-based) preferred over SAML (enterprise XML).
- **TLS** everywhere external. **mTLS** for service-to-service (Istio sidecar).

## Rate Limiting (Ch 6)
- **Token bucket**: most common. Allows bursts up to capacity, enforces average rate.
- **Sliding window counter**: two counters per window, weighted average — practical for distributed.
- Distributed: Redis + Lua script for atomicity.
- Response: 429 with `Retry-After` and `X-RateLimit-Remaining` headers.
- Dimensions: per user, per API key, per IP, per endpoint, global.

## Real-Time Communication (Ch 7)
- **SSE**: simplest server-push. One HTTP connection, auto-reconnect, text-only. Best for dashboards.
- **WebSocket**: bidirectional, binary, full-duplex. Use for chat, gaming, collaboration. Needs sticky sessions or Redis Pub/Sub.
- **Long Polling**: fallback for legacy systems. Higher latency, simpler infra.

## API Gateways (Ch 8)
- Centralizes cross-cutting: auth, rate limiting, routing, TLS termination, CORS, logging.
- **BFF pattern**: different gateway per client type (mobile → lean, web → rich, public → versioned).
- Gateway = **North-South** (client→service). Service Mesh = **East-West** (service→service). Both coexist.

## OpenAPI & API Specifications (Ch 9)
- **OpenAPI 3.x**: machine-readable API spec (YAML/JSON). Single source of truth for docs, codegen, testing.
- **Spec-first**: write spec → review → generate stubs. Best for public/platform APIs.
- **Code-first**: annotated code → auto-generated spec (FastAPI, NestJS). Best for internal services.
- **CI enforcement**: lint (Spectral), breaking change detection (openapi-diff), contract tests (Dredd).
- **Generate, don't write**: client SDKs, docs, mock servers — all from the spec.
- **Governance at scale**: style guides + central registry + deprecation tracking.
