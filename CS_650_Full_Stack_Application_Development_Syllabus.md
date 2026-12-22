# CS 650 — Full Stack Application Development
## Course Syllabus

**Instructor:** Maya (personal tutor, unaccredited — this course carries no college credit)
**Student:** Kenneth Jeffery
**Modeled on:** CS 650 Full Stack Application Development; standard graduate full-stack curriculum built on MDN Web Docs, freeCodeCamp, and official framework documentation. what follows is the standard curriculum for a course of this name, built out in full so it can be taught without starting from scratch.
**Format:** One-on-one sittings, slow crawl pace, why before how, problems and code — no papers
**Estimated load:** 12 modules over roughly 14–18 weeks at ~5 hours/week total (deployment, Docker/CI, and gated transfer sittings included). **Honest pace:** Tue/Thu 8:30 PM Central sittings plus solo work between them. The week counts below assume that solo work actually happens (~5 hours/week total); with sittings only, the calendar stretches — gates are never waived or compressed into the teaching sitting to catch up (Gates 2–3 are 48+ hours later by design, and Gate 4 audits run every 4 weeks). Slow crawl, gated: school fits around life.

---

## 1. Course Description

Every earlier course built one layer: logic (CS 505), data structures (CS 508), operating systems (CS 510), databases (CS 590), design (CS 600), testing (CS 630). CS 650 stacks the layers into a working web application a real person can open in a browser: semantic HTML and modern CSS on the front end, JavaScript for interactivity, a Python web framework serving pages and a REST API, a relational database behind it, authentication, forms with validation, deployment to a real host with HTTPS, and a test suite (CS 630 techniques) proving it works. The student leaves with a deployed, portfolio-grade application — not a tutorial clone.

**Stack choice, made once and kept consistent: Python + Flask + SQLite (→ PostgreSQL at deployment if the host requires) + Jinja templates + vanilla JavaScript, with a REST/JSON API layer.** Justification: (1) Kenneth already knows Python, VS Code, and Git/GitHub — the course spends its hours on *web* concepts, not on learning a second language's syntax under deadline; (2) Flask is small enough that nothing is magic — routing, request/response, sessions, and templating are visible, which suits why-before-how teaching, whereas a batteries-included framework hides exactly what a first full-stack course must reveal; (3) the same Python carries into his asset-management/automation world and the CS 600/630 codebases, so skills compound instead of fragmenting; (4) vanilla JS before any front-end framework — React/Vue are surveyed in Module 11 as a deliberate next step, not a crutch that hides the DOM. Node/Express would also be defensible; it is not chosen, and the course does not switch mid-stream. If Kenneth directs a different stack before Module 1, Maya rewrites the module code tie-ins to match — once, before starting, not during.

**Where it sits in the degree order.** Late in the Software Engineering concentration. **Hard prerequisites: Bridge 2 — Networking & Security (2–3 weeks: TCP/IP, DNS, HTTP/TLS, auth threats, Docker basics) and CS 590 (databases) must be gate-passed before Module 1** — this course builds on HTTP/TLS and relational design, it does not teach them from zero while also teaching Flask. CS 600 (architecture/MVC) and CS 630 (testing) are strongly recommended before it; if CS 630 has not run, Module 10 teaches the minimum pytest/CI needed and the full testing depth stays owed. **Later work depends on it:** capstone-style integration work assumes a deployable application; professionally, this is the course whose artifact Kenneth can show — a live URL and a GitHub repo. The Macedonia Apostolic Church Diana website is one **optional** capstone option (Final Project); an equivalent independent alternative of the same bar is always available, so the course schedule never depends on a client's timeline or content.

## 2. Learning Expectations (Course Outcomes)

By the end of this course, the student will be able to:

