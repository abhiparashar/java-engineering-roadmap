# Level 4 — Staff Engineer: Scale, the Frontier, and Leverage

> Goal: multiply the output of everyone around you. Staff is a change in *scope*, not just depth: your unit of work becomes the system-of-systems, the platform, the standard, the decision that shapes three years of engineering. But at the top 1%, staff engineers keep their hands dirty — this level has the hardest technical material in the roadmap *and* the leadership skills to make it count.

---

## 4.1 The JVM Frontier — Where the Platform Is Going

### Concepts
- **Project Valhalla:** value classes/objects, flattened layouts, why identity is the enemy of density; what `Integer` vs a value `int128` means for cache behavior; migration implications for the ecosystem
- **Project Panama:** FFM API (`MemorySegment`, `Arena`, `Linker`) replacing JNI; jextract; vector API (SIMD) — write one real SIMD kernel; off-heap memory with deterministic lifetime
- **Project Loom, advanced:** custom schedulers, structured concurrency at scale, scoped values design, io_uring integration direction; where virtual threads change architecture (thread-per-request renaissance) vs where reactive still wins
- **Project Leyden / AOT & startup:** CDS/AppCDS, AOT cache, CRaC checkpoint-restore, Native Image with PGO — the full startup/warmup toolbox and when each fits (serverless vs long-running)
- JIT at expert level: reading C2's decisions (inlining trees, `-XX:+PrintInlining`), profile pollution (megamorphic call sites — diagnose and fix one), vectorization by the auto-vectorizer vs Vector API, when to read the emitted assembly
- GC at expert level: ZGC/Shenandoah barrier costs quantified, generational ZGC internals, GC tuning as capacity engineering (allocation-rate budgets per service), region pinning problems, `-XX:+AlwaysPreTouch` and page-fault storms, THP interactions
- The runtime beneath: containers & the JVM (cgroup awareness, CPU quota vs shares → JIT thread & GC thread sizing, why `UseContainerSupport` matters), NUMA, huge pages

### Questions & Counter-Questions
1. **Q:** Why does Valhalla matter more for performance than any GC improvement?
   **Counter:** Quantify: `ArrayList<Point>` today — walk the pointer chain and cache misses per element vs a flattened array. What does "codes like a class, works like an int" require the JVM to give up? *(Identity: locking on it, `==`, `System.identityHashCode`.)* Why can't the JVM just flatten automatically today? *(Identity + nullability + tearing under races — how does Valhalla handle tearing of multi-word values?)*
2. **Q:** Design the FFM-based replacement for a JNI wrapper around a C library.
   **Counter:** Who owns the memory and when is it freed — walk through `Arena` confinement choices (confined/shared/auto). What happens when a shared arena is closed while another thread is mid-access? *(Safepoint-mediated safety — explain the mechanism.)* Upcalls: what are the reentrancy and exception hazards?
3. **Q:** A hot call site went megamorphic after a refactor and throughput dropped 30%.
   **Counter:** How do you *find* this? *(Profile + `PrintInlining`: "virtual call not inlined, megamorphic".)* Fixes ranked? *(Restore ≤2 receiver types on the hot path, peel a type-check, devirtualize by design.)* Why does profile pollution from a shared utility method poison unrelated call paths — and what does that imply about "DRY at all costs"?
