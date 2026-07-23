# Chapter 4: PHP Internals

---

**Volume:** IX — Language Internals
**Reviewed On:** July 2026
**Version:** PHP 8.4 (stable)
**Primary References:**
- [PHP Internals Book](https://www.phpinternalsbook.com/)
- [PHP-FPM Documentation](https://www.php.net/manual/en/install.fpm.php)

---

## The Shared-Nothing Architecture

PHP's defining characteristic: **each request starts fresh**. No shared state between requests. No long-lived process memory (by default).

```
  Request 1 → PHP-FPM worker → bootstrap → execute → respond → DESTROY everything
  Request 2 → PHP-FPM worker → bootstrap → execute → respond → DESTROY everything
  
  No memory leaks across requests (memory freed on every request).
  No shared state bugs (every request is isolated).
  No concurrency issues (one request per worker, no threads).
  
  But: expensive bootstrap on every request (autoloading, DB connections).
  Fix: OPcache (compiled bytecode cached), persistent connections.
```

### Zend Engine

PHP's execution engine (like V8 for JavaScript):

```
  Source code (.php)
       ↓
  Lexer → Tokens
       ↓
  Parser → AST (Abstract Syntax Tree)
       ↓
  Compiler → Opcodes (bytecode)
       ↓
  Zend VM → Executes opcodes
  
  OPcache: caches compiled opcodes in shared memory.
  Without OPcache: parse + compile on EVERY request. ~30% slower.
  With OPcache: parse + compile once, reuse across all requests.
```

### PHP-FPM (FastCGI Process Manager)

```
  NGINX → FastCGI → PHP-FPM master
                         │
                    ┌─────┼─────┐
                    │     │     │
                 Worker Worker Worker
                 (idle) (busy) (idle)
  
  pm = dynamic              ← adjust pool size based on demand
  pm.max_children = 50      ← max concurrent requests
  pm.start_servers = 10     ← initial pool
  pm.min_spare_servers = 5  ← min idle workers
  pm.max_spare_servers = 20 ← max idle workers
  
  Each worker: one process, one request at a time.
  50 workers = 50 concurrent requests max.
  Memory per worker: ~30-50MB → 50 workers ≈ 2.5GB.
```

### PHP 8.x Performance Improvements

- **JIT compiler** (8.0+): Compiles hot opcodes to machine code. 2-3× faster for CPU-bound. Minimal impact on I/O-bound web requests.
- **Fibers** (8.1+): Cooperative multitasking. PHP's answer to async (like Python's asyncio). Used by frameworks like Swoole, ReactPHP, and AMPHP.
- **Readonly properties** (8.1), **Enums** (8.1), **match expressions** (8.0): Modern language features.

### PHP vs Node.js vs Go for Backend

| | PHP | Node.js | Go |
|---|-----|---------|-----|
| Concurrency model | Process-per-request | Event loop | Goroutines |
| Memory per connection | ~40MB (worker) | ~1MB | ~4KB (goroutine) |
| 10K concurrent | 400GB (impossible) | ~10GB | ~40MB |
| Strengths | Simple, shared-nothing, huge ecosystem (WordPress, Laravel) | I/O throughput, npm ecosystem, real-time | CPU+I/O, low latency, static binary |
| Weaknesses | Memory per worker, no native async | CPU-bound blocks loop | Verbosity, error handling |

---

## Revision Box

- **Shared-nothing**: each request is isolated, memory freed after response. No leaks across requests.
- **OPcache**: caches compiled bytecode. Always enable in production (~30% faster).
- **PHP-FPM**: FastCGI process manager. `pm.max_children` = max concurrent requests.
- **Memory**: ~30-50MB per worker. 50 workers ≈ 2.5GB. Scale with more workers or more servers.
- **JIT** (8.0+): helps CPU-bound work. Minimal for typical web I/O.
- **Fibers** (8.1+): cooperative multitasking. Enables async PHP (Swoole, ReactPHP).
- PHP's strength: simplicity. Laravel/Symfony are productive frameworks. WordPress runs 43% of the web.

**Next: [C Memory and Systems →](ch05-c-memory.md)**
