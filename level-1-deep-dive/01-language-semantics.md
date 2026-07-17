# 1.1 — The Language, Properly

> **The thesis of this file:** Java's syntax is small enough to learn in a weekend. Its *semantics* — what the compiler actually emits, what the runtime actually guarantees — take years, and almost nobody does the work. Every section below is a place where the obvious mental model is wrong in a way that ships bugs.

---

## 1.1.1 Primitives, References, and the Cost of Pretending They're the Same

### The model you need

Java has exactly two kinds of values: **primitives** (`int`, `long`, `double`, `boolean`, `char`, `byte`, `short`, `float`) and **references** (everything else). A reference is a machine word that points to an object on the heap. There is no third category.

```java
int x = 42;          // 4 bytes, lives wherever the variable lives (stack slot / register / field)
Integer y = 42;      // 8 (or 4, compressed) bytes of reference, pointing to a 16-byte heap object
```

That `Integer y = 42;` is **autoboxing** — the compiler silently rewrote it as `Integer y = Integer.valueOf(42);`. Verify with `javap`:

```java
public class Boxing {
    public static void main(String[] args) {
        Integer y = 42;
    }
}
```

```
$ javac Boxing.java && javap -c Boxing
  public static void main(java.lang.String[]);
    Code:
       0: bipush        42
       2: invokestatic  #2   // Method java/lang/Integer.valueOf:(I)Ljava/lang/Integer;
       5: astore_1
       6: return
```

There it is: `Integer.valueOf`. The compiler chose `valueOf`, **not** `new Integer(42)`, and that choice is the entire reason the next section exists.

### The cost, quantified

Autoboxing in a hot loop is one of the most common self-inflicted performance wounds in Java:

```java
// Catastrophic: allocates ~1 billion Long objects
public static long sumBoxed() {
    Long sum = 0L;                 // <-- the bug is this type
    for (long i = 0; i < 1_000_000_000L; i++) {
        sum += i;                  // unbox, add, box. Every. Single. Iteration.
    }
    return sum;
}

// Fine: zero allocation
public static long sumPrimitive() {
    long sum = 0L;
    for (long i = 0; i < 1_000_000_000L; i++) {
        sum += i;
    }
    return sum;
}
```

The first version is routinely **5–20× slower** — not because addition is slow, but because you asked the allocator and the garbage collector to participate in arithmetic. `sum += i` on a `Long` compiles to `Long.valueOf(sum.longValue() + i)`. One object per iteration.

The lesson generalizes: **boxing is a type-level decision with runtime consequences.** `Map<Integer, Integer>` for a hot counter map isn't a style choice; it's a decision to allocate. (This is why Eclipse Collections, fastutil, and Agrona exist, and ultimately why Project Valhalla exists — see `04-staff-engineer.md`.)

---

## 1.1.2 The Integer Cache — Why `==` Lies

### The behavior

```java
Integer a = 127, b = 127;
System.out.println(a == b);   // true

Integer c = 128, d = 128;
System.out.println(c == d);   // false
```

This is the single most famous Java gotcha, and most engineers can recite the behavior while completely missing the point.

### The mechanism

`Integer.valueOf` is specified to cache boxed values in `[-128, 127]`:

```java
// java.lang.Integer (paraphrased from the JDK source)
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);
}
```

Inside `[-128, 127]` you get **the same object** back every time, so reference equality accidentally works. Outside it, you get a fresh object, and `==` compares two different addresses → `false`.

The JLS actually **requires** this caching (§5.1.7) for `boolean`, `byte`, `char` in `[0,127]`, `short` and `int` in `[-128,127]`. It's not an implementation quirk you can wish away — it's mandated, precisely so that the behavior is at least *consistently* surprising across JVMs.

### Counter-question: *Could the JVM legally cache a larger range? How would you configure it?*

**Yes** — the JLS specifies a *minimum* cache range, not a maximum. The spec explicitly permits implementations to cache more values, and HotSpot does, via a tunable upper bound:

```
java -XX:AutoBoxCacheMax=1000 MyApp
```

Now `Integer c = 128, d = 128; c == d` is `true`. **Read that again.** The correctness of `==` on boxed integers depends on a JVM flag. Someone can change your program's behavior from the command line without touching your code.

Note the asymmetry: only the **upper** bound is configurable. The low end stays at -128 (`IntegerCache` reads the property for `high` only, and the array is sized from a fixed `low`). And this applies only to `Integer` — there's no `AutoBoxCacheMax` for `Long`, whose cache is hardcoded at `[-128, 127]`.

### The real lesson

The correct takeaway is **not** "remember the -128..127 range." That's trivia. The takeaway is:

> **`==` on boxed types is never correct, and the fact that it sometimes works is worse than if it never worked.**

If it always failed, you'd learn in five minutes. Because it works for small values, it passes your tests (which use small values) and fails in production (which has real IDs). This is the *worst possible failure mode* for a bug: correlated with test data.

