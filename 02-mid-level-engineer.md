# Level 2 — Mid-Level Engineer: Concurrency, the JVM, and Real Systems

> Goal: understand the machine under your code. This is the level where the top 1% starts separating from the pack — most engineers never truly learn the Java Memory Model or how their GC works.

---

## 2.1 Concurrency I — The Java Memory Model (Non-Negotiable)

### Concepts
- Threads, `Runnable`/`Callable`, thread lifecycle, daemon threads, interruption *done correctly* (restore the flag or propagate)
- **The JMM:** happens-before, program order, `volatile` semantics (visibility + ordering, not atomicity), safe publication
- Data races vs race conditions (they are different — know why)
- `synchronized`: monitors, intrinsic locks, reentrancy; lock coarsening/elision by the JIT; biased locking history (and its removal in JDK 15+)
- `final` field semantics — the guarantee that makes immutable objects thread-safe to publish
- Atomics: CAS, `AtomicLong` vs `LongAdder` (striping), ABA problem, `VarHandle` as the modern `Unsafe`
- Double-checked locking: why it was broken, why `volatile` fixes it, why holder-class idiom is better

### Questions & Counter-Questions
1. **Q:** Define happens-before precisely.
   **Counter:** Thread A writes 3 plain fields then a `volatile` flag; Thread B reads the flag then the fields. Which reads are guaranteed? Now remove the volatile — what *may* B see, and can B see values "out of thin air"? Can the compiler reorder the writes even on x86 with its strong memory model? *(Yes — the JIT reorders regardless of hardware.)*
2. **Q:** Is `volatile long counter; counter++` thread-safe?
   **Counter:** Why not — decompose `++` into its read-modify-write. Fix it three ways (`synchronized`, `AtomicLong`, `LongAdder`) and tell me which wins under heavy contention and *why striping works* (false sharing, cache-line ping-pong, `@Contended`).
3. **Q:** What is safe publication? List the safe idioms.
   **Counter:** A `HashMap` is fully constructed and then handed to another thread via a plain field. What can the reader observe? *(Partially constructed state, even a broken internal table → infinite loop in old JDKs.)*
4. **Q:** Why was double-checked locking broken before Java 5?
   **Counter:** The reference can be published before the constructor's writes are visible — connect this to the JMM rework in JSR-133 and to `final` field semantics.
5. **Q:** What is the ABA problem?
   **Counter:** Why does it not matter for `AtomicInteger` counters but destroys a naive lock-free stack? How do `AtomicStampedReference` — and GC itself — mitigate it?

