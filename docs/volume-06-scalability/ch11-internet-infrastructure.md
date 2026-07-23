# Chapter 11: Internet Infrastructure and Protocols

---

**Volume:** VI — Scalability
**Reviewed On:** July 2026
**Primary References:**
- [RFC 9110 — HTTP Semantics](https://httpwg.org/specs/rfc9110.html)
- [RFC 793 — TCP](https://tools.ietf.org/html/rfc793)
- [RFC 768 — UDP](https://tools.ietf.org/html/rfc768)
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)

---

## Problem Statement

Your examination platform serves students globally. A student in Mumbai submits an exam answer. The HTTP request travels through: browser → OS network stack → DNS resolution → TCP handshake → TLS negotiation → CDN edge → load balancer → API gateway → application server. If ANY layer fails or is slow, the student's submission is lost.

Understanding the network stack isn't optional for backend engineers. You debug production issues at every layer. You design systems that account for network reality (latency, packet loss, DNS propagation). And you get asked about these in interviews.

---

## Internal Mechanism

### The Network Stack (Simplified OSI)

```
  Layer 7: Application    HTTP, gRPC, WebSocket, DNS (application protocols)
  Layer 4: Transport      TCP (reliable) / UDP (fast) / QUIC (modern)
  Layer 3: Network        IP (routing packets across networks)
  Layer 2: Data Link      Ethernet, Wi-Fi (frames on local network)
  Layer 1: Physical       Cables, fiber, radio waves
```

You operate at Layers 4-7. The infrastructure team handles 1-3. But understanding all layers helps you debug.

### TCP (Transmission Control Protocol)

**Reliable, ordered, connection-oriented.** The backbone of HTTP, database connections, and most backend communication.

**Three-Way Handshake (connection setup):**
```
  Client              Server
  ──────              ──────
  SYN    ────────────→
         ←──────────── SYN-ACK
  ACK    ────────────→
  
  Connection established. ~1 RTT overhead before data flows.
  Same-datacenter: ~0.5ms. Cross-continent: ~150ms.
```

**What TCP guarantees:**
- **Ordered delivery:** Packets arrive in the order they were sent
- **Reliable delivery:** Lost packets are retransmitted
- **Flow control:** Sender adjusts speed to match receiver capacity
- **Congestion control:** Sender adjusts speed to match network capacity

**TCP performance considerations:**
- **Connection overhead:** 3-way handshake adds 1 RTT before data. For short-lived requests, this dominates latency.
- **Head-of-line blocking:** One lost packet blocks ALL subsequent packets (even if they've arrived). HTTP/2 over TCP suffers from this.
- **Slow start:** New connections begin with small congestion windows, ramping up throughput gradually. Connection reuse (keep-alive, connection pooling) avoids this.
- **Connection pooling** (Vol I, implied throughout): Reuse TCP connections to avoid repeated handshake overhead. Critical for database connections, HTTP clients, and inter-service communication.

**When to use TCP:** Web traffic (HTTP/HTTPS), database connections, file transfers, email — anything requiring reliability.

### UDP (User Datagram Protocol)

**Fast, connectionless, no delivery guarantee.** Send and forget.

```
  Client              Server
  ──────              ──────
  Datagram ──────────→ (maybe arrives, maybe not)
  Datagram ──────────→ (no ACK, no retransmission)
  
  No handshake. No connection state. Minimal overhead.
```

**What UDP does NOT guarantee:**
- No ordered delivery (packets can arrive out of order)
- No reliable delivery (packets can be lost)
- No congestion control (sender can overwhelm the network)

**When to use UDP:**
- **DNS queries:** Small, fast, stateless. Retry at application level if needed.
- **Video streaming/VoIP:** Late data is worse than lost data. Drop the frame, don't wait.
- **Gaming:** Real-time position updates. Stale data is useless; just send the next one.
- **QUIC/HTTP/3:** UDP + reliability at application layer (see below).

### QUIC and HTTP/3

**QUIC** (originally by Google, now IETF standard RFC 9000) builds reliability on top of UDP, fixing TCP's problems:

```
  TCP + TLS:
  1 RTT: TCP handshake
  1 RTT: TLS handshake
  = 2 RTT before first byte of data (cold connection)
  
  QUIC:
  0 RTT or 1 RTT: combined transport + TLS handshake
  = faster connection establishment
  + no head-of-line blocking (streams are independent)
  + connection migration (survives IP change, e.g., Wi-Fi → cellular)
```

**HTTP/3** = HTTP over QUIC (instead of HTTP over TCP). Adopted by Google, Cloudflare, Meta. Becoming the default for web traffic.

### DNS (Domain Name System)

**Translates domain names to IP addresses.** The internet's phone book.

```
  Browser: "What is the IP of exam.platform.com?"
  
  1. Browser cache → OS cache → Router cache (check local first)
  2. Recursive resolver (ISP or 8.8.8.8)
  3. Root nameserver → "Ask the .com TLD server"
  4. .com TLD server → "Ask ns1.platform.com"
  5. Authoritative nameserver → "exam.platform.com = 203.0.113.42"
  6. Cached at each level for TTL duration
  
  Total time: <50ms (cached) to ~200ms (full resolution)
```

**DNS Record Types:**

| Record | Purpose | Example |
|--------|---------|---------|
| **A** | Domain → IPv4 address | `exam.platform.com → 203.0.113.42` |
| **AAAA** | Domain → IPv6 address | `exam.platform.com → 2001:db8::1` |
| **CNAME** | Domain → another domain (alias) | `www.platform.com → platform.com` |
| **MX** | Mail server for domain | `platform.com → mail.platform.com` |
| **NS** | Authoritative nameserver | `platform.com → ns1.cloudflare.com` |
| **TXT** | Arbitrary text (SPF, DKIM, verification) | `platform.com → "v=spf1 include:..."` |
| **SRV** | Service location (port + host) | `_grpc._tcp.platform.com → 8443 grpc.platform.com` |

**DNS in production:**
- **TTL (Time to Live):** How long DNS results are cached. Low TTL (60s) = fast failover but more DNS queries. High TTL (3600s) = fewer queries but slow propagation.
- **GeoDNS:** Route users to nearest datacenter based on their location (Vol VI, Ch 9).
- **DNS-based load balancing:** Return multiple A records; client picks one (round-robin). Crude but simple.
- **Managed DNS:** Cloudflare DNS, AWS Route 53, Google Cloud DNS. Provides DNSSEC, health checks, failover.

### HTTP/1.1 vs HTTP/2 vs HTTP/3

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|----------|--------|--------|
| Transport | TCP | TCP | QUIC (UDP) |
| Multiplexing | No (1 request per connection) | Yes (streams) | Yes (streams, independent) |
| Header compression | No | HPACK | QPACK |
| Server push | No | Yes | Yes |
| Head-of-line blocking | Yes (connection level) | Yes (TCP level) | No (stream level) |
| Connection setup | 2 RTT (TCP+TLS) | 2 RTT (TCP+TLS) | 0-1 RTT |
| Adoption | Universal | Dominant (~60% of web) | Growing (~30% of web, 2026) |

**Production impact:**
- **HTTP/2** reduces latency via multiplexing (one connection, many parallel requests). Enable on your load balancer.
- **HTTP/3** further reduces latency and eliminates head-of-line blocking. Enable if your CDN supports it (Cloudflare, Fastly do).
- gRPC uses HTTP/2 natively.

### IP Addressing and Subnets

**IPv4:** 32-bit, 4.3 billion addresses, exhausted. Example: `192.168.1.42`
**IPv6:** 128-bit, 340 undecillion addresses. Example: `2001:0db8:85a3::8a2e:0370:7334`

**Private IP ranges (non-routable on the internet):**
```
  10.0.0.0/8       → 10.0.0.0 - 10.255.255.255     (16M addresses)
  172.16.0.0/12    → 172.16.0.0 - 172.31.255.255    (1M addresses)
  192.168.0.0/16   → 192.168.0.0 - 192.168.255.255  (65K addresses)
```

Your Kubernetes pods, Docker containers, and internal services use private IPs. NAT (Network Address Translation) maps them to public IPs at the gateway.

### Proxies: Forward vs Reverse

```
  Forward Proxy (client-side):
  Client → [Forward Proxy] → Internet → Server
  
  Purpose: anonymity, content filtering, access control
  Example: corporate proxy that blocks social media
  
  Reverse Proxy (server-side):
  Client → Internet → [Reverse Proxy] → Server(s)
  
  Purpose: load balancing, SSL termination, caching, security
  Example: NGINX in front of your application servers (Vol VI, Ch 1)
```

Every production deployment uses a reverse proxy. Most use it without knowing the term — your load balancer IS a reverse proxy.

---

## Production Example

**Full Request Path: Student Submits Exam Answer**

```
  1. Browser resolves exam.platform.com (DNS, ~5ms cached)
  2. TCP handshake to CDN edge (3-way, ~10ms to nearest PoP)
  3. TLS handshake (1 RTT, ~10ms with session resumption)
  4. HTTP/2 POST /api/v1/submissions (multiplexed on existing connection)
  5. CDN edge → passes to origin (not cacheable, it's a POST)
  6. Load balancer (L7) → routes to healthy API server
  7. API server processes → writes to DB → returns 201
  8. Response travels back through the same path
  
  Total: ~50-100ms (same region), ~200-400ms (cross-continent)
  
  Where time is spent:
  DNS:      ~5ms  (cached)
  TCP+TLS:  ~20ms (kept alive after first request)
  Network:  ~30ms (speed of light through fiber)
  Server:   ~20ms (application processing)
  DB:       ~5ms  (cached query)
```

---

## Failure Story

A company's DNS TTL was set to 3600 seconds (1 hour). They migrated their API servers to new IP addresses. After updating DNS records, users continued hitting the old (now dead) IPs for up to 1 hour. During peak traffic, 30% of requests failed.

**Fix:** Set DNS TTL to 60 seconds BEFORE migration (let the old TTL expire). Perform migration. Then increase TTL back to 300 seconds.

**Lesson:** DNS propagation is not instant. Plan migrations around TTL windows. Lower TTL before changes, raise after.

---

## Common Mistakes

**Mistake 1: Not understanding that TCP is 1 RTT overhead per new connection.**

Opening a new database connection for every request = TCP handshake + TLS handshake per request. Use connection pooling. This is why PgBouncer exists.

**Mistake 2: Ignoring DNS TTL during migrations.**

Changing DNS records doesn't take effect immediately. Old TTL must expire first. Plan ahead.

**Mistake 3: Using TCP for real-time data where loss is acceptable.**

Game position updates, live video, VoIP — use UDP (or QUIC). TCP's retransmission adds unacceptable latency for real-time applications.

**Mistake 4: Not enabling HTTP/2 on load balancers.**

HTTP/1.1 opens multiple TCP connections per domain (6 in Chrome). HTTP/2 multiplexes all requests on one connection. Enabling it on your LB/reverse proxy is a free performance win.

---

## Interview Translation

**Question: "Explain what happens when you type a URL in the browser."**

**Principal answer:** "DNS resolution first — browser cache, OS cache, then recursive resolution through root/TLD/authoritative nameservers. With the IP, the browser initiates a TCP 3-way handshake, then a TLS handshake (1-2 RTT combined, 0 RTT with session resumption on HTTP/3). The HTTP request is sent — HTTP/2 multiplexes on a single connection, HTTP/3 over QUIC eliminates head-of-line blocking. The request hits the CDN edge (static content served directly), or passes to the origin through a reverse proxy/load balancer that terminates TLS, adds headers (X-Request-ID for tracing), and routes to a healthy backend. The backend processes the request, potentially hitting a cache (Redis), database (PostgreSQL), or downstream services (gRPC). The response travels back through the same path. Connection keep-alive means subsequent requests skip TCP/TLS setup. Total latency is dominated by network RTT (speed of light through fiber) for geographically distant users, which is why CDNs and multi-region deployments exist."

---

## Revision Box

- **TCP**: reliable, ordered, connection-oriented. 3-way handshake adds 1 RTT. Use for web, DB, files.
- **UDP**: fast, connectionless, no guarantees. Use for DNS, video, gaming, VoIP.
- **QUIC/HTTP/3**: reliability on UDP. 0-1 RTT setup, no head-of-line blocking. The future of web.
- **DNS**: domain → IP. Records: A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), NS (nameserver).
- **DNS TTL**: controls cache duration. Lower before migrations. Higher for stability.
- **HTTP/2**: multiplexing, header compression, server push. Enable on your LB — free perf win.
- **Forward proxy**: client-side (anonymity, filtering). **Reverse proxy**: server-side (LB, TLS, caching).
- **Connection pooling**: reuse TCP connections to avoid handshake overhead. Critical for DB and HTTP clients.
- **Private IPs**: 10.x, 172.16-31.x, 192.168.x. Used by containers, pods, internal services.
- Request latency = DNS + TCP + TLS + network transit + server processing + DB. Optimize each layer.
