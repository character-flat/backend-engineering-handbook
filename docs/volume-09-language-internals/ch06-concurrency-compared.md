# Chapter 6: Concurrency Models Compared

---

**Volume:** IX — Language Internals
**Reviewed On:** July 2026

---

## The Grand Comparison

| Model | Language | Unit | Memory | True Parallelism | I/O Scaling | CPU Scaling |
|-------|----------|------|--------|-------------------|-------------|-------------|
| **OS Threads** | Java, C++ | Thread | ~1MB/thread | ✓ Yes | Good | Good |
| **Green Threads (GIL)** | Python | Thread | ~1MB but GIL-serialized | ✗ No (GIL) | Good (GIL released on I/O) | ✗ Use multiprocessing |
| **Event Loop** | Node.js | Callback/Promise | ~1-10KB/connection | ✗ Single thread | ✓ Excellent | ✗ Use worker_threads |
| **Goroutines** | Go | Goroutine | ~2-8KB | ✓ Yes (GMP scheduler) | ✓ Excellent | ✓ Excellent |
| **Coroutines** | Python asyncio, Kotlin | Coroutine | ~1-4KB | ✗ Single thread | ✓ Excellent | ✗ Separate process |
| **Processes** | Python multiprocessing | Process | ~30MB+ (full copy) | ✓ Yes | ✓ Yes (expensive) | ✓ Yes |
| **Shared-Nothing** | PHP-FPM | Process/Request | ~40MB/worker | ✓ Isolated | ✗ (per-worker limit) | ✗ (per-worker limit) |
| **Actors** | Erlang/Elixir, Akka | Actor/Process | ~2KB | ✓ Yes (BEAM VM) | ✓ Excellent | ✓ Excellent |

### 10K Concurrent Connections (C10K Problem)

| Language | Approach | Memory for 10K connections |
|----------|----------|---------------------------|
| PHP-FPM | 10K workers | ~400GB ✗ (impossible) |
| Java (threads) | 10K threads | ~10GB (heavy) |
| Python (threads) | 10K threads (GIL) | ~10GB, only 1 core used |
| Python (asyncio) | 10K coroutines | ~40MB ✓ |
| Node.js | 10K event loop callbacks | ~100MB ✓ |
| Go | 10K goroutines | ~80MB ✓ |
| Erlang | 10K processes | ~20MB ✓ |

### Decision Framework

```
  Building a REST API with moderate traffic?
  └── Any language works. Choose by team expertise.
  
  High I/O concurrency (10K+ connections)?
  └── Go (goroutines), Node.js (event loop), Python asyncio, Erlang
  
  CPU-intensive processing (ML, video encoding)?
  └── Go (native parallelism), Rust, C++, or Python + C extensions
  
  Rapid prototyping with large ecosystem?
  └── Python (Django/FastAPI), Node.js (Express/Nest)
  
  Maximum request isolation (shared hosting, WordPress)?
  └── PHP (shared-nothing, process-per-request)
  
  Real-time bidirectional (chat, gaming)?
  └── Go (goroutines + channels) or Erlang/Elixir (WhatsApp uses Erlang)
```

---

## Revision Box

- **Threads** (Java/C++): true parallelism, ~1MB/thread. Good for both CPU and I/O.
- **GIL threads** (Python): serialized by GIL for CPU. Fine for I/O (GIL released).
- **Event loop** (Node.js): single-threaded, callback-driven. Excellent I/O, blocked by CPU.
- **Goroutines** (Go): ~2KB, multiplexed on OS threads. Best of both worlds.
- **Coroutines** (asyncio): cooperative, single-threaded. Like event loop but with async/await syntax.
- **Processes** (multiprocessing, PHP-FPM): full isolation, expensive memory, true parallelism.
- **Actors** (Erlang): lightweight processes, message-passing. Battle-tested at telecom/WhatsApp scale.
- For C10K+: use goroutines, event loop, or coroutines — NOT threads or processes.
