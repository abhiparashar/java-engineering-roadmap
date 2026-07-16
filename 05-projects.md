# Projects Index — Drills & Capstones

> Rule: every project lives in a public repo cloned from your Level-1 "professional skeleton" (CI, Error Prone, Spotless, JUnit 5, Testcontainers, JMH module, coverage gates). Every performance claim has a benchmark or profile committed next to it.

---

## How to Work a Project

1. **Write the README first** — what you're building, what "done" means, what you expect to learn.
2. **Build it. Measure it. Break it.** The breaking step is where senior intuition comes from.
3. **Write the retro** — 5–10 bullet "what I now know that I didn't." This becomes blog material.
4. **Get review.** Post the repo somewhere with sharp eyes (relevant subreddit/Discord, colleagues, mentors). Being wrong in public, gracefully, is a skill on this roadmap.

---

## Small Drills (1–5 days each)

### Level 1
| # | Project | Concept forced |
|---|---|---|
| 1 | `Money` value class + property-based equality tests, then break it with inheritance | equals/hashCode contract, Liskov |
| 2 | Exception hierarchy design for a file-sync tool | checked vs unchecked judgment |
| 3 | `MyHashMap` (chaining + open addressing) + JMH vs JDK | hashing, resize, benchmarking honesty |
| 4 | LRU cache ×2 (LinkedHashMap, then hand-rolled) | collection internals, canonical interview problem |
| 5 | Streams refactoring kata (20 loops → streams → 5 back) | taste, not just ability |
| 6 | Type-safe heterogeneous container + super type tokens | erasure, generics limits |
| 7 | `grep` clone with buffered vs mmap benchmark on 1 GB | I/O costs, NIO |
| 8 | OOM zoo (heap, metaspace, GC-overhead) + MAT walkthrough | memory model of the JVM, tooling |
| 9 | Professional skeleton repo | build engineering, CI, static analysis |

### Level 2
| # | Project | Concept forced |
|---|---|---|
| 10 | jcstress lab: demonstrate real reorderings/visibility bugs | JMM, for real |
| 11 | Counter shootout across 1–64 threads (JMH + plots) | contention, striping, false sharing |
| 12 | `ThreadPoolExecutor` clone with shutdown-drain | executor internals |
| 13 | Rate-limiter library (token bucket + sliding window, proxy annotation) | concurrency API design |
| 14 | Virtual-thread crawler (10k concurrent, structured concurrency, per-host limits) | Loom in anger |
| 15 | Deadlock clinic: 5 distinct deadlocks + annotated thread dumps | diagnosis fluency |
| 16 | JOL memory cheat-sheet lab | object layout, footprint intuition |
| 17 | GC observatory: same app under Parallel/G1/ZGC with graphs | GC log literacy |
| 18 | Leak zoo: 5 leaks found from dumps only | MAT mastery |
| 19 | Plugin system with isolating classloaders + provable unload | class loading |
| 20 | JIT diary: one method through the tiers, forced deopt, assembly | JIT literacy |
| 21 | Mini-DI container (~500 lines) + proxy-based `@Transactional` | Spring demystified |
| 22 | Custom Spring Boot starter for the rate limiter | auto-configuration mechanics |
| 23 | JDBC-only bookstore, 10M rows, every index justified by EXPLAIN | SQL + JDBC truth |
| 24 | N+1-detecting JUnit extension (publish it!) | ORM reality, OSS starter |
| 25 | HTTP server: blocking → NIO selectors → virtual threads, wrk benchmarks | networking from first principles |
| 26 | Resilient HTTP client + chaos stub server | timeouts, retries, deadlines |

### Level 3
| # | Project | Concept forced |
|---|---|---|
| 27 | Flame-graph clinic on 3 real apps (published) | profiling fluency |
| 28 | Coordinated-omission demo (closed vs open load model, side-by-side graphs) | measurement honesty |
| 29 | Allocation-zero JSON hot loop | memory-perf engineering |
| 30 | **Raft implementation** with partition-injecting harness | consensus, the real thing |
| 31 | Outbox → Kafka → inbox pipeline with kill-testing at every step | effectively-once |
| 32 | Consistent-hash ring with virtual nodes + resharding simulation | partitioning |
| 33 | Mini-Resilience4j (breaker/bulkhead/retry-budget decorators, property-tested) | resilience internals |
| 34 | Metastable-failure demo (blip → permanent outage → shed to recover) | overload intuition |
| 35 | Adaptive concurrency limiter vs fixed limits under step load | flow control |
| 36 | Observability retrofit + "friend breaks it, you debug blind" exercise | operating skills |
| 37 | Two-tier cache (Caffeine+Redis) with stampede protection & stated consistency model | caching architecture |
| 38 | Design-doc portfolio ×3, hostile-reviewed and rewritten | the senior craft |
| 39 | ArchUnit-enforced hexagonal boundaries | architecture with teeth |

