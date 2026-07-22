# Diagrams

Standalone architectural diagrams referenced across multiple chapters.

All diagrams in this handbook use ASCII art for portability and version control compatibility. No external image dependencies.

---

## Volume I: Database Internals

### InnoDB Architecture Overview

```
  ┌─────────────────────────────────────────────────────────────────┐
  │                        MySQL Server                             │
  │                                                                 │
  │  Client ──→ [Connection Handler] ──→ [Parser] ──→ [Optimizer]  │
  │                                                        │        │
  │                                                   [Executor]    │
  │                                                        │        │
  │  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ Handler API ─ ─ ─ ─ ─ ─ ─ ─ ─ ─   │
  │                                                        │        │
  │  ┌──────────────────── InnoDB ────────────────────────────┐    │
  │  │                                                         │    │
  │  │  ┌── Buffer Pool ──────────────────────────────────┐   │    │
  │  │  │ Data Pages | Index Pages | Undo Pages | AHI     │   │    │
  │  │  │ Change Buffer | Lock Table                       │   │    │
  │  │  └─────────────────────────────────────────────────┘   │    │
  │  │         │                              │                │    │
  │  │    (background flush)            (on commit)            │    │
  │  │         │                              │                │    │
  │  │  ┌──────┴──────┐              ┌────────┴────────┐      │    │
  │  │  │ .ibd files  │              │  Redo Log       │      │    │
  │  │  │ (tablespace)│              │  (WAL)          │      │    │
  │  │  └─────────────┘              └─────────────────┘      │    │
  │  │                                                         │    │
  │  │  ┌─────────────┐              ┌─────────────────┐      │    │
  │  │  │ Doublewrite  │              │  Undo           │      │    │
  │  │  │ Buffer       │              │  Tablespaces    │      │    │
  │  │  └─────────────┘              └─────────────────┘      │    │
  │  └─────────────────────────────────────────────────────────┘    │
  │                                                                 │
  │  ┌──────────────────── Binary Log ────────────────────────┐    │
  │  │  [Logical changes for replication and PITR]             │    │
  │  └─────────────────────────────────────────────────────────┘    │
  └─────────────────────────────────────────────────────────────────┘
```

### Query Lifecycle

```
  SQL Query
      │
      ▼
  ┌──────────┐
  │  Parse   │ Syntax check → AST
  └────┬─────┘
       │
  ┌────▼─────┐
  │ Resolve  │ Tables, columns, permissions
  └────┬─────┘
       │
  ┌────▼─────┐
  │ Optimize │ Cost-based plan selection
  └────┬─────┘     │
       │           ├── Cardinality estimates
       │           ├── Index selection
       │           ├── Join ordering
       │           └── Sort strategy
  ┌────▼─────┐
  │ Execute  │ Pull-based iterator model
  └────┬─────┘
       │
  ┌────▼─────┐
  │ Storage  │ B+ Tree traversal
  │ Engine   │ Buffer pool lookup
  │ (InnoDB) │ Lock acquisition
  └────┬─────┘
       │
       ▼
  Result Set → Client
```

---

*Additional diagrams will be added as volumes are written.*
