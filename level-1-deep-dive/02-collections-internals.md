# 1.2 — Collections: Internals, Not Just APIs

> **The thesis of this file:** you can use the Collections Framework for a decade without knowing how it works, and you will make bad decisions the entire time. The API surface teaches you *what*; only the source teaches you *when*. This file is a guided read of the JDK source — open it alongside.

---

## 1.2.1 `ArrayList` — The Default, and Why

### The structure

```java
// java.util.ArrayList (JDK source, trimmed)
public class ArrayList<E> extends AbstractList<E> {
    private static final int DEFAULT_CAPACITY = 10;
    transient Object[] elementData;   // the whole data structure
    private int size;                  // NOT elementData.length
}
```

That's it. An `Object[]` and an `int`. The array's `length` is the **capacity**; `size` is how many slots are actually used. This distinction is the source of half of `ArrayList`'s behavior.

### Growth: 1.5×, not 2×

```java
// ArrayList.grow() (paraphrased)
private Object[] grow(int minCapacity) {
    int oldCapacity = elementData.length;
    int newCapacity = ArraysSupport.newLength(oldCapacity,
            minCapacity - oldCapacity,  /* minimum growth */
            oldCapacity >> 1            /* preferred growth: 50% */);
    return elementData = Arrays.copyOf(elementData, newCapacity);
}
```

`oldCapacity >> 1` is `oldCapacity / 2`. So growth is **1.5×**: 10 → 15 → 22 → 33 → 49 → 73...

**Why 1.5 and not 2?** The trade-off is wasted memory vs. copy frequency. With 2×, worst-case waste is 50% of the array. With 1.5×, worst-case waste is ~33%. Both give **amortized O(1)** `add` — the geometric growth is what matters, not the ratio. (Amortized: adding N elements does O(N) total copying, because 1 + 1.5 + 2.25 + ... is a geometric series bounded by a constant multiple of N.)

The 1.5 choice reflects `ArrayList`'s role as the *default* collection: lists are everywhere, most are small, and memory waste across millions of small lists costs more than occasional copies. (Contrast: `ArrayDeque` and `HashMap` use 2× because they need power-of-two sizes for bitmask arithmetic.)

**The lazy-allocation trick:** `new ArrayList<>()` does **not** allocate a 10-element array. It assigns a shared static empty array (`DEFAULTCAPACITY_EMPTY_ELEMENTDATA`) and only allocates on first `add`. So an empty `ArrayList` costs one small object, not an array. This matters when you have a million objects each holding a usually-empty list.

**Pre-sizing is free performance:**
```java
List<String> l = new ArrayList<>(10_000);   // one allocation, zero copies
```
vs. 10,000 unsized adds → ~24 array allocations and ~30,000 element copies. If you know the size, say so.

### `remove(0)` is O(n) — and this is the whole story

```java
public E remove(int index) {
    // ...
    System.arraycopy(elementData, index + 1, elementData, index, size - index - 1);
    elementData[--size] = null;   // let GC do its work
}
```

Removing from the front shifts every remaining element left. In a loop, that's O(n²):

```java
// O(n²) — a classic
while (!list.isEmpty()) process(list.remove(0));

// O(n) — use the right type
Deque<T> dq = new ArrayDeque<>(list);
while (!dq.isEmpty()) process(dq.pollFirst());
```

Note `elementData[--size] = null`. Without it, the array would retain a reference to a dead object, and the GC couldn't collect it — a **memory leak in the collection itself**. This is the same bug Bloch describes in Effective Java's `Stack` example, and it's why "obsolete references" is a leak category (see `05-jvm-basics.md`).

---

## 1.2.2 `LinkedList` — The Collection You Almost Never Want

### Counter-question: *Why is `ArrayList` almost always faster than `LinkedList`, even for inserts? Prove it — what's the memory layout argument?*

**The theory says `LinkedList` should win at insertion: O(1) vs O(n). The theory is measuring the wrong thing.**

**Memory layout.** An `ArrayList<Integer>` holding 1M elements is one contiguous `Object[]` — 1M references packed side by side. A `LinkedList<Integer>` is 1M separate `Node` objects, each:

```java
private static class Node<E> {
    E item;         // 4 bytes (compressed oop)
    Node<E> next;   // 4
    Node<E> prev;   // 4
}
// + 16 bytes object header, + padding to 8-byte alignment = 32 bytes per node
```

