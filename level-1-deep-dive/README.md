# Level 1 Deep Dive

> The full treatment of [`../01-junior-engineer.md`](../01-junior-engineer.md). Where the outline gives you the map, these six files walk the ground: complete prose explanations, runnable code, `javap` output you can reproduce, and **written model answers to every counter-question** — not parenthetical hints.

---

## The Files

| File | Covers | The one thing it teaches |
|---|---|---|
| [`01-language-semantics.md`](01-language-semantics.md) | boxing, `Integer` cache, `equals`/`hashCode`, immutability, class init, exceptions, lambdas, string concat | The compiler emits something different from what you wrote — and the difference is where bugs live |
| [`02-collections-internals.md`](02-collections-internals.md) | `ArrayList`, `LinkedList`, `HashMap` internals, treeification, streams, `Optional` | Big-O counts operations; performance counts cycles. When the constant differs by 50×, asymptotics lose |
| [`03-generics-erasure.md`](03-generics-erasure.md) | erasure, `new T[]`, PECS, bridge methods, `@SafeVarargs`, super type tokens | Every strange generics rule is a downstream consequence of one 2004 decision |
| [`04-io-nio-serialization.md`](04-io-nio-serialization.md) | charsets, buffering, NIO.2, mmap, deserialization attacks | I/O is where your program meets the OS, and the OS charges tolls |
| [`05-jvm-basics.md`](05-jvm-basics.md) | bytecode, memory regions, escape analysis, the five OOMs, classloader leaks, stack traces | Where your objects live, and how to read the dump when they won't leave |
| [`06-tooling-practices.md`](06-tooling-practices.md) | dependency resolution, BOMs, testing, static analysis, debugging, the skeleton | Any bug a machine can find should never be found by a human |

**Read them in order.** They cross-reference forward and back, and §1.2's `hashCode` discussion assumes §1.1's contract.

---

## How to Read This

**Verify everything.** Every claim in these files is checkable on your machine in under a minute — `javap -c`, a JMH run, a heap dump. The files tell you *what* to expect; running it is what makes it yours. **That habit is the difference between someone who has read about Java and someone who knows it.**

**The counter-questions are the point.** Each section has a **Q** (what a normal interviewer asks) and a **Counter** (what a good one asks next). The first tests recall; the second tests whether you understand the mechanism. Every counter-question here has a complete written answer — but read the question, *answer it yourself out loud*, and only then read on. Reading the answer first feels like learning and isn't.

**The drills are not optional.** Building `MyHashMap` teaches you more than reading about `HashMap` ten times. Every file ends with drills sized 0.5–3 days, and every one of them produces something you can publish.

**Self-check lists are honest gates.** If you can't do an item without notes, you don't have it yet. That's fine — but don't move on and pretend.

---

## Recurring Themes

Four ideas thread through all six files. Notice them; they're the actual curriculum:

1. **Structural over procedural.** The fix for a bug class is to make the bad state unrepresentable — not to remember harder. Immutable map keys (§1.2.3), `sealed` result types (§1.1.6), Error Prone as a compile error (§1.6.3), `List.copyOf` (§1.1.4). Controls that rely on human vigilance lose, every time, under deadline. *This theme runs the entire roadmap, all the way to `07-security.md` §7.7.*

2. **Defer the strategy to the runtime.** `invokedynamic` for lambdas (§1.1.7) and `StringConcatFactory` for concatenation (§1.1.8) encode *intent* in bytecode, not *implementation* — so code compiled in 2017 got faster in 2019 without recompilation. The same philosophy explains why the JIT beats AOT on peak throughput (§1.5.1).

3. **The failure that correlates with your test data is the worst kind.** `Integer ==` works for small values and breaks on real IDs (§1.1.2). `toMap` works until a duplicate key (§1.2.5). A green suite with mocked boundaries ships a broken production (§1.6.2). Bugs that hide from tests *by construction* are the ones worth engineering against.

4. **Measure, don't guess.** Buffer size (§1.4.2), `MyHashMap` vs the JDK (§1.2), whether escape analysis fired (§1.5.2), whether `parallel()` helped (§1.2.5). Every performance claim in this roadmap comes with a benchmark or it doesn't get made.

---

## What "Done" Looks Like

You've finished Level 1 when:

- Every self-check box across all six files is checked, **without notes**
- The drills are on GitHub with READMEs that explain the *why*, not just the *what*
- The `taskd` capstone ([`../05-projects.md`](../05-projects.md)) passes its acceptance bar: **a senior engineer reads it and finds nothing about Level 1 to teach you**
- The security drills S1–S2 ([`../07-security.md`](../07-security.md) §7.1–7.2) are done — they belong here, not "later"

Then: [`../02-mid-level-engineer.md`](../02-mid-level-engineer.md).

---

## A Note on Level 1

It is tempting to skim this level. Don't.

Staff-level intuition is compressed junior-level scar tissue. The reason a principal engineer can look at a flame graph and say "that's boxing in a hot loop" is that they once spent a day finding it the hard way. The reason they design lock-free structures correctly is that they understand safe publication, which rests on `final` field semantics, which rests on knowing what immutability actually requires (§1.1.4).

**Every advanced topic in this roadmap has its roots in this level.** Escape analysis (§4.1) starts at §1.5.2. Valhalla (§4.1) is a direct answer to §1.1.1's boxing costs and §1.2.2's cache-locality problem. The JMM (§2.1) needs §1.1.4's immutability. Erasure (§1.3) is why Jackson needs `TypeReference` and why every framework's reflection loop calls `isBridge()`.

Do the work here and the rest is faster. Skip it and you'll be memorizing facts at every level above, wondering why they don't connect.
