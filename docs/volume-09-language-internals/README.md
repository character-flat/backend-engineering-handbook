# Volume IX: Language Internals for Interviews

**Goal:** Understand the runtime internals that differentiate senior engineers in interviews — GIL, event loops, memory models, garbage collection, concurrency primitives.

---

## Why This Volume Exists

Interviewers at companies like Google, Meta, Stripe, and Uber ask language-specific questions to gauge depth. "Explain the GIL." "How does the Node.js event loop work?" "Why is Go's goroutine cheaper than a thread?" These aren't trivia — they reveal whether you understand *why* your code behaves the way it does in production.

This volume covers **Python → JavaScript → Go → PHP → C** in descending priority for backend interviews (2026 market).

---

## Chapters

| # | Chapter | Key Concepts |
|---|---------|-------------|
| 1 | [Python Internals](ch01-python-internals.md) | GIL, memory model, GC, asyncio, multiprocessing, CPython vs PyPy |
| 2 | [JavaScript/Node.js Internals](ch02-javascript-internals.md) | V8, event loop, libuv, single-threaded model, worker threads |
| 3 | [Go Internals](ch03-go-internals.md) | Goroutines, scheduler (GMP), channels, GC, defer/panic/recover |
| 4 | [PHP Internals](ch04-php-internals.md) | Request lifecycle, shared-nothing, OPcache, PHP-FPM, Zend Engine |
| 5 | [C Memory and Systems](ch05-c-memory.md) | Stack vs heap, malloc/free, pointers, memory leaks, valgrind |
| 6 | [Concurrency Models Compared](ch06-concurrency-compared.md) | Threads vs processes vs coroutines vs actors — cross-language |
