# 1.5 — JVM Basics: Enough to Not Be Dangerous

> **The thesis of this file:** you don't need to understand C2's inlining heuristics yet. You *do* need to know where your objects live, why the JVM runs out of memory in three completely different ways, and how to read a heap dump. This is the floor. Below this line, you're guessing in production.

---

## 1.5.1 The Pipeline: Source → Bytecode → Machine Code

```
Foo.java  --javac-->  Foo.class  --ClassLoader-->  loaded/linked/initialized
                                                          |
                                                          v
                                                    Interpreter
                                                (executes bytecode, slow)
                                                          |
                                        [profiles: this method is hot]
                                                          |
                                                          v
                                                   JIT (C1 → C2)
                                              (native machine code, fast)
```

Two compilers, and conflating them is a classic junior error:

- **`javac`** — source → bytecode. Does almost **no** optimization. It does constant folding (§1.1.5), string-concat desugaring (§1.1.8), and generic erasure (§1.3). It does *not* inline, unroll loops, or eliminate dead code. `javac -O` hasn't existed since Java 1.3 — the flag was removed because there was nothing to do.
- **The JIT** — bytecode → machine code, **at runtime**, guided by profiling data. This is where all real optimization happens.

**Why this split?** Bytecode is a *portable, verifiable intermediate representation*, not an optimization target. The JIT knows things `javac` can never know: which branch actually gets taken, which concrete class is at a call site, which values are constant *in this run*. That's why Java can inline through interfaces (speculating on the observed receiver types) in ways an AOT compiler can't — and why a long-running JVM gets *faster* over time. (Deep dive: §2.4.)

**Read bytecode once, deliberately, so it stops being magic:**

```java
public class Simple {
    public int add(int a, int b) { return a + b; }
}
```
```
$ javap -c Simple
  public int add(int, int);
    Code:
       0: iload_1        // push a onto the operand stack
       1: iload_2        // push b
       2: iadd           // pop two, add, push result
       3: ireturn        // pop and return
```

The JVM is a **stack machine**: no registers in the bytecode model, just an operand stack per frame. (The JIT maps it onto real registers — the stack is a fiction of the IR.) Every instruction is typed by prefix: `i`=int, `l`=long, `f`=float, `d`=double, `a`=reference. Once you know `iload`/`istore`/`aload`/`invokevirtual`/`invokestatic`/`invokedynamic`, you can read most of what `javap` prints — which is how you *verify* claims (§1.1) instead of believing them.

---

## 1.5.2 Where Things Live

