# The Java Engineering Roadmap: Junior → Senior → Staff

> A production-grade curriculum for engineers who want to operate at the top 1% — written the way a principal engineer would mentor their own team.

---

## Who This Is For

Engineers who want to go beyond "knows Java syntax" to **"can design, build, debug, and operate JVM systems at scale, and can teach others to do the same."** By the end of the Staff track, you should be able to:

- Read a heap dump or a flight recording and find the bug before lunch.
- Design a service that survives a region failure and explain every trade-off you made.
- Contribute non-trivial patches to projects like Kafka, Netty, or Spring.
- Hold your own in a deep technical conversation with any senior engineer at a top-tier company — because you've *built* the things they ask about.

## How to Use This Roadmap

1. **Do not skip levels.** Staff-level intuition is compressed junior-level scar tissue. The concurrency bugs you debug at Level 1 are why you'll design lock-free systems correctly at Level 4.
2. **Every concept has three parts:** the concept itself, **questions & counter-questions** (the follow-ups a strong interviewer or tech lead would push you with), and a **project** that forces you to internalize it. Reading ≠ knowing. If you can't build it, you don't know it.
3. **Timebox honestly.** Rough guidance:
   - Level 1 (Junior → Solid Mid): 6–9 months of deliberate practice
   - Level 2 (Mid → Senior): 9–12 months
   - Level 3 (Senior → Strong Senior): 12 months
   - Level 4 (Staff): ongoing — this level is about scope and judgment, not just knowledge
4. **Ship everything to GitHub.** Every project in this roadmap should be public, with a README, CI, tests, and benchmarks. Your GitHub becomes your proof of work.
5. **Read source code weekly.** The single highest-leverage habit. Schedule 2 hours/week reading one of the codebases in `06-resources.md`.

## The Files

| File | Contents |
|---|---|
| `01-junior-engineer.md` | Language mastery, collections, generics, I/O, testing, tooling, JVM basics |
| `level-1-deep-dive/` | **Six-file expansion of Level 1** — full prose, code, and written answers to every counter-question |
| `02-mid-level-engineer.md` | Concurrency, JVM internals, GC, Spring deep-dive, persistence, networking |
| `03-senior-engineer.md` | Performance engineering, distributed systems, production operations, architecture |
| `04-staff-engineer.md` | Systems at scale, language/JVM frontier, technical leadership, open source |
| `05-projects.md` | All small drills + the 4 capstone projects, with acceptance criteria |
| `06-resources.md` | Books, engineering blogs, talks, and open source codebases mapped to each level |
| `07-security.md` | **Vertical slice across all levels** — threat modeling, injection, authN/authZ, crypto, supply chain, security as architecture |

> **On `07-security.md`:** it is deliberately *not* a level — security is a lens you apply from Level 1 onward, and burying it inside one stage is how orgs end up bolting it on. Each section is tagged with the level at which it becomes non-negotiable. Read §7.1–7.2 during Level 1–2, §7.3–7.4 alongside Level 2, §7.5–7.6 during Level 3, and §7.7 at Level 4.

## The Mindset Shift at Each Level

| Level | The question you're answering |
|---|---|
| Junior | "How do I make this work?" |
| Mid | "Why does this work, and when does it break?" |
| Senior | "How does this behave under load, failure, and time?" |
| Staff | "Should we build this at all? What will this cost the org over 5 years?" |

The knowledge in these files gets you into the conversation. What makes people say *"this person is exceptional"* is the ability to reason **from first principles under uncertainty** — every counter-question in this roadmap exists to train exactly that muscle.

## Ground Rules for the Whole Journey

- **Target Java version:** Learn on the latest LTS (21+), but know what changed since 8 — a huge amount of real-world code is still on 8/11/17, and "what changed and why" questions are a favorite way to separate readers from practitioners.
- **Measure, don't guess.** Any performance claim you make must come with a JMH benchmark or a profile. This habit alone puts you ahead of most engineers.
- **Write it down.** Keep an engineering journal / blog. Explaining a concept in writing is the fastest way to find the holes in your understanding — and a public blog compounds your reputation.
- **Production is the teacher.** Wherever possible, run your projects for real: deploy them, put load on them, break them, and write postmortems.
