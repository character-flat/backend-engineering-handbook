# Chapter 7: Social Network Feed

---

**Volume:** VIII — System Design
**References:** Vol I (Ch 5: composite indexes), Vol III (Ch 1: cache-aside, Ch 4: stampede, Ch 9: hot keys), Vol IV (Ch 1: events), Vol VI (Ch 4: sharding)

---

## Requirements

- 500M users, 100M DAU
- Home feed: aggregation of posts from friends/followed accounts
- New post visible in followers' feeds within 5 seconds
- Feed is personalized (ranked, not chronological)

---

## Key Design Decisions

### Fan-Out Strategies

**Fan-Out on Write (push model):**
```
  User posts → For each follower: write post_id to their feed (precomputed)
  
  User with 1000 followers → 1000 writes to feed tables/caches
  User with 10M followers (celebrity) → 10M writes. EXPENSIVE.
  
  Read: just fetch pre-built feed from cache. O(1). Fast.
```

**Fan-Out on Read (pull model):**
```
  User opens feed → Query: "get latest posts from all people I follow"
  
  Following 500 users → query 500 users' post lists, merge, rank, return top 50.
  Read is expensive (multi-way merge). Write is cheap (just store your post).
```

**Hybrid (production standard — Twitter/Instagram approach):**
```
  Regular users (< 5000 followers): Fan-out on write (push to followers' caches)
  Celebrities (> 5000 followers): Fan-out on read (followers pull on demand)
  
  This avoids the 10M-write problem for celebrities
  while keeping feed reads fast for most users.
```

### Feed Cache

References: Vol III, Ch 1 (cache-aside), Ch 9 (hot keys)

```
  Each user's feed: Redis sorted set (score = timestamp or rank score)
  ZADD feed:user_7891 <score> <post_id>
  ZREVRANGE feed:user_7891 0 49 → top 50 posts
  
  TTL: 24 hours. Rebuilt on miss from the fan-out pipeline.
  Hot users (celebrities): replicated key (Vol III, Ch 9)
```

### Storage

```
  Posts table (sharded by user_id, Vol VI, Ch 4):
  - All posts by one user co-located
  - Fetch "user X's last 50 posts" is fast (single shard)
  
  Feed materialization (Redis):
  - Pre-computed per user
  - Updated asynchronously via Kafka consumers
```

---

## Interview Presentation (5 minutes)

"The feed is a fan-out problem. I'd use a hybrid model: fan-out on write for regular users (push post_id to followers' Redis sorted sets) and fan-out on read for celebrities (merge at read time). The feed cache is a Redis ZADD/ZREVRANGE per user. Kafka handles the async fan-out pipeline. Posts are stored in a sharded database (shard by user_id). For ranking, a lightweight ML model re-ranks the top 200 candidates from the feed cache into the final 50 shown. Stampede prevention: pre-warmed feeds + single-flight on cache miss."