The structural fix is not vigilance — it's tooling. Error Prone catches this at compile time:

```java
Integer a = getUserId();
Integer b = getOtherId();
if (a == b) { ... }
// error: [ReferenceEquality] Comparison using reference equality instead of value equality
```

Turn it on (see `06-tooling-practices.md`). Any bug class that can be caught by a compiler plugin should never be caught by a human.

---

## 1.1.3 The `equals`/`hashCode` Contract

### The contract, precisely

From `Object`'s Javadoc, `equals` must be:

- **Reflexive:** `x.equals(x)` is `true`
- **Symmetric:** `x.equals(y) == y.equals(x)`
- **Transitive:** `x.equals(y) && y.equals(z)` ⟹ `x.equals(z)`
- **Consistent:** repeated calls return the same result if nothing changed
- **Non-null:** `x.equals(null)` is `false`

And `hashCode`:

- **Consistent** with itself across calls
- **If `x.equals(y)` then `x.hashCode() == y.hashCode()`** ← the one that matters
- The converse is *not* required: unequal objects may share a hash code (a **collision**)

### Counter-question: *`hashCode()` returns a constant 42 — is the contract satisfied? What breaks?*

**The contract is fully satisfied.** This is a legal implementation:

```java
@Override public int hashCode() { return 42; }
```

Equal objects have equal hash codes (all of them do — trivially). Nothing in the contract requires distribution. This is the correct answer, and it's why the question is good: it separates people who memorized "you must override both" from people who know *why*.

**What breaks is performance, not correctness.** Every key lands in the same `HashMap` bucket. The bucket becomes a linked list, and `get`/`put` degrade from O(1) to **O(n)** — you've built a linked list with extra steps.

The nuance that earns the follow-up: **since Java 8, it's not quite O(n).** When a bin exceeds `TREEIFY_THRESHOLD = 8` entries *and* the table capacity is at least `MIN_TREEIFY_CAPACITY = 64`, `HashMap` converts that bin from a linked list into a **red-black tree**, giving **O(log n)**. So a constant hash code degrades you to O(log n), not O(n) — assuming your keys are `Comparable`.

If they're not `Comparable`, `HashMap` falls back to comparing `System.identityHashCode` to impose a total order for the tree, which still works but is arbitrary. (See `02-collections-internals.md` for the full treeification walkthrough.)

Note *why* treeification exists: it was a **security fix** as much as a performance one. Hash-collision DoS attacks (submit 10,000 form fields whose names all hash to the same bucket → O(n²) parsing → CPU exhaustion) were a real vulnerability class around 2011. Treeification caps the damage at O(n log n). Security shows up in the strangest places — see `07-security.md`.

### Writing them correctly

```java
public final class Money {
    private final long amountMinor;   // never use double for money
    private final Currency currency;

    public Money(long amountMinor, Currency currency) {
        this.amountMinor = amountMinor;
        this.currency = Objects.requireNonNull(currency, "currency");
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;                  // cheap fast path
        if (!(o instanceof Money other)) return false; // pattern matching, Java 16+
        return amountMinor == other.amountMinor
            && currency.equals(other.currency);
    }

    @Override
    public int hashCode() {
        return Objects.hash(amountMinor, currency);
    }
}
```

Three things to notice:

1. **`instanceof` handles null for free.** `null instanceof Money` is `false`, so you never need an explicit null check.
2. **`Objects.hash(...)` is convenient but allocates** — it builds a varargs array and autoboxes every primitive. In a hot path, hand-roll it:
   ```java
   @Override public int hashCode() {
       int result = Long.hashCode(amountMinor);
       result = 31 * result + currency.hashCode();
       return result;
   }
   ```
   Why 31? It's odd (so multiplication doesn't lose bits to shifting), prime (historically believed to spread better), and `31 * i` compiles to `(i << 5) - i` — a shift and a subtract. It's tradition backed by adequate math, not magic.
3. **A `record` gives you both for free** — and correctly:
   ```java
   public record Money(long amountMinor, Currency currency) { }
   ```
   Use records for value types. But know what they generate, because you'll debug it.

### The inheritance trap (Bloch, Item 10)

> **There is no way to extend an instantiable class and add a value component while preserving the `equals` contract.**

This isn't a style guideline. It's a proof. Watch:

```java
public class Point {
    private final int x, y;
    public Point(int x, int y) { this.x = x; this.y = y; }

    @Override public boolean equals(Object o) {
        if (!(o instanceof Point p)) return false;
        return p.x == x && p.y == y;
    }
}

public class ColorPoint extends Point {
    private final Color color;
    public ColorPoint(int x, int y, Color color) { super(x, y); this.color = color; }

    @Override public boolean equals(Object o) {
        if (!(o instanceof ColorPoint cp)) return false;
        return super.equals(o) && cp.color == color;
    }
}
```

Now:

