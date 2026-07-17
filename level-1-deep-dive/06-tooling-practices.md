# 1.6 — Professional Tooling & Practices

> **The thesis of this file:** the gap between a hobbyist and a professional isn't language knowledge — it's the machinery around the code. Reproducible builds, tests that catch real bugs, static analysis that makes bug classes impossible, and the discipline to treat warnings as errors. This file ends with the skeleton you clone for every project in this roadmap.

---

## 1.6.1 Dependency Management — Where Builds Actually Break

### Counter-question: *Two transitive dependencies bring different versions of Jackson. What happens?*

**Exactly one version ends up on the classpath. Which one depends on your build tool, and if the loser's API was needed, you get a runtime failure — not a build failure.**

```
your-app
├── library-a  ──> jackson-databind 2.13.0
└── library-b  ──> jackson-databind 2.15.2
```

The JVM's classpath has **no version concept**. There is one `com.fasterxml.jackson.databind.ObjectMapper` class, and the first one found wins. Your build tool picks which jar goes on the path.

The failure mode is the nasty part: `library-a` compiled against 2.13's API. If 2.15 removed or changed a method it calls, you get:
```
java.lang.NoSuchMethodError: 'void com.fasterxml.jackson...'
```
**at runtime, on the code path that uses it** — possibly in production, months later, on a rare branch. It compiles fine. Tests may pass. This is **JAR hell**, and it's the single most common build pathology in the Java ecosystem.

### Maven: "nearest wins"

Maven resolves by **shortest path to the root**, ties broken by **declaration order**:

```
your-app
├── library-a  ──> jackson 2.13.0       (depth 2)
└── library-b  ──> library-c ──> jackson 2.15.2   (depth 3)
→ Maven picks 2.13.0  (nearer)
```

**The failure mode:** Maven picks the *nearer* version, which is frequently the **older** one. `library-b` needs 2.15 features and gets 2.13 → `NoSuchMethodError`. And the choice is a function of *tree shape* — a completely unrelated dependency upgrade can change depths and silently flip your Jackson version. **Builds that change behavior because an unrelated tree got deeper are the definition of non-reproducible.**

Diagnose:
```bash
mvn dependency:tree -Dverbose -Dincludes=com.fasterxml.jackson.core:jackson-databind
```
`-Dverbose` shows the *omitted* versions and why — that's the flag people don't know about.

### Gradle: "highest wins"

Gradle picks the **highest version** requested by anyone.

**The failure mode:** upgrading is *usually* safer than downgrading (semver says minor versions are backward compatible), so Gradle's default is right more often. But "usually" isn't "always" — libraries break compatibility, and now `library-a`, which asked for 2.13, silently runs against 2.15.

Gradle at least makes conflicts **visible and enforceable**:
```groovy
configurations.all {
    resolutionStrategy {
        failOnVersionConflict()          // fail the BUILD instead of silently picking
        force 'com.fasterxml.jackson.core:jackson-databind:2.15.2'
    }
}
```
```bash
./gradlew dependencyInsight --dependency jackson-databind
```
`dependencyInsight` is the best dependency-debugging tool in either ecosystem — it shows every requester, every version asked for, and *why* the winner won.

### Counter-question: *What's a BOM for?*

A **BOM (Bill of Materials)** is a POM that declares versions for a *set* of artifacts that are tested together, without adding dependencies. You import it and then declare dependencies **without versions**:

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>com.fasterxml.jackson</groupId>
      <artifactId>jackson-bom</artifactId>
      <version>2.15.2</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
    <!-- no version — the BOM decides -->
  </dependency>
