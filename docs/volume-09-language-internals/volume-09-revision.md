# Volume IX: 30-Minute Revision

Speed-run every language runtime concept in Volume IX. Use before interviews when you know the target language.

---

## Python Internals (Ch 1)
- **GIL**: only one thread executes bytecode at a time. I/O-bound → threads fine (GIL released during I/O). CPU-bound → use `multiprocessing`.
- **Free-threaded Python** (3.13t+, PEP 703): optional no-GIL build. Experimental, production-ready ~2027-2028.
- Memory: **reference counting** (primary, deterministic) + **cyclic GC** (3 generations for reference cycles).
- **asyncio**: single-threaded cooperative multitasking via event loop. Thousands of concurrent I/O ops. CPU-bound blocks the loop.
- Decision tree: I/O → asyncio or threads. CPU → multiprocessing or C extensions (NumPy releases GIL).

## JavaScript / Node.js Internals (Ch 2)
- **Single-threaded** JS execution. Concurrency via event loop (timers → poll → check → close, microtasks between phases).
- CPU-bound work blocks the entire event loop → ALL users affected. Offload to `worker_threads`.
- **V8**: Ignition (interpreter) → TurboFan (JIT). Hidden classes for fast property access; dynamic shape changes cause deopt.
- **libuv**: network I/O uses OS async (epoll/kqueue). File I/O + DNS use thread pool (default 4, `UV_THREADPOOL_SIZE` to increase).
- GC: generational (Scavenger + Mark-Sweep), incremental/concurrent for low pauses.

## Go Internals (Ch 3)
- **Goroutines**: ~2KB stack (vs ~1MB OS thread). 100K goroutines ≈ 200MB. GMP scheduler (Goroutine, Machine, Processor).
- **Work stealing**: idle P steals from another P's local queue. Async preemption since Go 1.14.
- **Channels**: "share memory by communicating." Buffered/unbuffered. `select` for multiplexing + timeouts.
- GC: concurrent **tri-color mark-and-sweep**. <500μs pauses. `GOGC=100` (trigger on heap double). `GOMEMLIMIT` (hard cap, Go 1.19+).
- `defer`/`panic`/`recover` for cleanup and error recovery (LIFO deferred calls).

## PHP Internals (Ch 4)
- **Shared-nothing**: each request bootstraps fresh, memory freed after response. No leaks across requests, no concurrency bugs.
- Zend Engine: source → lexer → AST → opcodes → VM. **OPcache** caches compiled bytecode (~30% faster).
- **PHP-FPM**: one process per request. `pm.max_children` = max concurrency. ~40MB/worker → 50 workers ≈ 2.5GB.
- JIT (8.0+): 2-3× CPU-bound speedup, minimal for I/O web requests. **Fibers** (8.1+): cooperative multitasking.
- C10K impossible (10K workers = 400GB RAM). PHP's strength: simplicity, isolation, Laravel/WordPress ecosystem.

## C Memory & Systems (Ch 5)
- **Stack**: automatic, fast, small (~1-8MB). **Heap**: manual (`malloc`/`free`), large, YOUR responsibility.
- Critical bugs: **memory leak** (malloc no free → OOM), **buffer overflow** (→ RCE), **use-after-free**, **double-free**, dangling pointer.
- C is underneath everything: Redis, NGINX, PostgreSQL, CPython, libuv, Linux kernel.
- Tools: **valgrind** (leak detection), **ASan** (buffer overflow), UBSan, strace (syscalls).

## Concurrency Models Compared (Ch 6)
- **Threads** (Java/C++): ~1MB, true parallelism, shared memory, lock hell.
- **Goroutines** (Go): ~2KB, multiplexed on OS threads, best of both worlds.
- **Event loop** (Node.js): single-threaded, excellent I/O, CPU blocks everyone.
- **GIL threads** (Python): I/O fine, CPU serialized. asyncio for coroutines.
- **PHP-FPM**: ~40MB/worker, full isolation, impossible at C10K.
- **Actors** (Erlang/Elixir): ~2KB, message-passing, WhatsApp scale.
- For **C10K+**: goroutines, event loop, or coroutines. NOT threads or processes.
