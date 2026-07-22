# Chapter 1: REST API Design

---

**Volume:** V — API & Service Design
**Reviewed On:** July 2026
**Primary References:**
- [Google API Design Guide](https://cloud.google.com/apis/design)
- [RFC 9110 — HTTP Semantics](https://httpwg.org/specs/rfc9110.html)
- [Microsoft REST API Guidelines](https://github.com/microsoft/api-guidelines)

---

## Problem Statement

Your examination platform exposes APIs for students (submit answers, view grades), admins (create exams, end exams), and external systems (university LMS sync). These APIs will be consumed by web frontends, mobile apps, and third-party integrations — all with different needs, all evolving independently.

A REST API is a contract. Breaking it breaks clients. Designing it well means years of backward compatibility with minimal friction.

---

## Internal Mechanism

### Resource Modeling

REST is resource-oriented. Design your API around **nouns** (resources), not **verbs** (actions):

```
  GOOD (resource-oriented):
  GET    /exams/1042/questions          ← list questions for exam
  POST   /exams/1042/submissions        ← create a submission
  GET    /students/7891/grades          ← list grades for student
  PATCH  /exams/1042                    ← update exam details
  
  BAD (RPC-style):
  POST   /getExamQuestions              ← verb in URL
  POST   /submitExam                    ← not a resource
  POST   /calculateGrade               ← action, not noun
```

### HTTP Methods and Semantics

| Method | Semantics | Idempotent | Safe | Use Case |
|--------|-----------|-----------|------|----------|
| GET | Read resource | Yes | Yes | Fetch data |
| POST | Create resource | **No** | No | Create new entity |
| PUT | Replace resource entirely | Yes | No | Full update |
| PATCH | Partial update | Yes* | No | Update specific fields |
| DELETE | Remove resource | Yes | No | Delete entity |

**Idempotent** = calling N times produces same result as calling once. Critical for retries (Volume II, Ch 10).

**Making POST idempotent:** Use `Idempotency-Key` header (Stripe pattern):
```
POST /payments
Idempotency-Key: req_abc123
Body: {amount: 99.99}

→ First call: creates payment, returns 201
→ Second call (same key): returns same 201 response (no double charge)
```

### Status Codes That Matter

```
  2xx: Success
  200 OK              — GET succeeded, or general success
  201 Created         — POST created a resource (include Location header)
  202 Accepted        — Async operation started (grading queued)
  204 No Content      — DELETE succeeded, nothing to return
  
  4xx: Client error
  400 Bad Request     — Malformed request body/params
  401 Unauthorized    — No/invalid authentication
  403 Forbidden       — Authenticated but not authorized
  404 Not Found       — Resource doesn't exist
  409 Conflict        — State conflict (e.g., exam already submitted)
  422 Unprocessable   — Valid syntax but semantic error
  429 Too Many Requests — Rate limited
  
  5xx: Server error
  500 Internal Error  — Bug or unexpected failure
  502 Bad Gateway     — Upstream service failed
  503 Service Unavailable — Overloaded, try later (include Retry-After)
  504 Gateway Timeout — Upstream timed out
```

### Request/Response Design

```json
// POST /exams/1042/submissions
// Request:
{
  "student_id": 7891,
  "answers": [
    {"question_id": 1, "selected_option": "C"},
    {"question_id": 2, "selected_option": "A"}
  ],
  "submitted_at": "2026-07-23T14:30:00Z"
}

// Response (201 Created):
{
  "id": "sub_839271",
  "exam_id": 1042,
  "student_id": 7891,
  "status": "pending_grading",
  "submitted_at": "2026-07-23T14:30:00Z",
  "links": {
    "self": "/submissions/sub_839271",
    "grade": "/submissions/sub_839271/grade"
  }
}
```

**Best practices:**
- Use `snake_case` for JSON fields (consistent with most backends)
- Return the created resource on POST (saves a follow-up GET)
- Include `links` for discoverability (HATEOAS lite)
- Use ISO 8601 for timestamps (always UTC)
- Wrap collections: `{"data": [...], "pagination": {...}}`

### Error Response Format

```json
{
  "error": {
    "code": "EXAM_ALREADY_SUBMITTED",
    "message": "Exam 1042 has already been submitted by student 7891",
    "details": [
      {"field": "exam_id", "issue": "Submission already exists"}
    ],
    "request_id": "req_abc123"
  }
}
```

Always include `request_id` for debugging. Never expose stack traces in production.

---

## Interview Translation

**Question: "How do you design a REST API?"**

**Principal answer:** "Resource-oriented design: identify nouns (exams, submissions, grades), model relationships as nested resources or links, use HTTP methods for CRUD semantics. POST is the only non-idempotent method — make it idempotent with idempotency keys for critical operations. Status codes communicate semantics: 201 for creation, 202 for async acceptance, 409 for conflicts, 429 for rate limiting. Responses include the resource representation plus hypermedia links. Error responses have machine-readable codes, human-readable messages, and a request_id for tracing. I design for evolution from day one: never expose internal IDs directly (use opaque external IDs), include API versioning, and use PATCH for partial updates so new fields don't break existing clients."

---

## Revision Box

- Design around **resources (nouns)**, not actions (verbs)
- GET/PUT/DELETE are idempotent; POST is not (use Idempotency-Key header)
- Use proper HTTP status codes — they communicate semantics to clients
- Return created resource on POST (201 + Location header)
- ISO 8601 timestamps, `snake_case` fields, wrap collections
- Include `request_id` in error responses for debugging
- Never expose stack traces or internal IDs

---

## Connections

REST uses text-based HTTP/JSON. For internal service-to-service communication where latency and payload size matter, **gRPC** offers binary serialization, streaming, and strongly-typed contracts.

**Next: [gRPC and Protocol Buffers →](ch02-grpc.md)**