</dependencies>
```

```groovy
// Gradle
implementation platform('com.fasterxml.jackson:jackson-bom:2.15.2')
implementation 'com.fasterxml.jackson.core:jackson-databind'
```

**Why it matters:** Jackson isn't one jar — it's `core`, `databind`, `annotations`, and a dozen datatype/format modules that **must be version-aligned**. Mixing `databind:2.15` with `core:2.13` produces bizarre errors. The BOM makes misalignment impossible.

`dependencyManagement`/`platform` also **wins over transitive resolution** — it's how you take control of the whole graph from one place. This is why `spring-boot-dependencies` exists: one import pins ~400 artifacts to a combination Spring actually tested together. **That's the real value — not convenience, but a tested combination.** Getting your dependency versions from a BOM rather than from whatever the resolution algorithm coughed up is the difference between a build you can reason about and one you can't.

### Dependency scopes

| Maven | Gradle | Meaning |
|---|---|---|
| `compile` | `implementation` | needed to compile and run |
| — | `api` | needed to compile, **and leaks into your public API** |
| `provided` | `compileOnly` | needed to compile; the runtime supplies it (servlet API, Lombok) |
| `runtime` | `runtimeOnly` | not needed to compile; needed at runtime (JDBC drivers) |
| `test` | `testImplementation` | tests only |

**Gradle's `api` vs `implementation` is genuinely important and Maven has no equivalent.** If your library's public method *returns* a Guava `ImmutableList`, Guava is `api` — consumers can't call you without it on their compile classpath. If you only use Guava internally, it's `implementation` — and Gradle then **hides it from your consumers' compile classpath**. That means:
- You can upgrade Guava without breaking consumers
- Consumers don't accidentally depend on your internal choices
- **Compilation gets dramatically faster** — changing an `implementation` dependency doesn't recompile downstream modules

Getting this right in a multi-module build is one of the highest-leverage things you can do for build times *and* for API hygiene. Default to `implementation`; use `api` only when the type genuinely appears in your signatures.

### Reproducible builds

A build is reproducible if the same source produces byte-identical artifacts. Blockers:
- **Version ranges** (`[1.0,2.0)`) — never use them. Your build changes when someone else publishes.
- **`SNAPSHOT` dependencies** — mutable by definition.
- **Timestamps in jars** — fix with `outputTimestamp` (Maven) / `preserveFileTimestamps = false` (Gradle).
- **Unpinned plugin versions.**

Why care? **Because "it worked yesterday" must be debuggable.** If today's build differs from yesterday's and the source didn't change, you cannot bisect, cannot trust CI, and cannot do incident forensics. It's also the foundation of supply-chain integrity (§7.6) — you can't verify what you can't reproduce.

Lock files: Gradle's `dependencyLocking`, Maven's `versions:lock-snapshots`/enforcer rules.

---

## 1.6.2 Testing — What Makes a Test Good

### Counter-question: *What makes a unit test good?*

Four properties, and there's a fifth that people forget:

1. **It fails when the code is wrong.** Sounds tautological. Most tests fail this. If you can't break the production code and see the test go red, the test is decoration. **Try it: comment out a line and run the suite. If it's green, delete the test.** (Or use mutation testing — PIT — to do this automatically at scale.)
2. **It doesn't fail when the code is right.** Flaky tests are worse than no tests: they train the team to ignore red. A flaky test in CI must be fixed or deleted **today**, not "when we have time."
3. **It tests behavior, not implementation.** The test should survive a refactor. If renaming a private method breaks 12 tests, those tests are coupled to structure and will punish every future change.
4. **When it fails, it tells you what's wrong.** `assertTrue(result)` gives you `expected: true but was: false`. Useless. AssertJ gives you the actual values, the diff, the context.
5. **It's fast, and it's isolated.** A test that depends on execution order, shared state, or wall-clock time is a time bomb.

```java
// Bad: opaque failure, tests nothing specific
assertTrue(users.size() == 3 && users.get(0).getName().equals("Ann"));

// Good: pinpoint failure with real diagnostics
assertThat(users)
    .hasSize(3)
    .extracting(User::name)
    .containsExactly("Ann", "Bob", "Cy");