```
┌─────────────────────────────────────────────────────────┐
│ JVM Process                                             │
│                                                         │
│  ┌───────────────────┐   ┌──────────────────────────┐   │
│  │  Per-thread       │   │  Shared across threads   │   │
│  │                   │   │                          │   │
│  │  • Stack          │   │  • HEAP                  │   │
│  │    - frames       │   │    - all objects         │   │
│  │    - locals       │   │    - all arrays          │   │
│  │    - operand stack│   │                          │   │
│  │  • PC register    │   │  • METASPACE (native)    │   │
│  │  • Native stack   │   │    - class metadata      │   │
│  │                   │   │    - method bytecode     │   │
│  └───────────────────┘   │  • CODE CACHE (native)   │   │
│                          │    - JIT-compiled code   │   │
│                          │  • Native/direct memory  │   │
│                          └──────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### Counter-question: *Where do local variables live? Where do the objects they point to live?*

```java
void method() {
    int x = 42;                     // the VALUE 42 → stack slot (or a register, post-JIT)
    String s = "hello";             // the REFERENCE → stack slot
                                    // the String OBJECT → heap (interned in the string pool)
    Point p = new Point(1, 2);      // the REFERENCE → stack slot
                                    // the Point OBJECT → heap
}
```

**The textbook answer:** primitives and references live on the stack (as slots in the current frame); objects live on the heap.

The stack is per-thread, so locals are **automatically thread-confined** — a fact you'll lean on heavily in §2.1. Frames are pushed/popped with method calls, so stack memory is reclaimed for free with no GC involvement. Blow the stack (unbounded recursion) → `StackOverflowError`, and the default stack is ~512KB–1MB per thread (tune with `-Xss`). This is why 10,000 platform threads cost you ~10GB of *reserved* address space before running a line of code — the fact that makes virtual threads (§2.2) matter.

### Counter-question: *Is "objects always live on the heap" strictly true on a modern JVM?*

**No — and this is the seed of everything in §2.4.**

The JIT performs **escape analysis**: it proves whether an object can be observed outside the compiling method. If it can't escape, the JIT can apply **scalar replacement** — the object is never allocated at all; its fields are exploded into registers/stack slots.

```java
public double distance(double x1, double y1, double x2, double y2) {
    Point p1 = new Point(x1, y1);       // "allocates"
    Point p2 = new Point(x2, y2);       // "allocates"
    return p1.distanceTo(p2);           // p1, p2 never escape this method
}
```

After C2 compiles it (with `distanceTo` inlined), the `Point` objects **may not exist**. The JIT sees they never escape, so it replaces them with four `double` values in registers. **Zero allocations. Zero GC pressure.** The heap never learns these objects were conceptually created.

The precise statement is therefore:

> **Objects are *semantically* on the heap. The JIT may prove otherwise and elide the allocation entirely.**

Caveats worth knowing now:
- Escape analysis is **not guaranteed**. It requires C2 (tier 4), and it's fragile — a method too large to inline, a virtual call it can't devirtualize, or storing the reference in a field all defeat it. You cannot *rely* on it.
- It only works after warmup. The interpreter and C1 allocate for real.
- **Never write worse code assuming it fires.** But equally: don't hand-roll object pools "to avoid allocation" without measuring — you may be optimizing away allocations that never happened (§3.1).

Related JIT tricks from the same analysis: **lock elision** (a lock on a non-escaping object is removed — `synchronized` on a method-local `StringBuffer` costs nothing) and **lock coarsening**.

**How to actually see it:** JFR's allocation profile or `-XX:+PrintEscapeAnalysis` (needs a fastdebug JVM); more practically, JMH's `-prof gc` shows `gc.alloc.rate.norm` — bytes allocated per operation. **If it's 0, escape analysis fired.** That's the drill in §2.4.

### The heap

Every object and array. Shared across all threads (hence the entire Java Memory Model, §2.1). Managed by the GC. Sized with `-Xms` (initial) and `-Xmx` (max).

**A practical tip most people learn too late:** set `-Xms == -Xmx` in production. Otherwise the JVM starts small and grows, and every growth is a full GC + a heap resize — you pay repeated pauses during warmup, precisely when you're least able to afford them. Fix it at the target and skip the drama. (In containers, prefer `-XX:MaxRAMPercentage=75` so the JVM tracks the cgroup limit rather than a hardcoded number that's wrong after every resize — §4.1.)

Allocation itself is **fast** — usually ~10ns. The JVM uses **TLABs** (Thread-Local Allocation Buffers): each thread owns a private chunk of Eden, and allocating is a **pointer bump** (`ptr += size`) with *no synchronization*. When the TLAB fills, the thread grabs another. This is why "allocation is expensive, so pool objects" is usually wrong advice on the JVM (§3.1).

### Metaspace

**Class metadata** — the runtime representation of your classes: field/method structures, bytecode, constant pool, `Class` objects' metadata.

Crucially: **metaspace is native memory, not heap.** Before Java 8 this was "PermGen" and lived in the heap with a fixed default (~64MB), which is why `OutOfMemoryError: PermGen space` was the defining error of the app-server era. Java 8 moved it to native memory, where it grows **unbounded by default** — better, but it means a metaspace leak now eats the whole machine instead of hitting a wall. **Set `-XX:MaxMetaspaceSize`** so you get a clean OOM instead of the OOM-killer.

### Code cache

Where JIT-compiled machine code lives. Also native. Bounded (`-XX:ReservedCodeCacheSize`, default 240MB with tiered compilation). If it fills, you get:
```
CodeCache is full. Compiler has been disabled.
```
and **the JVM silently reverts to the interpreter** — a 10–100× throughput cliff with no exception, no crash, just a mysteriously slow service. Huge apps (lots of Spring proxies, generated code) can hit it. Watch `jcmd <pid> Compiler.codecache`.

---

## 1.5.3 The Three (Really Five) `OutOfMemoryError`s

`OutOfMemoryError` is one class with several completely different meanings. **Read the message — it names the region, and the region names the bug.**

### 1. `Java heap space`
```
java.lang.OutOfMemoryError: Java heap space
```
Live objects exceeded `-Xmx`. Either a genuine leak, a legitimately-too-small heap, or one enormous allocation (a query returning 10M rows).

### 2. `GC overhead limit exceeded`
```
java.lang.OutOfMemoryError: GC overhead limit exceeded
```
The JVM spent **>98% of time in GC** while recovering **<2% of the heap**, repeatedly. This is a *mercy killing* — the app is technically alive but thrashing uselessly. It usually fires just *before* a true heap OOM, and it's a **better** diagnostic than the raw OOM because it tells you the heap has been full and struggling for a while, not that one allocation happened to fail. (Disabling it with `-XX:-UseGCOverheadLimit` to "fix" the error is a fireable idea; you've deleted the smoke alarm.)

### 3. `Metaspace`
```
java.lang.OutOfMemoryError: Metaspace
```
Too many classes. Almost always a **classloader leak** — see below.

### 4. `unable to create native thread`
```
java.lang.OutOfMemoryError: unable to create native thread
```
Not about the heap at all. You hit an **OS limit** — thread count (`ulimit -u`), or address space for thread stacks. Usually an unbounded thread pool or thread-per-request under load. **Ironically, a *smaller* `-Xmx` can fix it**, because thread stacks live in native memory *outside* the heap — a bigger heap leaves less room for stacks. This one confuses everyone the first time.

### 5. `Direct buffer memory` / `Requested array size exceeds VM limit`
Off-heap `ByteBuffer.allocateDirect` exceeded `-XX:MaxDirectMemorySize` (common with Netty), or you tried to allocate an array > ~2³¹ elements.

**The triage table:**

| Message | Region | First hypothesis |
|---|---|---|
| `Java heap space` | heap | leak, undersized heap, or a giant result set |
| `GC overhead limit` | heap | same, caught earlier and more informatively |
| `Metaspace` | native | classloader leak (redeploys, proxies, dynamic classes) |
| `unable to create native thread` | native | unbounded thread pool / OS limits |
| `Direct buffer memory` | native | Netty/NIO buffers not released; check ref-counting |

---

## 1.5.4 Classloader Leaks — The Weird One

### Counter-question: *Why do apps that hot-reload classes (or generate proxies) leak metaspace? What's a classloader leak?*

**A `Class` is garbage-collected only when its `ClassLoader` is garbage-collected.** (Precisely: when the loader, all its classes, *and* all instances of those classes are unreachable — the whole cluster goes or none of it does.) And here's the trap: **every `Class` holds a strong reference back to its `ClassLoader`**, and every *instance* holds a reference to its `Class`.

```
instance ──> Class ──> ClassLoader ──> every other Class it loaded ──> ...
```

So **one live instance of one class pins the entire classloader and every class it ever loaded.** Thousands of classes, all their static fields, all reachable from one stray object.

**The canonical app-server leak:**

1. Tomcat deploys `app.war` with a dedicated `WebappClassLoader`.
2. Your app calls `ThreadLocal.set(someAppObject)` on a **request thread from Tomcat's pool**.
3. You redeploy. Tomcat drops its reference to the old classloader.
4. **But the thread pool survives the redeploy** — it belongs to the container, not your app. That thread's `ThreadLocalMap` still holds `someAppObject`.
5. `someAppObject` → its `Class` → the old `WebappClassLoader` → **all 8,000 classes of the old app, forever.**
6. Redeploy 12 times → 12 copies of your app pinned in metaspace → `OutOfMemoryError: Metaspace`.

The tell: metaspace grows monotonically with **redeploys**, not with traffic.

**The same shape, no app server, very much alive today:**
- **`ThreadLocal` in any pooled thread** (any `ExecutorService`). Set it, never `remove()` it → the value lives as long as the pool. This is a *heap* leak too, and it's the #1 `ThreadLocal` bug. **Always `remove()` in a `finally`** — or use scoped values (§2.2).
- **JDBC drivers** registering themselves in `DriverManager`'s static list.
- **Logging frameworks** caching per-classloader.
- **Dynamic proxies / bytecode generation** — CGLIB, ByteBuddy, Groovy, and Spring's proxying generate classes at runtime. Generate them in a loop with a fresh loader each time and never release → metaspace climbs with no redeploys at all.
- **JVM shutdown hooks** or singleton registries holding app objects.

**Why `ThreadLocal`'s "weak reference" doesn't save you:** `ThreadLocalMap.Entry` extends `WeakReference<ThreadLocal<?>>` — the *key* is weak, but the **value is a strong reference**. So when your `ThreadLocal` object becomes unreachable, the key clears... and the value is still strongly held by the map until that slot happens to be cleaned during a later `get`/`set` on the same thread. On a pooled thread that never touches that slot again, the value leaks forever. This is a genuinely subtle design and it catches good engineers.

**Diagnosis:** heap dump → find the `ClassLoader` instances → look at **retained size** → find the **path to GC root**. The root is the culprit (a thread, a static field, a driver registry). Eclipse MAT has a built-in "Duplicate Classes" query that finds the same class loaded by N loaders — instant confirmation.

---

## 1.5.5 Reading a Stack Trace Properly

Most engineers read the top line and stop. That's usually the *wrong* line.

```
java.lang.IllegalStateException: Failed to process order 12345
    at com.app.OrderService.process(OrderService.java:42)
    at com.app.OrderController.submit(OrderController.java:18)
    ... 47 more
