# Chapter 4: Pagination

---

**Volume:** V — API & Service Design
**Reviewed On:** July 2026

---

## Problem Statement

`GET /exams/1042/submissions` returns 50,000 submissions. Returning all at once: 50MB response, 30-second query, client OOM. You need pagination.

---

## Internal Mechanism

### Offset Pagination (simple but broken at scale)

```
GET /submissions?limit=20&offset=0     ← page 1
GET /submissions?limit=20&offset=20    ← page 2
GET /submissions?limit=20&offset=980   ← page 50
```

**Problem:** `OFFSET 10000` reads and discards 10,000 rows (Volume I, Ch 8). Gets slower with every page. Also: if new items are inserted, items shift — user sees duplicates or misses items.

### Cursor-Based Pagination (keyset — production standard)

```json
// GET /submissions?limit=20
{
  "data": [...20 items...],
  "pagination": {
    "next_cursor": "eyJpZCI6MjB9",   // base64({"id": 20, "created_at": "..."})
    "has_more": true
  }
}

// GET /submissions?limit=20&cursor=eyJpZCI6MjB9
// Server: WHERE id > 20 ORDER BY id LIMIT 20
// → Instant, regardless of page number. Uses index.
```

**Benefits:** Constant performance regardless of page depth. No skipped/duplicated items. Uses index efficiently (Volume I, Ch 5 — leftmost prefix after equality).

**Tradeoff:** No "jump to page 50." Only forward/backward. Acceptable for infinite scroll and API consumers; problematic for page-number UIs.

### Decision

| | Offset | Cursor |
|---|--------|--------|
| Performance at depth | O(offset) — degrades | O(1) — constant |
| Jump to page N | ✓ Yes | ✗ No |
| Consistency (inserts/deletes) | Items shift | Stable |
| Use case | Admin dashboards (small data) | User-facing APIs (large data) |

---

## Revision Box

- **Cursor-based (keyset)** pagination for APIs: constant performance, stable results
- **Offset** only for small datasets or admin tools where jump-to-page is needed
- Cursor = opaque token encoding the last seen sort key (base64 encoded)
- Backend: `WHERE sort_key > cursor_value ORDER BY sort_key LIMIT N` — uses index

**Next: [Authentication and Authorization →](ch05-auth.md)**