// Failure: "Expecting actual: ["Ann","Bob"] to contain exactly ... but could not find: ["Cy"]"
```

### Counter-question: *Your suite is green but production broke. Enumerate the ways.*

This is the question that separates people who write tests from people who understand testing. Six mechanisms:

1. **You tested the implementation, not the behavior.** Mocks verified that `repository.save()` was called. Nobody checked the row landed. The test asserts your *belief* about the code, which is exactly the thing that was wrong.
2. **Mocked boundaries drifted from reality.** Your mock returns `Optional.of(user)`. The real repository throws `LazyInitializationException` outside a transaction. **Your mock is a model of the dependency, and the model was wrong.** This is the #1 cause of green-suite-broken-prod. Mocks encode your assumptions — and bugs live precisely where assumptions are wrong.
3. **No concurrency testing.** Every test runs single-threaded. Production runs 200 threads. Race conditions are invisible to a suite that never races. (jcstress, §2.1.)
4. **No property/contract testing.** You tested three examples. Production supplied the fourth. Example-based tests only find bugs you already imagined.
5. **Time, timezones, locale, encoding.** The test ran at 14:00 UTC on a UTC machine. Production ran at 23:30 in `America/Sao_Paulo` on the DST switch, with a Turkish locale (the famous `"I".toLowerCase()` → `"ı"` bug that broke case-insensitive comparisons for years). **Inject a `Clock`; never call `Instant.now()` directly in domain code.**
6. **The failure was operational, not logical.** The code was correct; the connection pool was 10, the timeout was infinite, the disk was full, the cert expired. No unit test finds these. (§3.3, §3.4.)

The right response isn't "write more unit tests." It's **the right test at the right level**:
- **Unit** — pure logic, no I/O, milliseconds, thousands of them
- **Property-based** (jqwik) — invariants over generated inputs; finds case #4
- **Integration with Testcontainers** — real Postgres, real Kafka; finds case #2
- **Concurrency** (jcstress) — finds case #3
- **Contract tests** (Pact) — finds drift between services
- **Load/chaos** — finds case #6 (§3.1, §3.3)

### Counter-question: *When is a mock the wrong tool? Your test has 6 mocks and verifies 12 interactions — what does that tell you?*

**It tells you the design is wrong, and the test is the messenger.**

Six mocks means six collaborators. Twelve verified interactions means the test knows the *exact call sequence* of the implementation. That test:
- Breaks on every refactor, even ones that preserve behavior
- Asserts nothing about correctness — only that the code called what you thought it would call
- Is a **restatement of the implementation in a second syntax**. It cannot find a bug, because it was derived from the same (possibly wrong) belief.

**Test pain is design feedback. Listen to it.** Hard to test usually means: too many dependencies (the class does too much), hidden dependencies (statics, `new` inside methods, singletons), or mixed I/O and logic. The fix is to split the class — the test gets easy *because the design got better*.

**The test-double taxonomy** (Meszaros), because using the words precisely matters:

| Double | What it is | Use when |
|---|---|---|
| **Dummy** | passed but never used | filling a parameter |
| **Stub** | returns canned answers | you need the collaborator to *provide* something |
| **Spy** | a stub that records calls | rarely — usually a smell |
| **Mock** | pre-programmed with expectations, **verifies** them | you're testing an *interaction* that is genuinely the contract |
| **Fake** | a working, simplified implementation | **most underused and most valuable** |

**Fakes are underrated.** An in-memory `Map`-backed `UserRepository` is 20 lines, and it makes 50 tests read like the domain instead of like Mockito. It's reusable, it can't drift into nonsense (it actually *works*), and it makes tests express *what the system does* rather than *how it does it*.

**Use a mock when the interaction IS the behavior** — "when payment fails, we must notify the customer exactly once" is genuinely about a call. **Don't mock to avoid a database** — use Testcontainers.

```java
@Testcontainers
class OrderRepositoryTest {
    @Container
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("postgres:16-alpine");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", pg::getJdbcUrl);
        r.add("spring.datasource.username", pg::getUsername);
        r.add("spring.datasource.password", pg::getPassword);
    }

    @Test
    void findsByEmail() { /* against a REAL Postgres. Real SQL. Real constraints. Real types. */ }
}
```

Note `static` on the container — one Postgres for the whole class, reused across tests. Testcontainers' reusable-containers mode makes this fast enough for the inner dev loop. **"Integration tests are slow" was a valid excuse in 2015. It isn't now.**

**And never mock types you don't own.** Mocking `ObjectMapper` or a JDBC `Connection` means encoding your *guess* about a third-party's behavior. If your guess is wrong, your test proves your bug is correct. Wrap it in your own interface and fake that.

### JUnit 5 essentials

```java
class OrderTest {
    @BeforeEach void setUp() { }         // per test — default lifecycle is PER_METHOD
    @AfterEach  void tearDown() { }