Caused by: java.sql.SQLException: Connection timed out
    at com.app.OrderRepository.save(OrderRepository.java:88)
    at com.app.OrderService.process(OrderService.java:40)
    ... 48 more
Caused by: java.net.SocketTimeoutException: connect timed out    <-- THE ACTUAL BUG
    at java.base/java.net.Socket.connect(Socket.java:633)
    ...
    Suppressed: java.lang.RuntimeException: Failed to close connection   <-- ALSO REAL
        at com.app.OrderRepository.close(OrderRepository.java:95)
```

**Rules:**

1. **Read the LAST `Caused by:` first.** That's the root cause. The top exception is usually a wrapper someone added while adding context. Here the bug isn't "failed to process order" — it's *the database is unreachable*.
2. **Read `Suppressed:` entries.** From try-with-resources (§1.1.6). Everyone skips them; they frequently contain a second, independent failure.
3. **`... 47 more`** means "identical frames to the enclosing trace." Not truncation — deduplication.
4. **Watch for a *missing* trace.** The JIT can optimize away stack traces for hot, repeatedly-thrown exceptions:
   ```
   java.lang.NullPointerException
   ```
   with **no frames at all**. That's `-XX:+OmitStackTraceInFastThrow` (on by default): after a JIT-compiled site throws the same implicit exception many times, HotSpot reuses a preallocated exception with no trace. The tell is an empty trace on a common exception. Fix: `-XX:-OmitStackTraceInFastThrow` in the environment where you're debugging. **This has cost teams days.** It looks like a logging bug; it's a JIT optimization.
5. **Helpful NullPointerExceptions (JEP 358, Java 14+, on by default since 15)** — turn `NullPointerException` into:
   ```
   Cannot invoke "String.length()" because the return value of
   "java.util.Map.get(Object)" is null
   ```
   It names *which* thing was null in `a.getB().getC().getD()`. If you're on 14+ and not seeing these, someone disabled `-XX:+ShowCodeDetailsInExceptionMessages`.

---

## Practice

### Drill — The OOM Zoo (2 days)

Write one program per OOM flavor, trigger it deliberately, then diagnose it from the artifacts alone. **Always run with:**
```
-Xmx256m -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=./dumps -Xlog:gc*:file=gc.log
```
(`HeapDumpOnOutOfMemoryError` costs nothing until it fires and is **mandatory in production**. If you take one operational habit from Level 1, take this one.)

**1. Heap OOM**
```java
var list = new ArrayList<byte[]>();
while (true) list.add(new byte[1024 * 1024]);   // 1MB at a time
```
Then open the dump in **Eclipse MAT** and follow the workflow you'll use for the rest of your career:
- **Leak Suspects report** — MAT's automated first guess
- **Dominator Tree** — sort by *retained* size. **Retained ≠ shallow:** shallow is the object itself; retained is everything that dies if it dies. Retained is what you want.
- **Path to GC Roots** (exclude weak/soft refs) — *why* is it still alive? The answer is always a chain to a root: a thread, a static field, a JNI ref.

**2. `GC overhead limit exceeded`**
Same idea, but keep objects *barely* reachable so GC runs constantly and reclaims almost nothing. Watch `gc.log` and correlate: GC frequency climbing, reclaimed bytes shrinking, until the JVM gives up. **This teaches you to read a GC log as a story, not a wall of text.**

**3. Metaspace OOM — the important one**
```java
// Generate classes with a NEW classloader each iteration and hold them
var holder = new ArrayList<Class<?>>();
for (int i = 0; ; i++) {
    var loader = new URLClassLoader(urls, null);         // fresh loader
    holder.add(loader.loadClass("Generated" + i));       // pinned forever
}
```
(Or use ByteBuddy to generate classes in a loop.) Run with `-XX:MaxMetaspaceSize=64m`. Then **make it not leak**: drop the `holder` reference and prove the classes get collected — take a weak reference to the loader and confirm it clears. *Proving the fix is the drill.*

**4. `unable to create native thread`**
```java
while (true) new Thread(() -> { try { Thread.sleep(999999); } catch (Exception e) {} }).start();
```
Note the count where it dies. Then re-run with `-Xss256k` and note the *new* count. Explain the relationship. Then do the same with virtual threads and watch it not die — **that comparison is the most vivid argument for Loom you'll ever run.**

**5. Direct buffer OOM**
```java
var list = new ArrayList<ByteBuffer>();
while (true) list.add(ByteBuffer.allocateDirect(1024 * 1024));
```
Run with `-XX:MaxDirectMemorySize=64m`. Then observe: the **heap is nearly empty** while the process is out of memory. This is why "check the heap" isn't always the answer, and why `jcmd <pid> VM.native_memory` (with `-XX:NativeMemoryTracking=summary`) exists.

**Deliverable — `OOM-FIELD-GUIDE.md`:** for each flavor, the exact error text, what you saw in the dump/log, the MAT steps that found it, and the one-line diagnosis. Write it as if handing it to a junior on call. **You will actually use this document.**

### Drill — Bytecode + escape analysis (half a day)
1. `javap -c` the `distance()` method from §1.5.2. Confirm two `new` instructions exist in the bytecode.
2. Run it in a JMH benchmark with `-prof gc`. Look at `gc.alloc.rate.norm`.
3. If it's ~0 B/op, **the bytecode says "allocate" and the machine allocated nothing.** Sit with that for a second — it's the moment you stop believing bytecode is what runs.
4. Now defeat it: store `p1` into a static field. Re-measure. Watch the allocations reappear.

---

## Self-Check

- [ ] Explain why `javac` does almost no optimization and what the JIT knows that it can't
- [ ] Read simple `javap -c` output and name the stack-machine model
- [ ] Say where a local, a reference, and an object each live — then correctly qualify "objects always live on the heap" with escape analysis and scalar replacement, *including why you can't rely on it*
- [ ] Explain TLABs and why allocation is a pointer bump (~10ns), and why that undermines naive object pooling
- [ ] Name all five OOM flavors and give the first hypothesis for each
- [ ] Explain why a *smaller* heap can fix `unable to create native thread`
- [ ] Explain a classloader leak via the `instance → Class → ClassLoader → all classes` chain, and why `ThreadLocal`'s weak *key* doesn't protect the strong *value*
- [ ] Describe the MAT workflow: leak suspects → dominator tree (retained size) → path to GC roots
- [ ] Read a nested trace root-cause-first, check `Suppressed:`, and recognize an empty trace as `OmitStackTraceInFastThrow`
- [ ] State why `-XX:+HeapDumpOnOutOfMemoryError` belongs in every production JVM

---

**Next:** [`06-tooling-practices.md`](06-tooling-practices.md) — the skeleton you'll clone for every project in this roadmap.
