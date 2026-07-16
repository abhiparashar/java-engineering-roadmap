# Level 3 — Senior Engineer: Performance, Distributed Systems, and Production

> Goal: own a system end-to-end. Seniority is not knowing more APIs — it's being the person the org trusts when the system is on fire, when the design is contested, and when the numbers matter.

---

## 3.1 Performance Engineering as a Discipline

### Concepts
- **Methodology first:** USE method (utilization/saturation/errors), latency vs throughput vs concurrency (Little's Law — internalize it), amdahl vs universal scalability law
- Percentiles done right: why averages lie, why p99 matters at fan-out (1 request → 50 backend calls → your p99 is their p50 problem), **coordinated omission** (know Gil Tene's argument cold), HdrHistogram
- Profiling: async-profiler (CPU, alloc, lock, wall), flame graphs (reading them fluently, icicles, off-CPU analysis), JFR + JMC (events, custom events, always-on profiling in prod, <1% overhead)
- Memory perf: allocation-rate reduction, object pooling (when it helps vs hurts with modern GCs), primitive collections, `ByteBuffer` pooling, false sharing & `@Contended`
- Mechanical sympathy: CPU caches (L1/L2/L3 latencies by heart), branch prediction, prefetching, NUMA awareness, why array-of-structs vs struct-of-arrays matters (→ Valhalla motivation)
- Low-latency patterns: warmup strategies, avoiding safepoint stalls, GC-free steady state (Aeron/LMAX style), busy-spinning vs parking trade-offs
- Load testing that means something: open vs closed workload models (this is where most load tests silently lie), Gatling/k6, workload modeling from prod traffic

### Questions & Counter-Questions
1. **Q:** Service p50=10ms, p99=800ms. Diagnose.
   **Counter:** Give me your top 5 hypotheses ranked, and the *one signal* that confirms/kills each. *(GC pauses → GC logs correlate with slow requests; pool exhaustion → checkout-wait metric; safepoints → safepoint log; noisy neighbor/CPU throttling → cgroup throttle counters; lock contention → JFR lock profile; downstream tail → dependency latency histograms.)* Now: which of those does averaging over 1-minute windows hide?
2. **Q:** Explain coordinated omission.
   **Counter:** Your load tool sends a request, waits for the response, sends the next. The server freezes 10s. What does the tool report vs what did users experience? How do open-model load generators fix this? Which of your current dashboards suffer from the same bug? *(Any latency measured only on completed requests.)*
3. **Q:** Little's Law: L = λW. Use it.
   **Counter:** 2,000 RPS, mean latency 50ms — how many requests are in flight? So how many threads/connections do you need? Your thread pool is 100 — what happens and *where does the extra latency appear*? *(Queue wait — invisible unless you measure it.)*
4. **Q:** When does object pooling help on a modern JVM?
   **Counter:** Allocation is 10ns and young GC is cheap — so defend Netty's ByteBuf pooling. *(Large/direct buffers, native memory, zero-copy — the pool avoids expensive *system* costs, not allocation itself.)* When did pooling make things *worse* in something you built? *(Old-gen promotion, contention on the pool, leak-on-missing-release.)*
5. **Q:** You must reduce p99.9 from 50ms to 5ms. What's on the table?
   **Counter:** Rank: GC choice (ZGC), allocation elimination, safepoint audit, core pinning/isolation, kernel bypass? Where does each stop helping? At what point do you say "not on the JVM" — and what would change your mind? *(Modern low-latency Java trading systems say: rarely.)*

### Small Projects
- **Flame-graph clinic:** take 3 open-source apps (e.g., a Spring PetClinic under load, Kafka broker, your own capstone), profile with async-profiler in all four modes, and write one diagnosis doc each. Publish them — profiling walkthroughs are rare and get read.
- **Coordinated-omission demo:** build a tiny server with injected 2s stalls; measure it with a closed-loop tool and an open-loop tool (wrk2); publish the two graphs side by side.
- **Allocation-zero exercise:** take a JSON-parsing hot loop and drive its allocation rate to ~0 (JFR alloc profile as proof) using streaming parsing and buffer reuse. Document each step's effect on throughput and pause behavior.

---

## 3.2 Distributed Systems — The Theory You Actually Use

### Concepts
- Fallacies of distributed computing; partial failure as the defining property
- Time: clock skew, NTP, monotonic vs wall clock (`System.nanoTime` vs `currentTimeMillis` — and which for what), Lamport clocks, vector clocks, TrueTime/HLC conceptually
- Consensus: what Raft solves, leader election, log replication, quorum intuition (read the Raft paper — it's readable); where ZooKeeper/etcd fit
- Replication: leader-follower, sync vs async (durability vs latency), multi-leader conflicts, quorum reads/writes (R+W>N and its caveats)
- Consistency models as a ladder: linearizable → sequential → causal → eventual; read-your-writes, monotonic reads; CAP (properly: it's about *during a partition*), PACELC
- Partitioning: hash vs range, consistent hashing (and virtual nodes), hot keys, resharding
- Exactly-once is a lie (at-least-once + idempotency = effectively-once); outbox pattern; sagas vs 2PC (why 2PC blocks; where it still lives)
- Failure detection: heartbeats, phi-accrual, the impossibility of distinguishing slow from dead
- **Kafka as a case study** (deep): partitions, consumer groups & rebalancing (incremental cooperative), ISR & acks (`acks=all`, `min.insync.replicas`), idempotent producer, transactions, log compaction, exactly-once semantics scope and limits

### Questions & Counter-Questions
1. **Q:** Design "exactly-once" payment processing over Kafka.
   **Counter:** Producer retries duplicate the message — idempotent producer fixes what scope exactly? *(Per-partition, per-producer-session.)* Consumer processes then crashes before commit — now what? *(Redelivery → your DB write must be idempotent: dedupe table keyed by event ID, or outbox/inbox.)* Where do Kafka transactions end and your DB begin — can a Kafka transaction span your Postgres write? *(No. Hence outbox.)*
2. **Q:** R+W > N gives you... what exactly?
   **Counter:** Does quorum read/write give linearizability? *(No — sloppy quorums, concurrent writes, read-repair races; see Kleppmann ch. 9.)* Construct a failing interleaving. What *does* give it? *(Consensus / single-leader with care.)*
3. **Q:** Your service ties a lease to a distributed lock (ZooKeeper/etcd). The GC pauses for 12s. What happens?
   **Counter:** *(Lease expires, another node takes the lock, then you wake up and keep writing — split brain.)* Fix it. *(Fencing tokens — and the storage must enforce them; where else does the same bug appear? Kafka zombie producers → epoch fencing.)*
4. **Q:** Sagas vs 2PC for an order → payment → inventory flow.
   **Counter:** What does a saga give up? *(Atomic visibility — intermediate states are observable.)* Design the compensation for "payment succeeded, inventory failed" — and the compensation for the compensation failing. Choreography vs orchestration: who debugs each at 3am and how?
5. **Q:** A Kafka consumer group with 10 consumers and one is slow.
   **Counter:** What happens on `max.poll.interval.ms` breach? *(Kicked from group → rebalance → duplicates.)* Why does "just increase the timeout" trade one incident for another? Design the fix. *(Pause/resume, hand off to worker pool with manual offset management, or bound processing time.)*

### Small Projects
- **Implement Raft.** Yes, really — leader election + log replication, in-memory, with a test harness that injects partitions and message drops (deterministic simulation if you're ambitious). This single project teaches more distributed systems than a year of blog posts. Validate against the Raft paper's figure-by-figure scenarios.
- **Outbox pattern, end to end:** Postgres outbox table + Debezium (or a poller) → Kafka → idempotent consumer with an inbox table. Kill processes at every step mid-flight and prove no loss, no double-effect.
- **Consistent-hash ring library** with virtual nodes; simulate adding/removing nodes and graph the key-movement percentage vs naive mod-N.

---

## 3.3 Building Resilient Services

### Concepts
- Timeouts/retries/budgets as a *system-wide* design (retry storms, metastable failure — read the Marc Brooker & metastability papers)
- Circuit breakers (Resilience4j internals — ring buffers, half-open), bulkheads, load shedding (prioritized), admission control, adaptive concurrency limits (Netflix concurrency-limits, gradient/Vegas ideas)
- Backpressure end-to-end: TCP → Netty channel writability → Reactive Streams `request(n)` → Kafka pause/resume → thread pools; what happens at each layer when the next one stalls
- Graceful degradation: fallbacks that are actually safe (a wrong answer can be worse than an error), feature flags, brownout modes
- Queues in front of everything: when they absorb bursts vs when they hide overload until it's fatal (unbounded queue = deferred outage)
- Zero-downtime deploys: rolling, blue-green, canary; connection draining; readiness vs liveness (and the outage patterns caused by getting them backwards); expand-contract for schemas and APIs
- gRPC/HTTP client hygiene at scale: per-dependency pools & limits, DNS TTLs, connection churn

### Questions & Counter-Questions
1. **Q:** Retries made your outage worse. Reconstruct the incident.
   **Counter:** 3 layers each retry 3× — what's the amplification at the bottom? *(27×.)* Where do retry budgets go and what's a sane budget? Which errors are retryable — is a timeout retryable for a non-idempotent call? Now define metastable failure and explain why the system stayed down *after* the trigger was removed.
2. **Q:** Liveness vs readiness — give me a concrete outage caused by each being wrong.
   **Counter:** DB goes down; your readiness check pings the DB; all pods go unready simultaneously — was that correct? *(Debatable — total unreadiness = total outage vs serving errors; discuss shallow vs deep health checks and "fail open" monitoring.)* Liveness check on a deadlocked-but-recoverable condition — when does restart-looping make it worse?
3. **Q:** Where should load shedding happen and what should it look at?
   **Counter:** CPU? Queue depth? Latency? *(Queue depth/wait time is usually the honest signal.)* Design prioritized shedding for a checkout service — what gets dropped first and how do you make dropping *cheap*? *(Reject before expensive work, at admission.)*
4. **Q:** A circuit breaker on a dependency shared by 5 endpoints trips due to one slow endpoint's query. Now all 5 fail.
   **Counter:** What's the right granularity for breakers and bulkheads — per host, per dependency, per operation? What are the costs of finer granularity? *(Slower trip detection from less data — discuss.)*

### Small Projects
- **Build a mini Resilience4j:** circuit breaker (state machine + sliding window), bulkhead, retry-with-budget, as composable decorators over `Supplier`/`CompletionStage`. Property-test the breaker's state machine.
- **Metastable failure demo:** two services + a retrying client; tune it so a 5-second blip causes a permanent outage until you shed load. Record the graphs. This demo will make you the person who *gets it* in every future incident review.
- **Adaptive concurrency limiter:** implement a gradient-based limit (à la Netflix), compare against fixed limits under a step-load test.

---

## 3.4 Observability — Operating What You Build

### Concepts
- Metrics: Micrometer deeply (meter types, *histogram vs summary and why it matters for aggregation*, tags & cardinality explosions), RED/USE dashboards, SLI/SLO/error budgets (define SLOs for your own capstones)
- Structured logging: correlation IDs, MDC (and its interaction with async/virtual threads → scoped values), sampling strategies, what *not* to log (PII, secrets), log volume as a cost & signal-to-noise problem
- Distributed tracing: OpenTelemetry (spans, context propagation — how it actually crosses thread pools and async boundaries), sampling (head vs tail), trace-driven debugging
- JFR in production: always-on recordings, custom events for your domain, JFR event streaming
- Alerting philosophy: symptoms not causes, burn-rate alerts, every page must be actionable; runbooks
- Debugging distributed systems: correlating traces + logs + metrics + JFR for one bad request; the "one slow request out of a million" workflow

### Questions & Counter-Questions
1. **Q:** Why can't you average percentiles across instances?
   **Counter:** So how do you get a fleet-wide p99? *(Histograms with mergeable buckets — Prometheus histograms, HdrHistogram — aggregated then quantiled.)* What does Micrometer publish for a `Timer` by default and what do you have to turn on?
2. **Q:** A user reports one slow request. Walk me through finding it.
   **Counter:** No trace ID in the report — now what? *(Exemplars linking metrics→traces, tail sampling keeping slow traces, log correlation by user+time window.)* Head sampling at 1% — what's the chance you kept it, and what's the fix? *(Tail-based sampling.)*
3. **Q:** Your metrics bill exploded. Diagnose.
   **Counter:** *(Cardinality: someone tagged by user ID or URL-with-IDs.)* Design tagging guidelines that survive 50 teams. What's the bounded-tag pattern for HTTP paths? *(Templated routes, not raw paths.)*
4. **Q:** Define an SLO for your URL shortener's redirect path.
   **Counter:** Availability measured where — server-side or client-side? What's excluded? Burn-rate alert math: with a 99.9% monthly SLO, what burn rate pages at 1 hour to exhaustion vs 3 days?

### Small Project
- **Full observability retrofit** of your Level-2 capstone: OTel tracing across an async hop (prove context propagates through `CompletableFuture` and Kafka), exemplars wired from latency histograms to traces, custom JFR events on the redirect path, burn-rate alerts, and a written runbook. Then: have a friend break the system in a way you don't know, and debug it *only* through your dashboards. Adjust what was missing.

---

## 3.5 Architecture & API Design at Senior Scope

### Concepts
- Modular monolith vs microservices: coupling/cohesion as the real axis; distribution as a *cost* you pay for organizational scale, not a virtue; Conway's law in practice
- Domain-driven design (the useful core): bounded contexts, aggregates as consistency boundaries, ubiquitous language; hexagonal/clean architecture without cargo-culting
- Event-driven architecture: events vs commands, event-carried state transfer, schema evolution & registries (Avro/Protobuf compatibility rules), event versioning strategy, CQRS (and its price), event sourcing (when it's worth it — rarely, but know it)
- API evolution: backward/forward compatibility, deprecation policy, contract tests (Pact), designing APIs you can't easily change (public APIs) vs ones you can
- Caching architecture: cache-aside vs read/write-through vs write-behind; invalidation strategies; stampede protection (locks, early recompute, request coalescing); TTL vs event-driven invalidation; local vs distributed (Caffeine internals — W-TinyLFU — vs Redis) and layering both
- Writing design docs that drive decisions: context, options *with real trade-offs*, chosen path, failure modes, rollout & rollback plan
- Estimation & capacity planning: back-of-envelope with real numbers (know your latency numbers table cold, adjusted for 2026 hardware)

### Questions & Counter-Questions
1. **Q:** When would you split a monolith?
   **Counter:** Give me the *symptoms* that justify it (deploy contention across teams, independent scaling with 10× different profiles, isolation of a risky domain) vs the fake reasons ("microservices are best practice"). What must be true of your platform maturity first? *(Observability, CI/CD, on-call.)* What's a modular monolith and how do you enforce module boundaries in Java? *(ArchUnit, Gradle modules, JPMS at the extreme.)*
2. **Q:** An aggregate in DDD is a consistency boundary. So how big should it be?
   **Counter:** Order with 10,000 line items as one aggregate — what breaks? *(Contention, memory, transaction size.)* Split it — now what's eventually consistent and how does the UI cope? Invariants that span aggregates: where do they live? *(Sagas/process managers, or reconsider the boundary.)*
3. **Q:** Design cache invalidation for product prices on an e-commerce site.
   **Counter:** TTL of 5 minutes — product goes on sale, legal says price must be correct *now*. Event-driven invalidation — what happens when the invalidation message is lost? *(Version-stamped cache entries + TTL as backstop; discuss delete-vs-update on invalidate and the race between DB commit and cache write — the classic cache-aside inconsistency window, and why "delete then let next read repopulate" plus a short TTL is the boring right answer.)*
4. **Q:** Your public API needs a breaking change. Walk me through the full lifecycle.
   **Counter:** How do you *measure* who's still on v1? Deprecation headers, sunset dates, brownouts ("scheduled 5-minute v1 outages to flush out ignored emails") — when is each justified?

### Small Projects
- **Design-doc portfolio:** write full design docs for three systems (rate limiter as a service, notification fan-out, inventory reservation). Get them reviewed brutally (colleagues, r/ExperiencedDevs, or a mentor). Rewrite. The rewriting is the training.
- **Caffeine + Redis two-tier cache** library with stampede protection (request coalescing via cache-of-futures) and event-driven invalidation over Redis pub/sub, with a documented consistency model ("what staleness can a reader observe, exactly, and for how long").
- **ArchUnit rules** for your capstone enforcing hexagonal boundaries; break them in a PR and watch CI fail.

---

## Level 3 Capstone

**"Mini-Payments": a small, correct, observable payment platform** — 3 services:
1. **API service** — idempotent `POST /charges` (idempotency keys), cursor pagination, RFC 7807
2. **Ledger service** — double-entry ledger in Postgres, SERIALIZABLE with retry, immutable entries, balance snapshots
3. **Notifier** — consumes events, sends (fake) emails, at-least-once with inbox dedupe

Connected by Kafka with the **outbox pattern**. Requirements:
- Chaos suite: kill any service at any point; money is never lost or double-counted (prove with an invariant-checking test that replays histories)
- Full OTel tracing across HTTP → outbox → Kafka → consumer
- Load-tested with an open-model generator; SLOs defined; burn-rate alerts firing in a demo
- Runbook + 2 written postmortems from real breakages you induced
- A design doc that would pass review at a serious company

**Acceptance bar:** an SRE could operate it from your docs alone; an interviewer could probe any component for an hour and you never say "the framework handles that."

---

## Exit Criteria for Level 3
- [ ] You've implemented Raft and the outbox pattern with your own hands
- [ ] You can take a flame graph, GC log, and trace for one slow request and tell one coherent story
- [ ] Your resilience knowledge comes from demos you built, not diagrams you saw
- [ ] Your design docs have survived hostile review
- [ ] You can do capacity math on a whiteboard with defensible numbers

## Reading for This Level
- **Designing Data-Intensive Applications** (Kleppmann) — the senior-engineer bible; do the chapter exercises seriously
- **Release It!** (Nygard) — production failure patterns
- **Site Reliability Engineering** + **The SRE Workbook** (Google) — free online
- **Understanding Distributed Systems** (Vitillo)
- Papers: Raft ("In Search of an Understandable Consensus Algorithm"), Amazon's "Fixing retries" / Marc Brooker's blog, "Metastable Failures in Distributed Systems", Google's "The Tail at Scale"
- Blogs: Marc Brooker, Aphyr/Jepsen analyses (read 5 of them — each is a masterclass), Netflix Tech Blog, Cloudflare Blog, AWS Builders' Library
- Source to read: Resilience4j, Caffeine (W-TinyLFU), Kafka client (producer internals), Micrometer