```java
Point p = new Point(1, 2);
ColorPoint cp = new ColorPoint(1, 2, Color.RED);

p.equals(cp);   // true  — Point.equals only looks at x,y
cp.equals(p);   // false — p is not a ColorPoint
```

**Symmetry violated.** Try to fix it by making `ColorPoint.equals` ignore color when compared to a plain `Point`:

```java
@Override public boolean equals(Object o) {
    if (!(o instanceof Point)) return false;
    if (!(o instanceof ColorPoint)) return o.equals(this);  // blind comparison
    return super.equals(o) && ((ColorPoint) o).color == color;
}
```

Symmetric now — but **transitivity dies**:

```java
ColorPoint red  = new ColorPoint(1, 2, Color.RED);
Point      mid  = new Point(1, 2);
ColorPoint blue = new ColorPoint(1, 2, Color.BLUE);

red.equals(mid);   // true
mid.equals(blue);  // true
red.equals(blue);  // false  ← transitivity violated
```

(It can also infinitely recurse if a sibling class plays the same trick.)

The `getClass()` approach fixes symmetry and transitivity but **violates Liskov substitution** — a `ColorPoint` is no longer usable everywhere a `Point` is, because it can never equal one. That's often an acceptable trade, but be honest that you made it.

**The real answer: favor composition.**

```java
public final class ColorPoint {
    private final Point point;
    private final Color color;

    public Point asPoint() { return point; }
    // equals/hashCode over (point, color) — no inheritance, no paradox
}
```

Or make the class `final` (or use a `record`, which is implicitly final) and sidestep the whole problem. Notice this is a recurring theme of the roadmap: **the fix for a whole bug class is usually structural, not procedural.**

---

## 1.1.4 Immutability — Harder Than `final`

### Counter-question: *All fields are `final`, one is a `List<Date>`. Immutable?*

**No. Two independent leaks, and a third lurking.**

```java
public final class Schedule {
    private final List<Date> dates;   // final! but useless
    public Schedule(List<Date> dates) { this.dates = dates; }
    public List<Date> getDates() { return dates; }
}
```

**Leak 1 — the constructor captures a live reference:**
```java
List<Date> input = new ArrayList<>(List.of(new Date()));
Schedule s = new Schedule(input);
input.add(new Date());          // mutated the "immutable" Schedule from outside
```

**Leak 2 — the getter hands out a live reference:**
```java
s.getDates().clear();           // same thing, through the front door
```

**Leak 3 — the elements themselves are mutable:**
```java
s.getDates().get(0).setTime(0); // even a defensive copy of the LIST doesn't save you,
                                // because Date is mutable
```

`final` means **the reference cannot be reassigned**. It says exactly nothing about the object it points at. This distinction is where most "immutable" classes die.

### Doing it properly

```java
public final class Schedule {
    private final List<Instant> dates;   // Instant is immutable — Date is not

    public Schedule(List<Instant> dates) {
        this.dates = List.copyOf(dates);  // defensive copy, unmodifiable, null-hostile
    }

    public List<Instant> getDates() {
        return dates;                      // safe: List.copyOf result is unmodifiable
    }
}
```

Four decisions worth naming:

1. **`List.copyOf`** (Java 10+) copies *and* returns an unmodifiable view. `Collections.unmodifiableList(dates)` would be a **view over the caller's list** — they can still mutate it through their reference. That's a genuinely common bug.
2. **`Instant`, not `Date`.** `java.util.Date` is mutable, badly designed, and effectively deprecated. Use `java.time` (`Instant`, `LocalDate`, `ZonedDateTime`) — all immutable by design.
3. **The getter needs no copy** because the field is already unmodifiable. If the field were a plain `ArrayList`, the getter would need `List.copyOf` on every call — an allocation per read.
4. **The class is `final`** so a subclass can't add mutable state or override behavior.

### Counter-question: *Do records make you safe?*

**No — and this is a trap people walk into constantly.**

```java
public record Schedule(List<Instant> dates) { }

List<Instant> input = new ArrayList<>();
Schedule s = new Schedule(input);
input.add(Instant.now());        // mutated it. The record is fully mutable in practice.
```

A record gives you: final fields, a canonical constructor, `equals`/`hashCode`/`toString`. It gives you **shallow immutability only**. It does not copy anything.

The fix is a **compact constructor**:

```java
public record Schedule(List<Instant> dates) {
    public Schedule {
        dates = List.copyOf(dates);   // reassigning the parameter; the field gets the copy
    }
}
```

Note the syntax: no parameter list, no `this.dates =`. You mutate the *parameter*, and the implicit assignment at the end picks it up. This is also where validation belongs:

```java
public record Money(long amountMinor, Currency currency) {
    public Money {
        Objects.requireNonNull(currency);
        if (amountMinor < 0) throw new IllegalArgumentException("negative: " + amountMinor);
    }
}
```

### Why `String` is immutable