So `LinkedList` costs **32 bytes of overhead per element**, versus `ArrayList`'s **4 bytes** (one reference). That's an **8× memory difference** before you store any data. Measure it with JOL (see §2.3 in `02-mid-level-engineer.md`).

**Cache locality — the part that actually decides it.** Modern CPU latencies, roughly:

| Access | Cycles | Relative |
|---|---|---|
| L1 cache | ~4 | 1× |
| L2 cache | ~12 | 3× |
| L3 cache | ~40 | 10× |
| Main memory | ~200+ | **50×+** |

A cache line is 64 bytes. Walking an `ArrayList`: one cache line fetch brings in **16 consecutive references** (4 bytes each, compressed). The hardware prefetcher detects the sequential pattern and loads the next lines *before you ask*. Result: near-zero stalls.

Walking a `LinkedList`: each `Node` was allocated at a different time, so it's scattered across the heap. Every `node = node.next` is a **pointer chase** — a dependent load. The CPU cannot prefetch, because it doesn't know the next address until the current load *completes*. Every step is a potential ~200-cycle stall, and there's no instruction-level parallelism to hide it.

**So: `ArrayList`'s O(n) `System.arraycopy` (which compiles to a vectorized `memmove` intrinsic, moving 32+ bytes per instruction, perfectly prefetched) routinely beats `LinkedList`'s O(1) insert — because the O(1) insert requires an O(n) traversal to *find* the position, and that traversal is 50× slower per step.**

```java
list.add(500_000, x);
// ArrayList:  O(1) index + one blazing memmove
// LinkedList: O(n) pointer-chase to position 500,000, then O(1) relink
//             The traversal dominates, and every step may miss cache.
```

This is **mechanical sympathy**: Big-O counts operations; performance counts *cycles*. When the constant factor differs by 50×, the asymptotics only win at sizes you don't have.

### Counter-question: *When does `LinkedList` actually win?*

**Almost never. Be suspicious of any answer that isn't "almost never."**

The honest candidates:

1. **Iterator-based removal while traversing:**
   ```java
   var it = list.iterator();
   while (it.hasNext()) if (test(it.next())) it.remove();
   ```
   `LinkedList.Iterator.remove()` is a true O(1) relink; `ArrayList`'s shifts. But for a full-scan filter, `ArrayList.removeIf` uses a single-pass compact algorithm that beats `LinkedList` anyway.

2. **As a `Deque`** — but `ArrayDeque` is faster and leaner for that (circular buffer, no per-node objects). **`ArrayDeque` beats `LinkedList` at being a `LinkedList`.**

3. **Huge elements + frequent middle splices, holding iterators** — a genuinely rare shape.

The JDK team's own position: `LinkedList`'s Javadoc has recommended `ArrayDeque` for deque usage for years. Joshua Bloch has publicly said he wrote it and never uses it. **When the author doesn't use it, that's your answer.**

**Rule:** `ArrayList` unless you can articulate why not; `ArrayDeque` for queue/stack; `LinkedList` essentially never.

---

## 1.2.3 `HashMap` — The Most Important Class in Java

Open `java.util.HashMap` now. This is the class most worth reading in the entire JDK.

### The structure

```java
public class HashMap<K,V> extends AbstractMap<K,V> {
    transient Node<K,V>[] table;      // the bucket array; length always a power of 2
    transient int size;
    int threshold;                     // resize when size exceeds this (capacity * loadFactor)
    final float loadFactor;            // default 0.75

    static class Node<K,V> {
        final int hash;                // CACHED — this is important
        final K key;
        V value;
        Node<K,V> next;                // chain
    }
}
```

### Counter-question: *Walk me through `put()` end to end.*

**Step 1 — Spread the hash.**
```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
}
```

**Step 2 — Index into the table.**
```java
// inside putVal:
if ((tab = table) == null || (n = tab.length) == 0)
    n = (tab = resize()).length;                    // lazy: table allocated on first put
if ((p = tab[i = (n - 1) & hash]) == null)          // <-- the index calculation
    tab[i] = newNode(hash, key, value, null);
```

**Step 3 — Handle collision.** If the bucket is occupied:
- If the head node matches (`hash equal && (key == k || key.equals(k))`) → replace value.
- Else if the head is a `TreeNode` → delegate to the red-black tree insert.
- Else → walk the chain; if found, replace; if the end is reached, append, and **if the chain now has ≥ `TREEIFY_THRESHOLD` (8) nodes, call `treeifyBin`**.

**Step 4 — Resize if needed.**
```java
if (++size > threshold) resize();
```

