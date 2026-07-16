# Security Engineering for Java Systems

> This file is a **vertical slice across all four levels** — security isn't a stage you reach, it's a lens you apply from your first `String` concatenation to your last architecture review. Each section is tagged with the level where it becomes non-negotiable.
>
> The organizing belief: **security is a property of design, not a checklist applied afterward.** Most engineers can name the OWASP Top 10. Almost none can explain why their JWT validation is subtly broken, or why their "encrypted" field offers no real protection. That gap is where the top 1% live.

---

## 7.1 The Threat-Modeling Mindset `[Level 1 — start here]`

Before any technique: security is about **attackers with goals**, not vulnerabilities in the abstract. An engineer who threat-models poorly will implement every control correctly and still ship an insecure system.

### Concepts
- **STRIDE:** Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege — use as a checklist against every trust boundary
- **Trust boundaries:** where data crosses from less-trusted to more-trusted. Every bug class below lives at a boundary
- The attacker's asymmetry: you must be right everywhere; they need one mistake
- **Defense in depth** vs single-control thinking; **fail-closed** as a default
- **Least privilege** as a design pressure (applies to DB users, service accounts, IAM roles, file permissions, and your own laptop)
- Security is a **socio-technical** property: the control that engineers route around doesn't exist
- Assets → entry points → threats → mitigations → residual risk (write it down; a threat model is a *document*, not a vibe)