Worth knowing as a design case study, not trivia. Four reasons, in rough order of importance:

1. **The string pool.** String literals are interned and shared across the whole JVM. If strings were mutable, one class mutating `"hello"` would corrupt every other class using that literal. Sharing *requires* immutability.
2. **Security.** `String` is the universal parameter for file paths, URLs, class names, SQL, credentials. If mutable, a classic TOCTOU appears: check `path` for traversal → attacker's other thread mutates it → open. Immutability makes check-then-use safe.
3. **Thread safety for free.** Immutable objects can be shared across threads with no synchronization and no publication concerns (see the `final` field semantics in `02-mid-level-engineer.md`).
4. **Hash caching.** `String` caches its hash code in a field. Only valid because the contents can't change — and it's why `String` is such a good `HashMap` key.

`String` immutability is the reason `String.substring` was able to share the backing array pre-Java-7 (and the reason that "optimization" caused memory leaks and was removed — a 10-char substring retaining a 10MB char array).

---

## 1.1.5 Class Initialization — When Does Static Code Run?

### The five triggers (JLS §12.4.1)

A class is initialized (its `static` initializers and `static` field initializers run) on **first** occurrence of:

1. An instance is created (`new`)
2. A static **method** is invoked
3. A static **field** is assigned
4. A static **field** is *used* — **unless it's a compile-time constant**
5. It's a top-level class and an assert lexically nested within it executes

Plus: initializing a class first initializes its **superclass** (but *not* its interfaces, unless the interface declares default methods).

**Loading ≠ Linking ≠ Initialization.** A class can be loaded and linked long before it's initialized. `Class.forName("X")` initializes by default; `Class.forName("X", false, loader)` does not. This distinction is exactly why JDBC's old `Class.forName("com.mysql.jdbc.Driver")` incantation worked — it forced initialization, and the driver's static block registered itself with `DriverManager`.

### Counter-question: *Does `MyClass.CONSTANT` trigger initialization? Does `new MyClass[10]`?*

**Neither. Both are "no," for completely different reasons.**

**Case 1 — compile-time constants are inlined and the class disappears:**

```java
public class Config {
    public static final int MAX = 100;              // compile-time constant
    static { System.out.println("Config initialized!"); }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Config.MAX);             // prints 100
    }
}
```

Output is just `100`. **"Config initialized!" never prints.** The compiler performed **constant folding**: `Config.MAX` is a `static final` initialized with a *constant expression* of primitive or `String` type, so it qualifies as a **compile-time constant** (JLS §4.12.4). Its value is baked directly into `Main`'s bytecode:

```
$ javap -c Main
       3: bipush        100        // <-- the literal 100. No reference to Config at all.
       5: invokevirtual #3  // println
```

There is no reference to `Config` in `Main.class`. You could **delete `Config.class`** and `Main` still runs.

This has a nasty real-world consequence: **constants are copied at compile time, not read at runtime.** Change `MAX` to 200 in a library, ship the new jar, don't recompile the consumer → the consumer still uses 100. Silent version skew. This is why constants in public APIs are a compatibility hazard.

Break the folding by making it non-constant:

```java
public static final int MAX = Integer.parseInt("100");  // NOT a compile-time constant
```

Now the value must be read at runtime → `getstatic` → **class initialization triggers** → "Config initialized!" prints.

**Case 2 — array creation creates a different class:**

```java
public class Main {
    public static void main(String[] args) {
        MyClass[] arr = new MyClass[10];   // "MyClass initialized!" does NOT print
        MyClass x = new MyClass();          // NOW it prints
    }
}
```

`new MyClass[10]` doesn't create any `MyClass` instances — it creates one array object with 10 null slots. The class being instantiated is `[LMyClass;` — the **array class**, a distinct runtime class synthesized by the JVM. Array classes have no static initializers.

```
$ javap -c Main
       0: bipush        10
       2: anewarray     #2   // class MyClass   <-- creates the array, not the element
```

`anewarray` requires `MyClass` to be *resolved* (loaded and linked) — but resolution is not initialization.

### Why this matters beyond trivia

The **holder idiom** for lazy singletons is built entirely on these rules:

```java
public class Singleton {
    private Singleton() {}

    private static class Holder {
        static final Singleton INSTANCE = new Singleton();  // not a compile-time constant
    }

    public static Singleton getInstance() {
        return Holder.INSTANCE;   // FIRST call triggers Holder's initialization, right here
    }
}
```

`Holder` isn't initialized when `Singleton` is loaded — only when `getInstance()` first touches `Holder.INSTANCE`. And the JVM **guarantees class initialization is thread-safe**: the JVM takes a per-class lock, so exactly one thread runs the initializer while others block. You get lazy, thread-safe, zero-synchronization-cost singleton initialization *for free from the classloader*, with no `volatile` and no double-checked locking.