### Small Projects
- **JMM violation lab:** Using [jcstress](https://github.com/openjdk/jcstress), write tests that *demonstrate* visibility failures and reordering on your own machine. Nothing builds JMM intuition faster than watching a "impossible" result appear 3 times in 10 million runs.
- **Counter shootout:** JMH benchmark of `synchronized` vs `AtomicLong` vs `LongAdder` vs `volatile`+CAS-loop at 1, 4, 16, 64 threads. Plot it. Explain every curve.

---

## 2.2 Concurrency II — Building With It

### Concepts
- `ExecutorService` deep-dive: `ThreadPoolExecutor` params (core, max, queue, rejection policies) and how they *actually interact* (the counterintuitive queue-before-max behavior)
- `CompletableFuture`: composition (`thenCompose` vs `thenApply`), error channels, `async` variants and which pool they run on, timeout patterns
- Coordination: `CountDownLatch`, `CyclicBarrier`, `Semaphore`, `Phaser`
- `ReentrantLock`, `ReadWriteLock`, `StampedLock` (optimistic reads), `Condition`
- `ConcurrentHashMap` internals (Java 8+): CAS on bins, `synchronized` on bin heads, no segment locks anymore; `compute` atomicity; size via `CounterCell`s
- `BlockingQueue` family; producer-consumer done right; backpressure as a concept
- **Virtual threads (Project Loom, JDK 21):** carrier threads, mounting/unmounting, pinning (synchronized blocks & native frames), structured concurrency (`StructuredTaskScope`), scoped values vs `ThreadLocal`
- Deadlock, livelock, starvation: detection (thread dumps, `jstack`, JFR) and prevention (lock ordering, tryLock with timeout)

### Questions & Counter-Questions
1. **Q:** In `ThreadPoolExecutor(core=10, max=100, queue=LinkedBlockingQueue(1000))`, when does the 11th thread get created?
   **Counter:** *(Trick: only after the queue is FULL.)* So how do you build a pool that scales up eagerly before queueing? *(SynchronousQueue, or the Tomcat/Netty-style trickery of a queue that lies about `offer`.)* What rejection policy do you pick for a payment service vs a metrics pipeline, and why?
2. **Q:** `thenApply` vs `thenCompose`?
   **Counter:** Your `CompletableFuture` chain lost an exception silently — where do exceptions travel in the chain, and what's the difference between `exceptionally`, `handle`, and `whenComplete`? Which thread executes a non-async callback? *(Whoever completes the future — including your caller thread. Why is that a latency landmine?)*
3. **Q:** Why do virtual threads make thread-per-request viable again?
   **Counter:** What is pinning, which two things cause it, and how do you detect it in production? *(`-Djdk.tracePinnedThreads`, JFR events.)* Why is a `ThreadLocal` cache of a 1MB buffer fine with 200 platform threads but a disaster with 1M virtual threads? Why does an unbounded semaphore-free virtual-thread design still need backpressure?
4. **Q:** How does `ConcurrentHashMap.computeIfAbsent` guarantee atomicity?
   **Counter:** What happens if your mapping function is expensive — or worse, touches the same map? *(Blocking other threads on that bin; recursive update → `IllegalStateException` or livelock.)* Design the fix. *(Map to `CompletableFuture` — the cache-of-futures pattern, as used in Caffeine.)*
5. **Q:** Producer is faster than consumer. Walk me through your options.
   **Counter:** Compare: unbounded queue (OOM), bounded+block (backpressure, but risks deadlock upstream), bounded+drop (which drop policy?), sampling. Now map these onto a real system you know — where does Kafka sit? Where does a log library sit?

### Small Projects
- **Build a `ThreadPoolExecutor` clone** (simplified): worker threads, bounded queue, rejection policies, graceful shutdown with drain. Torture-test it with jcstress-style assertions.
- **Rate limiter library:** token bucket + sliding window, thread-safe, with both blocking and `CompletableFuture` APIs, and a `@RateLimited` annotation via dynamic proxies. Benchmark under contention.
- **Virtual-thread crawler:** a web crawler with 10k concurrent fetches on virtual threads + `StructuredTaskScope`, with per-host concurrency limits (semaphores) and deadline propagation. Compare throughput/memory vs a 200-thread platform pool.
- **Deadlock clinic:** write 5 programs that deadlock in different ways (lock ordering, nested `computeIfAbsent`, thread pool exhaustion with dependent tasks, `synchronized` + virtual thread pinning, DB connection pool + thread pool interplay). Capture thread dumps for each and annotate them.

---

## 2.3 JVM Internals I — Memory & Garbage Collection

### Concepts
- Object layout: headers (mark word, class pointer), alignment, compressed oops (and the 32GB cliff), field packing; JOL (Java Object Layout) tool
- TLABs; bump-the-pointer allocation; why allocation in Java is ~10ns
- Escape analysis, scalar replacement, lock elision
- Generational hypothesis; young/old, minor/major/full GC; card tables & remembered sets; safepoints (and what else stops at safepoints — the "time to safepoint" problem)
- **Collectors:** Serial, Parallel, G1 (regions, mixed collections, humongous objects), ZGC (colored pointers, load barriers, sub-ms pauses), Shenandoah; generational ZGC
- Choosing & tuning: pause-time vs throughput vs footprint; reading GC logs (`-Xlog:gc*`); allocation rate as the metric that matters most
- Leaks in a GC'd language: static collections, listeners, `ThreadLocal` in pools, classloader leaks, unbounded caches
- References: strong/soft/weak/phantom; `WeakHashMap`; `Cleaner` vs finalization (dead)

### Questions & Counter-Questions
1. **Q:** How big is `new Object()` on a 64-bit JVM?
   **Counter:** *(16 bytes with compressed oops.)* Now `new byte[0]`? An `Integer`? Why does `Boolean.valueOf` matter given this? What happens to object size at heaps > 32GB and what's the practical advice? *(Compressed oops off → often better to stay under ~30GB or jump much higher.)*
2. **Q:** Explain G1 end-to-end.
   **Counter:** What is a humongous object and why do they hurt? Why does G1 need remembered sets and what do they cost? Your service has 200ms pauses with G1 on a 16GB heap — walk me through your diagnosis before touching any flag. *(GC logs first: pause cause — young? mixed? to-space exhaustion? Then allocation rate, then humongous stats.)*
3. **Q:** How does ZGC achieve sub-millisecond pauses on terabyte heaps?
   **Counter:** What's a colored pointer, what's a load barrier, and what's the throughput cost? Why did generational ZGC matter? When would you *still* choose Parallel GC in 2026? *(Batch jobs — pure throughput.)*
4. **Q:** "We have a memory leak" — go.
   **Counter:** Heap keeps growing but full GC reclaims it all — leak or not? *(Maybe just allocation pressure / promotion.)* Old gen grows and full GC reclaims nothing — now what's your MAT workflow? *(Dominator tree → biggest retained set → path to GC root → the guilty reference.)* Name the ThreadLocal-in-a-pool failure mode precisely.
5. **Q:** What is a safepoint?
   **Counter:** Why can a long counted loop delay a GC pause for everyone? What are safepoint polls and where does the JIT put them? What does `-Xlog:safepoint` tell you that GC logs don't?

### Small Projects
- **JOL lab:** measure real sizes of 15 common objects/collections. Publish a "memory cost cheat sheet" blog post (e.g., cost per entry of `HashMap<Long, Long>` vs a primitive long-long map from Eclipse Collections).
- **GC observatory:** one allocation-heavy app, run under Parallel, G1, ZGC. Collect `-Xlog:gc*` logs, graph pauses & throughput (GCViewer or your own parser), write the comparison up.
- **Leak zoo:** implement 5 distinct leaks (static list, listener, ThreadLocal-in-pool, classloader, unbounded cache), then find each one from *only* a heap dump, documenting your MAT steps as if teaching a junior.

---

## 2.4 JVM Internals II — Class Loading & JIT

### Concepts
- Class loading: loading/linking/initialization; delegation model; `ClassLoader` hierarchy; how app servers and plugins isolate classes; `NoClassDefFoundError` vs `ClassNotFoundException` vs `LinkageError`
- Bytecode: stack machine model, reading `javap -c` fluently, `invokedynamic`
- JIT: tiered compilation (C1/C2), profiling, inlining (the mother of all optimizations), deoptimization, on-stack replacement
- Intrinsics; why `System.arraycopy` and `String.equals` are faster than your loop
- JIT observation: `-XX:+PrintCompilation`, JITWatch
- **Why microbenchmarks lie:** dead-code elimination, constant folding, warmup — and how JMH's `Blackhole`/`@State` defeat each
- AOT landscape: GraalVM Native Image (closed-world, reflection config, build-time init), CRaC, Project Leyden — startup/footprint vs peak-throughput trade-offs

### Questions & Counter-Questions
1. **Q:** Why does the JVM interpret code at all instead of compiling everything upfront?
   **Counter:** What information does the JIT have that an AOT compiler can't have? *(Runtime profile: actual types at call sites, branch frequencies → speculative inlining through interfaces.)* What is deoptimization and what triggers it?
2. **Q:** Your JMH benchmark says method A is 100x faster than B. First reactions?
   **Counter:** *(Suspicion.)* How does dead-code elimination fake results and how does `Blackhole` stop it? Why do you need `@State` and non-constant inputs? What's the difference between throughput and sample-time modes and when does each mislead?
3. **Q:** Explain `NoClassDefFoundError` vs `ClassNotFoundException`.
   **Counter:** A class exists on the classpath but you still get `NoClassDefFoundError` — give two scenarios. *(Static initializer threw earlier → `ExceptionInInitializerError` then NCDFE; loaded by sibling classloader.)*
4. **Q:** GraalVM Native Image gives 50ms startup. What did you pay?
   **Counter:** Closed-world assumption — what breaks? *(Reflection, dynamic proxies, resources — need config/metadata.)* Peak throughput vs JIT? Where does profile-guided optimization fit? For which service shapes is native image the right call?

### Small Project
- **Plugin system:** an app that hot-loads plugins from jars at runtime with an isolating classloader per plugin, supports unload (prove the classes get GC'd — weak reference to the loader), and survives two plugins using different versions of the same library.
- **JIT diary:** take one hot method, watch it move through tiers with JITWatch, force a deopt, and write up what you saw with the assembly (via `hsdis`) for the final version.

---

## 2.5 The Framework Layer — Spring Done Deeply (Not Magically)

> Rule for this level: you may use Spring only after you can explain what it's doing.

### Concepts
- DI from first principles: why constructor injection wins; bean lifecycle (`BeanPostProcessor`, `BeanFactoryPostProcessor`, `@PostConstruct`), scopes, circular dependency handling (three-level cache) and why circular deps are a design smell anyway
- Proxies: JDK dynamic proxies vs CGLIB; self-invocation problem (`@Transactional`/`@Cacheable` not firing) — the single most common Spring bug in the wild
- Spring Boot: auto-configuration mechanics (`@Conditional`, `spring.factories`/`AutoConfiguration.imports`), starters, externalized config, profiles, Actuator
- `@Transactional` semantics: propagation (REQUIRED vs REQUIRES_NEW vs NESTED), isolation, rollback rules (checked exceptions don't roll back by default!), read-only, transaction + async pitfalls
- Testing: slices (`@WebMvcTest`, `@DataJpaTest`), `@SpringBootTest` cost, Testcontainers integration, context caching
- Observability wiring: Actuator + Micrometer

### Questions & Counter-Questions
1. **Q:** How does `@Transactional` actually work?
   **Counter:** Method A (no annotation) calls method B (`@Transactional`) *in the same class* — is there a transaction? *(No — self-invocation bypasses the proxy.)* Fix it three ways and rank them. Now: `@Transactional` on a `private` method? On a `final` class with CGLIB? What changes with AspectJ weaving?
2. **Q:** Walk me through what happens between `SpringApplication.run()` and "Started in 3.2s".
   **Counter:** How does auto-configuration decide whether to create a `DataSource`? How do you *debug* why a bean was or wasn't created? *(`--debug` conditions report, `ApplicationContextRunner` in tests.)*
3. **Q:** Propagation REQUIRED vs REQUIRES_NEW — give a real use case for the latter.
   **Counter:** *(Audit log that must survive rollback.)* What's the connection-pool deadlock hiding in REQUIRES_NEW under load? *(Outer tx holds connection, inner needs a second one → pool exhaustion.)*
4. **Q:** Why is field injection discouraged?
   **Counter:** Beyond testability — what does constructor injection give you for free? *(Immutability, fail-fast on cycles, explicit dependencies as a design pressure gauge: 8 constructor params hurt visibly — that's a feature.)*

### Small Projects
- **Build your own mini-DI container** (~500 lines): annotation scanning, constructor injection, singleton/prototype scopes, cycle detection with a clear error. Then add `@Transactional`-style method interception with JDK proxies. *This project permanently demystifies Spring.*
- **Auto-configuration from scratch:** write a custom Spring Boot starter for your Level-2 rate limiter, with conditions, properties metadata, and tests using `ApplicationContextRunner`.

---

## 2.6 Persistence — JDBC, JPA, and the Truth About ORMs

### Concepts
- JDBC properly: connection pooling (HikariCP — read its design notes on pool sizing), statement caching, batching, `fetchSize`, transactions at the JDBC level
- SQL fluency: joins, window functions, `EXPLAIN ANALYZE`, index design (B-tree mechanics, composite index column order, covering indexes, selectivity)
- Transaction isolation levels and the anomalies each permits (dirty read, non-repeatable read, phantom, write skew); MVCC in Postgres vs locking; optimistic vs pessimistic locking (`@Version`)
- JPA/Hibernate: persistence context, entity states, dirty checking, flush timing, first-level cache, N+1 (detect with datasource-proxy; fix with fetch joins / `@EntityGraph` / batch size), `LazyInitializationException` root cause, why `Open Session in View` is a trap
- When to drop to jOOQ / plain SQL; the read-model vs write-model split
- Migrations: Flyway/Liquibase discipline; zero-downtime migration patterns (expand-contract)

### Questions & Counter-Questions
1. **Q:** What is the N+1 problem and how do you *detect* it in CI, not just fix it?
   **Counter:** Fetch-join two collections at once — what happens? *(Cartesian product / `MultipleBagFetchException`.)* So what's the real strategy for an entity with 3 collections? *(Batch fetching, multiple queries, or step back and question the model.)*
2. **Q:** Pick an isolation level for a bank transfer.
   **Counter:** Does READ_COMMITTED + `SELECT ... FOR UPDATE` suffice? Where does SERIALIZABLE actually become necessary — construct a write-skew example *(two doctors both going off-call)*. What does SERIALIZABLE cost in Postgres and how do you handle serialization failures? *(Retry loops.)*
3. **Q:** How big should a connection pool be?
   **Counter:** Why is 100 usually worse than 10? *(Connections = CPU + disk parallelism on the DB; queueing beyond that adds latency. HikariCP's own guidance: pool size ≈ cores × 2 + spindles.)* Now combine a 10-connection pool with REQUIRES_NEW under 50 concurrent requests — what happens?
4. **Q:** Why is `Open Session in View` considered harmful?
   **Counter:** It "fixes" LazyInitializationException — so what does it silently cost? *(DB connection held through view rendering, N+1 in templates, transactions spanning I/O to clients.)*

### Small Projects
- **JDBC-only bookstore:** repository layer in pure JDBC with HikariCP — batching, optimistic locking, pagination. Load-test with 10M rows; use `EXPLAIN` to design every index; document each query plan.
- **N+1 hunter:** wrap datasource-proxy into a JUnit extension that *fails a test* if it exceeds an expected query count. (This is genuinely useful — polish it and publish it; libraries like this get GitHub stars.)
- Port the bookstore to JPA and record every place the ORM helped, hurt, or lied.

---

## 2.7 Networking & the Web Layer From First Principles

### Concepts
- HTTP/1.1 vs HTTP/2 (multiplexing, HOL blocking moved to TCP) vs HTTP/3-QUIC (conceptual); keep-alive, connection pools on the *client* side (everyone forgets these), timeouts as a design decision (connect vs read vs total; there is no correct default)
- TCP essentials for app engineers: handshake, Nagle vs delayed ACK, backlog, TIME_WAIT, what "connection reset" vs "timeout" actually tell you
- TLS: handshake, certificates, mTLS conceptually; debugging with `openssl s_client`
- Blocking vs NIO: `Selector`/`Channel` model, the reactor pattern, what Netty abstracts (event loops, pipelines, ByteBuf & reference counting, zero-copy)
- REST API design: resources, idempotency (PUT vs POST, idempotency keys), pagination (offset vs cursor — and why offset breaks), versioning, error contracts (RFC 7807), caching headers/ETags
- Serialization for APIs: Jackson deep-dive (mixins, views, custom (de)serializers, streaming API for huge payloads), Protobuf + gRPC (deadlines, streaming, backward compatibility rules)

### Questions & Counter-Questions
1. **Q:** Your service calls another service. Enumerate every timeout you must set.
   **Counter:** Connect=1s, read=2s — can the total call still take 30s? *(Yes: retries, DNS, pool checkout wait, redirects, per-read resets on streaming.)* Design a total deadline. How does gRPC's deadline propagation solve what HTTP doesn't?
2. **Q:** Why can 10 threads with NIO outperform 1000 blocking threads — and when can't they?
   **Counter:** What happens when someone does a blocking JDBC call on a Netty event loop? How do you *detect* event-loop stalls in production? With virtual threads here, when is Netty-style NIO still the right choice? *(Extreme connection counts, protocol servers, zero-copy paths.)*
3. **Q:** Make "charge this credit card" safe to retry.
   **Counter:** Where does the idempotency key live, who generates it, what's stored server-side, and what's the TTL/consistency story of that store? What if the *response* was lost but the charge succeeded?
4. **Q:** Cursor vs offset pagination.
   **Counter:** What does `OFFSET 1000000` cost the database? What breaks in offset pagination when rows are inserted between page fetches? Design a stable cursor for a feed sorted by (score, time).

### Small Projects
- **HTTP server from a raw `ServerSocket`:** parse requests, keep-alive, thread pool → then rewrite with NIO selectors → then with virtual threads. Benchmark all three with `wrk`; write up the architecture comparison. *This is one of the highest-value projects in the whole roadmap.*
- **Resilient HTTP client wrapper:** total-deadline enforcement, retries with jittered exponential backoff, retry budgets, idempotency-key support. Test against a chaos stub server you also build (random delays, resets, 500s).

---

## Level 2 Capstone

**Build a URL shortener you would actually put on the internet:**
- Spring Boot, Postgres, Redis cache-aside layer
- Correct concurrency: no duplicate codes under parallel creation (unique constraint + retry, not `SELECT`-then-`INSERT`)
- Idempotent creation API with idempotency keys
- Rate limiting (your Level-2 library), RFC 7807 errors, cursor pagination for a user's links
- Redirect path benchmarked and profiled: p99 < 5ms at 5k RPS on your laptop — *prove it with JFR recordings and GC logs in the repo*
- Load test with k6/Gatling; a `PERFORMANCE.md` with before/after of at least 3 real optimizations you made from profiles (not guesses)
- Deployed with Docker Compose; Actuator + Micrometer + Grafana dashboard

**Acceptance bar:** every number in your README is measured, and you can defend every dependency, index, timeout, and pool size in a design review.

---

## Exit Criteria for Level 2
- [ ] You can draw happens-before edges for arbitrary code and predict legal outcomes (and jcstress agrees with you)
- [ ] You can read GC logs and a JFR recording and produce a diagnosis, not a guess
- [ ] You've demystified Spring by building the core of it
- [ ] You can design an index and predict the query plan before running `EXPLAIN`
- [ ] Your capstone's performance claims survive hostile review

## Reading for This Level
- **Java Concurrency in Practice** (Goetz) — the most important Java book ever written; read it twice
- **Effective Java** — re-read; it reads differently now
- **High-Performance Java Persistence** (Vlad Mihalcea)
- **Spring in Action** + actual Spring reference docs
- Aleksey Shipilëv's blog (JMM, JOL, benchmarking) — required, not optional
- Source to read: `ConcurrentHashMap`, `ThreadPoolExecutor`, HikariCP, parts of Netty