Notice the check is **after** insertion and is on `size`, not on chain length. `HashMap` resizes based on total occupancy, not on any individual bucket being bad.

### Counter-question: *Why XOR the high bits (`h ^ (h >>> 16)`)?*

Because of how the index is computed:

```java
index = (n - 1) & hash;
```

Since `n` is always a power of two, `n - 1` is a mask of low bits. For a table of 16, `n - 1 = 15 = 0b1111` — so the index uses **only the bottom 4 bits of the hash**. Every other bit in that 32-bit hash is *discarded*.

Now consider keys whose hash codes differ only in high bits — extremely common in practice:

```java
Integer.valueOf(0x0000_0001).hashCode() = 0x00000001  →  low 4 bits: 0001
Integer.valueOf(0x0001_0001).hashCode() = 0x00010001  →  low 4 bits: 0001   ← COLLISION
Integer.valueOf(0x0002_0001).hashCode() = 0x00020001  →  low 4 bits: 0001   ← COLLISION
```

(`Integer.hashCode()` returns the value itself.) Any set of keys that varies in the upper 16 bits — object IDs, timestamps in millis, pointers, composite keys — collides catastrophically. Every entry lands in the same bucket.

`h ^ (h >>> 16)` fixes it: shift the top 16 bits down and XOR them into the bottom 16. Now **every bit of the original hash influences the low bits**, so the masking sees information from the whole word:

```
h        = 0x00020001
h >>> 16 = 0x00000002
XOR      = 0x00020003   →  low 4 bits: 0011  ← different bucket
```