This is why the holder idiom beats double-checked locking: **it delegates the hard part to a mechanism that was already correct.** (See §2.1 in `02-mid-level-engineer.md` for why DCL was broken.)

### Static initialization order — the footgun

Static initializers and static field initializers run **in textual order**. This compiles and prints `0`:

```java
public class Broken {
    static int a = compute();      // runs first: reads b, which is still 0
    static int b = 10;

    static int compute() { return b; }   // b is 0 here!

    public static void main(String[] args) {
        System.out.println(a);   // 0, not 10
    }
}
```

No warning, no error. Static state read before assignment yields the type's default. Now imagine this across a class hierarchy with circular static dependencies between two classes — you get initialization order that depends on which class was touched first. This is a real source of "works on my machine" bugs, and it's a strong argument for keeping static state minimal (which is a strong argument for dependency injection — see §2.5).

**If a static initializer throws**, the class is marked *erroneous* permanently. The first thread sees `ExceptionInInitializerError`; **every subsequent access gets `NoClassDefFoundError`** — with no useful message. This is a top cause of confusing production errors: the real exception happened once, at startup, and every log line afterward shows a misleading `NoClassDefFoundError`. (See `05-jvm-basics.md`.)

---

## 1.1.6 Exceptions — Design, Not Decoration

### The taxonomy

```
Throwable
├── Error                    — JVM is broken. Don't catch. (OutOfMemoryError, StackOverflowError)
└── Exception
    ├── RuntimeException     — UNCHECKED. Programming errors, unrecoverable conditions.
    └── everything else      — CHECKED. Compiler forces you to handle or declare.
```

Bloch's rule: **use checked exceptions for recoverable conditions, unchecked for programming errors.** The test isn't "is this bad?" — it's *"can a reasonable caller do something meaningful about it?"*

`IllegalArgumentException` is unchecked because passing a bad argument is a **bug**, and the caller can't recover — they can only be fixed. `FileNotFoundException` was made checked because a caller genuinely might prompt for a different path.

### Counter-question: *Why did Spring and Hibernate move to unchecked?*

Four converging reasons:

**1. Checked exceptions don't compose with lambdas.** This is fatal in modern Java:

```java
// Doesn't compile: Function.apply doesn't declare any checked exception
list.stream().map(f -> Files.readString(f)).toList();

// You're forced into this noise:
list.stream().map(f -> {
    try { return Files.readString(f); }
    catch (IOException e) { throw new UncheckedIOException(e); }
}).toList();
```

Every functional interface in `java.util.function` is checked-exception-hostile. When Java 8 shipped, checked exceptions became actively incompatible with the language's own new idioms. The JDK conceded this by adding `UncheckedIOException` — an admission that `IOException` being checked was a mistake.

**2. They leak implementation details through abstraction layers.** If `UserRepository.findById` throws `SQLException`, the interface has permanently declared "I am backed by JDBC." Swap to Mongo and every caller's signature breaks. Spring's `DataAccessException` hierarchy exists precisely to translate vendor-specific `SQLException`s into an unchecked, technology-neutral hierarchy.

**3. They're not actually versionable.** Adding a checked exception to a method is a **binary- and source-breaking change** for every caller. So library authors either never add one, or wrap everything in a broad type — at which point the type carries no information.

**4. In practice, they produce `catch (Exception e) {}`.** The empirical outcome of forcing developers to handle what they can't handle is that they silence it. A checked exception that gets swallowed is strictly worse than an unchecked one that propagates to a top-level handler and gets logged. **A control that people route around doesn't exist** — the same principle that governs security controls (`07-security.md`).

### Counter-question: *What did the designers get right that we lost?*

This is the half that most engineers can't answer, and it's the more interesting half. **Checked exceptions encode failure modes in the type system.** That's a genuinely valuable idea, and the industry's wholesale rejection threw it away rather than fixing it.

What was right:
- **Failure is part of a method's contract.** `readFile` *can* fail. That's not an edge case; it's the API's semantics. Making it invisible in the signature is a real loss of information.
- **The compiler as a checklist.** You cannot forget to consider `IOException`. Compare with Go's `if err != nil` — same idea, enforced by convention and linters instead of the compiler.
- **Documentation that can't rot.** A `throws` clause is machine-checked. Javadoc `@throws` for an unchecked exception is a comment, and comments lie.

What was wrong was the **execution**, not the idea:
- No way to be generic over exceptions (no `<throws E>`), so they can't pass through higher-order functions.
- No `Result<T, E>`-style value alternative, so the only choice was "in the signature or invisible."
- The JDK made bad calls about *which* exceptions were checked (`IOException` on `close()` — what are you going to do about it?).

**The modern synthesis** — and the answer that marks someone who's thought about this rather than absorbed a slogan — is to encode *expected* failures as **return values**, and reserve exceptions for the genuinely exceptional:

