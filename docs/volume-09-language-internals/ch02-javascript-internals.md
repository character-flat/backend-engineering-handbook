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

## V8 Memory Management and GC Deep Dive

### Heap Structure

```
  V8 Heap
  ├── New Space (Young Generation) — 1-8 MB, short-lived objects
  │   ├── Semi-space A (from-space)
  │   └── Semi-space B (to-space)
  ├── Old Space (Old Generation) — most of the heap
  │   ├── Old Pointer Space (objects with pointers)
  │   └── Old Data Space (raw data, strings, numbers)
  ├── Large Object Space — objects > 1 MB (not moved by GC)
  └── Code Space — JIT-compiled machine code
```

### Generational GC Strategy

**Scavenger (Young Generation):** Fast, copying collector. Objects that survive 2 Scavenge cycles get promoted to Old Space. Pause: ~1-5ms.

**Mark-Sweep + Mark-Compact (Old Generation):** Marks reachable objects, sweeps unreachable. Compact reduces fragmentation. Incremental + concurrent to avoid long pauses.

```javascript
// V8 GC flags for debugging:
node --max-old-space-size=4096 app.js    // Increase heap to 4 GB
node --expose-gc app.js                  // Enable manual gc()
node --trace-gc app.js                   // Log GC events
```

### Memory Leaks in Node.js (Common Patterns)

```javascript
// LEAK 1: Global arrays that grow forever
const cache = [];  // Never cleared → OOM over days
app.get('/data', (req, res) => {
  const result = processData(req);
  cache.push(result);  // Grows indefinitely
  res.json(result);
});

// LEAK 2: Closures capturing large scopes
function createHandler() {
  const largeData = loadEntireDataset();  // 500 MB
  return (req, res) => {
    res.json(largeData.find(item => item.id === req.params.id));
    // largeData is captured in closure — never freed
  };
}

// LEAK 3: Event listener accumulation
setInterval(() => {
  const emitter = getEmitter();
  emitter.on('data', handler);  // Adds listener every interval, never removed
}, 1000);

// LEAK 4: Unresolved promises
const pending = new Map();
app.post('/start', (req, res) => {
  pending.set(req.id, new Promise((resolve) => {
    // If never resolved/rejected → stays in map forever
  }));
});
```

**Detection:** Use `--inspect` + Chrome DevTools heap snapshot, or tools like `clinic.js`, `heapdump`.

---

## Closures, Prototypes, and the `this` Binding

### Closures (Lexical Scoping)

```javascript
function createCounter() {
  let count = 0;  // Captured by closure — lives beyond createCounter's execution
  return {
    increment() { return ++count; },
    getCount() { return count; }
  };
}
const counter = createCounter();
counter.increment();  // 1
counter.increment();  // 2
// count variable is NOT accessible from outside, but persists in memory
```

**Performance implication:** Every closure captures its enclosing scope. If that scope contains large objects, they're retained in memory.

### Prototype Chain

```javascript
// JavaScript uses prototypal inheritance (not classes — class is syntactic sugar)
const animal = { eat() { return 'eating'; } };
const dog = Object.create(animal);  // dog.__proto__ === animal
dog.bark = function() { return 'woof'; };

dog.eat();   // Found on prototype chain → 'eating'
dog.bark();  // Found on dog directly → 'woof'

// Property lookup: dog → dog.__proto__ (animal) → animal.__proto__ (Object.prototype) → null
```

**V8 optimization:** Hidden classes make this fast. When you always add properties in the same order, V8 reuses the same hidden class → fast property access.

### `this` Binding Rules

```javascript
// 1. Default: global (or undefined in strict mode)
function show() { console.log(this); }
show();  // window (browser) or global (Node)

// 2. Method: the object calling it
const obj = { name: 'Alice', greet() { return this.name; } };
obj.greet();  // 'Alice'

// 3. Explicit: call/apply/bind
show.call({ name: 'Bob' });  // { name: 'Bob' }

// 4. Arrow function: inherits `this` from enclosing scope (lexical)
const obj2 = {
  name: 'Charlie',
  greet: () => this.name  // `this` is NOT obj2 — it's the outer scope!
};
```