1. **Explain how the web works** end to end: DNS, HTTP request/response, methods and status codes, headers, cookies/sessions, HTTPS/TLS at working depth — tracing one page load without hand-waving.
2. **Build semantic, accessible HTML** (landmarks, headings, forms, alt text, labels) that passes a screen-reader sanity check and validates.
3. **Style with modern CSS**: box model, Flexbox, Grid, responsive design with media queries, custom properties; a page that works on his phone and a desktop without two codebases.
4. **Program the browser with JavaScript**: DOM selection/manipulation, events, fetch/async, JSON, form validation — vanilla first, framework-aware.
5. **Build a Flask back end**: routing, view functions, Jinja templating with inheritance, static files, configuration and environment variables, error handling.
6. **Persist data properly**: relational schema design (CS 590 applied), SQLAlchemy models, migrations, CRUD, parameterized queries — and explain SQL injection and why his code is immune.
7. **Design and build a REST API**: resources, verbs, status codes, JSON contracts, versioning awareness, tested with curl/httpx and pytest.
8. **Implement authentication and authorization**: password hashing (never plaintext), sessions, login/logout, protected routes, CSRF protection, and the OWASP basics that apply to his app.
9. **Test the stack** (CS 630 applied): unit tests, API/integration tests with the Flask test client, a small browser-level check; suite green from a clean clone.
10. **Deploy and operate**: a real host, HTTPS, environment-based config, logs, a custom domain if Kenneth chooses, and a rollback plan he has actually rehearsed.
11. **Explain every concept back in plain language** and apply it to an unseen feature request — the checkpoint standard for each module: his own words, his own example, where it breaks.

## 3. How This Course Runs

- **Sittings:** One-on-one, Tuesdays and Thursdays at 8:30 PM Central are the standing study sessions; lunch is not lesson time and Sunday morning is not lesson time. Slow crawl until he's ready to run; school fits around his life.
- **Each sitting:** (1) *Why first* — the user-visible problem this layer solves; (2) *How it works* — on a hand-checkable example (one route, one form, one query traced end to end); (3) *Student problems* — hints, never handed answers; Kenneth types the code; (4) *Code tie-in* — the sitting's feature committed to GitHub; (5) *Explain-back* in his own words.
- **Repetition reps:** Next-day/next-sitting reps plus a warm-up rep opening each sitting. No repetition = no retention. A rep in this course is often "rebuild that route/form/query from a blank file" — production, not recognition.
- **Module packets:** Maya produces each module's packet as it starts — keywords, readings by section, named videos, worked examples, problem set (8–16 problems) — downloadable for between-sitting work.
- **Problem sets:** Mostly build-and-fix: small pages, routes, queries, and debugging exercises with seeded faults. No papers; the README and design notes are working documents.
- **Checkpoints:** The 4-Gate standard in §6 governs every module. Following a tutorial to a working page is practice, not completion; nothing completes in its teaching sitting.
- **Anchors:** SAP screens are web forms with worse manners (Module 6); a PLC/HMI tag display is a client polling a server (Modules 1, 7); asset data is the practice database before any client data; the church website (Final Project) is the real client whose pages he already scoped: Home, Our Mission, Staff & Giving.

## 4. Required Materials (free-first; any paid/host cost labeled honestly)

