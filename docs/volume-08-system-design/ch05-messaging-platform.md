# Chapter 5: Messaging Platform

---

**Volume:** VIII — System Design
**References:** Vol II (Ch 2: ordering), Vol IV (Ch 2: partitions, Ch 4: Kafka), Vol V (Ch 7: WebSocket), Vol VI (Ch 4: sharding)

---

## Requirements

- 500M users, 50M daily active
- 1:1 and group messages (up to 500 members)
- Real-time delivery (<500ms end-to-end)
- Message persistence and history
- Online/offline presence
- Read receipts, typing indicators

---

## Key Design Decisions

### Message Ordering

References: Vol IV, Ch 2 (partition-level ordering)

```
  Per-conversation ordering guaranteed:
  Kafka partition key = conversation_id
  → All messages for one conversation on same partition → strict order
  
  Cross-conversation: no ordering needed (independent conversations)
```

### Delivery Path

```
  Sender → API → Kafka (persist) → WebSocket gateway → Recipient
  
  If recipient ONLINE:
    Kafka consumer → push via WebSocket (Vol V, Ch 7) → delivered
  
  If recipient OFFLINE:
    Message stored. On reconnect: fetch missed messages from DB.
    Push notification sent via FCM/APNs.
```

### Storage (Sharded by conversation_id)

```
  Messages table (sharded, Vol VI, Ch 4):
  conversation_id | message_id | sender_id | content | sent_at
  
  Shard key = conversation_id → all messages for a conversation co-located
  Pagination: cursor-based (Vol V, Ch 4) on message_id (time-ordered)
```

### WebSocket at Scale

```
  50M DAU → ~5M concurrent WebSocket connections
  Each gateway server handles ~100K connections
  → 50 WebSocket gateway servers
  
  When sending to user X: which gateway holds their connection?
  → Redis: user_id → gateway_server_id mapping
  → Publish to that gateway (Redis Pub/Sub or direct RPC)
```

---

## Interview Presentation (5 minutes)

"Messages are persisted to Kafka (partitioned by conversation_id for ordering), stored in a sharded database, and delivered in real-time via WebSocket gateways. For offline users, messages queue and are delivered on reconnect + push notification. The WebSocket layer tracks connection→server mapping in Redis. I'd shard the message store by conversation_id for locality. Group messages fan-out to each member's inbox. Presence/typing use ephemeral Redis pub/sub (no persistence needed)."
