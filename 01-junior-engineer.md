# Level 1 — Junior Engineer: Foundations Done Right

> **📖 Full treatment:** this file is the outline. The complete deep dive — full explanations, runnable code, `javap` output, and written model answers to every counter-question — lives in [`level-1-deep-dive/`](level-1-deep-dive/README.md). Use this file as the map; use those six files as the ground.

> Goal: stop writing Java that merely compiles. Start writing Java you can defend line-by-line.

Most junior engineers plateau because they learn *syntax* instead of *semantics*. This level forces you through the semantics: memory model basics, equality, generics erasure, collection internals, and the tooling that professionals actually use.

---

## 1.1 The Language, Properly

### Concepts
- Primitives vs references; autoboxing and its costs; `Integer` caching (-128..127)
- `equals()`/`hashCode()` contract; `Comparable` vs `Comparator`
- Immutability: `final`, defensive copies, records, why `String` is immutable
- `static` semantics, initialization order, class loading triggers
- Exceptions: checked vs unchecked, try-with-resources, suppressed exceptions, when to wrap vs rethrow
- Enums as full classes (fields, methods, abstract methods per constant)
- Nested/inner/anonymous/local classes; lambda capture rules ("effectively final")
- `Object` methods you must never get wrong: `equals`, `hashCode`, `toString`, `clone` (and why you should almost never use `clone`)
- Java 8→21 language evolution: lambdas, streams, `var`, switch expressions, text blocks, records, sealed classes, pattern matching

### Questions & Counter-Questions
These are asked in pairs deliberately — the counter-question is where interviews and design reviews are actually decided.

1. **Q:** Why must you override `hashCode()` when you override `equals()`?
   **Counter:** Your `hashCode()` returns a constant `42` — is the contract still satisfied? What breaks in practice? *(Yes, contract holds; HashMap degrades to O(n) buckets — or O(log n) after treeification. Explain why.)*
2. **Q:** `Integer a = 127, b = 127; a == b` is true; with 128 it's false. Why?
   **Counter:** Could the JVM legally cache a larger range? How would you configure it? What does this teach you about relying on `==` for boxed types ever?