    @Test
    @DisplayName("rejects orders with a negative quantity")   // sentences, not method names
    void rejectsNegativeQuantity() {
        assertThatThrownBy(() -> new Order(-1))
            .isInstanceOf(IllegalArgumentException.class)
            .hasMessageContaining("negative");
    }

    @ParameterizedTest
    @CsvSource({ "1, 10, 10", "2, 10, 20", "0, 10, 0" })
    void computesTotal(int qty, int unitPrice, int expected) {
        assertThat(new Order(qty, unitPrice).total()).isEqualTo(expected);
    }

    @Nested
    @DisplayName("when the order is already shipped")   // group by scenario — readable output
    class WhenShipped { /* ... */ }
}
```

And property-based, which finds what you didn't think of:
```java
@Property
void reversingTwiceIsIdentity(@ForAll List<@AlphaChars String> list) {
    assertThat(reverse(reverse(list))).isEqualTo(list);
}
```
jqwik generates hundreds of cases *and* **shrinks** failures to a minimal counterexample. When your `equals` symmetry property fails (§1.1), jqwik hands you the two-element case that breaks it, not a 400-element mess. **Shrinking is the feature that makes property testing usable.**

---

## 1.6.3 Static Analysis — Making Bug Classes Impossible

**The principle behind this whole roadmap:** any bug a machine can find should never be found by a human. Code review time is finite and precious; spend it on design, not on spotting `==` between Integers.

### Error Prone — the one that pays for itself in a week

Google's compiler plugin. It's not a linter; it hooks into `javac`'s AST with full type information, so it catches **real bugs**, not style:

```java
Integer a = 1000, b = 1000;
if (a == b) { }
// error: [ReferenceEquality] Comparison using reference equality instead of value equality
```
```java
list.stream().filter(x -> x > 5);      // no terminal operation
// error: [ReturnValueIgnored] Return value of 'filter' must be used
```
```java
String.format("%s %s", oneArg);
// error: [FormatString] extra format arguments: used 1, provided 2
```
```java
if (a = b) { }                          // assignment in condition
// error: [SelfAssignment] / [AssignmentExpression]
```

That first one is **§1.1.2 turned into a compile error**. The Integer-cache bug — the one that passes tests with small values and fails in production with real IDs — is now structurally impossible. **That's the pattern to internalize: don't remember the rule, install the check.**

```groovy
plugins { id 'net.ltgt.errorprone' version '3.1.0' }
dependencies { errorprone 'com.google.errorprone:error_prone_core:2.24.1' }
tasks.withType(JavaCompile) {
    options.errorprone {
        error('ReferenceEquality', 'DefaultCharset', 'FallThrough')  // upgrade to ERRORS
        disable('MissingSummary')
    }
    options.compilerArgs << '-Werror'      // all warnings are errors
}
```

**`-Werror` is the point.** A warning nobody fixes is noise, and noise makes real warnings invisible. Once you have 400 warnings, you have zero. **Warnings must be errors, or they must be off.** Adopt on a new project from day one; on a legacy one, use `-XepAllDisabledChecksAsWarnings` and ratchet.

### The rest of the stack

- **SpotBugs** — bytecode analysis; finds null-dereference paths, resource leaks, bad `equals`. Complementary to Error Prone (different technique, different bugs). Add the **Find Security Bugs** plugin — free, catches injection and crypto misuse (§7.2).
- **NullAway** — an Error Prone plugin giving you **compile-time null safety** for ~zero runtime cost. Annotate packages `@NullMarked`; NullAway then requires `@Nullable` on anything that can be null and rejects unchecked dereferences. This is the closest Java gets to Kotlin's null safety, and it eliminates NPEs — the most common Java exception — as a *class*.
- **Spotless** — formatting. Not a debate, a build step:
  ```groovy
  spotless { java { googleJavaFormat() } }
  ```
  **Never argue about formatting again.** `spotlessApply` in a pre-commit hook, `spotlessCheck` in CI. Every minute spent on brace placement in a code review is a minute not spent on the design. This is the cheapest culture win available to a team.
- **Checkstyle/PMD** — largely superseded by the above for bug-finding; still useful for project-specific conventions (naming, forbidden APIs).
- **ArchUnit** — architectural rules as **tests**:
  ```java
  @ArchTest
  static final ArchRule domainDoesNotDependOnInfrastructure =
      noClasses().that().resideInAPackage("..domain..")
                 .should().dependOnClassesThat().resideInAPackage("..infrastructure..");
  ```
  Now your architecture diagram can't rot, because CI fails when someone violates it (§3.5).

---

## 1.6.4 Version Control & Reviewable Commits

**Commit hygiene isn't aesthetics — it's a debugging tool.** The payoff is `git bisect`: given a bug introduced somewhere in 1,000 commits, bisect finds it in ~10 steps *if each commit builds and passes tests*. One broken commit in the history and bisect is useless.

```bash
git bisect start
git bisect bad HEAD
git bisect good v1.2.0
# git checks out a midpoint; you test; you say good/bad; repeat ~10 times
git bisect run ./gradlew test    # or fully automate it
```

**A good commit:**
- Does **one** thing. "Fix NPE in OrderService" — not "fix NPE, rename vars, upgrade Jackson, reformat."
- Builds and passes tests **on its own**.
- Has a message explaining **why**, not what (the diff shows what):
  ```
  Fix race condition in order cache invalidation

  Two concurrent updates could both read the stale entry and write back,
  losing one update. Use computeIfAbsent so the read-modify-write is
  atomic within the bin.

  Found via the jcstress test added in this commit.
  Fixes #1234.
  ```
- Keeps **formatting changes separate**. A commit mixing a logic change with a reformat is unreviewable — the diff is 400 lines and the bug is on one of them. (This is why Spotless-on-commit matters: format churn never enters a logic diff.)

**Trunk-based vs feature branches:** long-lived branches mean big merges, and big merges mean big conflicts and big risky deploys. Trunk-based (short branches, merged daily, incomplete work behind **feature flags**) has better outcomes at scale — and it's what the DORA research keeps finding. The trade: it requires real CI and real test coverage. If you don't have those, long branches are a symptom, not the disease.

---

## 1.6.5 Debugging Beyond `println`

- **Conditional breakpoints:** right-click a breakpoint → condition `order.id == 12345`. Stops on the *one* iteration that matters instead of 10,000.
- **Exception breakpoints:** break on `NullPointerException` *wherever it's thrown*, including inside library code you don't have source for. Invaluable when a framework swallows it.
- **Evaluate expression:** run arbitrary code in the paused frame. Reproduce the bug in the debugger, test the fix, *then* write it.
- **Field watchpoints:** break whenever a field is *modified*. The fastest answer to "who set this to null?"
- **Drop frame** (IntelliJ): pop the current frame and re-execute the call. Step past something? Just re-run it.
- **Remote debug into a container:**
  ```
  -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005
  ```
  Then attach. **Never expose 5005 in production** — JDWP is *unauthenticated remote code execution by design* (§7.6).
- **`jcmd`** — the one tool to know:
  ```bash
  jcmd <pid> Thread.print              # thread dump — deadlocks, what's blocked
  jcmd <pid> GC.heap_info              # heap usage
  jcmd <pid> GC.heap_dump /tmp/h.hprof # dump on demand
  jcmd <pid> VM.native_memory summary  # requires -XX:NativeMemoryTracking
  jcmd <pid> JFR.start duration=60s filename=rec.jfr   # flight recorder
  jcmd <pid> VM.system_properties
  ```
  `jcmd` works on a running production JVM with negligible overhead. **This is your first move in an incident, not your last.**

---

## 1.6.6 Javadoc That Earns Its Keep

```java
// Worthless — restates the signature
/** Gets the user. @param id the id @return the user */
User getUser(String id);

