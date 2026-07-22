# Chapter 2: Reverse Proxies and CDNs

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Key Technologies:** Cloudflare, AWS CloudFront, Fastly, Akamai, NGINX

---

## Internal Mechanism

### CDN Architecture

```
  User (Mumbai) → CDN Edge (Mumbai) → [Cache HIT] → Return instantly (5ms)
  User (Mumbai) → CDN Edge (Mumbai) → [Cache MISS] → Origin (US) → Cache + Return (200ms)
  
  Subsequent users in Mumbai → Edge cache → 5ms
  
  Edge servers: 200+ PoPs (Points of Presence) globally
  Content cached at the edge closest to the user
```

### What to Cache at CDN

| Content | Cache? | TTL | Invalidation |
|---------|--------|-----|-------------|
| Static assets (JS, CSS, images) | Always | Long (1 year + fingerprinted URL) | Deploy new fingerprint |
| API responses (public, read-only) | Selectively | Short (60s) | `Cache-Control: s-maxage=60` |
| User-specific data | Never | — | `Cache-Control: private, no-store` |
| HTML pages (SSR) | Sometimes | Short (5-60s) | Surrogate-Key purge |

### Cache-Control Headers

```
  Static asset:
  Cache-Control: public, max-age=31536000, immutable
  (1 year, never revalidate — URL changes on new deploy)
  
  API response (cacheable):
  Cache-Control: public, s-maxage=60, stale-while-revalidate=300
  (CDN caches 60s; serve stale for 5min while refreshing)
  
  Private/dynamic:
  Cache-Control: private, no-store, no-cache
  (Never cache at CDN or shared proxy)
```

### Origin Shielding

Without shielding: 200 edge PoPs × cache miss = 200 requests to origin
With shielding: Edge → Shield (single middle-tier cache) → Origin. Origin sees ~1 request.

```
  Edge (Mumbai)  ─┐
  Edge (Delhi)   ─┼──→ Shield (Singapore) ──→ Origin (US-East)
  Edge (Bangalore)┘     (caches for region)
  
  Origin receives 1 request instead of 200.
```

---

## Revision Box

- **CDN**: edge caching. 200+ global PoPs. Latency: 5ms (edge hit) vs 200ms (origin)
- Cache static assets with long TTL + fingerprinted URLs (immutable)
- `s-maxage` for CDN TTL; `max-age` for browser TTL; `stale-while-revalidate` for soft expiry
- Never cache user-specific data at CDN (`Cache-Control: private, no-store`)
- **Origin shielding**: middle-tier cache reduces origin load from N×PoPs to ~1 request
- CDN also provides: DDoS protection, TLS termination, edge compute (Cloudflare Workers)

**Next: [Read Replicas at Scale →](ch03-read-replicas.md)**