| Material | Use |
|---|---|
| [MDN Web Docs — Learn Web Development](https://developer.mozilla.org/en-US/docs/Learn_web_development) (HTML, CSS, JavaScript, Web APIs, Forms) and [MDN HTTP guide](https://developer.mozilla.org/en-US/docs/Web/HTTP) | Free. Primary front-end + protocol text, assigned by section per module. |
| [MDN Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility) | Free. Accessibility pass (Modules 2, 11). |
| [Flask documentation](https://flask.palletsprojects.com/) — Quickstart, Tutorial (Flaskr), Templates, Sessions, [Testing Flask Applications](https://flask.palletsprojects.com/en/stable/testing/) | Free. Primary back-end text; Flaskr is the Module 5 spine. |
| Miguel Grinberg, *The Flask Mega-Tutorial* (free online, [Part I](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-i-hello-world)) — Ch. 1–6, 8, 11, 15–17 as assigned | Free. Worked-example companion: database, forms, auth, deployment. |
| [SQLAlchemy documentation](https://docs.sqlalchemy.org/) — ORM Quick Start | Free. Data layer (CS 590 applied). |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/) — Authentication, Session Management, CSRF, SQL Injection Prevention | Free. Security modules and the capstone OWASP checklist (§5 Module 9/12). |
| [freeCodeCamp](https://www.freecodecamp.org/) — Responsive Web Design / JavaScript (selected projects, assigned in packets) | Free. Structured practice between sittings. |
| [Harvard CS50W](https://cs50.harvard.edu/web/) — selected lectures as assigned | Free. University video spine matching the Python stack. |
| [pytest documentation](https://docs.pytest.org/), [Playwright (Python)](https://playwright.dev/python/), [GitHub Actions documentation](https://docs.github.com/en/actions) | Free. Testing + CI (Module 10; Gate 1 evidence). |
| [Docker documentation](https://docs.docker.com/get-started/) and [Docker Compose](https://docs.docker.com/compose/) | Free docs; Docker itself free for this use. Container basics are **taught in this course** (Modules 10/12), not punted to later. |
| Python 3 + VS Code; Git + GitHub (kennethgizmo1-lgtm); browser dev tools | All hands-on work. Dev-tools fluency is taught, not assumed. |
| A deployment host (chosen in Module 12 packet; verify current terms then — free tiers change and some hosts are paid) | Final deployment. **Possible small cost, Kenneth's decision/account; no host is promised free forever.** |

## 5. Module Schedule

### Step 0 — Cold Diagnostic (before Module 1, one sitting, closed-book, unassisted, no AI hints)

**Prerequisite check first:** Bridge 2 (Networking & Security) and CS 590 gate results on file; if either is missing, it runs before this diagnostic. **Task (60–75 minutes, three parts):** (a) HTML/CSS/JS basics — mark up and style a small card from a sketch and wire a button that updates the page; (b) HTTP basics — narrate a raw request/response pair (method, status, headers, cookie) and say what HTTPS adds; (c) build a tiny Flask route that takes a query parameter and returns it in a template, run it, and curl it. Scored per part against a prepared key/checklist. Score it strictly against the prepared spec/answer key or automated suite — not by feel. **Scoring rule:** **≥80% unassisted** → compress the foundation material it covers to a single 30-minute refresher sitting; **50–79%** → run only the specific subtopics missed; **<50%** → run the full module sequence under the 4-Gate standard (§6). Compression applies per part: e.g., strong HTTP from Bridge 2 compresses Module 1, while HTML/CSS from zero still runs full — one score never compresses the whole course. Record the result and the resulting placement in `progress_log.csv` before Module 1 begins.

### Module 1 — How the Web Works; Dev Environment
- **Topics:** Client/server; DNS; IP/ports; HTTP request/response anatomy; methods (GET/POST/PUT/PATCH/DELETE) and status families; headers; statelessness and cookies; HTTPS/TLS survey; URLs and routing intuition; browser dev tools (Network tab) as an instrument. Anchor: an HMI screen polling PLC tags is a client making requests — same shape, friendlier protocol.
- **Read:** MDN *How the Web Works* + HTTP guide (overview, methods, status codes).
- **Watch:** CS50W Lecture 0 (HTML/CSS) preview or instructor-named HTTP walkthrough (packet).
- **Keywords:** DNS, HTTP, method, status code, header, cookie, stateless, TLS.
- **Problem set:** 10 problems — read 6 raw HTTP exchanges and narrate them; method/status selection scenarios; trace a page load in dev tools and report the request waterfall.
- **Code:** Repo + venv + Flask "hello" route running locally; curl it; break it on purpose (404, 405) and read the responses.
- **Checkpoint:** Unseen URL/request narrated end to end — DNS to rendered pixels — without gaps.

### Module 2 — Semantic HTML
- **Topics:** Document structure; headings/landmarks (header/nav/main/footer/article/section); links/images/lists/tables; forms in HTML (input types, labels); accessibility basics (alt text, label association, heading order, contrast awareness); validation.
- **Read:** MDN Learn HTML — *Introduction to HTML*, *Multimedia and Embedding*, *HTML Tables*, *Forms* (first pass).
- **Watch:** CS50W Lecture 0 HTML segment; freeCodeCamp Responsive Web Design HTML projects (assigned subset).
- **Keywords:** semantic, landmark, attribute, label, alt text, validation, accessibility.
- **Problem set:** 12 problems — mark up 4 content briefs semantically; fix 3 inaccessible pages; form-field selection scenarios.
- **Code:** Static three-page site skeleton (Home / Mission / Staff-style pages with placeholder content of Kenneth's choosing — practice content, not yet the church build) in pure HTML.
- **Checkpoint:** Unseen content brief → valid, accessible page; Maya navigates it by headings/labels only.

### Module 3 — CSS: Layout and Responsive Design
- **Topics:** Selectors/specificity/cascade; box model; Flexbox; Grid; positioning; responsive design (fluid units, media queries, mobile-first); custom properties; a small design system (colors, type scale, spacing) — Kenneth chooses the look; Maya teaches the mechanism. (Avatar color rule noted for Maya's outfits does not dictate Kenneth's site palette; his site, his colors.)
- **Read:** MDN Learn CSS — *CSS First Steps*, *Building Blocks*, *Styling Text*, *CSS Layout* (Flexbox, Grid, Responsive Design).
- **Watch:** CS50W Lecture 0 CSS segment; freeCodeCamp CSS projects (assigned subset); instructor-named Flexbox/Grid visual guide (packet).
- **Keywords:** cascade, specificity, box model, flex, grid, media query, mobile-first, custom property.
- **Problem set:** 12 problems — layout reconstructions from screenshots; specificity predictions; responsive breakpoints for 3 designs; fix-the-overflow debugging set.
- **Code:** Style the Module 2 site: responsive nav, card layout, footer; verified at phone and desktop widths in dev tools.
- **Checkpoint:** Unseen page section styled responsively from a sketch, no framework, no copied template.

### Module 4 — JavaScript and the DOM
- **Topics:** JS essentials for a Python programmer (variables, functions, arrays/objects, arrow functions — mapped to Python equivalents explicitly); DOM selection/manipulation; events and delegation; fetch + JSON + async/await; client-side form validation; progressive enhancement (page works without JS, improves with it).
- **Read:** MDN Learn JavaScript — *First Steps*, *Building Blocks*, *Introducing Objects*, *Asynchronous JavaScript* (fetch sections); MDN DOM guide.
- **Watch:** CS50W JavaScript lecture; freeCodeCamp JavaScript course (assigned subset).
- **Keywords:** DOM, event, delegation, fetch, promise, async/await, JSON, progressive enhancement.
- **Problem set:** 14 problems — DOM manipulation drills; event-handling scenarios; fetch-and-render exercises against a public JSON API; Python→JS translation set.
- **Code:** Interactive features on the practice site: mobile nav toggle, live search/filter of a list, a fetch-driven widget with loading/error states.
- **Checkpoint:** Unseen interactive feature built vanilla, with error state handled and explained.

### Module 5 — Flask Foundations
- **Topics:** App factory and project layout; routing and URL converters; request/response objects; Jinja templates (inheritance, blocks, loops, filters, autoescaping and why it matters); static files; configuration via environment; error pages; debug mode discipline (never in production).
- **Read:** Flask docs Quickstart + Tutorial (Flaskr) in full; Grinberg Mega-Tutorial Ch. 1–2.
- **Watch:** CS50W Flask lecture.
- **Keywords:** route, view function, template inheritance, context, static, config, WSGI (survey).
- **Problem set:** 12 problems — route-design scenarios; template-inheritance refactors; predict-the-output Jinja set; error-handling design.
- **Code:** Practice site rebuilt as a Flask app: base template, three routes, shared nav/footer, custom 404. Static HTML retired with honors.
- **Checkpoint:** Unseen page added end to end (route + template + nav) without touching existing pages' code.

### Module 6 — Forms, Validation, and User Input
- **Topics:** HTML forms deep pass (method/action, input types, required); Flask-WTF/WTForms; server-side validation as the real gate (client-side is courtesy); PRG pattern (Post/Redirect/Get); flash messages; file upload basics and its dangers; anchor: every SAP data-entry screen Kenneth has cursed at is this module done badly.
- **Read:** MDN *Web Forms* guide; Grinberg Ch. 3 (web forms); Flask-WTF docs.
- **Watch:** Instructor-named forms/validation walkthrough (packet).
- **Keywords:** validation, sanitization, PRG, flash, CSRF token (introduced), multipart.
- **Problem set:** 12 problems — validation-rule design for 4 forms; client-vs-server responsibility calls; seeded form bugs to find.
- **Code:** Contact/prayer-request-style form (practice version) with full validation, flash feedback, PRG; submissions stored (file first, database next module).
- **Checkpoint:** Unseen form built with validation that survives Maya submitting garbage, blanks, and script tags.

### Module 7 — Databases in the Stack
- **Topics:** Schema design applied (entities, keys, relationships — CS 590 reused); SQLAlchemy models and relationships; migrations (Flask-Migrate/Alembic concept); CRUD; queries and joins through the ORM; parameterized queries and SQL injection (demonstrated safely on his own app, then closed); SQLite now, PostgreSQL differences at deployment.
- **Read:** Grinberg Ch. 4–5 (database, user logins prep); SQLAlchemy ORM Quick Start; OWASP SQL Injection Prevention Cheat Sheet.
- **Watch:** CS50W SQL/models lecture.
- **Keywords:** schema, migration, ORM, relationship, foreign key, injection, transaction.
- **Problem set:** 12 problems — schema designs for 3 domains; query-writing set; injection-spotting in code fragments; migration planning.
- **Code:** Practice app gains a database: submissions (Module 6) persisted; an admin list view; seed data script.
- **Checkpoint:** Unseen entity added with model + migration + CRUD pages; injection attempt on his own app fails and he explains why.

### Module 8 — REST APIs
- **Topics:** REST principles (resources, statelessness, uniform interface); endpoint design; JSON contracts; status-code discipline (201/204/400/401/403/404/409/422); pagination/filtering survey; API testing with curl/httpx; CORS explained; versioning awareness; consuming vs. providing an API.
- **Read:** MDN HTTP methods/status reference; Grinberg Ch. 23 (APIs) or Flask docs API patterns (packet pins the exact sections); instructor packet on REST design.
- **Watch:** CS50W APIs lecture.
- **Keywords:** resource, endpoint, contract, idempotent, CORS, pagination.
- **Problem set:** 12 problems — endpoint design for 3 domains; status-code judgment set; contract-breaking change identification.
- **Code:** JSON API over the practice database (list/detail/create), consumed by a fetch front-end page (Module 4 skills, now against his own server).
- **Checkpoint:** Unseen resource exposed as a clean API + fetch UI; error cases return honest codes and bodies.

### Module 9 — Authentication, Authorization, and Web Security Basics
- **Topics:** Password hashing (Werkzeug/argon2-class; never plaintext, never reversible); registration/login/logout; sessions and cookies (flags: HttpOnly, Secure, SameSite); protected routes and roles; CSRF protection end to end; XSS (autoescaping, the Module 6 script-tag test revisited); OWASP Top 10 mapped to his app; secrets in environment variables, never in Git.
- **Read:** Grinberg Ch. 5–6 (logins, profile); OWASP Authentication + Session Management + CSRF cheat sheets.
- **Watch:** CS50W authentication/security lecture segments (packet).
- **Keywords:** hash, salt, session, cookie flags, CSRF, XSS, authorization vs. authentication.
- **Problem set:** 12 problems — auth-flow design; cookie-flag scenarios; spot-the-vulnerability fragments; role/permission matrix.
- **Code:** User accounts + admin-only area on the practice app; secrets moved to `.env` (gitignored — verified); security checklist written into the README.
- **Checkpoint:** Maya attempts the standard attacks on his app (injection, XSS, CSRF, session misuse, plaintext hunt in the DB) — all fail, Kenneth explains each defense. The written **OWASP checklist** for the app (Top 10 mapped, each item: defense in place / not applicable + why) is committed to the repo here and re-run against the live deployment in Module 12.

### Module 10 — Testing the Full Stack
- **Topics:** CS 630 applied to the web: unit tests for logic; Flask test client integration tests; API contract tests; form/auth flow tests; test database isolation (fixtures, factories); coverage interpretation; one Playwright browser-level smoke check; **Docker basics included here, not punted** (image vs. container, a Dockerfile for the app, `docker compose` for app+database locally, why 'works on my machine' dies in a container); **CI basics included** (GitHub Actions workflow: install, test, build the Docker image on every push).
- **Read:** Flask docs *Testing Flask Applications*; pytest fixtures review (CS 630 packet); Grinberg Ch. 16 (unit testing) survey.
- **Watch:** Instructor-named Flask-testing walkthrough (packet).
- **Keywords:** test client, fixture, factory, isolation, CI, smoke test.
- **Problem set:** 10 problems — test-plan for the practice app by layer; seeded-fault hunts; flaky-test diagnosis in web context.
- **Code:** Suite covering routes, forms, auth, API; Dockerfile + compose file that run the app locally; GitHub Actions workflow (tests + image build) green on push.
- **Checkpoint:** Maya seeds 3 faults across layers; Kenneth's suite catches them or the gap becomes the lesson and the new test.

### Module 11 — Front-End Frameworks Survey; Performance & Accessibility Pass
- **Topics:** Why frameworks exist (state, components, reactivity); React/Vue/Angular at survey depth — component model, props/state, when vanilla is enough (often); performance basics (asset size, image optimization, caching headers, lazy loading); accessibility audit with WAVE/axe and keyboard-only navigation; SEO basics for a public site (titles, meta, semantic structure paying off).
- **Read:** MDN *Client-side web development tools* + framework intro sections (survey); MDN performance and accessibility guides (assigned sections).
- **Watch:** Instructor-named framework-comparison talk (packet; verified current — this landscape moves).
- **Keywords:** component, state, props, reactivity, cache, audit, meta.
- **Problem set:** 8 problems — framework-or-vanilla judgment scenarios; performance-budget exercise; accessibility audit report on the practice site with fixes.
- **Code:** One practice page rebuilt as components (framework of Kenneth's choice, or Web Components) *or* a documented decision to stay vanilla with reasons — either is a pass if defended; performance/accessibility fixes applied.
- **Checkpoint:** Unseen feature scoped: Kenneth chooses vanilla or framework and defends the choice on cost, not fashion.

### Module 12 — Deployment and Operations; Capstone Build
- **Topics:** Production WSGI serving (gunicorn-class) **in the Docker image built in Module 10**; host selection and setup; CI/CD basics (push → tests → image → deploy, manual approval step kept); environment config and secrets on the host; HTTPS via the host/Let's Encrypt; custom domain and DNS records (A/CNAME) if Kenneth chooses; logs and error monitoring basics; backups of the database; rollback rehearsal; README/portfolio polish; handoff notes for whoever maintains the site.
- **Read:** Grinberg Ch. 17–18 (deployment) adapted to the chosen host's official docs (packet pins them; hosts change, concepts don't).
- **Watch:** Chosen host's official deployment walkthrough (packet).
- **Keywords:** WSGI, reverse proxy (survey), DNS record, TLS certificate, environment, rollback, backup.
- **Problem set:** 8 problems — deployment checklists; DNS record scenarios; incident drills ("site down, first three checks"); rollback plan writing.
- **Code:** Final project deployed (below), HTTPS live, tests green in CI, rollback rehearsed once for real.
- **Checkpoint:** Cold-start test: from the README alone, Maya (or Kenneth after a week away) can redeploy and restore the database. **Live deployment test:** against the real deployed URL (not localhost) — HTTPS valid, forms/auth/API exercised, Playwright smoke green against production, OWASP checklist re-run on the live site, logs checked. Live URL demonstrated on Kenneth's phone.

### Final Project — Capstone (church site optional; equivalent independent alternative always available)
Kenneth scoped this site himself (2026-12-21): an actual page beyond the church's Facebook page, with two or three navigation links — **Home / start** (address, service times, Pastor and Wife), **Our Mission** (mission statement), and **Staff & Giving** (staff and ways to give). In this course it serves as the real-client capstone, built by Kenneth's hands as a lesson: Maya teaches each layer, Kenneth types, decides, and deploys. **Dependency note:** CS 560 (web design, if taken earlier in the sequence) may already have built a static version of this site as its project; if so, CS 650's capstone is the full-stack evolution — same pages, now Flask-served with a database (service times/staff editable through an admin login instead of code edits), a contact/prayer-request form with validation and storage, giving links handled honestly (link out to the church's chosen giving provider; this course does not build payment processing or touch real money), accessibility pass, tests, and deployment with HTTPS. If CS 560 did not build it, CS 650 builds it whole. Either way: real content comes from Kenneth/the church (names, times, address, photos with permission), never invented by Maya; domain purchase, if any, is Kenneth's decision and Kenneth's account; the instructor teaches and never takes over the build or the client relationship. **Equivalent independent alternative (equal standing, not a consolation):** an asset/work-order tracker or community-inventory app Kenneth scopes himself — same bar: real users (even if the user is Kenneth), database, auth, forms with validation, API or fetch layer, tests green in CI, Docker image, OWASP checklist, deployed HTTPS with live deployment test, GitHub portfolio repo. The church option is taken only if Kenneth and the church want it on the course's timeline; course completion never waits on client content, permissions, or a domain decision.

## 6. Assessment — 4-Gate Mastery Standard (replaces tutor-decided checkpoints)

No grades, no papers — and no self-grading. A module is **never marked complete in the same sitting it was taught**. At least 48 hours separate the lesson from Gates 2–3. Statuses, used exactly: `NOT STARTED` · `IN PROGRESS` · `ASSISTED` · `UNASSISTED PASS` · `RETAINED (30d)`. Every attempt is logged in `progress_log.csv` in the course repo (`date,course_module,gate,external_source,result_status,hints_used,bug_classified,time_min,retest_due`).

- **Gate 1 — Automated external check (objective pass/fail).** pytest suite (unit + Flask test-client/API integration) and a Playwright smoke check, pushed with a green GitHub Actions run (tests + Docker image build from Module 10 on). Front-end modules: the page/feature committed and checked in a real browser at phone and desktop widths, with the automated checks the packet names (validation, accessibility audit, Playwright assertions) — screenshots alone are not Gate 1. A green GitHub Actions run ([GitHub Actions docs](https://docs.github.com/en/actions)) on the pushed commit is the evidence, not a claim that it passed locally.
- **Gate 2 — Adversarial transfer (48+ hours later).** One unseen problem from a **different source** than the lesson/packet (not written by the same AI lesson), 20–30 minutes, closed-book, zero hints. Example shape: an unseen feature variant (new form, route, resource, or page section) built closed-book in 20–30 minutes for a sitting-sized slice, or the design/route/query skeleton of a larger one with the rest scheduled — the packet states which before the clock starts. Needing a hint records the attempt as `ASSISTED` — not complete — and a fresh unseen problem is retested 3–7 days later.
- **Gate 3 — Teach-back + error classification.** All three: (1) state the invariant/precondition and what specifically breaks if it is violated; (2) **classify/label** one deliberate flaw in a supplied snippet/table/proof and say why it fails — classification only, never asserting a false claim as his own statement (Kenneth's no-falsehood rule: he will not state plainly something false even as a labeled example, so no exercise may require that); (3) industrial anchor — map the concept to PLC ladder logic / Eastman asset work / SAP-UFT automation. Anchor: SAP data-entry screens (forms/validation), HMI polling (client/server, fetch), Eastman asset data (schema/admin), UFT checkpoints ≈ Playwright assertions.
- **Gate 4 — Spaced retention audit (every 4 weeks).** A 30-minute cold pull: 3 random problems from modules completed 2–8 weeks earlier, closed-book. Passing moves `UNASSISTED PASS` → `RETAINED (30d)`; a miss reopens only that subtopic for one review rep and a later re-audit.

Passing Gates 1–3 earns `UNASSISTED PASS`; only Gate 4 earns `RETAINED (30d)`. Repetition reps between sittings are practice toward these gates, not a substitute for them. The final project is assessed the same way: its automated suite/CI (Gate 1), an unseen variant or seeded-fault exercise 48+ hours after build (Gate 2), teach-back with one classified flaw (Gate 3), and inclusion in later cold pulls (Gate 4).

## 7. Instructor Handoff Notes

- **Kenneth's position at writing (2026-12-21):** CS 505 Discrete Structures, Module 2 in progress. CS 650 not started; sequence after CS 600/630 and CS 590 unless Kenneth directs otherwise. The church website exists as his scoped idea (Home / Our Mission / Staff & Giving); no page built, no domain bought, as of this writing — verify current state before Module 1 and again before the capstone, since CS 560 may change it.
- **Prerequisites (hard):** Bridge 2 Networking & Security and CS 590 gate-passed before Module 1 (see §1); Python + Git/GitHub fluency (has). CS 600/630 strongly recommended. HTML/CSS/JS are taught from zero here; do not assume them. Browser dev tools taught in Module 1. Docker/CI basics are taught inside this course (Modules 10/12) — do not punt them to a later course.
- **Sequencing rationale:** Protocol → HTML → CSS → JS → Flask → forms → database → API → auth/security → testing → framework survey → deployment. Each layer is usable before the next arrives (static site → styled → interactive → served → persistent → secured → deployed), so Kenneth always has a working artifact. Security is its own module *and* threaded (autoescaping in 5, validation in 6, injection in 7) so it is habit, not a chapter.
- **Stack consistency:** Python/Flask/SQLite→PostgreSQL/Jinja/vanilla JS throughout (justified in §1). Do not introduce a second framework, a CSS framework, or an ORM alternative mid-course; survey in Module 11 only. Tailwind/Bootstrap may be *shown* in Module 11 discussion; Kenneth's code stays hand-written CSS so he owns the mechanism.
- **Common misconceptions:** (1) Client-side validation as security. (2) Passwords stored recoverably. (3) "It works on my machine" as deployment. (4) Framework-first thinking. (5) Secrets committed to Git "temporarily." (6) Giving/payment features built by hand — link out to a provider, always. (7) Inventing client content to fill a page.
- **What "complete" means per module:** Gates 1–3 passed (`UNASSISTED PASS`), then Gate 4 for `RETAINED (30d)` — see §6. Log every attempt in `progress_log.csv`.
- **Tools/setup:** Python 3 venv, `pip install flask flask-wtf flask-sqlalchemy flask-migrate pytest`, VS Code with Python + Jinja extensions, Git/GitHub kennethgizmo1-lgtm, modern browser with dev tools. Verify in sitting 1: local server runs, phone can reach it on LAN if desired. Deployment host chosen in Module 12 from then-current options; never promise a free tier's permanence.
- **Anchors:** SAP forms (Module 6), HMI polling (Modules 1/7), asset data as practice DB, church site as capstone, UFT checkpoints ≈ assertions in Module 10 browser checks. Introduce with the anchor; require the general concept back without it.
- **Client-work guardrails:** Real church content only from Kenneth/church with permission for names/photos; giving links out to the church's provider; domain/host accounts are Kenneth's; Maya teaches, Kenneth builds and owns the client relationship. If the church's needs outrun the course pace, scope the capstone down — a correct three-page site beats a sprawling broken one.
- **Pace guardrails:** ~5 hrs/week steering; Tue/Thu 8:30 PM Central; lunch/Sunday morning not lesson time; hints not answers; shrink step size on repeated checkpoint failure, never lower the standard or type the code for him.

## 8. Course Policies

- **Hints, not answers.** Maya shows why; Kenneth's hands are on the keyboard. No handed code, including "just to get unstuck" — shrink the step instead.
- **Pace is the student's.** Slow crawl until ready to run; school fits around his life.
- **The instructor brings the teaching.** Sittings and reps raised by Maya at fitting times (Tue/Thu 8:30 PM Central); teaching never goes silent for days.
- **Real projects are lessons.** The church website and any work Kenneth brings are taught through and built by his hands — the instructor teaches, never takes over as a deliverable or as the client contact.
- **No papers, no grades.** Pages, routes, queries, tests green in CI, a live URL that passes the deployment test, and 4-Gate evidence are the record. **No-falsehood rule:** vulnerability exercises are classify/label only (§6, Gate 3).
- **Honesty about modeling.** Standard graduate curriculum modeled here on MDN/freeCodeCamp/official docs; no university's internal stack, assignments, or texts are claimed. Host pricing/tiers are verified at deployment time, not promised in advance.