// Useful — documents the CONTRACT
/**
 * Returns the user with the given id.
 *
 * <p>Results are cached for up to 5 minutes, so a user modified elsewhere
 * may be returned stale. Callers requiring freshness must use
 * {@link #getUserUncached(String)}.
 *
 * @param id the user id; must not be null
 * @return the user, or empty if no user exists with that id
 * @throws IllegalArgumentException if id is not a valid UUID
 */
Optional<User> getUser(String id);
```

**Document what the caller can't see from the signature:** nullability, thread safety, mutability of returned collections, performance characteristics, side effects, staleness, iteration order guarantees (or their absence), and what happens on failure.

The JDK is the model. `HashMap`'s class doc tells you it's not synchronized, that iteration order isn't guaranteed *and may change*, and the load-factor trade-off. `ArrayList`'s tells you `add` is amortized constant time. **They document the things that would otherwise be discovered in production.**

For internal comments: **the code says *what*; the comment says *why*.**
```java
// BAD:  increment the counter
counter++;

// GOOD: The upstream API rate-limits at 100/min and returns 429 with no
// Retry-After header, so we throttle client-side rather than react.
// See incident 2024-03-15.
counter++;
```
That second comment survives refactors and saves the next engineer an hour. Link the incident. Link the ticket. **Comments that explain a non-obvious constraint are the highest-value documentation there is.**

---

## The Capstone Project: The Professional Skeleton

**You will clone this for every project in this roadmap.** Build it once, well.

```
project/
├── settings.gradle
├── build.gradle                 # conventions applied to all modules
├── gradle/libs.versions.toml    # version catalog — single source of truth
├── .github/workflows/ci.yml
├── app/
├── core/
└── benchmarks/                  # JMH module
```

**`gradle/libs.versions.toml`** — the version catalog. Every dependency version in one file, typo-checked, IDE-completed:
```toml
[versions]
junit = "5.10.1"
assertj = "3.24.2"
testcontainers = "1.19.3"

