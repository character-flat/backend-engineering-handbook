# Volume IX: Interview Cheat Sheet

Use this 5 minutes before walking into a language-specific technical interview.

---

## The One-Liner Answers

| Question | Answer |
|----------|--------|
| What is the GIL? | Global Interpreter Lock — only one thread executes Python bytecode at a time. I/O releases it. CPU doesn't. |
| How does Node.js handle concurrency? | Single-threaded event loop. I/O is async (libuv). CPU blocks everything → use worker_threads. |
| Why are goroutines cheap? | ~2KB stack (vs ~1MB OS thread). GMP scheduler multiplexes millions of goroutines onto few OS threads. |
| What is work stealing? | Idle processor steals goroutines from another processor's queue. Keeps all cores busy. |
| PHP shared-nothing? | Each request gets fresh memory, freed after response. No leaks across requests. No concurrency bugs. |
| Why learn C for backend? | Redis, NGINX, PostgreSQL, CPython, Linux kernel — all C. Understanding C = understanding the stack. |
| malloc vs stack? | Stack: automatic, fast, small (~1-8MB). Heap (malloc): manual, large, your job to free. |
| asyncio vs threads? | asyncio: cooperative, one thread, thousands of coroutines. Threads: preemptive, GIL-limited for CPU. |
| V8 hidden classes? | V8 optimizes property access by inferring object shapes. Changing shapes dynamically causes deoptimization. |
| What is OPcache? | Caches compiled PHP bytecode in shared memory. Skips lexer/parser on subsequent requests (~30% faster). |
| Channel vs mutex in Go? | Channels for communication between goroutines. Mutexes for protecting shared state. "Don't communicate by sharing memory." |
| Actor model? | Erlang/Elixir: lightweight processes (~2KB), communicate only via messages. No shared state. WhatsApp scale. |

---

## Concurrency Model Comparison

```
Model              Memory/Unit  True Parallel  Shared State  C10K?
OS Threads         ~1 MB        Yes            Yes (locks)   No (10K = 10GB)
Goroutines         ~2 KB        Yes            Yes (prefer channels) Yes
Event Loop (Node)  1 thread     No             No            Yes
GIL Threads (Py)   ~8 MB        No (CPU)       Yes (GIL)     No
asyncio (Py)       ~1 KB        No             No            Yes
PHP-FPM            ~40 MB       Yes (isolated)  No            No (10K = 400GB)
Actors (Erlang)    ~2 KB        Yes            No (messages) Yes
```

---

## Python Decision Tree

```
I/O-bound (HTTP, DB, file)?
  ├── High concurrency (1000+) → asyncio (aiohttp, FastAPI)
  ├── Moderate concurrency     → threading (GIL released during I/O)
  └── Simple script            → synchronous

CPU-bound (ML, image, crypto)?
  ├── NumPy/C extension?       → Just use it (releases GIL)
  ├── Pure Python?             → multiprocessing (separate processes, no GIL)
  └── Mixed I/O + CPU?         → Process pool for CPU, asyncio for I/O
```

---

## Node.js Event Loop Phases

```
   ┌─────────────────────────┐
   │         timers           │  ← setTimeout, setInterval
   │  ┌──────────────────┐   │
   │  │   microtasks      │   │  ← Promise.then, queueMicrotask (between EVERY phase)
   │  └──────────────────┘   │
   │       I/O callbacks      │  ← deferred callbacks
   │         idle/prepare     │  ← internal
   │           poll           │  ← I/O events (most work happens here)
   │         check            │  ← setImmediate
   │       close callbacks    │  ← socket.on('close')
   └─────────────────────────┘

CRITICAL: microtask queue drains completely between EVERY phase
```

---

## Go GMP Scheduler

```
G = Goroutine (lightweight, ~2KB)
M = Machine (OS thread)
P = Processor (execution context, GOMAXPROCS count)

         G G G  ← Global run queue
        ┌─┴─┐
   P₀ ──M₀   P₁ ──M₁
   │local│    │local│
   │G G G│    │G G  │  ← Local run queues (lock-free)
   └─────┘    └─────┘
              steal→

Work stealing: idle P steals half of another P's local queue
Preemption: since Go 1.14, long-running goroutines preempted at safe points
```

---

## Memory Bug Quick Reference (C)

| Bug | Cause | Impact | Detection |
|-----|-------|--------|-----------|
| Memory Leak | malloc without free | OOM over time | valgrind, ASan |
| Buffer Overflow | Write past array bounds | RCE vulnerability | ASan, bounds checking |
| Use-After-Free | Access freed memory | Crash or corruption | ASan, valgrind |
| Double Free | free() same pointer twice | Heap corruption | ASan |
| Dangling Pointer | Pointer to freed/out-of-scope memory | Undefined behavior | ASan |

---

## Principal-Level Keywords

- **GIL contention** (not just "Python is slow")
- **Free-threaded Python / PEP 703** (not just "remove the GIL")
- **libuv thread pool exhaustion** (not just "Node blocks on files")
- **GMP scheduler** (not just "goroutines are lightweight")
- **Tri-color mark-and-sweep** (not just "Go has GC")
- **GOMEMLIMIT** (not just "set GOGC")
- **OPcache interned strings** (not just "PHP caches code")
- **Hidden class deoptimization** (not just "V8 is fast")

---

## Common Traps

**Trap:** "Python can't do parallelism."
**Answer:** The GIL prevents parallel *bytecode* execution, but multiprocessing provides true parallelism. Also, C extensions like NumPy release the GIL, and free-threaded Python (3.13t+) removes it entirely.

**Trap:** "Node.js is single-threaded so it's slow."
**Answer:** It's single-threaded for JS execution but handles I/O concurrently via the event loop. One Node process can handle 10K+ concurrent connections. CPU-bound work needs worker_threads.

**Trap:** "Go doesn't have a garbage collector pause problem."
**Answer:** Go's GC pauses are <500μs (excellent), but GC still consumes CPU. At high allocation rates, GC can use 25%+ of CPU. Tune with GOGC and GOMEMLIMIT.

**Trap:** "PHP can't scale."
**Answer:** PHP scales horizontally: each request is isolated, add more FPM workers/servers. Wikipedia, Facebook (Hack), WordPress all run PHP at massive scale. The limitation is memory per worker, not architecture.
