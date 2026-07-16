# Resources — Books, Blogs, Talks, and Codebases

> Curation principle: fewer, deeper. Everything here earns its place. Read the books actively (notes + exercises), follow the blogs weekly, and treat the codebases as your real textbooks.

---

## Books, by Level

### Level 1 — Foundations
| Book | Why |
|---|---|
| **Effective Java, 3rd ed.** — Joshua Bloch | The Java book. Read at Level 1, re-read at Level 2 — it's a different book the second time. |
| **Core Java** (Horstmann) or the official Oracle Java Tutorials | Systematic gap-filling reference. |
| **Test Driven Development: By Example** — Kent Beck | Small, old, and still the best way to internalize the testing rhythm. |
| **The Pragmatic Programmer** — Hunt & Thomas | Professional habits; read once early, skim yearly. |

### Level 2 — The Machine
| Book | Why |
|---|---|
| **Java Concurrency in Practice** — Goetz et al. | The most important Java book ever written. Pre-dates Java 8 syntax; the JMM content is timeless. Read twice. |
| **High-Performance Java Persistence** — Vlad Mihalcea | JDBC, JPA, and databases without the folklore. |
| **Spring in Action** (Walls) + the official Spring Framework reference docs | Use the book for orientation, the reference docs for truth. |
| **Optimizing Java** — Evans, Gough, Newland | JVM internals, JIT, GC — the practitioner's bridge into the runtime. |
| **The Well-Grounded Java Developer, 2nd ed.** — Evans & Clark | Modern Java (11–17+) breadth done well. |

### Level 3 — Systems
| Book | Why |
|---|---|
| **Designing Data-Intensive Applications** — Martin Kleppmann | The senior-engineer bible. Chapters 5–9 are the interview-and-real-life core: replication, partitioning, transactions, consistency. |
| **Release It!, 2nd ed.** — Michael Nygard | Production failure patterns (circuit breakers, bulkheads) from real scar tissue. |
| **Site Reliability Engineering** + **The SRE Workbook** — Google (free at sre.google) | SLOs, error budgets, being on-call like an adult. |
| **Understanding Distributed Systems** — Roberto Vitillo | The gentlest correct on-ramp; read before/alongside DDIA. |
| **Systems Performance, 2nd ed.** — Brendan Gregg | USE method, flame graphs, OS-level truth beneath the JVM. |

### Level 4 — Frontier & Leadership
| Book | Why |
|---|---|
| **Database Internals** — Alex Petrov | Read it while building your LSM engine — theory and your code will click together. |
| **A Philosophy of Software Design** — John Ousterhout | Deep modules, complexity as the enemy; shapes staff-level design taste. |
| **Staff Engineer** — Will Larson & **The Staff Engineer's Path** — Tanya Reilly | The role itself: archetypes, influence, scope. |
| **Software Engineering at Google** — Winters, Manshreck, Wright (free online) | How engineering practice scales to thousands of engineers. |
| **Good Strategy Bad Strategy** — Richard Rumelt | Diagnosis → guiding policy → coherent action; the antidote to buzzword "strategy." |
| **The Art of Multiprocessor Programming** — Herlihy & Shavit | Lock-free algorithms, linearizability formally. For the concurrency-obsessed path. |

### Papers (read at Level 3–4; all free)
- **Raft:** "In Search of an Understandable Consensus Algorithm" — Ongaro & Ousterhout
- **Dynamo** (Amazon, 2007) — eventual consistency, quorums, hinted handoff
- **Spanner** (Google) — TrueTime, external consistency
- **Kafka** (original paper) + the KIP index as ongoing reading
- **"The Tail at Scale"** — Dean & Barroso
- **"Metastable Failures in Distributed Systems"** — Bronson et al.
- **"How Complex Systems Fail"** — Richard Cook (3 pages, read yearly)
- FoundationDB's deterministic simulation testing talk ("Testing Distributed Systems w/ Deterministic Simulation" — Will Wilson)

---

## Engineering Blogs & People to Follow

### JVM / Java platform (non-negotiable follows)
- **Inside.java** — official OpenJDK firehose; JEP news, deep dives
- **Aleksey Shipilëv** (shipilev.net) — JMM pragmatics, JOL, "JVM Anatomy Quarks"; the gold standard for benchmarking honesty
- **Gil Tene** — talks on latency, coordinated omission ("How NOT to Measure Latency" — watch it this week)
- **Martin Thompson** (Mechanical Sympathy blog + talks) — low-latency design
- **Vlad Mihalcea** — persistence and transactions
- **Baeldung** — reference-grade how-tos (Level 1–2)
- **Thomas Würthinger / GraalVM blog** — AOT frontier
- **JEP index (openjdk.org/jeps)** — skim every new JEP; it's the platform's roadmap in public

