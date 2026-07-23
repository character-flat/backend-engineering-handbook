# Chapter 3: Go Internals

---

**Volume:** IX — Language Internals
**Reviewed On:** July 2026
**Version:** Go 1.24 (stable)
**Primary References:**
- [Go Runtime Scheduler](https://go.dev/src/runtime/proc.go)
- [A Guide to the Go Garbage Collector](https://tip.golang.org/doc/gc-guide)

---

## Goroutines and the GMP Scheduler

Go's killer feature: **goroutines** — lightweight green threads (~2KB initial stack vs ~1MB per OS thread).

```go
func main() {
    for i := 0; i < 100_000; i++ {
        go processSubmission(i)  // 100K goroutines — ~200MB total stack
    }                            // 100K OS threads would need ~100GB
}
```

### GMP Model

```
  G = Goroutine (unit of work)
  M = Machine (OS thread)
  P = Processor (logical CPU, scheduling context)
  
  ┌───────────────────────────────────────────────┐
  │  Runtime Scheduler                             │
  │                                               │
  │  P0:  [M0] ← running G1                      │
  │       Local queue: [G4, G5, G6]               │
  │                                               │
  │  P1:  [M1] ← running G2                      │
  │       Local queue: [G7, G8]                   │
  │                                               │
  │  P2:  [M2] ← running G3                      │
  │       Local queue: [G9]                       │
  │                                               │
  │  Global queue: [G10, G11, G12, ...]           │
  │                                               │
  │  GOMAXPROCS = 3 (number of P's = CPU cores)  │
  └───────────────────────────────────────────────┘
  
  Work stealing: if P1's queue is empty, it steals from P0's queue.
  Preemption: goroutines are preempted at safe points (since Go 1.14 — async preemption).
  Blocking: if G1 does a syscall, M0 is blocked → scheduler creates/reuses another M.
```

### Channels

Go's preferred communication primitive. **"Don't communicate by sharing memory; share memory by communicating."**

```go
ch := make(chan int, 100)  // buffered channel, capacity 100

// Producer goroutine
go func() {
    for _, sub := range submissions {
        ch <- sub.ID  // send to channel (blocks if buffer full)
    }
    close(ch)
}()

// Consumer goroutine
for id := range ch {  // receive from channel (blocks if empty)
    process(id)
}
```

**Select** for multiplexing:
```go
select {
case msg := <-gradeChannel:
    handleGrade(msg)
case <-time.After(5 * time.Second):
    handleTimeout()
case <-ctx.Done():
    return  // context cancelled
}
```

### Garbage Collector

Go uses a **concurrent, tri-color mark-and-sweep** GC:

```
  White: not yet examined (potentially garbage)
  Gray:  examined but references not yet traced
  Black: examined and all references traced (definitely alive)
  
  Phase 1: Mark (concurrent with goroutines, brief STW for root scanning)
  Phase 2: Sweep (concurrent, reclaim white objects)
  
  Target: GC pause < 500μs. Achieved via concurrent marking.
  GOGC=100 (default): trigger GC when heap doubles.
  GOMEMLIMIT: hard memory limit (Go 1.19+) — GC runs more aggressively near limit.
```

### defer, panic, recover

```go
func processExam(id int) {
    defer cleanup(id)  // runs when function returns (LIFO order)
    
    if id < 0 {
        panic("invalid exam ID")  // unwinds stack, runs deferred functions
    }
    // ... processing
}

func safeProcess(id int) (err error) {
    defer func() {
        if r := recover(); r != nil {  // catches panic
            err = fmt.Errorf("recovered: %v", r)
        }
    }()
    processExam(id)
    return nil
}
```

---

## Revision Box

- **Goroutines**: ~2KB stack, multiplexed onto OS threads by GMP scheduler. 100K+ goroutines = normal.
- **GMP**: G=goroutine, M=OS thread, P=processor (GOMAXPROCS). Work stealing for load balance.
- **Channels**: typed, optionally buffered. Preferred over mutexes for goroutine communication.
- **GC**: concurrent tri-color mark-sweep. Sub-ms pauses. `GOGC=100` (trigger at 2× heap). `GOMEMLIMIT` for hard cap.
- **No GIL**: Go has true parallelism. Multiple goroutines run on multiple cores simultaneously.
- **defer**: runs on function exit (LIFO). **panic/recover**: Go's exception-like mechanism (use sparingly).
- Go compiles to a single static binary. No runtime dependency. Ideal for containers and CLI tools.

**Next: [PHP Internals →](ch04-php-internals.md)**
