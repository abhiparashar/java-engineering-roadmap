# 1.4 — I/O, NIO, and Serialization Basics

> **The thesis of this file:** I/O is where your program meets the operating system, and the OS charges tolls your CPU-bound intuitions don't account for. A missing buffer is a 100× slowdown. A `readObject` on untrusted bytes is remote code execution. Both come from not knowing what happens *below* the JDK.

---

## 1.4.1 The Stream Abstraction, and the Charset Trap

Java splits I/O into two hierarchies:

- **Byte streams:** `InputStream` / `OutputStream` — raw bytes. For binary data (images, protobuf, compressed files).
- **Character streams:** `Reader` / `Writer` — decoded text. For anything you'll treat as `String`.

The bridge between them is a **charset**, and it is the single most common source of "works on my machine, mojibake in production" bugs.

```java
// The bug that has shipped a million times:
new InputStreamReader(inputStream);           // uses the PLATFORM DEFAULT charset
new String(bytes);                             // same trap
Files.readAllLines(path);                      // pre-Java-18: platform default

// The fix — always specify:
new InputStreamReader(inputStream, StandardCharsets.UTF_8);
new String(bytes, StandardCharsets.UTF_8);
Files.readString(path, StandardCharsets.UTF_8);
```

**Why "always" needs saying:** before Java 18, the default charset was `file.encoding`, derived from the OS locale. Your Mac dev box was UTF-8; the Linux container was UTF-8; but a Windows CI runner was Windows-1252, and a JVM launched under a C locale was US-ASCII. The *same code* decoded the *same bytes* differently across environments. A `€` became `â‚¬` or a `?` depending on where it ran.

**JEP 400 (Java 18) finally made UTF-8 the default** for the standard APIs. But: (a) huge amounts of code still run on 8/11/17, (b) `System.out`/`System.err` and `Charset.defaultCharset()` still track the *console* encoding, not `file.encoding`, and (c) explicit-is-free. **Specify the charset every time.** It's a one-line habit that eliminates an entire class of Heisenbug. Turn on Error Prone's `DefaultCharset` check to enforce it.

---

## 1.4.2 Buffering — Why a Missing Buffer Costs 100×

### Counter-question: *Why is reading a file byte-by-byte through `FileInputStream` catastrophically slow?*

**Because each `read()` is a system call, and a system call is ~1000× more expensive than the work it does.**

```java
// CATASTROPHE: one syscall per byte
try (var in = new FileInputStream("1gb.dat")) {
    int b;
    while ((b = in.read()) != -1) process(b);   // 1 billion read() syscalls
}
```

`FileInputStream.read()` with no argument is a **native method** that traps into the kernel every call. Anatomy of that cost:

1. **Mode switch** user → kernel: save registers, switch stacks, ~100–1000+ cycles of pure overhead.
2. The kernel copies **one byte** from the page cache to your buffer.
3. **Mode switch** back.

You paid ~1000 cycles of ceremony to move 1 byte. For a 1GB file that's a **billion** syscalls — minutes of pure overhead for microseconds of actual data movement.

The fix is amortization — one syscall for many bytes:

```java
// 100× faster: one syscall per 8KB
try (var in = new BufferedInputStream(new FileInputStream("1gb.dat"))) {
    int b;
    while ((b = in.read()) != -1) process(b);   // ~128,000 syscalls, not 1 billion
}
```

`BufferedInputStream` maintains an internal `byte[]` (default 8192). Your billion `read()` calls now mostly hit the in-memory buffer; a syscall happens only when the buffer drains — once per 8KB. Same 1GB, ~8000× fewer syscalls.

**Modern reality check:** for most tasks, skip the manual loop entirely — the JDK already buffers optimally:
```java
byte[] all = Files.readAllBytes(path);          // small files; slurps in one shot
String text = Files.readString(path, UTF_8);    // small text files
try (var lines = Files.lines(path, UTF_8)) {    // large files; lazy, buffered, streaming
    lines.filter(...).forEach(...);
}
try (var in = Files.newInputStream(path)) {
    in.transferTo(out);                          // Java 9+; buffered copy, near-optimal
}
```
The manual `BufferedInputStream` loop matters mostly when you're *composing* streams (decompression, decryption, protocol parsing) where you control the pipeline.

### Counter-question: *How big should the buffer be, and how would you find out rather than guess?*