4. **Q:** Your service runs in a container with `cpu.limit=2` on a 64-core host.
   **Counter:** What do GC threads, JIT compiler threads, `ForkJoinPool.commonPool`, and `availableProcessors()` each do — before and after container support? What failure mode does CPU *quota* (vs shares) create for tail latency? *(Throttling windows → 100ms stalls; discuss going limit-less with correct requests, and how you'd detect throttling — cgroup stats.)*
5. **Q:** Startup must go from 45s to <1s for scale-to-zero. Options?
   **Counter:** Rank AppCDS/AOT-cache, CRaC, Native Image for a Spring Boot service — with the operational cost of each (CRaC: checkpoint hygiene — open sockets, secrets in the image, uniqueness/randomness after restore; Native: build times, reflection metadata, peak-perf gap even with PGO). What would make you instead argue the *product* requirement is wrong?

### Small Projects
- **SIMD kernel:** implement a hot loop (e.g., cosine similarity over embeddings) three ways — scalar, auto-vectorized-friendly, Vector API — and read the emitted assembly for each. Publish the write-up.
- **FFM binding:** wrap a real C library (e.g., zstd or SQLite) with the FFM API + jextract; benchmark vs the JNI-based library everyone uses.
- **Startup lab:** one Spring Boot app, measured cold-start across JIT / AppCDS / AOT cache / CRaC / Native Image, with a decision matrix you'd hand to platform teams.
- **Megamorphic hunt:** find a real megamorphic hot path in an open-source project via profiling, fix it, send the PR with benchmarks. *(This exact category of PR is how several well-known contributors got noticed.)*

---

## 4.2 Data Systems Internals — Build the Things You've Been Using

> Staff-level intuition about databases, queues, and caches comes from having built their cores.

### Concepts
- Storage engines: LSM trees (memtable, SSTables, compaction strategies — leveled vs tiered, write/read/space amplification triangle) vs B-trees (WAL, page splits, buffer pool); bloom filters; why Kafka is "just" a log and why that's genius (sequential I/O, page cache, zero-copy `sendfile`)
- Write-ahead logging & recovery: fsync semantics (and lies — `fsync` failures, `O_DIRECT`), group commit, torn writes, checksums
- Indexes beyond B-trees: inverted indexes (Lucene's segment model), skip lists, HNSW for vectors (2026: you should know how vector search works)
- Query execution: iterators/volcano model, vectorized execution, predicate pushdown — enough to reason about *any* engine's EXPLAIN
- Serialization & columnar formats: Parquet/Arrow layout, dictionary encoding, why columnar + SIMD go together
- Off-heap data structures in Java: chronicle-style memory-mapped queues, open-addressing off-heap maps, the discipline of manual layout with `MemorySegment`
- Deterministic simulation testing (FoundationDB-style) — the highest-leverage testing idea in modern systems; and Jepsen-style property checking (linearizability checkers)

### Questions & Counter-Questions
1. **Q:** LSM vs B-tree — pick for a write-heavy time-series workload and defend it.
   **Counter:** Now the product adds "read latest value per key at p99 < 2ms" — what changes? Walk the read path of an LSM with 5 levels — where do bloom filters save you and where can't they? *(Range scans.)* Compaction is eating your I/O budget at peak hours — enumerate your levers. *(Strategy, throttling, tiering, time-windowed compaction for TTL data.)*
2. **Q:** Why is Kafka fast despite writing everything to disk?
   **Counter:** Sequential writes, page cache, zero-copy — now break each: what happens to zero-copy with TLS? *(Gone — kernel can't encrypt; discuss KTLS.)* With consumers reading old data (cold reads) — where does the page cache story fall apart, and what does that imply about mixing real-time and replay consumers on one cluster?
3. **Q:** Your fsync returned success but the data isn't there after power loss.
   **Counter:** Enumerate the liars in the stack (disk write cache, virtualized storage, fsync-error semantics — the Postgres fsyncgate story). How do real databases cope? *(Checksums, WAL replay, O_DIRECT+FUA, treating fsync failure as fatal.)*
4. **Q:** How would you *test* a storage engine to a level you'd trust it with money?
   **Counter:** Beyond unit tests: crash-injection at every write point, property-based invariants, deterministic simulation of thread interleavings and I/O failures, linearizability checking of the public API under concurrent histories. Which bugs does each layer catch that the others can't?

### Small Projects
- **Build an LSM-tree storage engine** ("MiniRocks"): memtable (skip list), WAL with checksums + crash recovery, SSTables with bloom filters + sparse index, leveled compaction, snapshot iterators. Then: crash-inject after every write syscall and prove recovery. This is the single most impressive project on this list.
- **Memory-mapped IPC queue** (Chronicle-style): single-writer many-reader over `MemorySegment`, with a documented memory-ordering argument for correctness (this ties Level-2 JMM to real off-heap engineering).
- **Toy vector index:** HNSW over your SIMD cosine kernel from 4.1; benchmark recall vs latency against brute force.

---

## 4.3 Architecture at Organizational Scale

### Concepts
- Platform thinking: paved roads vs golden cages; internal platforms as products (with users, SLOs, and deprecation policies); build-vs-buy-vs-adopt frameworks with TCO honesty
- Multi-region: active-passive vs active-active, data-residency constraints, conflict strategies (CRDTs conceptually, last-write-wins dangers), regional failover *testing* (untested failover = no failover), cell-based architecture & shuffle sharding (AWS-style blast-radius control)
- Scale economics: cost as an architectural force (egress, cross-AZ chatter, storage tiering); performance work as cost work; carbon/efficiency as an emerging requirement
- Evolution of large systems: strangler fig in practice, data migrations at billions of rows (dual-write hazards vs change-data-capture, shadow reads, dark launches, verification jobs), API sunsetting across 100 internal consumers
- Reliability at scale: SLO hierarchies across service graphs, error-budget policy with teeth, dependency criticality tiers, static stability (surviving control-plane outages), gray failure
- Security & supply chain as architecture: threat modeling, zero-trust service auth (mTLS/SPIFFE), secrets lifecycle, dependency provenance (SLSA, sigstore), the Log4Shell lessons institutionalized
- Technical strategy: writing a 2-page strategy that actually changes behavior; "diagnosis → guiding policy → coherent action" (Rumelt); saying no with alternatives

### Questions & Counter-Questions
1. **Q:** Your company wants active-active in two regions "for availability." Interrogate that.
   **Counter:** What's the *actual* SLO gap and is active-passive with 5-minute failover cheaper by 10×? Which datasets can tolerate async replication and which invariants break under concurrent regional writes — find the one workflow (e.g., uniqueness of usernames) that quietly forces consensus or home-region pinning. How do you *prove* failover works? *(Regular game days that actually flip traffic — if you've never failed over, you can't.)*
2. **Q:** Design the migration of a 10B-row `orders` table to a new schema/store with zero downtime.
   **Counter:** Dual-write from the app — what's the failure mode? *(Partial failure → divergence; ordering across the two stores.)* Why is CDC+backfill+shadow-read verification the safer spine? What's your verification job's own consistency problem? When do you cut over reads vs writes, and what's the rollback story *after* writes cut over? *(The hard one — reverse CDC or accept a point of no return, made explicit in the plan.)*
3. **Q:** What is shuffle sharding and what problem does it solve that ordinary sharding doesn't?
   **Counter:** With 8 workers and customers assigned to 2-worker shuffles, what fraction of customers share *both* workers with a poison-pill customer? Work the combinatorics. What does this cost you in capacity fragmentation and in cache hit rates?
4. **Q:** Two teams want to build the same platform capability differently. You're the staff engineer. Go.
   **Counter:** What do you do *before* having an opinion? *(Understand both contexts — the disagreement is usually about unstated requirements.)* When do you standardize vs let both live? What's the cost of premature convergence vs permanent divergence? Show me the doc you'd write.
5. **Q:** An engineer proposes rewriting a core service in another language "for performance."
   **Counter:** What's your evaluation framework? *(Measured bottleneck? JVM headroom exhausted — did we try ZGC/Valhalla-track/profiling? Team capability, hiring, operational maturity in the new stack, interop cost, 5-year TCO.)* Name the situations where you'd say yes. *(There are some — be honest about them; credibility comes from not being a zealot.)*

### Small Projects (staff-scale "projects" are often docs, prototypes, and processes)
- **Write a technical strategy doc** for a fictional (or your real) org: "How we'll handle 10× traffic growth in 2 years." Include the diagnosis, the guiding policy, three coherent actions, what you're explicitly *not* doing, and the first quarter's milestones. Get it torn apart by the most senior people you can find.
- **Cell-based architecture prototype:** take your Level-3 payments capstone and make it cell-based with shuffle-sharded assignment; demonstrate blast-radius containment by poisoning one cell.
- **Run a game day:** author failure scenarios for your capstone stack, run them with 2–3 friends as "on-call," produce real postmortems, and fix the top findings. Leading this exercise is a staff skill in itself.

---

## 4.4 Technical Leadership & Influence

> The difference between a senior engineer with staff-level knowledge and an actual staff engineer is leverage: decisions, documents, mentorship, and taste that scale beyond your own keyboard.

### Concepts
- The staff archetypes (Larson): tech lead, architect, solver, right hand — know which you are and which the org needs
- Design review as a craft: asking the question that changes the design (invariants, failure modes, "what breaks at 10×", "who gets paged"), disagreeing without demolishing, knowing when *not* to comment
- Writing as the core staff skill: one-pagers that get decisions made, RFC culture, decision records (ADRs), writing the doc that ends a two-month argument
- Mentorship & sponsorship (they're different); growing seniors, not just helping juniors; code review as teaching
- Managing technical risk: prototypes to kill uncertainty early, walking skeletons, "what would we need to believe" analysis
- Incident leadership: incident command, blameless postmortems that actually change things, resisting the root-cause fallacy (complex systems fail multi-causally)
- Working with product & execs: translating tech debt into risk and cost language, sequencing platform work against feature pressure, the art of the reversible decision (one-way vs two-way doors)
- Interviewing & bar-setting: designing interview loops that actually predict, calibrating across interviewers

### Questions & Counter-Questions (these are asked in staff interviews and staff *life*)
1. **Q:** Tell me about a time you changed a major technical decision you didn't own.
   **Counter:** What did you do when the owner disagreed after your best argument? *(Disagree-and-commit vs escalate vs gather evidence — when is each right?)* How do you escalate without burning the relationship?
2. **Q:** Two months before a critical launch, you discover a design flaw that risks data corruption in rare cases. Walk me through your next two weeks.
   **Counter:** Quantify "rare" — how? What's the smallest mitigation that makes launch safe vs the full fix? Who do you tell, in what order, in what medium? What if leadership says ship anyway — what's your line, and what do you write down?
3. **Q:** How do you decide what *you* personally work on?
   **Counter:** Your calendar says architecture reviews and mentoring; your identity says builder. How do you keep technical credibility without becoming the bottleneck on the critical path? What did you *stop* doing last year?
4. **Q:** A team you don't manage keeps shipping outages. You have no authority over them.
   **Counter:** Influence toolkit, in order: what do you try first? *(Understand → help concretely on one incident → make the good path the easy path (platform/tooling) → then process/standards → escalation as the last tool, with data.)*

### Practice
- Review 2 design docs/week (open-source RFCs count: OpenJDK JEPs, Kafka KIPs, Rust RFCs) and write your review comments even if you don't post them. Compare with what committers said.
- Write one ADR or one-pager per month on a real decision, in the "context / options / decision / consequences" format.
- Run blameless postmortems for your own project failures — practice the format before you need it at work.

---

## 4.5 Open Source — From User to Contributor to Maintainer

> The most legible proof of top-1% skill. A merged patch in Kafka or Netty is worth more than any certificate.

### The Ladder
1. **Read** (Level 2–3): pick 2 projects from `06-resources.md`; read code 2h/week; keep notes.
2. **Triage & docs:** reproduce bugs, improve error messages, write missing docs. Maintainers remember good reproducers forever.
3. **Small patches:** flaky-test fixes, benchmark additions, javadoc, small perf wins *with JMH proof*. Learn the project's contribution process (Kafka KIPs, OpenJDK's CSR, Spring's guidelines).
4. **Substantial work:** own a KIP/JEP-adjacent improvement, a new feature behind a flag, a performance project with published numbers.
5. **Maintainership** of something — your own extracted library (the N+1 test tool, the resilience decorators, the two-tier cache from earlier levels are all candidates) or committer status on an established project.

### Choosing Your Project (match to your interest)
- **Concurrency/perf:** Netty, Caffeine, Agrona/Aeron, JCTools
- **Data:** Apache Kafka, Apache Lucene, Apache Pinot/Druid, RocksDB (C++ but Java-adjacent), Debezium
- **Frameworks:** Spring (framework/boot), Micronaut, Quarkus, Hibernate
- **Platform:** OpenJDK itself (start with jdk mailing lists + a docs/test patch), GraalVM, Micrometer, OpenTelemetry Java
- **Build/quality:** Gradle, Error Prone, Checkstyle, JUnit 5, Testcontainers

### Questions to Ask Yourself Before Every PR
1. Did I read the last 20 merged PRs to learn the project's real (not documented) standards?
2. Is my change's motivation stated in the project's terms (their issues, their benchmarks), not mine?
3. If it's performance: are my JMH benchmarks in the PR, run the way *this project* runs them?
4. Would I merge this if I were the maintainer who has to own it for 10 years?

### Staff-Level Open Source Project
- **Take one real improvement from idea → design discussion (mailing list/KIP/issue) → merged patch** in a major project. Budget 3–6 months. Document the journey publicly — the *process* write-up ("how I got a patch into Kafka") will teach hundreds of engineers and mark you as the real thing.

---

## Level 4 Capstone

**"Ledger-DB": a purpose-built embedded storage engine + replicated service, built to be defended in front of anyone.**

Combine everything:
- Your LSM engine (4.2) hardened: crash-injection suite green, deterministic simulation harness, JMH suite tracked over time
- Replicated via your Raft (Level 3), with fencing, snapshots, and log compaction
- Client library with your resilience decorators, deadline propagation, and OTel tracing
- Jepsen-style test: concurrent client histories checked for linearizability under partitions you inject
- FFM/SIMD used where measured to matter (checksums, comparisons) — with the measurements
- Full design doc, operational runbook, capacity model, and a public talk-style write-up ("Building a linearizable KV store on the JVM") — submit it to a meetup or conference

**Acceptance bar:** engineers from any top-tier infrastructure team could grill you for two hours on any layer — memory ordering, compaction, consensus edge cases, tail latency — and every answer is grounded in something you built and measured. That is what "impressive to anyone" actually means: not vocabulary, but scar tissue.

---

## Exit Criteria for Level 4 (ongoing)
- [ ] A merged non-trivial contribution in a major open-source project
- [ ] A design/strategy doc that changed a real decision (at work or in OSS)
- [ ] You've built a storage engine and a consensus implementation and connected them
- [ ] You can explain Valhalla/Panama/Loom/Leyden trade-offs to a CTO in 5 minutes and to a JVM engineer for an hour
- [ ] People seek your review *before* writing code — the truest staff signal

## Reading for This Level
- **Staff Engineer** (Larson) & **The Staff Engineer's Path** (Reilly)
- **Database Internals** (Petrov) — alongside your LSM build
- **A Philosophy of Software Design** (Ousterhout) — deep modules, complexity as the enemy
- **Good Strategy Bad Strategy** (Rumelt)
- **Software Engineering at Google** (free online) — how engineering scales as an org
- Papers: Dynamo, Spanner, Kafka (the original), FoundationDB testing talk, "How Complex Systems Fail" (Cook), Tail at Scale, Shuffle Sharding (AWS Builders' Library)
- Follow: OpenJDK mailing lists (amber/valhalla/loom-dev), JEP index, Aleksey Shipilëv, Gil Tene's talks, Martin Thompson (mechanical sympathy), Marc Brooker, Jepsen
