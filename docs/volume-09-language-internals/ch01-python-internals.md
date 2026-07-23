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

**Reference counting** (primary): Each object has an `ob_refcnt`. When it drops to 0, the object is freed immediately. Deterministic but can't handle cycles.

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

## CPython Object Model and Memory Allocation

### Everything is an Object

In CPython, **everything** is a `PyObject` — integers, strings, functions, classes, modules. Each has:

```c
// Simplified CPython object header
typedef struct {
    Py_ssize_t ob_refcnt;    // Reference count
    PyTypeObject *ob_type;    // Pointer to type object
} PyObject;
```

This means even `x = 42` allocates a heap object (though CPython pre-allocates small integers -5 to 256).

### Memory Allocator Hierarchy

```
  Layer 3: Object-specific allocators (list, dict, tuple, etc.)
  Layer 2: Python object allocator (pymalloc — arena-based for objects ≤ 512 bytes)
  Layer 1: CPython raw memory (wraps malloc/realloc/free)
  Layer 0: OS malloc (glibc, jemalloc)
  
  pymalloc: 256 KB arenas → 4 KB pools → 8-byte aligned blocks
  Avoids calling malloc for every small object (extremely frequent in Python)
```

### Why Python Uses More Memory Than You Think

```python
import sys
sys.getsizeof(42)           # 28 bytes (!) — PyObject header + value
sys.getsizeof("")           # 49 bytes — string object overhead
sys.getsizeof([])           # 56 bytes — empty list
sys.getsizeof({})           # 64 bytes — empty dict

# A list of 1M integers:
# Naive: 1M × 28 bytes (int) + 1M × 8 bytes (pointers) + list overhead ≈ 36 MB
# NumPy: 1M × 8 bytes (raw int64) = 8 MB — no PyObject wrapper per element
```

This is why NumPy/Pandas are essential for large datasets — they store raw C values, not Python objects.

### `__slots__` — Reducing Instance Memory

```python
# Normal class: every instance gets a __dict__ (hash table for attributes)
class User:
    def __init__(self, name, age):
        self.name = name
        self.age = age

sys.getsizeof(User("Alice", 30).__dict__)  # 104 bytes per instance

# With __slots__: fixed attribute layout, no __dict__
class User:
    __slots__ = ('name', 'age')
    def __init__(self, name, age):
        self.name = name
        self.age = age

# ~40% less memory per instance for small objects
# 1M User instances: saves ~100 MB
```

---

## CPython Bytecode and Execution

### How Python Executes Code

```
  source.py → compile → bytecode (.pyc) → CPython VM interprets bytecode
  
  1. Lexer → tokens
  2. Parser → AST (Abstract Syntax Tree)
  3. Compiler → bytecode (series of instructions)
  4. VM → executes bytecode instruction by instruction (interpreter loop)
```

Inspect bytecode with `dis`:

```python
import dis
def add(a, b):
    return a + b

dis.dis(add)
#   LOAD_FAST    0 (a)
#   LOAD_FAST    1 (b)
#   BINARY_ADD
#   RETURN_VALUE
```

### Why Python Is "Slow"

Each bytecode instruction goes through the **interpreter loop** — a giant C switch statement. Every operation involves:
1. Fetch the next bytecode instruction
2. Decode the operation
3. Dispatch to the C function implementing it
4. Type-check operands (dynamic typing → runtime checks)
5. Execute the operation

Compare with compiled languages where operations translate directly to CPU instructions.

### Optimizations

- **`__pycache__`**: cached `.pyc` bytecode files avoid recompilation
- **Peephole optimizer**: constant folding (`3 * 5` → `15` at compile time)
- **Specializing adaptive interpreter** (3.11+): bytecode instructions specialize at runtime for observed types
- **PyPy JIT**: traces hot code paths and compiles to machine code (2-5× faster for long-running programs, but less C extension compatibility)

---

## Decorators, Descriptors, and Metaclasses (Under the Hood)

### Decorators Are Just Function Composition

```python
@cache
def expensive(n):
    ...

# Is exactly: expensive = cache(expensive)
# The decorator receives the function, returns a wrapper
```

### The Descriptor Protocol (How @property Works)

```python
class Property:
    def __get__(self, obj, objtype=None):    # Called on attribute access
        return self.fget(obj)
    def __set__(self, obj, value):           # Called on attribute assignment
        self.fset(obj, value)

# @property is a descriptor. So is @classmethod, @staticmethod, __slots__
# Understanding descriptors = understanding how Python attribute access works
```

### Metaclasses (How `class` Works)