[libraries]
junit-jupiter = { module = "org.junit.jupiter:junit-jupiter", version.ref = "junit" }
assertj = { module = "org.assertj:assertj-core", version.ref = "assertj" }
testcontainers-postgres = { module = "org.testcontainers:postgresql", version.ref = "testcontainers" }

[bundles]
testing = ["junit-jupiter", "assertj"]
```

**`build.gradle`** — the conventions:
```groovy
plugins {
    id 'java'
    id 'jacoco'
    id 'com.diffplug.spotless' version '6.23.3'
    id 'net.ltgt.errorprone'   version '3.1.0'
    id 'me.champeau.jmh'       version '0.7.2'
}

java {
    toolchain { languageVersion = JavaLanguageVersion.of(21) }   // pins the JDK for everyone
}

dependencies {
    errorprone 'com.google.errorprone:error_prone_core:2.24.1'
    testImplementation libs.bundles.testing
}

tasks.withType(JavaCompile) {
    options.compilerArgs << '-Werror' << '-Xlint:all'
    options.errorprone {
        error('ReferenceEquality', 'DefaultCharset', 'FallThrough')
    }
}

spotless { java { googleJavaFormat(); removeUnusedImports() } }

test {
    useJUnitPlatform()
    testLogging { exceptionFormat = 'full' }        // full stack traces in CI
    jvmArgs '-XX:+HeapDumpOnOutOfMemoryError'
    finalizedBy jacocoTestReport
}

