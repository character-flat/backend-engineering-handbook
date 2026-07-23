# Chapter 1: Python Internals

---

**Volume:** IX — Language Internals
**Reviewed On:** July 2026
**Versions:** CPython 3.13 (stable), 3.14 (beta — free-threaded mode)
**Primary References:**
- [CPython Developer Guide](https://devguide.python.org/)
- [PEP 703 — Making the Global Interpreter Lock Optional](https://peps.python.org/pep-0703/)
- [Real Python — GIL](https://realpython.com/python-gil/)

---

## The GIL (Global Interpreter Lock)

The **GIL** is a mutex that allows only ONE thread to execute Python bytecode at a time, even on multi-core CPUs.

```
  4-core CPU, 4 Python threads:
  
  With GIL:
  Core 1: [Thread 1 running] [Thread 2 running] [Thread 3 running] [Thread 4 running]
  Core 2: [idle]
  Core 3: [idle]
  Core 4: [idle]
  
  Only ONE thread executes Python bytecode at any moment.
  Other threads wait for the GIL. Multi-core CPUs are wasted for CPU-bound work.
```

### Why the GIL exists

CPython's memory management (reference counting) is NOT thread-safe. The GIL prevents race conditions on reference counts. Removing it would require making every object access thread-safe — historically too expensive.

### GIL impact

**CPU-bound work:** GIL is the bottleneck. 4 threads on 4 cores = ~1 core performance.

**I/O-bound work:** GIL is released during I/O (network, disk). 4 threads doing HTTP calls = 4× throughput. This is why Django/Flask can handle concurrent requests with threads.

```python
# CPU-bound: GIL hurts. Use multiprocessing.
from multiprocessing import Pool
with Pool(4) as p:
    results = p.map(cpu_heavy_function, data)  # 4 processes, 4 cores

# I/O-bound: GIL doesn't matter. Use asyncio or threads.
import asyncio
async def fetch_all(urls):
    async with aiohttp.ClientSession() as session:
        tasks = [session.get(url) for url in urls]
        return await asyncio.gather(*tasks)  # concurrent I/O
```

### Free-threaded Python (3.13+ experimental, 3.14+)

PEP 703 makes the GIL **optional**. Build CPython with `--disable-gil`:

```
  python3.14t  ← "t" suffix = free-threaded build
  
  True multi-threaded Python. No GIL.
  4 threads on 4 cores = 4× CPU throughput.
  
  Status (July 2026): experimental. Not default. Many C extensions not yet compatible.
  Production readiness: 2027-2028 estimated.
```

### Memory Model

**Reference counting** (primary): Each object has a `ob_refcnt`. When it drops to 0, the object is freed immediately. Deterministic but can't handle cycles.

**Cyclic garbage collector** (secondary): Detects reference cycles (A→B→A) that reference counting misses. Runs periodically. Three generations (gen0, gen1, gen2) — young objects collected more frequently.

```python
import gc
gc.get_threshold()  # (700, 10, 10) — gen0 after 700 allocs, gen1 after 10 gen0 collections
gc.collect()         # Force a full collection
gc.get_stats()       # Collection statistics per generation
```

### asyncio (Coroutine-Based Concurrency)

Single-threaded cooperative multitasking. Coroutines yield control at `await` points:

```python
async def grade_exam(submission_id):
    submission = await db.fetch(submission_id)    # yields, other coroutines run
    score = compute_grade(submission)              # CPU work, blocks the loop
    await db.save_grade(submission_id, score)      # yields again
    await notify_student(submission.student_id)    # yields again
```

**Event loop** drives everything. ONE thread, thousands of concurrent I/O operations:

```
  Event Loop (single thread):
  
  [grade_exam(1)] ──await db.fetch──→ suspended
  [grade_exam(2)] ──await db.fetch──→ suspended
  [grade_exam(3)] ──await db.fetch──→ suspended
  
  ...db.fetch(1) completes → resume grade_exam(1)
  ...db.fetch(3) completes → resume grade_exam(3)
  
  Concurrency without threads. No GIL issue (single thread).
  But CPU-bound compute_grade() blocks the entire loop.
  Solution: run CPU-bound work in a thread/process pool.
```

### Python Concurrency Decision Tree

```
  I/O-bound (network, DB, files)?
  └── Yes → asyncio (best) or threading (simpler)
  
  CPU-bound (computation, ML inference)?
  └── Yes → multiprocessing (separate processes, bypass GIL)
            or C extension (NumPy, Cython — releases GIL)
            or free-threaded Python 3.14+ (experimental)
  
  Celery tasks (Vol IV, Ch 6)?
  └── prefork pool for CPU-bound
  └── gevent pool for I/O-bound
```

---

## Interview Translation

**Question: "Explain the GIL."**

**Principal answer:** "The GIL is a mutex in CPython that serializes bytecode execution to one thread at a time. It exists because CPython uses non-thread-safe reference counting for memory management. For I/O-bound work, the GIL is released during system calls, so threading works fine — this is why Django serves concurrent requests. For CPU-bound work, the GIL prevents multi-core utilization; the fix is multiprocessing (separate processes with separate GILs), C extensions that release the GIL (NumPy), or asyncio for I/O concurrency without threads. PEP 703 introduces an optional free-threaded mode in Python 3.13+, which removes the GIL entirely, but it's experimental with limited C extension compatibility as of 2026. In production, I use asyncio for I/O-heavy services (FastAPI), multiprocessing for CPU-heavy batch jobs (Celery prefork), and keep CPU-heavy work in compiled extensions when possible."

---

## Revision Box

- **GIL**: one thread executes Python bytecode at a time. Affects CPU-bound, not I/O-bound.
- **Reference counting** + **cyclic GC** (generational, 3 generations) = Python memory management
- **asyncio**: single-threaded, cooperative multitasking. Best for I/O-bound. `await` yields control.
- **multiprocessing**: separate processes, separate GILs. Best for CPU-bound.
- **Free-threaded Python** (3.13+ experimental): no GIL, true multi-threading. Not production-ready yet.
- **Celery pools**: prefork (CPU) vs gevent (I/O) — matches the concurrency model to the workload
- CPython is the reference implementation. PyPy is faster (JIT) but less compatible with C extensions.

**Next: [JavaScript/Node.js Internals →](ch02-javascript-internals.md)**