```java
// Expected failure: not exceptional. Model it in the type.
sealed interface ParseResult {
    record Success(Config config) implements ParseResult {}
    record Failure(String reason, int line) implements ParseResult {}
}

ParseResult parse(String input);   // the caller cannot ignore the failure case
```

With `sealed` interfaces + records + pattern-matching `switch` (Java 21), Java finally has the tools that checked exceptions were reaching for in 1995:

```java
switch (parse(input)) {
    case Success(var config) -> use(config);
    case Failure(var reason, var line) -> log.warn("line {}: {}", line, reason);
    // compiler enforces exhaustiveness — you cannot forget the failure case
}
```

That's the honest answer: the *goal* of checked exceptions was right; the *mechanism* was wrong; and the language took 25 years to build a better one.

### try-with-resources and suppressed exceptions

```java
try (var conn = dataSource.getConnection();
     var stmt = conn.prepareStatement(SQL)) {
    return stmt.executeQuery();
}   // closed in REVERSE order: stmt, then conn — always, even on exception
```

The subtlety worth knowing: **what if both the body and `close()` throw?**

Pre-try-with-resources, the manual `finally` idiom silently *lost* the original exception, because the exception from `close()` in the `finally` block replaced it. You'd debug a "connection close failed" while the real bug — the SQL error — vanished. This was one of the most pernicious bugs in old Java code.

try-with-resources fixes it: the **body's exception wins**, and the `close()` exception is attached as **suppressed**:

```java
try (var r = new FlakyResource()) {
    throw new RuntimeException("body failed");     // this one propagates
}   // close() throws too — attached as suppressed

// catch:
catch (Exception e) {
    System.out.println(e.getMessage());                          // "body failed"
    for (Throwable s : e.getSuppressed()) {
        System.out.println("suppressed: " + s.getMessage());     // "close failed"
    }
}
```

**Read `getSuppressed()` in your logging.** Most logging frameworks print it by default in the stack trace (`Suppressed: ...`), but hand-rolled error handlers routinely drop it — and then you're debugging blind.

### Wrap vs rethrow

- **Wrap** when crossing an abstraction boundary. `SQLException` → `UserNotFoundException`. **Always chain the cause:** `new UserNotFoundException("id=" + id, e)`. An unchained wrap destroys the stack trace and is a fireable offense in a code review.
- **Rethrow** when you're adding nothing. `catch (X e) { log.error("...", e); throw e; }` is an anti-pattern: you've now logged it here *and* it'll be logged again by the top-level handler. Duplicate stack traces in logs make incidents harder. **Log it once, at the boundary where you handle it.**
- **Never** `catch (Exception e) {}`. If you truly must swallow, comment *why*, and log at debug.
- **Never catch `Throwable`/`Error`** unless you're a framework's top-level loop. Catching `OutOfMemoryError` and continuing means running in an undefined state.

---

## 1.1.7 Lambdas — What Actually Gets Compiled

### Counter-question: *Is a lambda an anonymous inner class under the hood?*

**No, and the difference is architectural.** This is the highest-signal question in this section, because the answer reveals whether someone has ever looked at bytecode.

An **anonymous inner class** generates a real class file at compile time:

```java
Runnable r = new Runnable() { public void run() { System.out.println("hi"); } };
```
```
$ javac Anon.java && ls
Anon.class    Anon$1.class      <-- a whole extra class file, eagerly generated
```

A **lambda** generates nothing:

```java
Runnable r = () -> System.out.println("hi");
```
```
$ javac Lambda.java && ls
Lambda.class                     <-- that's it
```

Where did it go? `javap -c -p`:

```
       0: invokedynamic #2,  0     // InvokeDynamic #0:run:()Ljava/lang/Runnable;
       5: astore_1

  private static void lambda$main$0();     <-- the body became a private static method
    Code:
       0: getstatic     #3   // System.out
       3: ldc           #4   // "hi"
       5: invokevirtual #5   // println
```

Two pieces:
1. The lambda **body** became a plain `private static` method — `lambda$main$0()`.
2. The lambda **creation** became an `invokedynamic` instruction.

`invokedynamic` is a call site that is **unbound at compile time**. On first execution, the JVM calls a **bootstrap method** — here, `LambdaMetafactory.metafactory()` — which *spins a class at runtime* implementing `Runnable` and delegating to `lambda$main$0`. The call site is then **linked permanently** to that implementation; subsequent executions are a direct call with no overhead.

### Why this matters

**1. Startup and footprint.** N lambdas = 0 class files on disk. N anonymous classes = N class files that must each be loaded, verified, and linked at startup. In a Spring app with thousands of lambdas, this is measurable — it's why lambda-heavy code loads fewer classes than the equivalent anonymous-class code.

There's a counterweight: `LambdaMetafactory` itself must warm up (the first lambda in a JVM pays for bootstrapping the machinery, several ms). So lambdas trade *eager, distributed* cost for *lazy, concentrated* cost. This tension is exactly why GraalVM Native Image and Project Leyden care so much about `invokedynamic` — a closed-world AOT compiler must resolve those call sites at build time (see §4.1).