The JDK's own comment calls this a trade-off: it's "a compromise between speed, utility, and quality of bit-spreading." A proper hash-mixing function (like MurmurHash's finalizer) would spread better but cost more; one shift and one XOR is nearly free and captures most of the benefit. **This is a beautiful example of an engineer choosing 80% of the value for 5% of the cost, and documenting the decision in the source.** Go read the comment.

### Counter-question: *Why treeify at 8 — where does that number come from?*

**Straight from the JDK source comment in `HashMap`** (this is one of the most cited comments in the JDK):

> Because TreeNodes are about twice the size of regular nodes, we use them only when bins contain enough nodes... And when they become too small (due to removal or resizing) they are converted back to plain bins. In usages with well-distributed user hashCodes, tree bins are rarely used. Ideally, under random hashCodes, the frequency of nodes in bins follows a Poisson distribution... with a parameter of about 0.5 on average for the default resizing threshold of 0.75, although with a large variance because of resizing granularity. Ignoring variance, the expected occurrences of list size k are `(exp(-0.5) * pow(0.5, k) / factorial(k))`. The first values are:
>
> ```
> 0:    0.60653066
> 1:    0.30326533
> 2:    0.07581633
> 3:    0.01263606
> 4:    0.00157952
> 5:    0.00015795
> 6:    0.00001316
> 7:    0.00000094
> 8:    0.00000006
> more: less than 1 in ten million
> ```

**The answer:** with a good hash function and a 0.75 load factor, bucket occupancy is Poisson-distributed with λ ≈ 0.5. The probability of a bucket reaching 8 entries is about **6 × 10⁻⁸** — under 1 in ten million.

So the threshold isn't tuned for performance; it's a **statistical impossibility marker**. If a bin reaches 8 entries, the hash function is not behaving randomly. Either it's a genuinely bad `hashCode()`, or **someone is attacking you** with deliberately colliding keys.

That reframes treeification entirely: it is **not** an optimization for normal operation (in normal operation it never fires). It's a **safety net that bounds worst-case behavior at O(log n)** when the statistical assumption is violated. It's insurance, and the premium is ~zero because it never triggers.

The historical driver: around 2011, hash-collision DoS (submitting thousands of colliding HTTP parameter names → O(n²) → CPU exhaustion) hit basically every web framework in every language. Java 8's treeification was the structural fix.

**Related constants worth knowing:**
- `UNTREEIFY_THRESHOLD = 6` — trees revert to lists when they shrink to 6. Why 6 and not 8? **Hysteresis.** If both thresholds were 8, a bin hovering at exactly 8 would thrash between tree and list on every put/remove. The gap prevents oscillation. (Same principle as circuit-breaker hysteresis in §3.3 — good engineering ideas recur.)
- `MIN_TREEIFY_CAPACITY = 64` — a bin will **not** treeify if the table is smaller than 64. Instead, `HashMap` **resizes**. Rationale: in a tiny table, a long chain is more likely caused by too few buckets than by a bad hash. Resizing is the cheaper, more likely fix. Only when the table is already ≥64 does `HashMap` conclude the hash is genuinely bad and reach for the tree.

### Counter-question: *What must be true of keys before a bin can treeify?*

A red-black tree needs a **total order**. `HashMap` gets one in three fallback tiers:

1. **Compare hashes.** Every node caches its hash. Different hashes → order by hash. But nodes in the same bin often have the *same* hash (that's why they collided).
2. **If the key implements `Comparable`** (and both keys are the same class) → use `compareTo`. This is why `String` and `Integer` keys treeify cleanly.
3. **`tieBreakOrder`** — the fallback when keys aren't `Comparable`:
   ```java
   static int tieBreakOrder(Object a, Object b) {
       int d;
       if (a == null || b == null ||
           (d = a.getClass().getName().compareTo(b.getClass().getName())) == 0)
           d = (System.identityHashCode(a) <= System.identityHashCode(b)) ? -1 : 1;
       return d;
   }
   ```
   Compare class names; if equal, compare **identity hash codes**. Arbitrary, but consistent within a JVM run — enough to build a valid tree.

The catch: with `tieBreakOrder`, the tree gives you the O(log n) *insert* bound, but a **lookup can't binary-search** on an arbitrary order that doesn't match `equals`. `HashMap` handles this by searching both subtrees when necessary — so a non-`Comparable` key with a pathological hash gets less benefit. **Making your hot map keys `Comparable` is a real (if rarely needed) hardening measure.**

### Counter-question: *What happens if you mutate a key after inserting it?*

**The entry becomes unreachable — a silent, permanent leak.**

```java
class MutablePoint {
    int x, y;
    @Override public int hashCode() { return 31 * x + y; }
    @Override public boolean equals(Object o) { /* by x,y */ }
}

var map = new HashMap<MutablePoint, String>();
var p = new MutablePoint(1, 2);
map.put(p, "hello");

p.x = 99;                    // mutate the key

map.get(p);                  // null! — but the entry is still there
map.containsKey(p);          // false
map.size();                  // 1  ← the entry exists and is unreachable
map.remove(p);               // does nothing
```

**Why:** `put` computed `hash(p)` when `x==1` and stored the entry in bucket `A`, caching the hash **in the Node**. After mutation, `hash(p)` computes a different value → `get` looks in bucket `B` → nothing there. The entry in bucket `A` is stranded. You can't retrieve it, can't remove it, and it holds a strong reference to key and value forever. Only iterating the whole map finds it.

Note the cached `final int hash` in `Node` — the map *cannot* notice the change even in principle. It never re-reads `hashCode()`.

**Counter-question: how do you design an API to prevent this class of bug entirely?**

Escalating in strength:

1. **Documentation.** ("Keys must not be mutated.") Worthless. Nobody reads it, and nothing enforces it.
2. **Defensive copy on insert.** `put(new MutablePoint(p), v)` — the map owns a private copy, so the caller's mutation can't reach it. Costs an allocation per put, and doesn't help if the key type has a mutable *field* that also gets copied by reference (shallow copy problem again).
3. **Make the key type immutable.** The real fix. A `record Point(int x, int y)` cannot be mutated, so the bug is **unrepresentable**. There is no vigilance required and no test that can fail.
4. **Make it a compile error.** If you truly must accept arbitrary keys, accept only a marker type:
   ```java
   public final class Cache<K extends Immutable, V> { ... }
   ```
   Now the type system rejects mutable keys at compile time.

Again the recurring theme: **the fix for a bug class is structural — make the bad state unrepresentable — not procedural.** Options 1 and 2 rely on humans; 3 and 4 rely on the compiler. Only one of those scales.

(This is precisely why `String` being immutable is such a good design: it is the most common map key in existence, and the bug is impossible.)

### Resizing

```java
final Node<K,V>[] resize() {
    // newCap = oldCap << 1 (double); newThr = oldThr << 1
    // rehash every entry into the new table
}
```

The Java 8 improvement worth knowing: because capacity is always a power of two and doubles, an entry's new index is either **the same** or **old index + oldCapacity** — determined by a single bit test (`(e.hash & oldCap) == 0`). So resize splits each bin into a "lo" list and a "hi" list with **no hash recomputation** (the hash is cached) and no modular arithmetic:

```java
if ((e.hash & oldCap) == 0) { /* stays at index j */ }
else                        { /* moves to index j + oldCap */ }
```

This also **preserves relative order** within a bin — unlike Java 7, whose resize reversed chains. That reversal, combined with concurrent access, is what caused the infamous **`HashMap` infinite loop**: two threads resizing simultaneously could create a **circular chain**, and a subsequent `get` would spin forever at 100% CPU. Java 8's order-preserving split makes the infinite loop impossible — but **`HashMap` is still not thread-safe** (you'll get lost updates and torn state instead of a hang). Use `ConcurrentHashMap` (§2.2).

**Sizing tip:** `new HashMap<>(expectedSize)` is *not* enough. With load factor 0.75, a map sized 16 resizes at 12 entries. To hold `n` entries without resizing:
```java
new HashMap<>((int) (n / 0.75f) + 1);
// or, Java 19+:
HashMap.newHashMap(n);   // does the math for you
```

---

## 1.2.4 The Rest of the Family — When to Reach for What

| Collection | Backing | Get | Insert | Ordering | Use when |
|---|---|---|---|---|---|
| `ArrayList` | `Object[]` | O(1) | O(1) amortized end; O(n) middle | insertion | **default** |
| `LinkedList` | doubly-linked nodes | O(n) | O(1) *given* a node | insertion | ~never |
| `ArrayDeque` | circular `Object[]` | O(1) ends | O(1) amortized ends | insertion | stack/queue — **beats both above** |
| `HashMap` | bucket array + chains/trees | O(1) avg | O(1) avg | **none** | **default map** |
| `LinkedHashMap` | HashMap + doubly-linked entries | O(1) | O(1) | insertion **or access** | LRU, deterministic iteration |
| `TreeMap` | red-black tree | O(log n) | O(log n) | **sorted** | range queries, sorted iteration |
| `EnumMap` | plain array indexed by ordinal | **O(1) exact** | O(1) | ordinal | **always**, for enum keys |
| `IdentityHashMap` | `==` not `equals` | O(1) | O(1) | none | graph traversal, serialization |

**Two under-used ones:**

**`EnumMap`** is not a hash map at all — it's an array indexed by `ordinal()`. No hashing, no collisions, no boxing, perfect cache locality. It is strictly faster and smaller than `HashMap<MyEnum, V>` in every dimension. **If your key is an enum, using `HashMap` is simply a mistake.** Same for `EnumSet`, which is a bitmask in a `long` (for ≤64 constants) — `EnumSet.of(A, B)` is *one long*, and set operations are single CPU instructions.

**`LinkedHashMap` in access-order mode** is an LRU cache in five lines:
```java
new LinkedHashMap<K, V>(capacity, 0.75f, true /* accessOrder */) {
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > MAX_ENTRIES;
    }
};
```
The third constructor arg flips it from insertion-order to access-order: every `get` moves the entry to the tail. `removeEldestEntry` is called after each `put`, and returning `true` evicts the head. That's a complete LRU — and it's a canonical interview question you'll now *derive* instead of memorize.

(For anything real, use **Caffeine** — its W-TinyLFU admission policy beats LRU substantially, and it's concurrent. See §3.5. But know how to build it.)

### Fail-fast vs weakly consistent iterators

```java
for (String s : list) {
    if (s.equals("x")) list.remove(s);   // ConcurrentModificationException
}
```

**`modCount`** is the mechanism: every structural modification increments it. The iterator snapshots `modCount` at creation and checks it on every `next()`:

```java
final void checkForComodification() {
    if (modCount != expectedModCount) throw new ConcurrentModificationException();
}
```

Two things engineers get wrong:

1. **CME is not about concurrency.** The name is misleading — the single-threaded loop above throws it. It means "the collection changed structurally while an iterator was live," full stop.
2. **It's a best-effort *bug detector*, not a guarantee.** The Javadoc is explicit: *"Fail-fast iterators throw `ConcurrentModificationException` on a best-effort basis... programs that depend on this exception for correctness are wrong."* It's a debugging aid. It can miss violations (notably: removing the second-to-last element makes `hasNext()` return `false` and the loop exits silently — **no exception, wrong answer**). Try it.

**The correct removals:**
```java
list.removeIf(s -> s.equals("x"));            // best: single pass, clear intent
// or
var it = list.iterator();
while (it.hasNext()) if (it.next().equals("x")) it.remove();   // iterator's own remove updates modCount
```

**Weakly consistent** iterators (`ConcurrentHashMap`, `CopyOnWriteArrayList`) never throw CME. They traverse the state as it was at some point and may or may not reflect concurrent updates. No exception, no guarantee — a deliberate trade for concurrency (§2.2).

---

## 1.2.5 Streams — Power and Its Price

### The model

```java
list.stream()                       // source
    .filter(x -> x.age > 18)        // intermediate — LAZY, returns a stream
    .map(x -> x.name)               // intermediate — LAZY
    .collect(toList());             // terminal — EAGER, triggers everything
```

**Nothing runs until the terminal operation.** This is not a detail; it's the whole design:

```java
list.stream().filter(x -> { System.out.println("filtering"); return true; });
// prints NOTHING. No terminal op, no work.
```

Laziness enables **fusion**: `filter` + `map` + `findFirst` on a million-element list doesn't build two intermediate million-element lists. Each element flows through the whole pipeline individually, and `findFirst` **short-circuits** — it stops after the first match. On an infinite stream, this is the difference between working and hanging:

```java
Stream.iterate(1, i -> i + 1)      // infinite
      .filter(i -> i % 7 == 0)
      .findFirst();                 // returns 7 immediately — never evaluates element 8
```

### `groupingBy` vs `toMap`

**Counter-question: when does `toMap` throw?**

**On duplicate keys.** This surprises people because the failure is data-dependent — it passes tests and explodes in production:

```java
Stream.of("apple", "avocado")
      .collect(Collectors.toMap(s -> s.charAt(0), s -> s));
// IllegalStateException: Duplicate key a (attempted merging values apple and avocado)
```

The 3-arg version takes a **merge function**:

```java
// last write wins
toMap(keyFn, valFn, (a, b) -> b)

// first write wins
toMap(keyFn, valFn, (a, b) -> a)

// combine
toMap(Order::customerId, Order::total, BigDecimal::add)   // sum per customer

// collect all — but at this point you want groupingBy
toMap(keyFn, v -> new ArrayList<>(List.of(v)), (a, b) -> { a.addAll(b); return a; })
```

There's also a 4-arg version taking a map supplier — how you get a `TreeMap` or `LinkedHashMap` out of a collector:

```java
toMap(keyFn, valFn, (a, b) -> b, LinkedHashMap::new)   // preserves encounter order
```

**A `toMap` gotcha most people hit once:** `toMap` throws NPE on **null values** (because it uses `Map.merge` internally, which is null-hostile), whereas `groupingBy` doesn't care. `Collectors.toMap(User::id, User::nickname)` blows up the day one user has no nickname.

**`groupingBy` is the multi-map:**

```java
Map<Dept, List<Employee>> byDept = employees.stream()
    .collect(groupingBy(Employee::dept));

// with a downstream collector — this is where it gets powerful
Map<Dept, Long> countByDept = employees.stream()
    .collect(groupingBy(Employee::dept, counting()));

Map<Dept, Optional<Employee>> topEarner = employees.stream()
    .collect(groupingBy(Employee::dept, maxBy(comparing(Employee::salary))));

// nested grouping
Map<Dept, Map<Grade, List<Employee>>> nested = employees.stream()
    .collect(groupingBy(Employee::dept, groupingBy(Employee::grade)));

// teeing (Java 12+): two collectors, one pass
record Stats(long count, BigDecimal total) {}
Stats stats = orders.stream().collect(teeing(
    counting(),
    reducing(BigDecimal.ZERO, Order::total, BigDecimal::add),
    Stats::new));
```

`partitioningBy` is `groupingBy` specialized for a predicate — it returns a `Map<Boolean, List<T>>` that is **guaranteed to contain both keys** (even if one list is empty), which `groupingBy` won't do. Slightly faster too (it's backed by a 2-element structure, not a hash map).

### Counter-question: *Is `stream().parallel()` free performance?*

**No. It is one of the most misused features in Java, and the failure modes are severe.**

**1. It all runs on the `ForkJoinPool.commonPool()` — a single JVM-wide, shared, non-configurable-per-call pool** sized to `availableProcessors() - 1`. On an 8-core box that's **7 threads for your entire application**.

**2. Blocking on it is a production incident.**
```java
urls.parallelStream().map(this::httpGet).toList();   // DON'T
```
Each `httpGet` blocks a common-pool thread for ~100ms. With 7 threads, you have 7-way concurrency, not 1000. Worse — **you've now starved every other parallel stream in the JVM**, including ones inside libraries you don't control. A slow HTTP call in a report generator can stall an unrelated `parallelStream()` in your request path. The failure is *non-local*, which makes it hell to diagnose.

If you must, supply your own pool (an ugly but real trick — submitting to a `ForkJoinPool` makes the stream use *that* pool):
```java
var pool = new ForkJoinPool(32);
pool.submit(() -> urls.parallelStream().map(this::httpGet).toList()).get();
```
But if you're doing I/O, **use virtual threads** (§2.2) — parallel streams are for CPU-bound work over in-memory data. That's the entire design intent.

**3. Splitting cost varies enormously by source.**

| Source | Splits | Verdict |
|---|---|---|
| `ArrayList`, arrays, `IntStream.range` | O(1) — just index arithmetic | good |
| `HashMap`/`HashSet` | decent (splits the bucket array) | okay |
| `LinkedList` | **O(n) to even find the midpoint** | terrible |
| `Stream.iterate` | **cannot split at all** | pointless |
| `BufferedReader.lines()` | must read sequentially | pointless |

Parallelizing a `LinkedList` stream can be *slower than sequential* — you pay traversal cost to split, then re-traverse.

**4. The NQ rule of thumb** (from Brian Goetz's own guidance): parallelism pays when **N × Q** is large, where N = number of elements and Q = cost per element. The frequently-cited threshold is roughly **N × Q > 10,000**. Summing 1000 integers? Sequential wins — the fork/join overhead exceeds the work. Doing FFTs on 10,000 arrays? Parallelize.

**5. Ordering and side effects.** `forEach` on a parallel stream runs in **arbitrary order** (use `forEachOrdered` if you need order — which usually eliminates the benefit). And any side effect into a non-thread-safe structure is a data race:
```java
List<String> out = new ArrayList<>();
list.parallelStream().forEach(out::add);   // ArrayList is not thread-safe. Corruption or ISE.
```
Use `collect` — collectors are designed for parallel merging.

**The rule:** default to sequential. Reach for `parallel()` only when (a) the work is CPU-bound, (b) the source splits cheaply, (c) N×Q is large, and (d) **you have benchmarked it with JMH on production-like data**. Anything else is cargo cult.

### When streams *hurt*

Streams are not universally better, and mature engineers say so:

```java
// Worse than a loop: you can't break, you can't easily debug, and it allocates
int firstBadIndex = IntStream.range(0, list.size())
    .filter(i -> !valid(list.get(i)))
    .findFirst().orElse(-1);

// Clearer:
for (int i = 0; i < list.size(); i++) if (!valid(list.get(i))) return i;
return -1;
```

Streams lose when:
- You need the **index** (`IntStream.range` + `get` is a code smell)
- You need to **break with complex conditions** or return from the enclosing method
- You're mutating **multiple accumulators** (a loop is honest; a stream forces contortions)
- The lambda **throws checked exceptions** (§1.1.6)
- You need to **step through in a debugger** — stream stack traces are notoriously opaque
- **Performance is critical and the source is primitive** — a plain `for` over an `int[]` beats a boxed `Stream<Integer>` by a wide margin (use `IntStream`, not `Stream<Integer>`, when you must stream primitives)

**The taste to develop:** streams excel at *declarative transformation pipelines* — map/filter/collect. They're worse at *imperative control flow*. Use each for what it's good at, and don't let a style guide bully you into `IntStream.range`.

---

## 1.2.6 `Optional` — Use and Abuse

Brian Goetz has stated the intent plainly: **`Optional` was designed as a return type for methods that might not return a value.** That's it. Everything else is people extrapolating.

**Good:**
```java
Optional<User> findById(String id);

// consume it
findById(id).map(User::email).ifPresentOrElse(this::send, this::logMissing);
String name = findById(id).map(User::name).orElse("anonymous");
```

**Bad — fields:**
```java
class User {
    private Optional<String> middleName;   // NO
}
```
`Optional` isn't `Serializable`, adds 16 bytes per field, and adds a pointer hop on every access. Use a nullable field and return `Optional.ofNullable(middleName)` from the getter.

**Bad — parameters:**
```java
void process(String id, Optional<Config> config);   // NO
```
Now callers must write `process(id, Optional.empty())`. You've made the API *worse*. Overload instead, or accept `@Nullable`.

**Bad — collections:**
```java
Optional<List<User>> findAll();   // NO
```
Return an **empty list**. `Optional<Collection>` is two ways to say "nothing" and forces callers to handle both.

**Worst — `.get()` without checking:**
```java
User u = findById(id).get();   // NoSuchElementException — you reinvented NPE, with more steps
```
If you're sure it's present, say so with `orElseThrow()`, which is self-documenting and gives you a good message:
```java
User u = findById(id).orElseThrow(() -> new UserNotFoundException(id));
```
(`get()` is soft-deprecated in favor of `orElseThrow()` for exactly this reason.)

**Don't do this either:**
```java
if (opt.isPresent()) { doSomething(opt.get()); }   // you just wrote a null check with ceremony
opt.ifPresent(this::doSomething);                   // the point of Optional
```

---

## Practice

### Drill 1 — Build `MyHashMap` (3 days) — *the highest-value drill in Level 1*

Implement `MyHashMap<K,V>` from scratch, twice:

**A. Separate chaining** (like the JDK):
- Power-of-two table, `(n-1) & hash` indexing
- The `h ^ (h >>> 16)` spread — and a variant **without** it
- Resize at load factor 0.75, doubling, with the lo/hi split trick
- Fail-fast iterator with `modCount`

**B. Open addressing** with linear probing:
- Tombstones for deletion (and understand why naive deletion breaks probe chains)
- Why open addressing needs a *lower* load factor (~0.5) and why it's more cache-friendly

**Then benchmark with JMH** against `java.util.HashMap`:
```java
@Benchmark public void put_myMap(Blackhole bh)   { ... }
@Benchmark public void put_jdkMap(Blackhole bh)  { ... }
@Benchmark public void get_hit(Blackhole bh)     { ... }
@Benchmark public void get_miss(Blackhole bh)    { ... }
```

**The required deliverable is not the code — it's the write-up explaining every gap.** You will be slower than the JDK. Figure out *why*: missing treeification? Worse resize? No cached hash? Bounds-check elimination the JIT couldn't do on your code? Explaining the gap is the learning; the code is just how you earn the right to explain it.

**Then run the experiment that makes it click:** insert 1M keys with `hashCode() { return 42; }` into (a) your map without treeification, (b) the JDK's. Graph the times. Watch O(n) meet O(log n).

### Drill 2 — LRU two ways (1 day)
Implement it via `LinkedHashMap` (5 lines), then hand-roll `HashMap` + doubly-linked list (~80 lines). Benchmark both. Then answer in writing: why does Caffeine not use LRU? (Read the W-TinyLFU paper's intro — LRU is vulnerable to scans, where one sequential pass over cold data evicts your entire hot set.)

### Drill 3 — Streams refactoring kata (2 days)
Take 20 imperative loops. Convert each to streams. Then **convert 5 back** because the stream version is worse — and write down the rule you extracted from each reversal. Deliverable: a personal one-page "when I use streams" doc, defended with examples. This drill teaches **taste**, which is the thing that doesn't come from documentation.

### Drill 4 — Parallel stream disaster lab (half a day)
1. `parallelStream()` with a 100ms blocking call, 1000 elements. Measure. Explain why it's ~14s, not 100ms.
2. While that runs, fire an unrelated `parallelStream()` in another thread. Watch it starve. **This is the demo that makes common-pool sharing real.**
3. Same workload on virtual threads. Compare.
4. Parallelize a `LinkedList` stream vs `ArrayList` stream. Explain the gap via `Spliterator`.

---

## Self-Check

- [ ] Explain `ArrayList`'s 1.5× growth and why `HashMap` uses 2× instead
- [ ] Give the **memory layout + cache locality** argument for `ArrayList` over `LinkedList`, with rough cycle counts
- [ ] Walk `HashMap.put()` end to end from memory, including treeify and resize
- [ ] Explain `h ^ (h >>> 16)` by showing keys that collide without it
- [ ] Cite the **Poisson** rationale for `TREEIFY_THRESHOLD = 8`, and explain why it's a safety net rather than an optimization
- [ ] Explain `UNTREEIFY_THRESHOLD = 6` as hysteresis and `MIN_TREEIFY_CAPACITY = 64` as "resize is the likelier fix"
- [ ] Describe the three-tier ordering fallback for treeification and why `Comparable` keys matter
- [ ] Explain the mutable-key leak *and* rank four API designs that prevent it, structural over procedural
- [ ] Explain why CME is a best-effort **bug detector**, not a concurrency guarantee — and demo a case where it silently doesn't fire
- [ ] Give four independent reasons `parallelStream()` can be slower, including the non-local starvation failure
- [ ] Explain why `EnumMap` isn't a hash map and why `HashMap<MyEnum, V>` is a mistake

---

**Next:** [`03-generics-erasure.md`](03-generics-erasure.md) — why `new T[10]` is illegal, and what the compiler threw away to give you type safety.