### Level 4
| # | Project | Concept forced |
|---|---|---|
| 40 | SIMD kernel ×3 (scalar / auto-vec / Vector API) with assembly read | Panama, mechanical sympathy |
| 41 | FFM binding for a real C library, benchmarked vs JNI incumbent | Panama FFM |
| 42 | Startup lab: JIT vs AppCDS vs AOT-cache vs CRaC vs Native Image | Leyden-era trade-offs |
| 43 | Megamorphic hunt: find + fix + PR in a real OSS project | JIT expertise → OSS |
| 44 | Memory-mapped IPC queue with written memory-ordering proof | off-heap + JMM synthesis |
| 45 | Toy HNSW vector index on your SIMD kernel | modern data structures |
| 46 | Cell-based refactor of Mini-Payments + shuffle sharding + poison-cell demo | blast-radius architecture |
| 47 | Technical strategy doc ("10× in 2 years"), torn apart and rewritten | staff writing |
| 48 | Game day: authored scenarios, run live, real postmortems | incident leadership |

### Security (from `07-security.md` — interleave with the level shown)
| # | Project | Level | Concept forced |
|---|---|---|---|
| S1 | Threat model your own capstone (STRIDE, trust boundaries, accepted risks) | L1 | Attacker mindset as a document |
| S2 | OWASP Juice Shop / WebGoat teardown: 15 exploits + Java fix + structural fix | L1–2 | Bug classes, hands-on |
| S3 | Injection lab: SQLi/XSS/traversal/SSRF/XXE/deserialization, each fixed twice | L2 | Tactical vs structural fixes |
| S4 | ysoserial RCE against your own endpoint (sandboxed) | L2 | Why deserialization is fatal |
| S5 | Auth server from scratch → rebuilt with Spring Security + comparison doc | L2 | Sessions, Argon2id, TOTP, CSRF |
| S6 | JWT attack lab: alg:none, algorithm confusion, kid injection — exploit then fix | L2 | The most misused technology |
| S7 | Full OIDC + PKCE against Keycloak (Testcontainers) with BFF cookie handling | L2 | Real-world auth |
| S8 | Multi-tenant skeleton ×3 (column / RLS / schema) + cross-tenant leak test suite | L3 | Isolation, publishable |
| S9 | Zanzibar-lite relationship authz with check() + caching staleness model | L3 | ReBAC, modern authz |
| S10 | Envelope encryption + KEK rotation + crypto-shredding (Vault/LocalStack) | L3 | Key management is the game |
| S11 | Padding-oracle attack, then watch it die under AES-GCM | L3 | Crypto misuse, viscerally |
| S12 | Supply-chain sprint: SBOM, SCA triage policy, hash pinning, cosign, gitleaks | L3–4 | `SECURITY.md` that means something |
| S13 | CI escape lab: malicious-PR exfiltration, then OIDC + trigger hygiene fix | L4 | Your pipeline is a target |
| S14 | Authz test harness (auto cross-tenant/escalation attempts, fails CI) — open-source it | L4 | Bug class → impossibility |
| S15 | Security game day + IR exercise + published postmortem | L4 | Assume-breach, rehearsed |
| S16 | Security strategy doc (diagnosis → policy → 3 actions → metric), hostile-reviewed | L4 | Staff-level leverage |

---

## The Four Capstones

### Capstone 1 — `taskd` (end of Level 1)
Production-quality CLI task manager. SQLite via raw JDBC, JSON import/export with schema migration, property-based tests for recurrence logic, `jpackage` binary, search benchmarked at 1M tasks.
**Done when:** a senior reviewer finds nothing Level-1 to teach you.

### Capstone 2 — URL Shortener (end of Level 2)
Spring Boot + Postgres + Redis. Correct under concurrency (no dup codes), idempotent creation, rate-limited, cursor-paginated, RFC 7807. Redirect p99 < 5ms @ 5k RPS **proven** with JFR + GC logs in-repo; `PERFORMANCE.md` documents 3 profile-driven optimizations; Grafana dashboard included.
**Done when:** every number is measured and every dependency, index, timeout, and pool size is defensible in review.

### Capstone 3 — Mini-Payments (end of Level 3)
Three services (API / double-entry Ledger / Notifier) over Kafka with the outbox pattern. Chaos suite proves money is never lost or duplicated across process kills. SERIALIZABLE ledger with retry. Full OTel tracing across async hops. Open-model load test, SLOs, burn-rate alerts, runbook, two genuine postmortems, and a real design doc.
**Done when:** an SRE could operate it from docs alone; an interviewer can probe any layer for an hour without hitting "the framework handles that."

### Capstone 4 — Ledger-DB (Level 4, the flagship)
Embedded LSM storage engine (WAL, memtable, SSTables, bloom filters, leveled compaction, crash-injection suite, deterministic simulation) replicated by your own Raft (snapshots, fencing), with a resilient traced client. Jepsen-style linearizability checking under injected partitions. FFM/SIMD where measurements justify it. Ships with design doc, runbook, capacity model, and a conference-style public write-up.
**Done when:** senior infrastructure engineers anywhere can grill you for two hours on any layer and every answer traces to something you built and measured.

---

## Sequencing Notes
- Drills 30 (Raft) and the LSM engine are the two hardest items; schedule slack around them. It is normal for Raft to take 3–6 weekends to pass partition tests.
- Publishable byproducts to prioritize (these build reputation): #24 (N+1 extension), #28 (coordinated-omission write-up), #33 (resilience library), #37 (two-tier cache), #43 (OSS perf PR), Capstone 4's write-up.
- If you have limited time, the minimum "top 1%" spine is: 3, 10, 21, 25, 30, 31, S3, S6, S8, plus Capstones 2–4.
- Security drills are **not optional extras** — S1 belongs in Level 1, and S3/S6 will change how you write every endpoint afterward. Interleave them; do not "get to them later."
