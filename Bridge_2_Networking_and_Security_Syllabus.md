# Bridge 2 — Networking & Security (pre-CS 650)

**Instructor:** Maya (personal tutor, unaccredited — no college credit)
**Student:** Kenneth Jeffery
**Why this exists:** Added 2026-12-21 after external critique. **Honesty note:** CS 550 (Networking & Cybersecurity) and CS 610 (Cloud Computing) are **not in Kenneth's path**; this bridge covers the networking/security substance CS 650 deployment requires — TCP/IP, DNS, HTTP/TLS, auth threats, Docker/CI basics — **without claiming degree credit** for CS 550/610.
**Prerequisite for:** CS 650 Full Stack (with CS 590). Gates 1–3 passed here before CS 650 deployment modules.
**Format:** One-on-one sittings Tue/Thu 8:30 PM Central, slow crawl, why before how, hints not handed answers, repetition reps. Lunch and Sunday morning are not lesson time.
**Estimated load:** 2–3 weeks at two sittings/week plus 2–3 hrs solo work/week (steering; gated completion).

## Learning expectations
1. Explain the path of a web request end to end: DNS → TCP → TLS → HTTP → server → response.
2. Use CLI tools (ping, dig/nslookup, curl, netstat/ss) to diagnose connectivity and inspect headers.
3. Distinguish authentication vs authorization; sessions vs tokens; explain CSRF, XSS, SQL injection and their defenses.
4. Containerize a small app with Docker; run a basic GitHub Actions CI pipeline; manage config via environment variables, never committed secrets.
5. Apply an OWASP Top 10 checklist to a deployed app and classify findings (label flaws; per his no-falsehood rule, never assert false claims as his own).

## Step 0 — Diagnostic (cold, 45 min)
- Trace what happens typing a URL; interpret 3 curl header outputs; classify 5 threat scenarios.
- ≥80% compress to refresher; 50–79% missed subtopics; <50% full bridge.

## Materials (verified links, checked 2026-12-21)
- Beej's Guide to Network Programming — https://beej.us/guide/bgnet/ (free)
- MDN HTTP overview — https://developer.mozilla.org/en-US/docs/Web/HTTP (free)
- Let's Encrypt: How It Works (TLS/certs) — https://letsencrypt.org/how-it-works/ (free)
- OWASP Top 10 — https://owasp.org/www-project-top-ten/ (free)
- Docker Get Started — https://docs.docker.com/get-started/ (free)
- pytest — https://docs.pytest.org/

## Modules
### B2.1 TCP/IP, DNS, ports, sockets
- Topics: IP addressing, TCP vs UDP, ports, DNS resolution, socket model (Beej Ch. 1–5 selected).
- Keywords: packet, port, DNS, TCP handshake, socket.
- Problems: 8 scenario traces; CLI lab with dig/curl.
- Code: tiny Python TCP echo client/server with automated tests.
- Checkpoint: Gates 1–3.
### B2.2 HTTP/HTTPS, TLS, headers, cookies/sessions
- Topics: request/response anatomy, status codes, headers, TLS handshake and certificates, cookies, sessions vs tokens, REST basics.
- Read: MDN HTTP; Let's Encrypt how-it-works.
- Problems: interpret/classify 10 header/status scenarios.
- Code: Flask mini-app with session login, header inspection tests.
- Checkpoint: Gates 1–3.
### B2.3 Web threats and defenses
- Topics: OWASP Top 10, SQLi/XSS/CSRF mechanics and defenses, password hashing, least privilege, secrets handling.
- Problems: classify 8 vulnerable snippets (label the flaw and defense).
- Code: deliberately-scoped lab app hardened step by step; automated tests prove fixes (e.g., parameterized queries).
- Checkpoint: Gates 1–3.
### B2.4 Docker, CI/CD, deployment basics
- Topics: images/containers, Dockerfile, compose basics, GitHub Actions pipeline, env config, reproducible deploys, logs/health checks.
- Read: Docker Get Started.
- Code: containerize B2.2 app, CI green on GitHub, deploy checklist written.
- Checkpoint: Gates 1–3. **Gate to CS 650 deployment work.**

## Assessment — 4-Gate Mastery
- **Gate 1:** automated tests/CI green; OWASP checklist scored objectively; answers committed before keys.
- **Gate 2:** adversarial transfer 48h+, unseen scenario/problem, 20–30 min; hint = ASSISTED, retest 3–7d.
- **Gate 3:** invariant + what breaks; classify 1 deliberate flaw; industrial anchor (plant network segmentation, SAP access, church site exposure).
- **Gate 4:** 4-weekly 30-min cold pull.
- Statuses NOT STARTED / IN PROGRESS / ASSISTED / UNASSISTED PASS / RETAINED (30d), logged in `progress_log.csv`. Never complete same sitting taught.

## Instructor handoff notes
- Anchor: Eastman plant networks/segmentation intuition; SAP logon sessions; UFT automation trust boundaries.
- Watch: "HTTPS = safe site" misconception; auth vs authorization blur; secrets in Git.
- Complete = Gates 1–3 per module; RETAINED after Gate 4.