```python
class MyClass:       # → type('MyClass', (object,), {'methods': ...})
    pass

# `type` is the default metaclass. It creates class objects.
# Django models, SQLAlchemy declarative base, and dataclasses all use metaclasses/class decorators
# to generate code at class creation time.
```

---

## Common Performance Patterns

### String Concatenation

```python
# BAD: O(n²) — creates new string each iteration
result = ""
for item in items:
    result += str(item)

# GOOD: O(n) — joins at the end
result = "".join(str(item) for item in items)
```

### Dict Comprehension vs Loop

```python
# Comprehensions are faster — bytecode is optimized for them
squares = {x: x**2 for x in range(1000)}  # faster than loop + assignment
```

### Avoiding Repeated Attribute Lookups in Hot Loops

```python
# BAD: attribute lookup on every iteration
for item in large_list:
    self.results.append(item.process())

# BETTER: local references
append = self.results.append
for item in large_list:
    append(item.process())
```

### Generator Expressions for Memory Efficiency

```python
# List: allocates all 10M items in memory
total = sum([x**2 for x in range(10_000_000)])  # ~80 MB RAM

# Generator: processes one item at a time
total = sum(x**2 for x in range(10_000_000))    # ~0 MB extra RAM
```

---

## Production Python Patterns

### Connection Pooling

```python
# SQLAlchemy connection pool — reuse DB connections
engine = create_engine(
    "postgresql://...",
    pool_size=20,           # Keep 20 connections warm
    max_overflow=10,        # Allow 10 more under load
    pool_timeout=30,        # Wait max 30s for a connection
    pool_recycle=1800,      # Recycle connections every 30 min (avoid stale)
)
```

### Profiling

```python
# CPU profiling
python -m cProfile -o profile.out app.py
# Then: snakeviz profile.out (visual flame graph)

# Memory profiling
pip install memory-profiler
@profile
def process_data():
    ...
# python -m memory_profiler app.py

# Line-by-line timing
pip install line-profiler
@profile
def hot_function():
    ...
# kernprof -l -v app.py
```

### Type Hints (Performance and Maintainability)

```python
from typing import Optional
from pydantic import BaseModel

class OrderRequest(BaseModel):
    user_id: str
    items: list[dict[str, int]]
    coupon_code: Optional[str] = None

# Pydantic validates at runtime. mypy checks at build time.
# FastAPI uses type hints for automatic request validation + OpenAPI generation.
```

---

## Interview Translation

**Question: "Explain the GIL."**

**Principal answer:** "The GIL is a mutex in CPython that serializes bytecode execution to one thread at a time. It exists because CPython uses non-thread-safe reference counting for memory management. For I/O-bound work, the GIL is released during system calls, so threading works fine — this is why Django serves concurrent requests. For CPU-bound work, the GIL prevents multi-core utilization; the fix is multiprocessing (separate processes with separate GILs), C extensions that release the GIL (NumPy), or asyncio for I/O concurrency without threads. PEP 703 introduces an optional free-threaded mode in Python 3.13+, which removes the GIL entirely, but it's experimental with limited C extension compatibility as of 2026. In production, I use asyncio for I/O-heavy services (FastAPI), multiprocessing for CPU-heavy batch jobs (Celery prefork), and keep CPU-heavy work in compiled extensions when possible."

---

## Revision Box

- **GIL**: one thread executes Python bytecode at a time. Affects CPU-bound, not I/O-bound.
- **Reference counting** + **cyclic GC** (generational, 3 generations) = Python memory management.
- **pymalloc**: arena-based allocator for small objects (≤512 bytes). Avoids malloc per object.
- **Everything is a PyObject**: even `int` = 28 bytes. Use NumPy for large numeric arrays.
- **`__slots__`**: eliminates `__dict__` per instance → ~40% less memory for small objects.
- **asyncio**: single-threaded, cooperative multitasking. Best for I/O-bound. `await` yields control.
- **multiprocessing**: separate processes, separate GILs. Best for CPU-bound.
- **Free-threaded Python** (3.13+ experimental): no GIL, true multi-threading. Not production-ready yet.
- **Bytecode**: source → AST → bytecode → interpreter loop. Specializing interpreter (3.11+) speeds hot paths.
- **Profiling**: `cProfile` for CPU, `memory-profiler` for RAM, `line-profiler` for hot functions.
- **Celery pools**: prefork (CPU) vs gevent (I/O) — matches the concurrency model to the workload.
- CPython is the reference implementation. PyPy (JIT, 2-5× faster) for long-running programs.

**Next: [JavaScript/Node.js Internals →](ch02-javascript-internals.md)**