**2. Non-capturing lambdas are singletons.**
```java
Runnable a = () -> System.out.println("hi");
Runnable b = () -> System.out.println("hi");
System.out.println(a == b);   // often TRUE — same linked call site, cached instance
```
A lambda that captures nothing has no per-instance state, so the metafactory can return the *same* instance forever. An anonymous class allocates a new object every time. In a hot loop, `list.forEach(x -> count++)`... well, that doesn't compile — but `list.forEach(System.out::println)` allocates **zero** objects, while the anonymous-class version allocates one per call.

Capturing lambdas *do* allocate (they need somewhere to put the captured values) — though escape analysis often eliminates it (see §2.4).

**3. `this` means different things.** Inside an anonymous class, `this` is the anonymous instance. Inside a lambda, `this` is the **enclosing** instance — because the lambda body is just a method on the enclosing class. This bites people porting anonymous classes to lambdas.

**4. The strategy was deliberate.** Brian Goetz's design goal was to *avoid committing to a representation*. By deferring to `invokedynamic`, the JVM is free to change how lambdas are implemented — and Valhalla may make them cheaper still — without recompiling a single class file. It's a genuinely good piece of API design: **the bytecode encodes intent, not implementation.**

### Capture rules — "effectively final"

```java
int count = 0;
list.forEach(x -> count++);   // COMPILE ERROR: local variables referenced from a lambda
                              // must be final or effectively final
```

**Why?** Because a lambda captures **by value**, not by reference. The value is copied into the generated instance. If `count` could change afterward, which value should the lambda see — and what happens when the enclosing method returns and the stack frame is gone? Java's answer is to forbid the ambiguity outright.

Note the asymmetry that trips everyone up:
```java
int[] count = {0};
list.forEach(x -> count[0]++);   // COMPILES FINE
```
The *reference* `count` never changes — only the array's contents. Effectively final is about the **variable**, not the object. This is legal but a smell: if you're doing it for accumulation, you want `stream().count()` or a `Collector`; if you're doing it across threads, you want an `AtomicInteger` and you have bigger problems (§2.1).

**The deeper reason** is thread safety by construction. Lambdas are frequently handed to other threads. If they captured mutable locals by reference, every lambda would be a data race. "Effectively final" makes lambda capture **safe by default** — a language design choice that eliminates a bug class rather than documenting it. Same theme, again.

---

## 1.1.8 String Concatenation — Two Eras

### Counter-question: *How does `"a" + "b" + c` compile on Java 8 vs Java 9+?*

**First, a trick within the trick:** `"a" + "b"` is folded at compile time into `"ab"`. Both operands are compile-time constants, so no runtime work happens at all. The real question is what happens with `c`.

**Java 8 and earlier — `StringBuilder` chains:**

```java
String s = "a" + "b" + c;
```
```
       0: new           #2   // class java/lang/StringBuilder
       3: dup
       4: invokespecial #3   // StringBuilder."<init>"
       7: ldc           #4   // String ab          <-- already folded
       9: invokevirtual #5   // StringBuilder.append:(Ljava/lang/String;)
      12: aload_1            // c
      13: invokevirtual #5   // StringBuilder.append
      16: invokevirtual #6   // StringBuilder.toString
```

The compiler desugars to `new StringBuilder().append("ab").append(c).toString()`. Allocations: a `StringBuilder`, its internal `char[]` (possibly resized), and the final `String` (with another array copy).

**Java 9+ — `invokedynamic` + `StringConcatFactory` (JEP 280):**

```
       0: ldc           #7   // String ab
       2: aload_1            // c
       3: invokedynamic #8,  0  // makeConcatWithConstants:(Ljava/lang/String;)Ljava/lang/String;
```

**One instruction.** The bytecode now expresses *intent* ("concatenate these") rather than *strategy* ("build a StringBuilder"). At runtime, `StringConcatFactory` bootstraps a `MethodHandle` chain that — in the default strategy — computes the exact final length, allocates the byte array **once**, and fills it. No `StringBuilder`, no resize, no double copy.

Same design philosophy as lambdas: **defer the strategy to the runtime, so it can improve without recompilation.** Java 9's strategy already beat Java 8's; Java 11+ improved it again; code compiled in 2017 got faster for free. That's the payoff of not baking strategy into bytecode.

### Counter-question: *So when would you still hand-roll a `StringBuilder`?*

**Loops.** The optimization is per-expression, and a loop is N expressions:

```java
// O(n²) — DISASTER
String result = "";
for (String s : items) {
    result += s;      // each += is a full concat: allocates a NEW string of the full length
}
```

Each iteration copies everything accumulated so far. For 10,000 items averaging 10 chars, that's ~500 million character copies. This is genuinely the most common performance bug in beginner Java, and neither `StringBuilder` desugaring nor `StringConcatFactory` saves you — both make each *individual* concat fast; neither can see across iterations.

