# Chapter 2: JavaScript / Node.js Internals

---

**Volume:** IX — Language Internals
**Reviewed On:** July 2026
**Versions:** Node.js 24 LTS (stable), V8 13.x
**Primary References:**
- [Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)
- [V8 Blog](https://v8.dev/blog)

---

## The Event Loop

Node.js is **single-threaded** for JavaScript execution. ALL JavaScript runs on ONE thread. Concurrency comes from non-blocking I/O and the event loop.

```
   ┌───────────────────────────┐
┌─>│       timers (setTimeout)  │
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │     pending callbacks      │ (system-level callbacks)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
│  │       idle, prepare        │
│  └─────────────┬─────────────┘      ┌───────────────┐
│  ┌─────────────┴─────────────┐      │   incoming:    │
│  │          poll              │<─────┤  connections,  │
│  │   (I/O callbacks)         │      │  data, etc.    │
│  └─────────────┬─────────────┘      └───────────────┘
│  ┌─────────────┴─────────────┐
│  │         check              │ (setImmediate)
│  └─────────────┬─────────────┘
│  ┌─────────────┴─────────────┐
└──┤      close callbacks       │
   └───────────────────────────┘

Between each phase: process microtask queue (Promises, queueMicrotask)
```

**Key insight:** CPU-heavy work in ANY callback blocks the ENTIRE event loop. No other requests can be processed.

```javascript
// BAD: blocks event loop for 5 seconds — ALL users affected
app.get('/grade', (req, res) => {
  const result = heavyComputation(req.body);  // synchronous, CPU-bound
  res.json(result);
});

// GOOD: offload to worker thread
const { Worker } = require('worker_threads');
app.get('/grade', (req, res) => {
  const worker = new Worker('./grading-worker.js', { workerData: req.body });
  worker.on('message', (result) => res.json(result));
});
```

### V8 Engine

Google's JavaScript engine. Compiles JS to machine code:

```
  Source code → Parser → AST → Ignition (interpreter, bytecode)
                                    ↓
                              TurboFan (JIT compiler, optimized machine code)
                                    ↓
                              Deoptimization (if assumptions violated)
```

**Hidden classes**: V8 assigns internal "shapes" to objects for fast property access. Changing object shape (adding/deleting properties dynamically) causes deoptimization.

**Garbage Collection**: Generational (young gen: Scavenger, old gen: Mark-Sweep/Mark-Compact). Incremental and concurrent — minimizes pause times.

### libuv (Async I/O)

Node.js delegates I/O to **libuv**, which uses OS-level async primitives (epoll on Linux, kqueue on macOS, IOCP on Windows):

```
  JavaScript (single thread) → libuv thread pool (4 threads default)
                                 → DNS resolution
                                 → file system operations
                                 → crypto operations
  
  Network I/O uses OS async (epoll) — NOT the thread pool.
  File I/O and DNS use the thread pool.
  
  UV_THREADPOOL_SIZE=8  ← increase for heavy file I/O workloads
```

---

## Revision Box

- **Single-threaded** for JS execution. Concurrency via event loop + non-blocking I/O.
- **Event loop phases**: timers → poll (I/O) → check → close. Microtasks between phases.
- **CPU-bound work blocks everything.** Offload to worker_threads or child processes.
- **V8**: interpreter (Ignition) + JIT compiler (TurboFan). Hidden classes for fast property access.
- **libuv**: async I/O layer. Network = OS async (epoll). Files/DNS = thread pool (4 threads default).
- **GC**: generational (Scavenger + Mark-Sweep). Incremental/concurrent to minimize pauses.
- Node.js scales via **cluster module** (multiple processes) or **worker_threads** (CPU-bound).

**Next: [Go Internals →](ch03-go-internals.md)**