---

## Event Loop Execution Order (Precise)

Understanding the exact order prevents subtle bugs in production:

```javascript
console.log('1 - synchronous');

setTimeout(() => console.log('2 - timer (macrotask)'), 0);

Promise.resolve().then(() => console.log('3 - promise (microtask)'));

queueMicrotask(() => console.log('4 - queueMicrotask'));

process.nextTick(() => console.log('5 - nextTick (highest priority microtask)'));

setImmediate(() => console.log('6 - setImmediate (check phase)'));

// Output:
// 1 - synchronous
// 5 - nextTick
// 3 - promise
// 4 - queueMicrotask
// 2 - timer
// 6 - setImmediate
```

**Priority order:**
1. Synchronous code
2. `process.nextTick` queue (drained completely before any other microtask)
3. Promise microtask queue (drained completely before next event loop phase)
4. Macrotasks (timers, I/O callbacks, setImmediate — one per tick)

**Production danger:** Infinite microtask queue (recursive `process.nextTick`) starves I/O:

```javascript
// BAD: starves the event loop — I/O callbacks never fire
function danger() {
  process.nextTick(danger);  // Recursive — microtask queue never empties
}
danger();  // Event loop frozen. Server unresponsive.
```

---

## Scaling Node.js in Production

### Cluster Module (Multi-Process)

```javascript
const cluster = require('cluster');
const os = require('os');

if (cluster.isPrimary) {
  // Fork one worker per CPU core
  for (let i = 0; i < os.cpus().length; i++) {
    cluster.fork();
  }
  cluster.on('exit', (worker) => {
    cluster.fork();  // Replace dead workers
  });
} else {
  // Workers share the same port via SO_REUSEPORT
  const app = require('./app');
  app.listen(3000);
}
```

Each worker is a **separate process** with its own V8 heap and event loop. No shared memory (use Redis or IPC for shared state).

### Worker Threads (CPU-Bound in Same Process)

```javascript
const { Worker, isMainThread, parentPort, workerData } = require('worker_threads');

if (isMainThread) {
  const worker = new Worker(__filename, { workerData: { n: 45 } });
  worker.on('message', (result) => console.log('Fibonacci:', result));
} else {
  const result = fibonacci(workerData.n);  // CPU-heavy, runs in separate thread
  parentPort.postMessage(result);
}
```

**Worker threads share memory** (via `SharedArrayBuffer`) — useful for image processing, ML inference, crypto operations that would block the event loop.

### Stream Processing (Memory Efficiency)

```javascript
// BAD: loads entire file into memory
const data = fs.readFileSync('10gb-file.csv', 'utf8');
processData(data);  // OOM for large files

// GOOD: stream processing — constant memory usage
const readline = require('readline');
const rl = readline.createInterface({ input: fs.createReadStream('10gb-file.csv') });
rl.on('line', (line) => processLine(line));  // One line at a time
rl.on('close', () => console.log('Done'));

// Pipe pattern: transform streams compose like Unix pipes
fs.createReadStream('input.csv')
  .pipe(csv.parse())
  .pipe(transform)
  .pipe(fs.createWriteStream('output.json'));
```

### Error Handling Best Practices

```javascript
// Unhandled rejections crash Node.js (since v15+)
process.on('unhandledRejection', (reason, promise) => {
  logger.error('Unhandled rejection:', reason);
  // In production: graceful shutdown (finish current requests, then exit)
  process.exit(1);
});

// Express error middleware
app.use((err, req, res, next) => {
  logger.error({ err, requestId: req.id });
  res.status(err.statusCode || 500).json({
    error: err.message || 'Internal Server Error',
    request_id: req.id
  });
});

// Async/await with try-catch (not .catch chains)
app.get('/users/:id', async (req, res, next) => {
  try {
    const user = await UserService.findById(req.params.id);
    if (!user) return res.status(404).json({ error: 'Not found' });
    res.json(user);
  } catch (err) {
    next(err);  // Forward to error middleware
  }
});
```