### Questions & Counter-Questions
1. **Q:** Threat-model a "password reset" flow.
   **Counter:** You emailed a reset link — enumerate the threats. *(Token guessable? Token in URL → leaks via Referer/logs/browser history? Token expiry & single-use? Does the flow reveal whether an account exists — enumeration? Does reset invalidate existing sessions? Host-header poisoning making the link point at the attacker's domain? Rate limiting?)* Which of those did you catch before I listed them — and what does that tell you about relying on memory instead of STRIDE?
2. **Q:** Where are the trust boundaries in your Level-2 URL shortener?
   **Counter:** Is the boundary at the HTTP layer, or does it move once an internal service can be reached from a compromised pod? Argue for and against treating your own service mesh as trusted.
3. **Q:** "We're internal-only, so we don't need authentication between services."
   **Counter:** Name the three ways that assumption dies. *(SSRF from an internet-facing service, a compromised dependency running in-cluster, a misconfigured ingress/network policy.)* What's the cost of mTLS everywhere, honestly, and where does it *not* pay?

### Small Project
- **Threat model your own capstone.** Produce a real document: data-flow diagram with trust boundaries, STRIDE per boundary, mitigations, and an explicit "risks we're accepting and why" section. Have someone try to poke holes. This document is also a *staff-level artifact* — practice it early.

---

## 7.2 Input, Injection, and the Bug Classes That Never Die `[Level 1–2]`

### Concepts
- **SQL injection:** why `PreparedStatement` works (query plan vs data separation), where parameterization *can't* save you (dynamic identifiers — table/column names, `ORDER BY` — → allowlist), ORMs are not immunity (JPQL/HQL injection, native queries, `@Query` with concatenation)
- **Validation vs sanitization vs encoding** — three different things, and encoding is *context-dependent* (HTML body vs attribute vs JS vs URL vs CSS)
- **XSS** (reflected/stored/DOM), why output encoding at the sink beats input filtering, CSP as defense-in-depth, template-engine auto-escaping (Thymeleaf) and how people disable it
- **Path traversal:** canonicalization (`Path.normalize()` + `startsWith` check on the *real* path), zip-slip, symlink hazards
- **Command injection** and why `ProcessBuilder` with arg arrays ≠ `Runtime.exec(String)`
- **XXE (XML External Entity):** the JDK's XML parsers are insecure by default in older configs; `setFeature(XMLConstants.FEATURE_SECURE_PROCESSING, true)`, disallow-doctype-decl; also affects XLSX/SVG/SOAP paths
- **SSRF:** the modern king of bug classes (cloud metadata endpoints at 169.254.169.254, internal admin panels); DNS rebinding; why URL allowlists must resolve-then-validate-then-pin
- **Deserialization:** Java native serialization gadget chains (ysoserial), JEP 290 filters, Jackson polymorphic typing (`enableDefaultTyping` = remote code execution waiting to happen), SnakeYAML's unsafe constructor
- **Mass assignment / over-posting:** binding request bodies straight to entities; DTO discipline as a security control
- **Log injection & the Log4Shell lesson:** untrusted data reaching a logging framework's *interpreter*; the deeper lesson — every "harmless" component that evaluates input is an attack surface
- **Regex DoS (ReDoS):** catastrophic backtracking; where user-supplied or user-influenced regexes appear
- **IDOR / broken object-level authorization** — the #1 real-world API bug: authenticated ≠ authorized for *this object*

### Questions & Counter-Questions
1. **Q:** Is `PreparedStatement` sufficient to prevent SQL injection?
   **Counter:** Show me the case it doesn't cover. *(Dynamic ORDER BY / column names / `IN` clause built by concatenation / `LIKE` pattern with user-controlled wildcards.)* Now: you must let users sort by an arbitrary column. Design it safely. *(Allowlist mapped to an enum — never pass the string through.)*
2. **Q:** Your API returns `GET /api/invoices/{id}` and checks the JWT is valid. What's wrong?
   **Counter:** *(Authentication without object-level authorization — IDOR.)* How do you make this class of bug *structurally* impossible rather than remembering to check each time? *(Scope every query by owner at the repository layer — `findByIdAndTenantId` — or enforce with row-level security in Postgres. Discuss why "remember to check" always loses at scale.)* Now UUIDs instead of sequential IDs — does that fix it? *(No — that's obscurity, not authorization.)*
3. **Q:** Explain Log4Shell to me as an architecture lesson, not a CVE.
   **Counter:** Why did a *logging* library have a JNDI interpreter? Generalize: name three other components in your stack that silently evaluate/interpret untrusted input. *(Template engines, expression languages — SpEL/OGNL, YAML/XML parsers, JSON polymorphic deserializers.)* What structural defense would have blunted it? *(Egress network policy — the exploit needed an outbound LDAP call. Defense in depth beats patch speed.)*
4. **Q:** Design an SSRF-safe "fetch this user-provided URL" feature.
   **Counter:** Allowlist the host — but DNS resolves at connect time. Where's the TOCTOU? *(Resolve → validate IP → but the library re-resolves; DNS rebinding.)* Fix it properly. *(Custom resolver/socket factory pinning the validated IP, block link-local/private/loopback ranges including IPv6 and IPv4-mapped forms, disable redirects or re-validate every hop, egress proxy as the real control.)* Why is the egress proxy the answer a staff engineer reaches for? *(One control, all services, not per-codebase discipline.)*
5. **Q:** Jackson `enableDefaultTyping()` — what did you just do?
   **Counter:** Walk the gadget chain conceptually: attacker controls a type name → Jackson instantiates it → a setter/constructor does something dangerous. Why do blocklists of gadget classes keep failing? *(New gadgets are found continuously; it's an unbounded set.)* What's the correct design? *(Never polymorphic-deserialize untrusted input; if you must, `@JsonTypeInfo` with an explicit id→class allowlist / `PolymorphicTypeValidator`.)*

### Small Projects
- **Vulnerable-app teardown:** run **OWASP Juice Shop** or **WebGoat**; exploit at least 15 issues by hand (Burp Suite Community or OWASP ZAP). Then, for each, write the *Java* fix and the *architectural* control that would have prevented the class.
- **Injection lab:** build a deliberately vulnerable Spring Boot app with SQLi, XSS, path traversal, SSRF, XXE, and an insecure deserialization endpoint. Exploit each. Then fix each *twice*: once tactically, once structurally. This dual-fix habit is the thing that separates security-aware seniors from checklist-followers.
- **ysoserial demo:** in an isolated container, achieve RCE against a Java-deserialization endpoint you wrote. Nothing makes "never deserialize untrusted data" stick like watching your own calculator open.

---

## 7.3 Authentication & Session Management `[Level 2]`

### Concepts
- **Passwords:** why fast hashes (MD5/SHA) are catastrophic; **bcrypt / scrypt / Argon2id** and their work factors; per-password salt (automatic in these), pepper (and its key-management cost); constant-time comparison; credential stuffing vs brute force vs offline cracking — different threats, different defenses (rate limiting + breach-password checks vs work factor)
- **Session cookies:** `HttpOnly`, `Secure`, `SameSite` (Lax/Strict/None and what each actually blocks), session fixation (regenerate ID on login), server-side session invalidation, idle vs absolute timeout
- **CSRF:** why it exists (ambient credentials), synchronizer tokens vs double-submit, why `SameSite=Lax` mitigates but doesn't eliminate, why a `Bearer` header-based API is generally CSRF-immune — and the exact conditions under which that's false
- **MFA/2FA:** TOTP mechanics (HOTP → TOTP, clock skew windows, replay prevention), WebAuthn/passkeys (why phishing-resistant: origin binding), SMS as the weakest tier, recovery codes as the real attack surface
- **JWT — the most misunderstood technology in the industry:**
  - Structure, signing (HS256 vs RS256/ES256), the `alg: none` and algorithm-confusion attacks (HS256 verified with the RSA *public* key as the HMAC secret)
  - Claims you must validate: `iss`, `aud`, `exp`, `nbf`, `sub` — and that "the library validates it" is a claim you must verify
  - **The revocation problem:** JWTs are bearer tokens valid until expiry; "logout" doesn't exist without server state → short-lived access tokens + refresh tokens + denylist, or just... sessions
  - When JWTs are the wrong choice (which is more often than people think — a stateful session with a Redis lookup is simpler, revocable, and smaller)
- **OAuth2 / OIDC:** the distinction (OAuth2 = delegated *authorization*; OIDC = *authentication* layered on top — using OAuth2 alone for login is a classic error); Authorization Code + **PKCE** as the default flow; why implicit flow is dead; `state` for CSRF; token types (access/refresh/ID) and who validates what; scopes vs roles; confidential vs public clients; token exchange for service-to-service
- **Spring Security architecture:** the filter chain (understand the *order*), `AuthenticationManager`/`Provider`, `SecurityContextHolder` (and its `ThreadLocal` — what breaks with async/virtual threads), method security (`@PreAuthorize` + SpEL), the resource-server vs client vs authorization-server roles

### Questions & Counter-Questions
1. **Q:** Why bcrypt over SHA-256 for passwords?
   **Counter:** Both are one-way — so? *(Speed is the vulnerability: GPUs do billions of SHA-256/sec.)* What is a work factor and how do you pick it? *(Target ~100–250ms on *your* hardware; re-evaluate yearly.)* Argon2id has memory *and* time parameters — why does memory-hardness matter specifically? *(Defeats GPU/ASIC parallelism.)* Now: you must upgrade 10M bcrypt(cost=10) hashes to Argon2id without forcing a password reset. Design the migration. *(Rehash-on-login + a wrapped/nested scheme for dormant accounts, with a scheme tag stored per hash.)*
2. **Q:** Explain JWT algorithm confusion.
   **Counter:** Server expects RS256, attacker sends HS256 signed with the RSA public key as the HMAC key — why does a naive library accept it? *(It reads `alg` from the attacker-controlled header.)* What's the fix? *(Pin the expected algorithm server-side; never trust the header.)* Extends to: what else in the token header is attacker-controlled and dangerous? *(`jku`, `jwk`, `kid` — kid injection into path traversal or SQLi.)*
3. **Q:** "We use JWTs so we're stateless — that's why we scale."
   **Counter:** Challenge the premise. How do you revoke a stolen token in 30 seconds? *(You can't — unless you add state, at which point what did statelessness buy?)* What does a compromised signing key cost you vs a compromised session store? For a monolith with one Redis, defend using plain sessions instead. *(Simpler, revocable, smaller cookies, no crypto footguns. Say this out loud in a design review and watch who actually understands the trade-off.)*
4. **Q:** Your SPA stores the JWT in `localStorage`. Assess.
   **Counter:** XSS steals it — but a cookie can be stolen by XSS too, no? *(No — `HttpOnly` blocks JS access; XSS can still *use* the cookie via requests, but can't exfiltrate the token for offline use.)* So what's the actual recommendation and its cost? *(HttpOnly+Secure+SameSite cookie, accept CSRF defense obligations; or BFF pattern.)* Explain the BFF pattern and why it's become the default advice.
5. **Q:** OAuth2 Authorization Code + PKCE — walk it end to end and tell me what PKCE protects against.
   **Counter:** *(Authorization-code interception on public clients.)* Why is PKCE now recommended even for confidential clients? What does `state` do that PKCE doesn't? *(CSRF on the callback vs code interception — different threats; you need both.)* Where does the ID token get validated and where must the access token *never* be validated? *(Client validates ID token; access token is opaque to the client — validating/parsing it in the frontend is a classic error.)*
6. **Q:** Why is WebAuthn phishing-resistant when TOTP isn't?
   **Counter:** *(Origin binding — the authenticator signs the actual origin; a lookalike domain gets a signature the real site rejects. TOTP codes are just typed anywhere.)* So what's still attackable in a passkey deployment? *(Account recovery — the perennial weakest link; device loss flows; push fatigue in fallback paths.)*

### Small Projects
- **Auth server from scratch** (no Spring Security): session cookies with proper flags, Argon2id passwords with rehash-on-login, TOTP enrollment + verification with skew handling and replay prevention, CSRF synchronizer tokens, session fixation prevention, lockout with jittered backoff. Attack your own implementation.
- **Then rebuild it with Spring Security** — and write a doc comparing what the framework does for you, what it *doesn't* (the defaults that are wrong for you), and the filter-chain order that matters.
- **JWT attack lab:** implement a JWT verifier deliberately vulnerable to `alg:none`, algorithm confusion, missing `aud` check, and `kid` injection. Write the exploit for each, then fix. Use jwt.io / your own tooling.
- **Full OIDC integration:** Auth Code + PKCE against Keycloak (run it in Testcontainers), with refresh rotation, a denylist for revocation, and BFF-style cookie handling for a small SPA.

---

## 7.4 Authorization & Multi-Tenancy `[Level 2–3]`

### Concepts
- **Models:** RBAC (roles), ABAC (attributes/policies), ReBAC (relationships — Google Zanzibar's model), and when each fits; role explosion as the symptom of RBAC outgrown
- **Policy engines:** OPA/Rego, Cedar, SpiceDB/OpenFGA (Zanzibar-inspired); the "check" latency problem and caching authorization decisions safely
- **Enforcement placement:** gateway vs service vs data layer — and why the data layer is the only one that's hard to bypass (Postgres **row-level security**, tenant-scoped repositories)
- **Multi-tenancy isolation:** shared schema + tenant column (cheap, one bug from disaster), schema-per-tenant, database-per-tenant; noisy-neighbor and blast-radius arguments (ties to cell architecture in `04-staff-engineer.md`)
- **Service-to-service authz:** mTLS + SPIFFE/SPIRE identities, service mesh policy, workload identity in cloud (IRSA/workload identity federation) — killing long-lived static credentials
- **Privilege boundaries in your own app:** admin functionality, impersonation ("login as user" — audit it or lose your compliance audit), background jobs running as god
- **Confused-deputy problems:** your service has permissions the caller doesn't; token exchange / on-behalf-of flows as the fix

### Questions & Counter-Questions
1. **Q:** RBAC vs ABAC vs ReBAC — pick for "users can share documents with specific other users, and folders inherit permissions."
   **Counter:** *(ReBAC/Zanzibar — this is literally Google Docs' problem.)* Why does RBAC fall apart here? *(Role per document = unbounded roles.)* Now: what's hard about ReBAC operationally? *(Every check is a graph traversal → latency; consistency of the relationship store vs the app's writes — Zanzibar's "zookies"/consistency tokens exist for exactly this. Explain the "new enemy problem".)*
2. **Q:** Where do you enforce tenant isolation?
   **Counter:** Your service layer adds `WHERE tenant_id = ?` everywhere. What's the failure mode? *(One forgotten query = cross-tenant data leak; and code review won't reliably catch it forever.)* How does Postgres RLS change the risk profile, and what does it cost? *(Enforcement below the app; but connection-pool + `SET LOCAL` discipline, plan caching, and superuser bypass are real gotchas.)* Argue for database-per-tenant despite the operational cost — when does that argument win? *(Regulated data, large enterprise tenants, hard blast-radius requirements.)*
3. **Q:** Your reporting service can read any tenant's data; it exposes an endpoint that takes a `tenantId` parameter.
   **Counter:** Name the vulnerability class. *(Confused deputy.)* Fix it with token exchange / on-behalf-of. Why is "we validate the caller is allowed" insufficient as a *pattern* even when correct here? *(It re-implements authorization in every deputy; centralize identity propagation instead.)*
4. **Q:** Caching authorization decisions — what could go wrong?
   **Counter:** Permission revoked; cached "allow" persists for TTL. What's your tolerance and how do you decide it? *(Threat-dependent: 60s for read of low-sensitivity, 0 for admin actions.)* How do you invalidate on revocation without a thundering herd — and what's the *safe* failure direction? *(Fail closed on cache miss + policy-engine outage → but then policy-engine availability becomes your app's availability. This trade-off is a genuinely hard staff-level call — argue both sides.)*

### Small Projects
- **Multi-tenant SaaS skeleton:** the same app implemented three ways (tenant column, RLS, schema-per-tenant), with a **cross-tenant leak test suite** that tries to break each. Measure the performance delta. This is a genuinely publishable comparison — very little good material exists on it.
- **Zanzibar-lite:** implement a relationship-tuple store with `check(user, relation, object)` supporting group membership and folder inheritance, with a consistency-token story. Benchmark check latency and add a cache with a documented staleness model.
- **OPA integration:** externalize your Mini-Payments authorization into Rego policies, with policy unit tests in CI and a decision-log audit trail.

---

## 7.5 Cryptography for Engineers (Not Cryptographers) `[Level 3]`

> Rule zero: **you are not writing crypto primitives.** Your job is to *choose and compose* them correctly, and to know when you're out of your depth. Nearly all real breaks are misuse, not broken math.

### Concepts
- **Symmetric:** AES-GCM (AEAD — authenticated encryption), the **nonce reuse catastrophe** in GCM (reuse = plaintext recovery *and* forgery of the auth key), why CBC without a MAC is broken (padding oracles), ChaCha20-Poly1305
- **Asymmetric:** RSA vs ECC (Curve25519/P-256), key sizes, why you encrypt a *key* not a *message* (hybrid encryption)
- **Hashing vs MAC vs signature** — three distinct tools; HMAC; length-extension attacks (why `SHA256(secret || msg)` is not a MAC)
- **Key management is the whole game:** KMS/HSM, envelope encryption (DEK/KEK), key rotation *with data already encrypted* (re-encrypt vs versioned keys), key destruction as a deletion strategy (crypto-shredding for GDPR), why "the key next to the ciphertext" is theater
- **Randomness:** `SecureRandom` vs `Random`, seeding, `/dev/urandom` vs `/dev/random` mythology, JVM startup entropy issues in containers
- **Constant-time operations:** `MessageDigest.isEqual`, timing attacks on token comparison
- **TLS in practice:** handshake (1.2 vs 1.3 differences), certificate validation (chain, hostname verification — the thing people disable "temporarily"), pinning and its operational hazards, mTLS, cert rotation and expiry as an *availability* incident (the #1 cause of self-inflicted outages), `keytool`/JKS/PKCS12, debugging with `openssl s_client` and `-Djavax.net.debug=ssl:handshake`
- **Encryption at rest, honestly:** what disk encryption protects against (stolen disks) vs what field-level encryption protects against (compromised DB, insider, backup leak); the searchability problem (blind indexes, deterministic encryption's leakage)
- **Java APIs:** JCA/JCE architecture, providers (SunJCE, BouncyCastle, Tink), why **Google Tink** is the right default (misuse-resistant API design), and why raw `Cipher.getInstance("AES")` is a trap *(defaults to ECB!)*

### Questions & Counter-Questions
1. **Q:** `Cipher.getInstance("AES")` — what did you get?
   **Counter:** *(AES/ECB/PKCS5Padding — ECB, the mode that leaks structure; the penguin image.)* Why does the JDK have this default in 2026? *(Backward compatibility — a lesson about API design: insecure defaults are a permanent tax.)* What should you write instead, and what does Tink do differently at the API level to make the mistake unrepresentable?
2. **Q:** AES-GCM: what happens if you reuse a nonce with the same key?
   **Counter:** Be precise — it's worse than "plaintexts XOR." *(Authentication key recovery → attacker can forge arbitrary ciphertexts.)* So how do you generate nonces at 100k msgs/sec across 50 stateless pods? *(Random 96-bit nonces have a birthday bound — do the math for your volume; or counter-based with a per-pod partition; or key rotation before the bound. This calculation is exactly the kind of thing that impresses in a design review because almost no one does it.)*
3. **Q:** Design field-level encryption for PII in Postgres, searchable by exact match.
   **Counter:** Deterministic encryption makes it searchable — what did you leak? *(Equality patterns, frequency analysis: "which encrypted value appears 40% of the time?" → probably a common value.)* Blind index with HMAC — same leak, better key hygiene; what's the mitigation for frequency? *(Bucketing/truncation, accepting false positives + re-filter after decrypt.)* Now the hard part: how does key rotation work when 500M rows are encrypted with key v1? *(Envelope encryption — rotate the KEK, not the DEKs; version tags on every ciphertext; lazy re-encryption on write.)*
4. **Q:** Someone disabled hostname verification to fix a staging issue. What's the actual risk?
   **Counter:** *(Any valid cert from any CA now works → trivial MITM. It's not "slightly weaker" — it's off.)* How do you make this class of change impossible to ship? *(Static analysis rules, `TrustManager` implementations banned in CI via Error Prone/SpotBugs, and — crucially — fixing the *underlying pain* so people don't need the shortcut: proper dev CA + automated cert issuance.)* Note the pattern: **controls people route around don't exist.**
5. **Q:** Your TLS certs expire in 30 days across 200 services.
   **Counter:** Why is this a *reliability* problem more than a security one? Design automated rotation (ACME/cert-manager/mesh-issued certs with hour-long lifetimes) and the monitoring that catches the failure *before* the outage. What's the argument that short-lived certs are safer *and* more available? *(Rotation exercised constantly → the pipeline can't silently rot; ties to the "untested failover = no failover" principle from Level 3.)*
6. **Q:** When is it acceptable to write your own crypto protocol?
   **Counter:** Essentially never for primitives — but you *will* compose protocols (token formats, envelope schemes). What discipline replaces "rolling your own"? *(Use vetted constructions — Tink, libsodium-style APIs, JWT/JWE/COSE where appropriate; write down the security goals; get external review; document the threat model.)* What's your honest signal that you're out of your depth?

### Small Projects
- **Envelope encryption service:** DEK-per-record wrapped by a KEK in a KMS (use LocalStack or Vault in Testcontainers), version-tagged ciphertexts, KEK rotation with zero re-encryption, and **crypto-shredding** (delete key → data unrecoverable) as a GDPR deletion mechanism. Prove each property with tests.
- **Padding-oracle attack:** implement AES-CBC without a MAC, build the oracle, decrypt a ciphertext without the key. Then swap to AES-GCM and show the attack die. (One afternoon; permanently changes how you read crypto code.)
- **Nonce-collision simulator:** empirically demonstrate the birthday bound for random GCM nonces at various message volumes; produce the graph that tells you when you *must* rotate keys.
- **mTLS mesh in miniature:** two services, a private CA, mutual auth, 1-hour cert lifetimes with automated rotation, and a chaos test that expires a cert mid-load to prove rotation works.

---

## 7.6 Supply Chain & Platform Security `[Level 3–4]`

### Concepts
- **Dependency risk:** transitive depth (your 40 direct deps → 400 real ones), typosquatting, dependency confusion (internal package names resolving to a public registry — the Alex Birsan attack), protestware/maintainer compromise (event-stream, xz-utils as the modern cautionary tale)
- **SCA & inventory:** SBOM (CycloneDX/SPDX), OWASP Dependency-Check, Snyk/Grype, and the **triage problem** — most CVEs in your report aren't reachable from your code; reachability analysis vs "upgrade everything" churn; the CVSS-score-worship trap
- **Provenance & integrity:** SLSA levels, sigstore/cosign signing, reproducible builds, pinning by hash not version range, Gradle/Maven verification metadata, locking down repository configuration
- **Secrets:** why `git-secrets`/gitleaks in CI is table stakes; the rotation problem after a leak (assume-compromised, rotate — don't just delete the commit); Vault/KMS/cloud secret managers; short-lived dynamic credentials as the endgame; secrets in env vars vs files vs memory (and what each exposes: `/proc`, crash dumps, logs)
- **Build/CI as a target:** the CI runner has your prod credentials and executes arbitrary code from PRs — think about that; `pull_request_target` footguns; least-privilege OIDC federation instead of long-lived cloud keys; protecting the release path
- **Container & runtime:** minimal/distroless base images, non-root users, read-only filesystems, dropping capabilities, image scanning, admission policy; the JVM angle — don't ship a JDK with a debugger port, don't enable JMX/JDWP on prod interfaces (remote code execution as a feature)
- **JVM-specific hardening:** the Security Manager is deprecated/removed (JEP 411) — what replaced it *(nothing at that layer — isolation moved to OS/container boundaries; know this, it's a common interview trap)*; serialization filters (`jdk.serialFilter`); `-XX:+ExitOnOutOfMemoryError`; keeping the JDK patched (and knowing *why* JDK CVEs are usually less scary than they look for server apps)
- **Zero trust in practice:** network policy as containment (recall Log4Shell needed egress), assume-breach architecture, blast-radius thinking as a security control (cells again)

### Questions & Counter-Questions
1. **Q:** Your scanner reports 340 CVEs. What do you do Monday morning?
   **Counter:** Not "upgrade everything" — why? *(Churn, breakage, alert fatigue → the real vulnerability becomes invisible.)* Build the triage framework. *(Reachable from our code paths? Exploitable given our config? Exposed to untrusted input? Compensating controls? Then: fix / accept-with-expiry / suppress-with-justification — documented.)* Who owns that decision, and how do you keep suppressions from becoming permanent? *(Expiry dates enforced in CI.)*
2. **Q:** Explain dependency confusion.
   **Counter:** Your internal artifact `com.acme:billing-core` isn't on Maven Central — an attacker publishes it there with version 99.0. What happens? *(Depends on repository resolution order/mirroring — walk through Maven's and Gradle's actual behavior.)* Fix it structurally. *(Exclusive repository content filtering, namespace ownership on the public registry, a proxying repository manager with an allowlist.)* Why is "we told everyone to configure it right" a non-answer?
3. **Q:** xz-utils: a maintainer was socially engineered over two years. What technical control stops that?
   **Counter:** *(Honestly? Almost none of the usual ones — signing, SBOMs, and scanning all say "legitimate.")* So what actually reduced exposure? *(Reproducible builds + build-from-source scrutiny caught the discrepancy; and it was found by a performance anomaly — a 500ms SSH delay. Sit with that.)* What's the organizational answer? *(Reduce dependency count, prefer boring/well-staffed deps, fund maintainers, defense in depth so one compromised lib isn't game over.)* This question is a good test of whether someone thinks in checklists or in systems.
4. **Q:** Your GitHub Actions workflow runs tests on PRs from forks and has an AWS key in secrets.
   **Counter:** Draw the attack. *(Malicious PR modifies the build script → runner executes it → exfiltrates the secret.)* Which trigger makes it worse? *(`pull_request_target` — runs with secrets in the *base* repo context.)* What's the correct architecture? *(Untrusted code never touches privileged contexts; OIDC short-lived creds scoped per-workflow; required approvals for fork workflows; separate build and deploy identities.)*
5. **Q:** JEP 411 removed the Security Manager. Doesn't that make Java less secure?
   **Counter:** What was the Security Manager actually good at, and why did nobody use it correctly? *(Applet-era sandboxing; unusable performance and complexity for server apps; a false sense of security since it never contained a determined attacker.)* Where does isolation live now? *(Process/container/VM boundaries, OS-level controls, `seccomp`, and language-level care.)* What does this teach about security controls that are too hard to use?

### Small Projects
- **Supply-chain hardening sprint** on your capstone: generate an SBOM in CI, add SCA with a *triage policy* (documented suppressions with expiry), pin dependencies by hash, sign artifacts with cosign, and add gitleaks. Write the `SECURITY.md` including your triage philosophy — this file is what a senior reviewer will actually read.
- **Dependency-confusion demo** in a sandbox: stand up a private repo + a public mirror, and demonstrate the resolution hijack, then the content-filtering fix.
- **CI escape lab:** in a throwaway repo, write the malicious-PR exfiltration attack against your own misconfigured workflow (using a fake secret). Then fix it with OIDC + trigger hygiene. You'll never misconfigure a pipeline again.
- **Hardened container:** distroless JVM image, non-root, read-only FS, dropped caps, no JDWP/JMX, egress network policy — then verify each control is actually on by trying to violate it from inside the container.

---

## 7.7 Security as an Architectural Force `[Level 4 — Staff]`

> At staff level, security stops being about finding bugs and becomes about **making whole bug classes unrepresentable**, and about the org's ability to survive being wrong.

### Concepts
- **Secure by design:** types that carry security meaning (`TenantScopedQuery`, `SanitizedHtml`, `Secret<T>` that redacts in `toString()` and refuses serialization); making the safe path the *easy* path; paved roads that bake in authN/authZ/TLS/logging so teams get security by using the platform, not by being careful
- **Structural controls > procedural controls:** repository-layer tenant scoping > "remember the WHERE clause"; egress proxy > per-service SSRF validation; short-lived creds > rotation runbooks. Rank every proposed mitigation on this axis
- **Blast radius as security:** cells, shuffle sharding, credential scoping, network segmentation — assume-breach design (ties directly to `04-staff-engineer.md` §4.3)
- **Detection & response:** security-relevant logging (auth events, authz denials, admin actions, key usage) and its overlap with your observability stack; audit logs as an *immutable, separately-owned* store; anomaly detection basics; the honest question — "how would we know?"
- **Incident response:** IR as a variant of the incident command you already practice; forensic preservation vs restoration tension; breach notification clocks (GDPR 72h) as an engineering constraint; assume-compromised credential rotation at scale (can you rotate everything in a day? Have you tried?)
- **Compliance without theater:** SOC2/ISO/PCI-DSS/GDPR as *requirements* to be engineered (data residency → architecture; right-to-erasure → crypto-shredding; audit → immutable logs), not documents to be produced; the staff skill of translating auditor-speak into design constraints — and pushing back when a control is theater
- **Privacy engineering:** data minimization as an architectural principle, PII inventory & tainting, pseudonymization vs anonymization (k-anonymity, and why "we removed names" isn't anonymization), retention as a designed feature, the AI/LLM angle — what leaves your boundary in a prompt
- **The security org interface:** working with AppSec/red teams; bug bounty triage; making security reviews a design accelerant rather than a gate; measuring what matters (time-to-patch, % on paved road, coverage of authz tests) instead of vanity metrics (CVE counts closed)
- **Risk communication to executives:** likelihood × impact in money and legal exposure; the "what would we need to believe" framing; when to say "I will not sign off on this"

### Questions & Counter-Questions
1. **Q:** Your org ships an IDOR every quarter despite training, checklists, and code review. You're the staff engineer. Fix it.
   **Counter:** Why is more training the wrong answer? *(It's a procedural control against a systematic pressure — it will lose every time under deadline.)* Design the structural fix. *(Tenant-scoped repository types that make an unscoped query not compile; RLS as backstop; an integration-test harness that auto-generates cross-tenant access attempts for every endpoint — the "authz fuzzer".)* How do you roll it out across 40 teams without a mandate? *(Make it the paved road, migrate the highest-risk service yourself, publish the incident math, then standardize once adoption proves it.)* What's your metric?
2. **Q:** "We must be SOC2 compliant by Q3." Turn that into engineering.
   **Counter:** Which controls are real risk reduction and which are theater? *(Access reviews and change management: real. Some evidence collection: theater.)* How do you get the real ones for free? *(Emit evidence from systems you already have — CI provenance, IAM as code, audit logs — instead of building a compliance side-channel.)* When do you tell leadership a demanded control is worthless, and how do you say it so they hear it?
3. **Q:** Assume you are breached right now and have been for 3 months. What do you wish you'd built?
   **Counter:** Order them: immutable audit logs in a separate trust domain, credential inventory + fast rotation, egress logging, cell isolation, backup integrity/offline copies, IR runbooks that have been *rehearsed*. Which of these does your current employer actually have? *(Ask it honestly — this question tends to reorganize someone's roadmap.)*
4. **Q:** A team wants to send customer support tickets (containing PII) to a third-party LLM API.
   **Counter:** What's your framework? *(Data classification → what actually leaves the boundary; DPA/subprocessor status; retention & training-use terms; residency; redaction pipeline and its false-negative rate; prompt injection → what can the model's output *do*; audit trail.)* Now the hard one: the model output feeds an automated action. What's the new attack surface? *(Prompt injection as privilege escalation — the model is a confused deputy with your service's permissions. Design the containment: treat model output as untrusted input, never grant the model your ambient authority.)*
5. **Q:** Rank these by real risk reduction per engineering-hour for a 200-engineer company: MFA everywhere, SAST in CI, egress network policy, short-lived cloud credentials, a bug bounty, dependency scanning, an authz test harness.
   **Counter:** Defend your top pick against my objection. Now: how does the answer change for a 5-engineer startup? For a bank? *(There is no universal ranking — and knowing that, while still committing to a defended answer for a specific context, is exactly what staff-level judgment looks like.)*

### Staff-Level Projects
- **Write the security strategy doc** for a fictional (or real) org: diagnosis (where do our incidents actually come from?), guiding policy (structural over procedural; paved road over training), 3 coherent actions, explicit non-goals, and the metric that proves it worked. Get it torn apart. Rewrite.
- **Build the authz test harness** described in Q1: a JUnit/ArchUnit-style tool that enumerates your endpoints and auto-attempts cross-tenant and privilege-escalation access, failing CI on any success. Open-source it — this is a genuinely under-served niche and a strong reputation play.
- **Run a security game day:** red-team your own capstone (or pair with a colleague who tries to break it while you defend), with a real IR exercise — detection, containment, forensics, postmortem, and credential rotation under time pressure. Then write the postmortem you'd publish.
- **Ship a `Secret<T>` / paved-road library:** types and Spring auto-config that make the secure thing automatic (redacting secrets, tenant-scoped repositories, safe HTTP client with SSRF protections, secure defaults for Jackson/XML parsers). Measure adoption in your own projects.

---

## Exit Criteria (map to your level)
- [ ] **L1:** You can threat-model a feature with STRIDE and produce a real document
- [ ] **L2:** You've exploited SQLi, XSS, SSRF, XXE, and Java deserialization *with your own hands*, and fixed each structurally
- [ ] **L2:** You can explain JWT algorithm confusion, the revocation problem, and argue *against* JWTs convincingly
- [ ] **L3:** You've built envelope encryption with KEK rotation and executed a padding-oracle attack
- [ ] **L3:** You can triage 340 CVEs with a defensible framework instead of panic
- [ ] **L4:** You've converted a recurring bug class into a structural impossibility and rolled it out by influence
- [ ] **L4:** You can tell an executive "no" with risk quantified in their language

---

## Resources for This File

### Books
| Book | Why |
|---|---|
| **The Web Application Hacker's Handbook** — Stuttard & Pinto | Dated in tooling, unmatched in attacker mindset. Read it as *thinking*, not as reference. |
| **Alice and Bob Learn Application Security** — Tanya Janca | The best practical on-ramp for engineers (Level 1–2). |
| **Real-World Cryptography** — David Wong | The right depth for engineers: what to use, what to never do. Replaces the urge to read Applied Cryptography. |
| **Serious Cryptography, 2nd ed.** — Jean-Philippe Aumasson | Go here when Wong isn't enough. |
| **Threat Modeling: Designing for Security** — Adam Shostack | STRIDE, done properly, by the person who taught Microsoft. |
| **Security Engineering, 3rd ed.** — Ross Anderson (free online) | The staff-level book: security as a socio-technical system. Enormous; read chapters as needed. |
| **Building Secure and Reliable Systems** — Google (free online) | The bridge between SRE and security; pairs perfectly with the SRE books in `06-resources.md`. |
| **Iron-Clad Java** — Manico & Detlefsen | Java-specific, though check currency against modern APIs. |

### Standards & References (bookmark, don't read cover to cover)
- **OWASP Top 10** (the awareness doc) and — more usefully — the **OWASP ASVS** (the actual requirements checklist) and **OWASP Cheat Sheet Series** (the practical fixes; the JWT, Password Storage, and SSRF sheets are excellent)
- **OWASP API Security Top 10** — closer to what actually breaks in your services (BOLA/IDOR is #1)
- **NIST SP 800-63B** — digital identity guidelines; the source that killed forced password rotation
- **CWE Top 25** — bug classes, for taxonomy
- **RFC 6749/6750/7636/9700** (OAuth2 + PKCE + current BCP), **RFC 8725** (JWT BCP) — read 8725 in full; it's short and will fix your JWT code
- **SLSA framework** (slsa.dev), **sigstore** docs

### Blogs, People, Tooling
- **Portswigger Web Security Academy** (free, hands-on labs) — the single best way to learn attacks; do the SSRF, JWT, and OAuth modules
- **Portswigger Research** & **James Kettle** — the frontier of web attack research (request smuggling, etc.)
- **Snyk / GitHub Security Lab / Google Project Zero blogs** — real vulnerability write-ups; Project Zero for how deep the rabbit hole goes
- **Filippo Valsorda** (filippo.io) — crypto engineering judgment
- **Latacora blog** ("Cryptographic Right Answers") — the pragmatic "just use this" reference
- **tl;dr sec** newsletter — weekly AppSec signal
- **Tools to be fluent in:** Burp Suite / OWASP ZAP, ysoserial, jwt_tool, gitleaks, Trivy/Grype, semgrep, Error Prone security checks

### Codebases to Read
| Project | What to read |
|---|---|
| **Spring Security** | The filter chain, `AuthenticationManager`, method-security interceptors — the reference implementation of "security as architecture" |
| **Google Tink** | The API design itself: how they made misuse hard. Study this if you ever design a security-sensitive API |
| **Keycloak** | A full OIDC provider in Java; read the token issuance and validation paths |
| **Bouncy Castle** | When you need a primitive the JDK lacks — and to see how much complexity you're avoiding by not writing it |
| **OpenFGA / SpiceDB** | Zanzibar-style authorization in practice |
| **ysoserial** | Read the gadget chains. This will change how you look at every `readObject` forever |

### The Weekly Loop
- **Weekly:** one Portswigger lab or one vulnerability write-up
- **Monthly:** one OWASP cheat sheet read in full; re-triage your own projects' dependencies
- **Quarterly:** threat-model something you own; try to break a colleague's service (with permission!)
- **Yearly:** re-read your threat models — the system changed, the threats did too
