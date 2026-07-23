# Volume V: Interview Cheat Sheet

Use this 5 minutes before walking into an API design interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| REST vs gRPC vs GraphQL? | REST: external/browser (JSON). gRPC: internal S2S (Protobuf, 10× faster). GraphQL: flexible client queries. |
| What makes an API idempotent? | Same request repeated = same outcome. GET/PUT/DELETE yes. POST needs an `Idempotency-Key`. |
| Cursor vs offset pagination? | Cursor: O(1) at any depth, stable. Offset: O(n) at depth, duplicates on insert. Cursor for APIs. |
| OAuth 2.0 flows? | Auth Code (web), Auth Code + PKCE (mobile/SPA), Client Credentials (S2S). Never Implicit. |
| JWT best practices? | RS256, short-lived access (15 min), refresh token (7 days), never in localStorage (XSS). |
| Token bucket rate limiting? | Fixed capacity bucket, tokens added at constant rate. Request takes a token. No token = 429. |
| WebSocket vs SSE? | WebSocket: bidirectional, binary. SSE: server-push only, text, auto-reconnect, simpler. |
| API Gateway purpose? | Edge: auth, rate limiting, routing, TLS, CORS, logging. Centralizes cross-cutting concerns. |
| BFF pattern? | Backend-For-Frontend: separate gateway per client type (mobile/web/public) with tailored responses. |
| How to version APIs? | URL path (`/v1/`) is production standard. Additive-only within versions. New major for breaking changes. |
| RBAC vs ABAC? | RBAC: role-based (admin, editor). ABAC: attribute-based (department=engineering AND level≥senior). |
| SSO protocols? | OIDC (modern, JWT, preferred) or SAML (enterprise, XML). Both solve single sign-on. |
| Spec-first vs code-first? | Spec-first for public APIs (forces design review). Code-first for internal services (FastAPI auto-generates). Either way, spec must exist. |
| How to prevent breaking API changes? | Lint specs in CI (Spectral), detect breaking changes (openapi-diff), contract tests. Additive-only within versions. |

---

## API Design Checklist

```
✓ Resources are nouns (/users, /orders), not verbs (/getUser)
✓ HTTP methods: GET (read), POST (create), PUT (replace), PATCH (partial), DELETE
✓ Status codes: 200, 201, 202, 204, 400, 401, 403, 404, 409, 429, 500
✓ Consistent response envelope: {"data": ..., "meta": {...}, "errors": [...]}
✓ snake_case fields, ISO 8601 UTC timestamps
✓ Pagination: cursor-based with next_cursor
✓ Rate limiting: X-RateLimit-Remaining, Retry-After headers
✓ Versioning: /v1/ in URL path
✓ request_id in every response for debugging
```

---

## Auth Decision Tree

```
Browser web app?           → OAuth 2.0 Auth Code + PKCE
Mobile/SPA?                → OAuth 2.0 Auth Code + PKCE (NOT Implicit)
Server-to-server?          → OAuth 2.0 Client Credentials + mTLS
Simple API access?         → API Key (rotate regularly, rate limit)
Enterprise SSO?            → OIDC (or SAML for legacy)
Internal microservices?    → mTLS via service mesh (Istio/Linkerd)
```

---

## Rate Limiting Algorithms

| Algorithm | Best For | Burst? |
|-----------|----------|--------|
| Token Bucket | General purpose | Yes, up to capacity |
| Leaky Bucket | Smooth output rate | No, strict constant |
| Fixed Window | Simple counting | Boundary burst (2× at edge) |
| Sliding Window Counter | Distributed systems | Weighted, practical |

---

## Real-Time Protocol Comparison

```
            SSE              WebSocket         Long Polling
Direction   Server → Client  Bidirectional     Client polls
Protocol    HTTP             WS (upgrade)      HTTP
Binary      No (text only)   Yes               No
Reconnect   Automatic        Manual            N/A
Use case    Dashboards       Chat, gaming      Legacy fallback
Complexity  Low              Medium            Low
```

---

## Principal-Level Keywords

- **Idempotency key** (not just "retry safe")
- **Keyset pagination** (not just "cursor-based")
- **PKCE flow** (not just "OAuth for mobile")
- **mTLS** (not just "service-to-service auth")
- **Request coalescing** (not just "rate limiting")
- **Content negotiation** (not just "API versioning")
- **BFF pattern** (not just "API gateway")

---

## Common Traps

**Trap:** "GraphQL is better than REST."
**Answer:** GraphQL solves over/under-fetching but adds complexity: no HTTP caching (all POST), N+1 queries (need DataLoader), query cost analysis, field-level authorization.

**Trap:** "JWT is stateless so you can't revoke tokens."
**Answer:** Short-lived access tokens (15 min) limit exposure. Revoke via: token blacklist (Redis), version counter on user, or refresh token revocation.

**Trap:** "API keys are fine for authentication."
**Answer:** API keys identify the caller but aren't a standard auth protocol. Use for rate limiting and access control. Use OAuth 2.0 for proper authentication.

**Trap:** "WebSocket for everything real-time."
**Answer:** SSE is simpler, auto-reconnects, works through proxies, and is sufficient for server→client push (dashboards, notifications). WebSocket only when you need bidirectional.