```java
// O(n) — correct
StringBuilder sb = new StringBuilder();
for (String s : items) sb.append(s);
String result = sb.toString();

// Better still, if you're just joining:
String result = String.join("", items);
String csv    = items.stream().collect(Collectors.joining(", ", "[", "]"));
```

**Rules:**
- Straight-line concat of a few values → **just use `+`**. It's clearer and, on Java 9+, optimal. Rewriting `a + b + c` as a `StringBuilder` is a pessimization *and* uglier.
- Concat **in a loop** → `StringBuilder` (and pre-size it: `new StringBuilder(expectedLength)` avoids resizes).
- Joining a collection → `String.join` / `Collectors.joining`.
- **Logging** → never concat. `log.debug("user {} did {}", id, action)` defers formatting; `log.debug("user " + id)` builds the string even when debug is disabled. In a hot path that's pure waste — and, as Log4Shell taught us, what a logging framework does with your string is not always what you expect (§7.2).

---

## Practice: Making This Stick

### Drill 1 — `Money`, then break it (1 day)
Implement `Money` with `equals`/`hashCode`. Then write property-based tests with **jqwik** that *prove* the contract:

```java
@Property
void equalsIsSymmetric(@ForAll("monies") Money a, @ForAll("monies") Money b) {
    assertThat(a.equals(b)).isEqualTo(b.equals(a));
}

@Property
void equalsIsTransitive(@ForAll("monies") Money a, @ForAll("monies") Money b, @ForAll("monies") Money c) {
    assumeThat(a.equals(b) && b.equals(c)).isTrue();
    assertThat(a.equals(c)).isTrue();
}

@Property
void hashCodeConsistentWithEquals(@ForAll("monies") Money a, @ForAll("monies") Money b) {
    if (a.equals(b)) assertThat(a.hashCode()).isEqualTo(b.hashCode());
}
```

Then add `TaxedMoney extends Money` with an extra field, and **watch `equalsIsSymmetric` fail**. Seeing a property test find the Bloch Item 10 violation *automatically* is the moment the theory becomes yours. Write up which property broke and why.

### Drill 2 — Bytecode archaeology (half a day)
For each of these, predict the bytecode, then check with `javap -c -p`:
- A lambda vs the equivalent anonymous class (count the class files)
- `"a" + "b" + c` on `--release 8` vs `--release 21` (use `javac --release`)
- A compile-time constant vs `Integer.parseInt("100")`
- `new MyClass[10]` vs `new MyClass()`

Being wrong here is the point. Write down every place your prediction missed.

### Drill 3 — The initialization order lab (half a day)
Build a small class hierarchy with static initializers that print, plus a circular static dependency between two classes. Predict the output order, then run it. Then make one static initializer throw, and observe:
- the first access → `ExceptionInInitializerError`
- every subsequent access → `NoClassDefFoundError` with a useless message

This is a production incident you will one day debug at 2am. Debug it now instead.

### Drill 4 — Exception design kata (1 day)
Design the exception hierarchy for a file-sync tool: network failures, merge conflicts, permission denials, disk-full, corrupt local state. For each, write down:
- checked or unchecked, and the *one-sentence* justification ("can a reasonable caller do something meaningful?")
- what it wraps, and what it exposes
- whether it should instead be a `sealed` result type

Then implement the `sealed interface SyncResult` alternative for at least one of them and compare the call-site ergonomics. **This is the drill that teaches judgment rather than facts.**

---

## Self-Check

You've got 1.1 when you can, without notes:

- [ ] Explain why `==` on `Integer` is a JVM-flag-dependent behavior, and why that makes it *worse* than simply broken
- [ ] Prove that no subclass can add a value component and preserve the `equals` contract — with the actual counterexample
- [ ] Explain why a constant hash code is contract-compliant, and why treeification makes it O(log n) *and* was a security fix
- [ ] Name three ways an "all-final-fields" class leaks mutability, and fix a record's shallow immutability with a compact constructor
- [ ] Explain why `Config.MAX` doesn't initialize `Config`, and why that causes silent version skew across jars
- [ ] Explain the holder idiom by reference to JLS §12.4.1 and the JVM's per-class initialization lock
- [ ] Argue *both* sides of checked exceptions — including what the designers got right — and show the `sealed`+`switch` synthesis
- [ ] Explain `invokedynamic`/`LambdaMetafactory`, and why non-capturing lambdas can be singletons
- [ ] Explain why `StringConcatFactory` made old bytecode faster, and why it doesn't save you in a loop

If any of these is fuzzy, the answer isn't to re-read — it's to **run the code and look at the bytecode.** Every claim in this file is verifiable on your machine in under a minute. Verify them. That habit *is* the difference.

---

**Next:** [`02-collections-internals.md`](02-collections-internals.md) — where the `hashCode` contract meets the data structure that actually enforces it.
