# Backend Engineering Handbook

**From SDE-1 to Principal Engineer: A Progressive Curriculum**

---

## What This Is

This is not documentation. It is not a reference manual.

This is a curriculum. Every chapter solves the problem created by the previous chapter. Every concept naturally demands the next concept. When you finish, you will not just know backend engineering—you will think in systems.

The handbook assumes you already ship production code. You know SQL. You know HTTP. You have deployed services. You have used Docker. You write APIs.

What you do not yet have is the mental model that connects all of it. The model that lets you look at a system design and immediately see where it will fail at scale.

That is what this handbook builds.

---

## Structure

The handbook is organized into ten volumes. Each builds upon the previous.

| Volume | Title | Goal |
|--------|-------|------|
| [I](volume-01-database/README.md) | **Database Internals** | Understand exactly what happens between SQL and disk |
| [II](volume-02-distributed/README.md) | **Distributed Systems** | Understand how multiple machines behave like one |
| [III](volume-03-caching/README.md) | **Caching** | Scale reads while preserving acceptable correctness |
| [IV](volume-04-messaging/README.md) | **Messaging & Stream Processing** | Move data between systems reliably |
| [V](volume-05-api-design/README.md) | **API & Service Design** | Design interfaces that survive evolution |
| [VI](volume-06-scalability/README.md) | **Scalability** | Handle growth without rewriting everything |
| [VII](volume-07-observability/README.md) | **Observability** | Know what your system is doing in production |
| [VIII](volume-08-system-design/README.md) | **System Design** | Apply everything to real systems |
| [IX](volume-09-language-internals/README.md) | **Language Internals** | Understand runtime internals: GIL, event loops, GC, memory |
| [X](volume-10-cloud-aws/README.md) | **AWS & Cloud Infrastructure** | Map concepts to production cloud services |

---

## How to Read This

**Read sequentially.** Volume I creates the need for Volume II. Volume III solves problems that Volume II exposes. Skipping ahead means missing the "why" behind every "how."

Each chapter follows a consistent template:

1. **Problem Statement** — What production problem exists?
2. **Motivation** — Why previous approaches fail
3. **Mental Model** — Simple intuition before complexity
4. **Internal Mechanism** — What actually happens, at implementation level
5. **Production Example** — Real backend systems, not toy examples
6. **Failure Story** — Real production incidents
7. **Common Mistakes** — What junior engineers get wrong, and why
8. **Interview Translation** — Junior, Senior, and Principal-level answers
9. **Summary Diagram** — ASCII diagrams
10. **Revision Box** — Bullet point summary
11. **Connections** — How this leads to the next chapter

---

## Version Information

This handbook tracks current production versions of all technologies discussed.

Each chapter begins with version metadata to make future updates straightforward.

Key versions as of July 2026:

| Technology | LTS / Stable | Latest | Common in Production |
|------------|-------------|--------|---------------------|
| MySQL | 8.4 LTS | 8.4.10 | 8.0.x, 8.4.x |
| MySQL Innovation | 9.7 | 9.7.1 | Rare in production |
| PostgreSQL | 18 | 18.4 | 16, 17, 18 |

---

## Supporting Materials

- [Glossary](glossary/README.md) — Key terms defined precisely
- [References](references/README.md) — Authoritative sources cited throughout
- [Revision Guides](revision/README.md) — Quick-review materials for interviews
- [Diagrams](diagrams/README.md) — Standalone architectural diagrams

---

## Philosophy

**Concepts before tools.** We learn consensus before Raft. We learn Raft before etcd. We learn etcd before Kubernetes. When a tool becomes obsolete, the concept remains.

**Problems before solutions.** We never introduce a technology before the reader feels the pain it solves. Cache stampede is not a chapter title—it is the consequence of everything learned about caching up to that point.

**Production before theory.** Every mechanism is explained through production systems: examination platforms, streaming services, payment systems, recommendation engines. Not academic exercises.

---

## Contributing

This handbook is maintained as a living software project. Chapters are versioned, cross-linked, and regularly updated as technologies evolve.

File issues for:
- Outdated version information
- Incorrect technical claims
- Missing cross-references
- Production experiences that contradict recommendations

---

*The objective is not merely to pass interviews. The objective is to think like a Principal Engineer.*