jacocoTestCoverageVerification {
    violationRules { rule { limit { minimum = 0.80 } } }
}
check.dependsOn jacocoTestCoverageVerification
```

**Note `java.toolchain`.** It makes Gradle *download and use* JDK 21 regardless of what's on the developer's `PATH`. "Works on my machine" caused by a JDK mismatch is now impossible. This single block eliminates one of the most common team-onboarding failures.

**`.github/workflows/ci.yml`:**
```yaml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: '21', distribution: 'temurin', cache: 'gradle' }
      - run: ./gradlew build --scan
      - uses: actions/upload-artifact@v4
        if: failure()
        with: { name: test-reports, path: '**/build/reports/tests/' }
```

Uploading reports **on failure** is the detail people skip — and then debug CI by pushing "add logging" commits. Don't be that person.

### Acceptance criteria

- [ ] `./gradlew build` passes from a fresh clone with **no local JDK setup** (toolchain does it)
- [ ] A deliberate `Integer == Integer` **fails the build** via Error Prone
- [ ] A formatting violation fails `spotlessCheck`; `spotlessApply` fixes it
- [ ] Coverage below 80% fails the build
- [ ] A Testcontainers test spins up real Postgres and passes in CI
- [ ] `./gradlew jmh` runs a benchmark
- [ ] CI uploads test reports on failure
- [ ] The README explains **every** plugin: what it catches and why it's worth the build time

That last one is the actual assignment. Anyone can copy a `build.gradle`. **Explaining why each line is there is the professional skill** — and it's what you'll be asked to defend when someone says "these checks slow us down."

---

## Self-Check

- [ ] Explain Maven "nearest wins" vs Gradle "highest wins" and the *distinct* failure mode each creates
- [ ] Explain why the failure is `NoSuchMethodError` at runtime rather than a compile error
- [ ] Explain what a BOM does, why version-aligned module families need one, and why it beats resolution luck
- [ ] Explain Gradle `api` vs `implementation` — for API hygiene *and* build speed
- [ ] Name the six mechanisms by which a green suite ships a broken production
- [ ] Explain why 6 mocks + 12 verifications is design feedback, and what a **fake** would do instead
- [ ] Explain "never mock what you don't own"
- [ ] Explain why `-Werror` is the point of static analysis, and how Error Prone turns §1.1.2 into a compile error
- [ ] Explain how commit hygiene enables `git bisect`, and why one broken commit ruins it
- [ ] List five `jcmd` subcommands you'd use in an incident, in order
- [ ] Explain why `java.toolchain` eliminates a whole class of onboarding failure

---

## Level 1 Complete

You've now got the semantics (§1.1), the data structures (§1.2), the type system (§1.3), the I/O boundary (§1.4), the runtime (§1.5), and the machinery (§1.6).

**The capstone — `taskd`, in `../05-projects.md`** — puts all six together: a real CLI tool, raw JDBC, schema migration, property-based tests, `jpackage` binary, benchmarked search.

The acceptance bar is the one that matters: **a senior engineer reads your code and finds nothing about Level 1 to teach you.**

Then: [`../02-mid-level-engineer.md`](../02-mid-level-engineer.md) — concurrency, the JVM's memory model, and the point where most engineers stop and the top 1% keep going.