---

## Node.js vs Deno vs Bun (2026)

| Feature | Node.js | Deno | Bun |
|---------|---------|------|-----|
| Runtime | V8 | V8 | JavaScriptCore (WebKit) |
| Package Manager | npm/yarn/pnpm | URL imports + npm compat | bun (built-in, fastest) |
| TypeScript | Requires build step | Native (no config) | Native |
| Security | No sandboxing | Permission-based (--allow-net) | No sandboxing |
| Speed | Baseline | ~Same as Node | ~2-3× faster startup, faster I/O |
| Ecosystem | Largest (2M+ packages) | npm-compatible | npm-compatible |
| Production maturity | Very high | Growing | Growing |
| Best for | Everything (default) | TypeScript-first, security | Performance-critical, new projects |

**Production reality (2026):** Node.js dominates production. Deno for TypeScript-first greenfield projects. Bun where startup time matters (serverless, CLI tools). All three converge toward Web Standards compatibility.

---

## Common Performance Anti-Patterns

### 1. Blocking the Event Loop

```javascript
// Synchronous operations in request handlers:
JSON.parse(hugeString);          // > 100ms for large payloads
crypto.pbkdf2Sync(password, salt, 100000, 64, 'sha512');  // > 500ms
fs.readFileSync('large-file');   // Blocks until done

// Fix: use async versions or worker_threads
await crypto.pbkdf2(password, salt, 100000, 64, 'sha512');
await fs.promises.readFile('large-file');
```

### 2. Creating Objects in Hot Paths

```javascript
// BAD: creates a new RegExp on every request
app.get('/search', (req, res) => {
  const pattern = new RegExp(req.query.q, 'i');  // Compiled every call
  ...
});

// GOOD: compile once, reuse
const patterns = new Map();
function getPattern(q) {
  if (!patterns.has(q)) patterns.set(q, new RegExp(q, 'i'));
  return patterns.get(q);
}
```

### 3. Unbounded Concurrency

```javascript
// BAD: 10,000 concurrent HTTP requests → ephemeral port exhaustion, target overload
const results = await Promise.all(urls.map(url => fetch(url)));

// GOOD: limit concurrency with p-limit
const pLimit = require('p-limit');
const limit = pLimit(50);  // Max 50 concurrent
const results = await Promise.all(urls.map(url => limit(() => fetch(url))));
```

---

## Revision Box

- **Single-threaded** for JS execution. Concurrency via event loop + non-blocking I/O.
- **Event loop phases**: timers → poll (I/O) → check → close. Microtasks (nextTick > Promises) between phases.
- **CPU-bound work blocks everything.** Offload to worker_threads or child processes.
- **V8**: interpreter (Ignition) + JIT compiler (TurboFan). Hidden classes for fast property access.
- **V8 heap**: Young gen (Scavenger, copying GC, ~1-5ms) + Old gen (Mark-Sweep, incremental/concurrent).
- **libuv**: async I/O layer. Network = OS async (epoll). Files/DNS = thread pool (default 4).
- **Memory leaks**: global arrays, closures over large scopes, event listener accumulation, unresolved promises.
- **Cluster module**: one process per core, SO_REUSEPORT. No shared memory (use Redis).
- **Worker threads**: share memory via SharedArrayBuffer. Use for CPU-bound in same process.
- **Streams**: constant memory for large data. Pipe pattern composes like Unix pipes.
- **Execution order**: sync → nextTick → promises → macrotasks. Recursive nextTick starves I/O.
- **Node vs Deno vs Bun**: Node dominates production. Bun fastest startup. Deno for TypeScript-first.

**Next: [Go Internals →](ch03-go-internals.md)**
