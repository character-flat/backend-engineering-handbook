# Chapter 8: Collaborative Editor

---

**Volume:** VIII — System Design
**References:** Vol II (Ch 1: consistency), Vol V (Ch 7: WebSocket), Vol VI (Ch 9: multi-region)

---

## Requirements

- Real-time collaborative editing (Google Docs-like)
- Multiple users editing same document simultaneously
- Conflict-free: no user's edits are lost
- Low latency: edits appear within 100ms for co-editors
- Offline support: edit offline, sync on reconnect

---

## Key Design Decisions

### Conflict Resolution: CRDTs vs OT

**Operational Transformation (OT):** Transform concurrent operations against each other. Used by Google Docs. Requires a central server for transformation. Complex but proven.

**CRDTs (Conflict-Free Replicated Data Types):** Data structures that merge automatically without coordination. No central server needed. Used by Figma, Apple Notes, and many new editors.

**Recommendation:** CRDTs for new systems (simpler distributed model, better offline support). OT if integrating with existing Google Docs-like infrastructure.

### Architecture

```
  Editor Client A ←─── WebSocket ───→ Document Server ←─── WebSocket ──→ Editor Client B
                                            │
                                       ┌────┴────┐
                                       │ Document │
                                       │ Store    │
                                       │ (events) │
                                       └─────────┘
  
  Each edit is an operation: {insert, position: 42, char: 'a', author: A, clock: 7}
  
  CRDT: Operations are commutative — order doesn't matter for final state.
  Server broadcasts operations to all connected clients.
  Offline client accumulates operations, syncs on reconnect.
```

### Multi-Region

```
  Document server per region (Vol VI, Ch 9)
  
  US user → US document server (local edits, <50ms latency)
  EU user → EU document server (local edits, <50ms latency)
  
  Cross-region sync: operations replicated async between servers
  CRDT guarantees convergence regardless of network delay.
  
  Temporary divergence: US and EU might show slightly different states
  for ~100ms. CRDT ensures they converge to the same final state.
```

---

## Interview Presentation (5 minutes)

"Real-time collaboration requires conflict-free concurrent editing. I'd use CRDTs — data structures that merge deterministically without coordination. Edits are operations (insert/delete at position with logical clock). WebSocket delivers operations to co-editors in <100ms. The document server persists operations (event-sourced) and broadcasts to connected clients. For multi-region, each region has a local server; CRDT operations replicate async and converge automatically. Offline support: accumulate operations locally, sync CRDT state on reconnect."
