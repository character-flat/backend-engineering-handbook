# Chapter 5: C Memory and Systems Programming

---

**Volume:** IX — Language Internals
**Reviewed On:** July 2026

---

## Why C Matters for Backend Engineers

You don't write backend services in C. But you USE software written in C every day: Linux kernel, NGINX, Redis, PostgreSQL, Python (CPython), Node.js (libuv), and the network stack. Understanding C's memory model helps you understand why these systems behave the way they do.

---

## Stack vs Heap

```
  ┌─────────────────────────────┐  High addresses
  │          Stack              │  ← grows downward
  │  (local variables, frames)  │  
  │  Automatic allocation/free  │  
  │  Fixed size (~1-8MB)        │  
  ├─────────────────────────────┤
  │                             │
  │         (free space)        │
  │                             │
  ├─────────────────────────────┤
  │          Heap               │  ← grows upward
  │  (malloc/free, dynamic)     │  
  │  Manual management          │  
  │  Limited by available RAM   │  
  ├─────────────────────────────┤
  │   Data (globals, statics)   │
  ├─────────────────────────────┤
  │   Text (code, read-only)    │
  └─────────────────────────────┘  Low addresses
```

**Stack**: fast (just move pointer), automatic, small. Function returns → frame destroyed.
**Heap**: slower (malloc syscall), manual, large. YOU must free it. Forget → memory leak.

```c
void process_exam() {
    int score = 85;                         // Stack: freed when function returns
    char *name = malloc(256);               // Heap: must free manually
    
    // ... use name ...
    
    free(name);                             // If you forget this: MEMORY LEAK
    // name is now a dangling pointer
    name = NULL;                            // Defensive: set to NULL after free
}
```

### Common C Memory Bugs

| Bug | Cause | Consequence |
|-----|-------|-------------|
| **Memory leak** | `malloc` without `free` | Process memory grows until OOM kill |
| **Use after free** | Access memory after `free()` | Undefined behavior, crash, security vulnerability |
| **Double free** | `free()` same pointer twice | Heap corruption, crash |
| **Buffer overflow** | Write past allocated size | Stack smashing, RCE vulnerability |
| **Null pointer dereference** | Access `*NULL` | Segmentation fault (SIGSEGV) |
| **Dangling pointer** | Pointer to freed/out-of-scope memory | Silent corruption, intermittent crashes |

### Why This Matters for Backend

- **Redis crash**: a bug in C code → segfault → Redis process dies → cache avalanche (Vol III, Ch 7)
- **NGINX buffer overflow**: CVE. Attacker sends crafted HTTP header → RCE.
- **PostgreSQL memory**: shared buffers, work_mem — all C memory management. Misconfigure → OOM.
- **Python C extensions**: NumPy, Pillow, cryptography — written in C. Bugs here bypass Python's safety.

### Tools

```bash
valgrind --leak-check=full ./my_program    # Detect memory leaks
gcc -fsanitize=address ./my_program.c      # AddressSanitizer (ASan) — buffer overflows
gcc -fsanitize=undefined ./my_program.c    # UBSan — undefined behavior
strace ./my_program                        # Trace system calls
```

---

## Revision Box

- **Stack**: automatic, fast, small (~1-8MB), destroyed on function return
- **Heap**: manual (malloc/free), large, slow. YOUR responsibility to free.
- **Memory leak**: malloc without free → process bloats → OOM kill
- **Buffer overflow**: write past bounds → crash or security vulnerability (RCE)
- C is underneath: Redis, NGINX, PostgreSQL, CPython, Node.js (libuv), Linux kernel
- Use valgrind and ASan to detect memory bugs in C/C++ software you depend on
- Understanding C memory model explains: why PostgreSQL shared_buffers matters, why Redis can segfault, why NGINX CVEs happen

**Next: [Concurrency Models Compared →](ch06-concurrency-compared.md)**
