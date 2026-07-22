# Chapter 3: API Versioning

---

**Volume:** V — API & Service Design
**Reviewed On:** July 2026

---

## Internal Mechanism

### Versioning Strategies

**1. URL Path Versioning** (most common):
```
GET /v1/exams/1042
GET /v2/exams/1042    ← new response format
```
Pros: Explicit, easy to route, cacheable. Cons: Version proliferation.

**2. Header Versioning**:
```
GET /exams/1042
Accept: application/vnd.examplatform.v2+json
```
Pros: Clean URLs. Cons: Harder to test (can't just change URL in browser).

**3. Query Parameter**:
```
GET /exams/1042?version=2
```
Pros: Simple. Cons: Pollutes query space, caching complications.

**Production recommendation:** URL path versioning (`/v1/`, `/v2/`). It's the most explicit and widely understood approach.

### Breaking vs. Non-Breaking Changes

**Non-breaking (safe):** Adding a new field, adding a new endpoint, adding an optional parameter.

**Breaking (requires new version):** Removing a field, renaming a field, changing field type, changing URL structure, changing error format.

**Rule:** Additive changes only within a version. Anything that could break an existing client requires a new version.

### Sunset Strategy

```
  v1: Active (full support)
  v2: Active (current)
  v3: Beta (opt-in)
  
  v1 sunset timeline:
  - Announce deprecation (6 months before)
  - Add Sunset header: Sunset: Sat, 01 Jan 2027 00:00:00 GMT
  - Monitor v1 traffic; reach out to remaining consumers
  - After sunset date: return 410 Gone
```

---

## Revision Box

- URL path versioning (`/v1/`) is the production standard
- **Additive-only** within a version; breaking changes require new version
- Non-breaking: add fields/endpoints/optional params. Breaking: remove/rename/retype
- Sunset deprecated versions with advance notice, `Sunset` header, and monitoring

**Next: [Pagination →](ch04-pagination.md)**