### Distributed systems & production engineering
- **Marc Brooker** (brooker.co.za) — AWS; retries, caches, formal thinking made practical
- **Jepsen / Aphyr** (jepsen.io) — read 5 analyses; each is a masterclass in consistency-model reality
- **AWS Builders' Library** — timeouts, shuffle sharding, cell architecture, from the people who run it
- **Martin Kleppmann's blog** — DDIA follow-ups
- **Netflix TechBlog** — concurrency limits, chaos engineering, JVM at scale
- **Cloudflare Blog** — networking internals with real incident write-ups
- **Uber, LinkedIn, Shopify, Discord engineering blogs** — Kafka/JVM/data war stories
- **Dan Luu** (danluu.com) — latency, culture, measurement skepticism
- **Brendan Gregg** (brendangregg.com) — performance methodology, flame graphs

### Craft & career
- **Will Larson** (lethain.com) — staff+ engineering, strategy
- **The Pragmatic Engineer** (Gergely Orosz) — industry context
- **Charity Majors** (charity.wtf) — observability, operating software honestly

### Talks worth scheduling like meetings
- Gil Tene — "How NOT to Measure Latency"
- Aleksey Shipilëv — "Java Memory Model Pragmatics" & "The Lord of the Strings"
- Martin Thompson — "Designing for Performance"
- Will Wilson — "Testing Distributed Systems with Deterministic Simulation" (FoundationDB)
- Ron Pressler — Loom talks (why virtual threads, what changes)
- Brian Goetz — Valhalla state-of-the-union talks (yearly)
- Devoxx / JVM Language Summit / Strange Loop archives — graze regularly

---

## Open Source Codebases as Textbooks

> Schedule 2 hours/week of code reading from Level 2 onward. Read with a question ("how does X handle Y?"), not passively.

### Read at Level 1–2
| Project | What to read | What it teaches |
|---|---|---|
| **JDK** (`java.util`) | `ArrayList`, `HashMap`, `ConcurrentHashMap`, `ThreadPoolExecutor` | The canon. CHM is a graduate course in one file. |
| **Guava** | `com.google.common.collect`, `cache` | API design taste, preconditions, immutability discipline. |
| **HikariCP** | the whole thing (it's small) + design wiki | Micro-optimization with measurements; pool math. |
| **JUnit 5** | extension model | Clean extensibility architecture. |

### Read at Level 2–3
| Project | What to read | What it teaches |
|---|---|---|
| **Netty** | `EventLoop`, pipeline, `ByteBuf` & ref-counting, `PooledByteBufAllocator` | Reactor pattern, zero-copy, off-heap discipline. |
| **Caffeine** | `BoundedLocalCache`, W-TinyLFU design docs | State-of-the-art caching + lock-free techniques. |
| **Spring Framework** | `DefaultListableBeanFactory`, `@Transactional` interceptor chain, Boot auto-config | How the magic is implemented; proxy machinery. |
| **Resilience4j** | circuit breaker state machine | Small, clean, resilience internals. |
| **Micrometer** | `Timer`, histogram implementations | Measurement done right. |
| **Kafka clients** | producer (`RecordAccumulator`, idempotence), consumer (fetcher, rebalance protocol) | Batching, protocol design, failure handling. |

### Read at Level 3–4
| Project | What to read | What it teaches |
|---|---|---|
| **Apache Kafka broker** | log/segment code, replication (`ReplicaManager`), controller | The log abstraction at production grade. |
| **Apache Lucene** | segments, postings, `IndexWriter` | Immutable-segment architecture; masterpiece-grade Java. |
| **JCTools** | MPSC/SPSC queues | Lock-free queues with written correctness reasoning. |
| **Agrona / Aeron** | buffers, `IdleStrategy`, log buffer design | GC-free, mechanical-sympathy Java at its peak. |
| **Chronicle Queue** | memory-mapped journaling | Off-heap persistence patterns. |
| **Debezium** | Postgres connector | CDC in the real world; outbox support. |
| **OpenJDK hotspot** (surgical strikes) | a GC barrier, an intrinsic, `LibraryCallKit` | Where Java ends and the VM begins. |
| **GraalVM / Native Image** | reachability analysis entry points | Closed-world compilation. |

### Contribution-friendly on-ramps (good first-PR ecosystems)
- **Testcontainers**, **AssertJ**, **Micrometer**, **Resilience4j**, **Caffeine** — active, friendly, well-labelled issues
- **Spring** portfolio — excellent contribution docs; start with documentation/tests
- **Apache Kafka** — start with flaky-test fixes and docs; graduate to a small KIP
- **OpenJDK** — begin on the mailing lists (loom-dev, amber-dev), then a test/docs patch via the Oracle Contributor Agreement flow
- Your **own extracted libraries** from this roadmap (N+1 test extension, resilience decorators, two-tier cache) — maintaining something small end-to-end teaches what no PR can

---

## Staying Current (the weekly loop)
- **Weekly:** Inside.java + one engineering-blog post + 2h code reading
- **Monthly:** one paper or one Jepsen analysis; one JEP read in full; write one blog post/ADR yourself
- **Quarterly:** one talk from the list; review your project retros; prune what you believe that you haven't verified
- **Yearly:** re-read "How Complex Systems Fail"; re-benchmark one old belief (hardware changed; maybe the answer did too)
