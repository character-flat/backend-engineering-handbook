# Chapter 7: Real-Time Communication

---

**Volume:** V — API & Service Design
**Reviewed On:** July 2026

---

## Problem Statement

Your exam dashboard must show live submission counts updating every second. Polling every second from 1000 admin browsers = 1000 req/s for data that changes once per second. You need **server-push**.

---

## Internal Mechanism

### Comparison

| | Long Polling | SSE | WebSocket |
|---|---|---|---|
| Direction | Server → Client | Server → Client | Bidirectional |
| Protocol | HTTP (repeated) | HTTP (single connection) | WS (upgrade from HTTP) |
| Complexity | Low | Low | High |
| Reconnection | Automatic (new request) | Built-in (EventSource API) | Manual |
| Binary data | No | No | Yes |
| Load balancer | Easy | Easy | Sticky sessions needed |
| Use case | Notifications | Live feeds, dashboards | Chat, gaming, collaboration |

### Server-Sent Events (SSE) — Best for most server-push

```python
# Server (Python/FastAPI)
@app.get("/exams/{exam_id}/live-stats")
async def live_stats(exam_id: int):
    async def event_stream():
        while True:
            stats = get_current_stats(exam_id)
            yield f"data: {json.dumps(stats)}\n\n"
            await asyncio.sleep(1)
    return StreamingResponse(event_stream(), media_type="text/event-stream")
```

```javascript
// Client (browser)
const source = new EventSource('/exams/1042/live-stats');
source.onmessage = (event) => {
    updateDashboard(JSON.parse(event.data));
};
// Automatic reconnection built into EventSource API
```

### WebSocket — For bidirectional (chat, collaboration)

```
  Client                    Server
  ──────                    ──────
  HTTP Upgrade request  →
                        ←   101 Switching Protocols
  
  WS frame: "hello"    →
                        ←   WS frame: "world"
  WS frame: "typing"   →
                        ←   WS frame: "new message from user B"
  
  Full duplex. Either side can send at any time.
```

### Decision Guide

- **One-way server updates (dashboards, notifications):** SSE
- **Bidirectional real-time (chat, live editing, gaming):** WebSocket
- **Simple compatibility (older systems):** Long Polling
- **High fan-out (1M connections):** WebSocket with Redis Pub/Sub for cross-server broadcast

---

## Revision Box

- **SSE**: simplest server-push. Single HTTP connection, auto-reconnect, text only. Use for dashboards.
- **WebSocket**: bidirectional, binary support. Use for chat, gaming, collaboration.
- **Long Polling**: fallback. Higher latency, simpler infrastructure.
- WebSockets need **sticky sessions** or a pub/sub layer (Redis) for multi-server
- SSE works through standard load balancers and proxies without special config

**Next: [API Gateways →](ch08-api-gateways.md)**