3. **Q:** What does "immutable" actually require?
   **Counter:** Your class has all `final` fields, one of which is a `List<Date>`. Immutable? *(No — leaked mutable references. Discuss defensive copying, `List.copyOf`, and why records don't automatically make you safe.)*
4. **Q:** Checked vs unchecked exceptions — when do you choose each?
   **Counter:** Why did essentially every modern framework (Spring, Hibernate) move to unchecked? What did the designers of checked exceptions get right that we lost?
5. **Q:** What is a lambda compiled into?
   **Counter:** Is it an anonymous inner class under the hood? *(No — `invokedynamic` + `LambdaMetafactory`.)* Why does that matter for startup and memory?
6. **Q:** When does a class get initialized?
   **Counter:** Does `MyClass.CONSTANT` (a compile-time constant) trigger initialization? Does creating an array `new MyClass[10]`? *(No and no — explain constant folding and array class creation.)*
7. **Q:** `String s = "a" + "b" + c;` — how many objects are created?
   **Counter:** How does the compiler translate string concatenation on Java 9+ vs Java 8? *(`StringConcatFactory` via invokedynamic vs `StringBuilder` chains.)* When would you still hand-roll a `StringBuilder`? *(Loops.)*

### Small Projects (1–3 days each)
- **`equals`/`hashCode` lab:** Build a `Money` value class. Write property-based tests (with jqwik) proving reflexivity, symmetry, transitivity, consistency with `hashCode`. Then intentionally break symmetry with inheritance (`Money` vs `TaxedMoney`) and document why `instanceof`-based equals + subclassing is fundamentally broken (Bloch, Item 10).
- **Exception design kata:** Design the exception hierarchy for a file-sync tool (network errors, conflicts, permission errors). Justify every checked/unchecked decision in the README.
- **Immutability audit:** Take any small open-source class you use, list every way its state can leak, and submit the analysis as a blog post.

---

## 1.2 Collections Framework — Internals, Not Just APIs

### Concepts
- `ArrayList` growth policy, `LinkedList` (and why you almost never want it), `ArrayDeque`
- `HashMap` internals: buckets, hashing spread function, treeification threshold (8) and why, resize mechanics, load factor
- `LinkedHashMap` (access-order → LRU), `TreeMap` (red-black tree), `EnumMap`, `IdentityHashMap`
- Set implementations as map views; `NavigableMap`/`NavigableSet`
- Fail-fast iterators vs weakly consistent iterators; `ConcurrentModificationException`
- `Iterable`/`Iterator` contracts; implementing your own collection
- Big-O of every operation on every major collection — cold
- Streams: intermediate vs terminal ops, laziness, short-circuiting, `Collectors` (grouping, partitioning, teeing), when streams *hurt* readability/performance
- `Optional` — intended use (return types), abuse (fields, parameters)

### Questions & Counter-Questions
1. **Q:** Walk me through `HashMap.put()` end to end.
   **Counter:** Why XOR the high bits of the hash (`h ^ (h >>> 16)`)? Why treeify at 8 — where does that number come from? *(Poisson distribution under random hashing; probability of 8 collisions ≈ 6×10⁻⁸.)* What must be true of keys before a bin can treeify? *(Comparable, or fallback tie-breaking.)*
2. **Q:** Why is `ArrayList` almost always faster than `LinkedList`, even for inserts?
   **Counter:** Prove it — what's the memory layout argument? *(Cache locality, pointer chasing, per-node overhead.)* When does `LinkedList` actually win? *(Almost never; iterator-based removal in the middle, maybe — and `ArrayDeque` beats it as a deque.)*
3. **Q:** What happens if you mutate a key after inserting it into a `HashMap`?
   **Counter:** How would you design an API to prevent this class of bug entirely?
4. **Q:** `Collectors.groupingBy` vs `toMap` — when does `toMap` throw?
   **Counter:** How do you handle duplicate keys, and what does the 3-arg version's merge function let you build? *(Reductions like "last write wins" or count maps.)*
5. **Q:** Is `stream().parallel()` free performance?
   **Counter:** What's the common pool, what happens when two libraries both use it, and why is a blocking call inside a parallel stream a production incident waiting to happen?

### Small Projects
- **Build `MyHashMap<K,V>`** from scratch: open addressing *and* separate chaining variants, resize, iterator with fail-fast behavior. Benchmark against `java.util.HashMap` with JMH and explain every gap.
- **LRU cache** two ways: extend `LinkedHashMap` (override `removeEldestEntry`), then hand-rolled `HashMap` + doubly-linked list. This is also a canonical interview problem — you'll now understand it instead of memorizing it.
- **Streams refactoring kata:** Take 20 imperative loops (write them or grab from an old codebase) and convert each to streams. Then convert 5 of the stream versions *back* because they got worse — and write down your rules for when streams help.

---

## 1.3 Generics — Erasure and Everything It Breaks

### Concepts
- Type parameters, bounded types (`<T extends Comparable<? super T>>`)
- Wildcards and **PECS** (Producer-Extends, Consumer-Super)
- Type erasure: what survives to runtime, bridge methods, why `new T[]` is illegal
- Reifiable vs non-reifiable types; heap pollution; `@SafeVarargs`
- Generic method inference; the diamond; intersection types (`T extends A & B`)
- Recursive bounds (`Enum<E extends Enum<E>>` — actually understand this one)
- Super type tokens / `TypeReference` pattern (how Jackson keeps generic type info)

### Questions & Counter-Questions
1. **Q:** Why can't you write `new T[10]`?
   **Counter:** Arrays are covariant and reified, generics are invariant and erased — walk me through the exact bug this combination prevents. Then: how does `ArrayList` implement its backing array anyway? *(`Object[]` + casts, or `Arrays.copyOf` tricks.)*
2. **Q:** Explain PECS with `Collections.copy(List<? super T> dest, List<? extends T> src)`.
   **Counter:** Why is `List<Object>` not a supertype of `List<String>`, but `List<?>` is a supertype of both? What can you *do* with a `List<?>`? *(Read as Object, add only null.)*
3. **Q:** What is a bridge method?
   **Counter:** Show me a class where the compiler must generate one, and what breaks in reflection if you forget they exist.
4. **Q:** How does Jackson's `TypeReference<List<User>>` recover generic type info at runtime if erasure destroyed it?
   **Counter:** So erasure isn't total — what exactly is preserved? *(Signatures of fields/methods/superclasses in the class file.)*

### Small Project
- **Type-safe heterogeneous container** (Bloch Item 33): a `Favorites` class keyed by `Class<T>`, then extend it to support generic types via super type tokens. Write the README explaining exactly where erasure forced each design decision.

---

## 1.4 I/O, NIO, and Serialization Basics

### Concepts
- Streams vs Readers/Writers; charsets (UTF-8 everywhere, and why "everywhere" needs saying)
- Buffering: why `BufferedInputStream` exists, what a syscall costs
- `java.nio.file`: `Path`, `Files`, directory walking, watch service
- Memory-mapped files (`MappedByteBuffer`) — first taste
- Java serialization: why it's a security minefield (deserialization gadgets) and effectively deprecated for new designs; alternatives (JSON/Jackson, Protobuf)

### Questions & Counter-Questions
1. **Q:** Why is reading a file byte-by-byte through `FileInputStream` catastrophically slow?
   **Counter:** How big should the buffer be, and how would you *find out* rather than guess? *(Benchmark; relate to page size and syscall overhead.)*
2. **Q:** Why is Java native serialization considered dangerous?
   **Counter:** Sketch how a gadget-chain attack works conceptually. What did the JDK add to mitigate it? *(Serialization filters, JEP 290/415.)* What would you use instead and why?

### Small Project
- **`grep` clone**: search a directory tree for a regex, with a `--parallel` flag. Benchmark buffered vs unbuffered vs memory-mapped reading on a 1 GB file. Publish the numbers.

---

## 1.5 JVM Basics — Enough to Not Be Dangerous

### Concepts
- Compile → class file → class loader → bytecode → interpreter → JIT (just the pipeline, deep dive comes in Level 2)
- Heap vs stack vs metaspace; what lives where
- `-Xmx`, `-Xms`, `OutOfMemoryError` flavors (heap, metaspace, GC overhead)
- Reading a stack trace *properly*: caused-by chains, suppressed exceptions
- `javap -c` — read bytecode of a simple class once, so it stops being magic

### Questions & Counter-Questions
1. **Q:** Where do local variables live? Where do the objects they point to live?
   **Counter:** Is "objects always live on the heap" strictly true on a modern JVM? *(Escape analysis / scalar replacement — plant the seed for Level 2.)*
2. **Q:** Your service throws `OutOfMemoryError: Metaspace`. What's your first hypothesis?
   **Counter:** Why do apps that hot-reload classes (or generate proxies) leak metaspace? What's a classloader leak?

### Small Project
- Write a program that deliberately produces each OOM flavor (heap, metaspace via classloader churn, "GC overhead limit exceeded"). Capture and read the heap dump for the first one in Eclipse MAT. Write up what you saw.

---

## 1.6 Professional Tooling & Practices

### Concepts
- **Build:** Maven or Gradle — dependency scopes, BOMs, dependency convergence/conflicts, multi-module builds, reproducible builds
- **Testing:** JUnit 5 (lifecycle, parameterized, dynamic tests), AssertJ, Mockito (and when mocking is a design smell), Testcontainers for real dependencies, jqwik for property-based testing
- **Version control:** trunk-based vs feature branches, writing reviewable commits, bisecting
- **Static analysis:** Error Prone, SpotBugs, Checkstyle; treat warnings as bugs
- **Debugging:** conditional breakpoints, evaluate-expression, remote debug a container
- **Docs & style:** Google Java Style Guide; Javadoc that says *why*, not *what*

### Questions & Counter-Questions
1. **Q:** Two transitive dependencies bring different versions of Jackson. What happens, and how do you fix it?
   **Counter:** Maven's "nearest wins" vs Gradle's "highest wins" — which failure modes does each create? What's a BOM for?
2. **Q:** When is a mock the wrong tool?
   **Counter:** Your test has 6 mocks and verifies 12 interactions — what is that telling you about the design? When do you use a fake, a stub, Testcontainers, or just the real thing?
3. **Q:** What makes a unit test *good*?
   **Counter:** Your suite is green but production broke — enumerate the ways that happens. *(Testing implementation not behavior, mocked boundaries drifting from reality, no property/contract tests, time/concurrency untested.)*

### Small Project
- **The "professional skeleton":** a multi-module Gradle project with CI (GitHub Actions), Error Prone, Spotless, JUnit 5 + Testcontainers, code coverage gates, and release tagging. You will clone this skeleton for every project in this roadmap.

---

## Level 1 Capstone

**Build a production-quality CLI task manager** (`taskd`):
- Local persistence in SQLite (via JDBC — *no ORM yet, on purpose*)
- Full-text search, tags, due dates, recurring tasks
- Import/export JSON (Jackson) with schema versioning (v1 → v2 migration)
- 85%+ meaningful test coverage, property-based tests for date recursion logic
- Packaged with `jlink`/`jpackage` into a self-contained binary
- README with architecture decisions and benchmark of the search on 1M tasks

**Acceptance bar:** a senior engineer should be able to read the codebase and find nothing to teach you about Level 1 material.

---

## Exit Criteria for Level 1
You can move on when you can:
- [ ] Implement a correct `HashMap` and LRU cache from memory
- [ ] Answer every counter-question above without notes
- [ ] Read `javap -c` output of your own classes
- [ ] Diagnose a heap OOM from a dump in MAT
- [ ] Explain PECS and erasure to another junior in under 10 minutes, with examples

## Reading for This Level
(Full details in `06-resources.md`)
- **Effective Java** (Bloch) — read it twice; it *is* this level
- **Java: The Complete Reference** or the official Java tutorials for gaps
- Blogs: Baeldung (reference), Inside.java (start following now)
- Source to read: `java.util.ArrayList`, `java.util.HashMap` — yes, the actual JDK source