**You benchmark it — but you benchmark with a hypothesis, not blindly.** The hypothesis comes from knowing the layers:

The relevant physical constants:
- **Memory page:** 4KB (the OS's unit of memory management)
- **Disk block / filesystem block:** typically 4KB
- **L1 data cache:** ~32KB (you want the buffer to fit in cache so copies are fast)
- **L2 cache:** ~256KB–1MB

Reasoning from these: a buffer smaller than a page (say 512B) wastes syscalls; a buffer larger than L2 (say 16MB) stops helping (you've already amortized syscalls to near-zero) and starts hurting (cache eviction, more memory pressure). The **sweet spot is 8KB–64KB** — which is exactly why the JDK defaults `BufferedInputStream` to 8KB and `transferTo` uses 16KB. Those defaults aren't arbitrary; they're chosen against these constants.

Then confirm empirically with JMH, because your storage matters (NVMe vs network filesystem vs spinning disk have different profiles):

```java
@State(Scope.Benchmark)
public class BufferSizeBench {
    @Param({"512", "4096", "8192", "16384", "65536", "1048576"})
    int bufferSize;

    @Benchmark
    public long read() throws IOException {
        try (var in = new BufferedInputStream(new FileInputStream(FILE), bufferSize)) {
            long sum = 0; int b;
            while ((b = in.read()) != -1) sum += b;
            return sum;
        }
    }
}
```

You'll typically see a steep improvement from 512→4096, diminishing returns past 8192, and a flat-to-slightly-worse line past 64KB. **The graph teaches more than the number** — it shows you the amortization curve flattening exactly where the theory said it would. That's the point of the drill: not "use 8KB," but "understand *why* the curve has that shape."

---

## 1.4.3 NIO.2 — The Modern File API

`java.io.File` is legacy: methods return `boolean` with no error detail (`file.delete()` returns `false` — but *why*? permission? not found? in use? You can't tell), poor symlink handling, no metadata access. Use `java.nio.file` (NIO.2, Java 7+).

```java
Path path = Path.of("/var/log/app.log");

Files.exists(path);
Files.size(path);
Files.readAttributes(path, BasicFileAttributes.class);   // real metadata, one syscall
Files.createDirectories(path.getParent());               // mkdir -p, no-op if present

// Delete with a real exception on failure:
Files.delete(path);   // throws NoSuchFileException / DirectoryNotEmptyException / AccessDenied...
```

**Walking a tree** — lazy and safe:
```java
try (var stream = Files.walk(start)) {                   // MUST close — holds OS handles
    stream.filter(Files::isRegularFile)
          .filter(p -> p.toString().endsWith(".java"))
          .forEach(System.out::println);
}
```
`Files.walk` returns a `Stream<Path>` backed by open directory handles. **It's `Closeable` for a reason** — leak it in a loop and you'll exhaust file descriptors (`Too many open files`). Always try-with-resources it. This is a genuine production incident source.

**WatchService** — react to filesystem changes without polling:
```java
try (WatchService watcher = FileSystems.getDefault().newWatchService()) {
    dir.register(watcher, ENTRY_CREATE, ENTRY_MODIFY, ENTRY_DELETE);
    while (running) {
        WatchKey key = watcher.take();          // blocks until an event
        for (WatchEvent<?> event : key.pollEvents()) { ... }
        key.reset();                            // MUST reset or you get one event, ever
    }
}
```
It uses OS-native mechanisms (inotify on Linux, kqueue on macOS, ReadDirectoryChangesW on Windows), so it's cheap — but the semantics vary by platform (macOS historically had latency; some events coalesce). Know your target OS.

---

## 1.4.4 Memory-Mapped Files — A First Taste

```java
try (var channel = FileChannel.open(path, READ)) {
    MappedByteBuffer buffer = channel.map(READ_ONLY, 0, channel.size());
    while (buffer.hasRemaining()) process(buffer.get());
}
```

`mmap` maps the file **directly into your process's virtual address space**. Reading the buffer touches memory; the OS faults pages in from disk **on demand**, transparently. The wins:

1. **No copy into the JVM.** Normal `read()` copies: disk → kernel page cache → your `byte[]`. `mmap` lets you read straight from the page cache (**zero-copy** for the read path) — the buffer *is* a window onto kernel memory.
2. **The OS manages caching, prefetching, and eviction** — using the same page cache it uses for everything, shared across processes mapping the same file.
3. **Random access is free** — no `seek()` syscalls; just index into the buffer.

The catches (which is why it's a "first taste" here and a deep topic in §4.2):
- Mapping cost is real; for small files, plain reads win. `mmap` pays off for **large files with random access**, or files shared across processes.
- **Unmapping is not deterministic** in older JDKs — the mapping is released when the buffer is GC'd, which you can't force cleanly. On Windows this means you may not be able to delete the file until GC runs. (Panama's `Arena` fixes this properly — §4.1.)
- A page fault to a network filesystem can block unpredictably, and there's no timeout.

This is the mechanism behind Kafka's speed, Lucene's index reads, and Chronicle Queue (§3.2, §4.2). For now: know it exists, know *why* it's fast (zero-copy + OS page cache), and use it in the `grep` drill.

---

## 1.4.5 Serialization — A Security Minefield

### Counter-question: *Why is Java native serialization considered dangerous?*

**Because `readObject()` is a hidden, attacker-controlled object constructor that can execute code — and the attack needs no cooperation from your own classes.**

Recall the mechanism. Java serialization turns an object graph into bytes (`ObjectOutputStream.writeObject`) and back (`ObjectInputStream.readObject`). Deserialization **constructs objects from the byte stream** and, along the way, invokes "magic" callback methods if the class defines them: `readObject`, `readResolve`, `readExternal`, `validateObject`, plus finalizers.

**The gadget chain attack:**

1. `readObject` on untrusted bytes will **instantiate whatever classes the bytes name** — any `Serializable` class *on your classpath*, not just the type you expected.
2. Among your hundreds of transitive dependencies, some `Serializable` class has a `readObject` (or a field-setter, or a `hashCode`, or a `toString` triggered during deserialization) that does something powerful — reflection, a lookup, opening a resource.
3. An attacker **chains** these — object A's deserialization triggers B's method, which triggers C's — until the final "gadget" runs `Runtime.exec()`.

The **ysoserial** tool ships pre-built chains for common libraries (older Commons-Collections, Spring, Groovy, etc.). The attacker doesn't need a vulnerability *in your code* — just the right gadget classes on your classpath, which you probably have transitively.

**The critical, counterintuitive point:** the attack fires **during deserialization, before you get your object back and before any validation you wrote.** You cannot defend by checking the result — by the time `readObject` returns, `Runtime.exec("...")` has already run. The type you *asked* for is irrelevant; the attacker names the types.

This is not theoretical — Java deserialization has driven some of the largest breaches of the last decade (multiple Struts, WebLogic, and Jenkins RCEs). Oracle's chief architect Mark Reinhold called serialization a **"horrible mistake"** and a "gift that keeps on giving," and there is active long-term work to remove the current mechanism.

### Counter-question: *What did the JDK add to mitigate it?*

**Serialization filters (JEP 290, Java 9; JEP 415, Java 17 for context-specific filters).** An allowlist/blocklist consulted *before* each class is deserialized:

```java
// Reject everything except an explicit allowlist:
var filter = ObjectInputFilter.Config.createFilter(
    "com.myapp.dto.*;java.util.*;java.lang.*;!*");
    //  allow these packages       ; reject everything else (! = deny, * at end = default deny
ois.setObjectInputFilter(filter);
```

Or JVM-wide via `-Djdk.serialFilter=...`. The filter also caps depth, array sizes, and reference counts — defending against the *other* serialization attack, the **billion-laughs / decompression bomb** (a tiny payload that inflates into an OOM). Filters help enormously, but they're a mitigation on a fundamentally dangerous mechanism, not a cure — a maintained allowlist is a control that can drift.

### What to use instead

**Don't deserialize untrusted data with Java serialization at all.** For new designs, don't use Java serialization even for trusted data — use an explicit format:

| Format | Use for | Notes |
|---|---|---|
| **JSON (Jackson)** | APIs, config, human-debuggable data | Ubiquitous. **But:** never enable `activateDefaultTyping()` on untrusted input — it reintroduces exactly the gadget problem (§7.2). |
| **Protobuf** | Service-to-service, performance-critical | Schema-defined, compact, fast, cross-language, versioned. No code execution: it only ever produces the message types you compiled. |
| **Avro** | Kafka, data pipelines, schema evolution | Schema registry, strong compatibility rules. |

The structural reason these are safe: **they deserialize into a fixed, known set of types you defined** — the bytes select *values*, never *classes to instantiate*. Java serialization deserializes into whatever the bytes name. That difference is the whole security story: data formats describe data; Java serialization describes *programs*.

If you must implement `Serializable` (a framework requires it), Bloch's Effective Java Chapter 12 is mandatory: use `serialVersionUID`, prefer the serialization proxy pattern (Item 90), write defensive `readObject` methods, and set a filter.

---

## Practice

### Drill — Parallel `grep` with a buffering benchmark (2–3 days)

Build a tool that searches a directory tree for a regex, with a `--parallel` flag. This drill forces every concept in this file to touch real numbers.

**Part 1 — Correctness first (sequential):**
```java
try (var paths = Files.walk(root)) {           // try-with-resources — don't leak handles
    paths.filter(Files::isRegularFile)
         .forEach(p -> searchFile(p, pattern));
}

void searchFile(Path p, Pattern pattern) {
    try (var reader = Files.newBufferedReader(p, StandardCharsets.UTF_8)) {   // charset explicit
        String line; int n = 0;
        while ((line = reader.readLine()) != null) {
            n++;
            if (pattern.matcher(line).find())
                System.out.printf("%s:%d:%s%n", p, n, line);
        }
    } catch (MalformedInputException e) {
        // not UTF-8 (binary file / different encoding) — skip or report; DON'T crash the whole run
    } catch (IOException e) {
        System.err.println("skip " + p + ": " + e.getMessage());
    }
}
```

**Part 2 — Benchmark three read strategies on a 1GB file:**

1. **Unbuffered** — `FileInputStream.read()` byte-by-byte (feel the pain: this may take *minutes*; that's the lesson)
2. **Buffered** — `BufferedReader` / `BufferedInputStream`
3. **Memory-mapped** — `FileChannel.map` + scan the `MappedByteBuffer`

Measure each with JMH (or careful `System.nanoTime` with warmup). **Then vary the buffer size** (512 / 4K / 8K / 64K / 1M) and plot the curve. Predict the shape from §1.4.2 *before* you run it, then explain any surprise.

**Part 3 — Parallelism, and where it actually helps:**

The key finding you're after: **`grep` is often I/O-bound, and I/O-bound work doesn't parallelize the way CPU-bound work does.**
- Parallelize **across files** (many files → thread-per-file-ish via an executor or virtual threads), not within a file.
- On a single spinning disk, parallel reads can be *slower* (seek thrashing). On NVMe, parallelism helps because the device has internal queue depth. **On which storage did parallel win for you? Why?** — that question is the whole point.
- Where's the bottleneck — disk throughput, regex CPU, or `System.out` contention (a classic hidden serialization point: every thread fighting for the console lock)?

**Deliverable — a `BENCHMARK.md` with:**
- The buffer-size curve, with your pre-run prediction and the explanation of the shape
- Sequential vs parallel across storage types, with your bottleneck analysis
- The unbuffered number, stated in full, as a monument to what a missing buffer costs
- One paragraph: "when does memory-mapping win here, and why?"

Publishing real I/O numbers with *analysis* (not just "parallel go faster") is rare and marks you as someone who measures. That habit — hypothesis from the layer model, then confirm with a benchmark — is the entire engineering method compressed into one drill.

---

## Self-Check

- [ ] Explain why the platform-default charset causes environment-specific bugs, and why JEP 400 didn't end the need to specify it
- [ ] Explain a single unbuffered `read()` as a user↔kernel mode switch, and why that's ~1000× the cost of the byte moved
- [ ] Reason from page size / cache size to a buffer-size *hypothesis*, then say how you'd confirm it — and predict the curve's shape
- [ ] Explain why `Files.walk` must be closed and what happens if you leak it (fd exhaustion)
- [ ] Explain memory-mapping as zero-copy over the OS page cache, and name when it beats plain reads (large files, random access, cross-process sharing)
- [ ] Explain a deserialization gadget chain, and *why the attack fires before your validation runs* and needs no bug in your own code
- [ ] Explain what serialization filters (JEP 290) do and why they're a mitigation, not a cure
- [ ] Explain the structural reason Protobuf/JSON are safe: bytes select values, not classes to instantiate

---

**Next:** [`05-jvm-basics.md`](05-jvm-basics.md) — where your objects actually live, and how to read the dump when they won't leave.
