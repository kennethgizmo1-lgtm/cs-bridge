# CS 590 — Database Design & Development
## Course Syllabus

**Instructor:** Maya (personal tutor, unaccredited — no college credit)
**Student:** Kenneth Jeffery
**Modeled on:** CS 590; standard graduate database curriculum (Elmasri & Navathe, *Fundamentals of Database Systems*; Silberschatz, Korth & Sudarshan, *Database System Concepts*). No university's assignments or catalog text are claimed.
**Format:** One-on-one sittings, slow crawl, why before how, problems and code — no papers
**Honest pace:** Tue/Thu 8:30 PM Central sittings plus solo work between them; completion is gated (Section 7), not calendared. Realistic steering estimate: 12–15 weeks at ~5 hours/week including solo SQL practice — steering only; gated completion governs.
**Sessions:** Tuesdays and Thursdays, 8:30 PM Central, plus solo work between sittings. Lunch and Sunday morning are not lesson time.
**Database/language:** PostgreSQL (fine as-is) with Python (`psycopg`) for application work — Kenneth's stack. SQL fluency is ramped from the Step 0 diagnostic, not assumed.

## 1. Course Description

Databases are how software remembers: structured data, enforced rules, fast questions, and many users at once without corruption. This course covers the full arc — conceptual modeling (ER diagrams), the relational model, SQL fluency, schema design and normalization, application development against a real database (PostgreSQL, Python), transactions/concurrency/recovery, indexing/performance, security, and an honest survey of NoSQL/distributed ideas. Kenneth designs, builds, breaks, and fixes real schemas; nothing stays diagram-only.

**Degree position:** Middle of the degree, after Discrete Structures (CS 505 — sets, relations, logic are literally the relational model's foundations) and programming/data-structures courses; it feeds CS 540 (data to visualize comes from somewhere) and CS 530 (models train on database extracts), and any software-engineering/capstone work that persists data. **Later courses depend on it** for schema design, SQL, transactions, and data-integrity judgment in every system Kenneth builds thereafter.

Running anchor: **asset/equipment data** from Kenneth's work as an Asset Management Specialist at Eastman Chemical — assets, locations, work orders, inspections, parts (synthetic schemas modeled on the shape, never employer data or systems). His SAP experience anchors enterprise-data thinking (master data, transactions, why integrity rules exist); ladder-logic/PLC ground anchors discrete states, alarm/event history tables, and interlock-like integrity constraints: rules the system must never violate.

## 2. Learning Expectations

By the end, Kenneth will be able to:

1. Model a domain with ER diagrams: entities, attributes, keys, relationships, cardinality/participation, weak entities, specialization.
2. Translate ER models to relational schemas; state keys, foreign keys, and integrity constraints precisely.
3. Write SQL fluently: DDL, inserts/updates/deletes, joins, aggregation/grouping, subqueries, set operations, views, CTEs, window functions (introductory).
4. Design schemas with functional dependencies and normalization (1NF–BCNF, 4NF idea); argue anomalies prevented and when deliberate denormalization is justified.
5. Build a database-backed Python application safely: parameterized queries (no string-built SQL), migrations idea, connection handling, testing against a real database.
6. Explain transactions (ACID), isolation levels, locking/MVCC idea, deadlocks, and recovery (logging/checkpoints) at working depth.
7. Read query plans (`EXPLAIN`), design indexes (B-tree, composite, covering idea), and fix a slow query with evidence.
8. Apply database security: least-privilege users/roles, grants, injection defense, backups/restore drill, sensitive-data handling.
9. Compare relational vs. document/key-value/columnar models and choose by access pattern, not fashion; state distributed-data trade-offs (CAP idea) honestly.
10. Design, build, document, and demo a complete database system as a GitHub portfolio piece.
11. **Explain every concept back in his own words** with his own example and a failure case, and apply it to an unseen domain/query — verified through the 4-Gate system (Section 7), not tutor judgment alone.

## 3. How This Course Runs

One-on-one, one idea per sitting, slow crawl until ready to run; school fits around Kenneth's life. Each sitting: (1) why first, anchored in asset/SAP/PLC ground; (2) how, on a small hand-checkable schema/dataset; (3) student problems with hints, never handed answers; (4) SQL/Python code tie-in in VS Code against PostgreSQL, pushed to GitHub; (5) explain-back. Next-day/spaced repetition reps — "no repetition = retention" (SQL fluency especially). Each module gets a packet as the course runs (keywords, readings, videos, problem set, code). Problem sets: 8–16 problems (design exercises, SQL queries, hand traces), work shown. No papers — deliverables are schemas, SQL files, apps, READMEs. Assessment is the 4-Gate system (Section 7): no module completes in the sitting it was taught, Gates 2–3 run 48+ hours later on unseen domains/queries, and status is logged in `progress_log.csv`. Pace is Kenneth's and gated, not calendared; Maya brings the teaching Tue/Thu 8:30 PM Central, with solo SQL practice between sittings. Real projects he brings are lessons built by his hands.

### Step 0 — Cold Diagnostic Placement (before Module 1)
Closed-book, unassisted, no AI hints, **45 minutes**: complete **10 queries** across Basic and Aggregates on SQLBolt (https://sqlbolt.com/) and/or PGExercises (https://pgexercises.com/) **without peeking at solutions** — answers committed/written before any solution or grader output is opened, then scored strictly against the external grader. This is also the SQL ramp: Kenneth's SQL is assumed near zero until this diagnostic proves otherwise, and placement follows the score — a low score simply means Modules 4–5 run in full with SQLBolt/PGExercises reps built into solo work; a high score compresses early SQL modules to refreshers and moves time to design/normalization.
**Scoring rule (applies per foundation module the diagnostic touches):** **≥80% unassisted** → compress that module to a single 30-minute refresher sitting; **50–79%** → run only the specific subtopics missed; **<50%** → run the full module through all 4 gates. The diagnostic result and placement decision are the first rows in `progress_log.csv`. The diagnostic is placement, not a grade — it exists so Kenneth never sits through teaching he can already prove, and never skips ground he cannot.

## 4. Required Materials (free primary; paid texts optional and labeled as such)

Kenneth knows Python/VS Code/Git/GitHub (kennethgizmo1-lgtm). No purchase required; library/used copies fine.

| Material | Use |
|---|---|
| PostgreSQL official documentation (free) — https://www.postgresql.org/docs/ ; tutorial https://www.postgresql.org/docs/current/tutorial.html | Database of record; every SQL feature checked here |
| SQLBolt (free, interactive) — https://sqlbolt.com/ | SQL ramp, Step 0 diagnostic, repetition reps |
| PGExercises (free, external grader) — https://pgexercises.com/ | Gate 1 external grading for SQL modules; Step 0 diagnostic |
| Mode SQL tutorial (free) — https://mode.com/sql-tutorial/ | Supplementary SQL practice/reps |
| SQLite official docs (free) — https://www.sqlite.org/docs.html | Embedded contrast database, Modules 5–6, 12 |
| `psycopg` docs (free) — https://www.psycopg.org/psycopg3/docs/ ; SQLAlchemy docs (free, survey) — https://docs.sqlalchemy.org/ | Application development, Module 8 |
| Silberschatz, Korth & Sudarshan, *Database System Concepts* companion site (free resources) — https://db-book.com/ | Second voice, esp. SQL, transactions, recovery |
| Mermaid (free) — https://mermaid.js.org/ | ER diagrams as text in the repo, Module 2 |
| `pytest` https://docs.pytest.org/ ; GitHub Actions https://docs.github.com/en/actions | Gate 1 tests for the Python app; green CI |
| Docker docs (free, optional setup path) — https://docs.docker.com/ ; PostgreSQL downloads https://www.postgresql.org/download/ | Reproducible PostgreSQL setup; instructor picks one path in packet |
| Elmasri & Navathe, *Fundamentals of Database Systems* — **optional paid text** (library/used copy only; never required to purchase; free primary sources above carry the course) | Optional depth; chapters below by title/number — match by title across editions |
| Silberschatz, Korth & Sudarshan, *Database System Concepts* (book) — **optional paid text** (library/used; companion site above is free) | Optional depth |
| Public/synthetic datasets only | Asset schemas are synthetic; never employer data/systems |

**Setup (Module 1):** PostgreSQL locally (installer https://www.postgresql.org/download/ or Docker https://docs.docker.com/ — one path, documented in repo README), `psql` working, Python `pip install "psycopg[binary]"`, GitHub repo e.g. `cs590-database-design` with `progress_log.csv` and CI, folder+README per module, `.sql` files under version control. Verify: create/drop a test database, run a query from Python, push first commit with green CI.

## 5. Module Schedule

### Module 1 — Why Databases: Data, DBMS, Architecture
- **Topics:** Files vs. DBMS, data independence, three-schema architecture, DBMS components, data models survey, database users/roles; SAP master-data anchor.
- **Read:** PostgreSQL docs, introduction/tutorial (https://www.postgresql.org/docs/current/tutorial.html); Elmasri & Navathe Ch. 1–2 (**optional paid**). **Watch:** introductory material via the PostgreSQL documentation hub (https://www.postgresql.org/docs/); any lecture video is named in the module packet from a verified course page — no unverified lecture links are listed in this syllabus.
- **Keywords:** DBMS, schema vs. instance, data independence, catalog, transaction (preview).
- **Problems:** 10 — file-system failure scenarios, architecture mapping, user-role analysis.
- **Code:** Setup verification (Section 4); first tables/queries in `psql`; repo skeleton.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen scenario: argue DBMS vs. files, map architecture, explain-back.

### Module 2 — Entity-Relationship Modeling
- **Topics:** Entities/attributes/keys, relationships, cardinality, participation, weak entities, ER notation, modeling pitfalls, specialization/generalization (EER survey).
- **Read:** Elmasri & Navathe Ch. 3–4 (**optional paid**); Mermaid entity-relationship diagram syntax (https://mermaid.js.org/). **Watch:** ER material named in the packet from a verified course page.
- **Keywords:** entity, attribute, key, cardinality, participation, weak entity, discriminator.
- **Problems:** 14 — ER diagrams for asset/work-order, library, clinic-shaped domains; critique flawed diagrams.
- **Code:** Mermaid ER diagrams in repo (https://mermaid.js.org/); data dictionary as Markdown table.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Model unseen domain cold; defend keys/cardinalities in explain-back.

### Module 3 — Relational Model and ER→Relational Mapping
- **Topics:** Relations/tuples/attributes (CS 505 sets/relations payoff), domain/key/entity/referential integrity, mapping ER→tables incl. M:N, weak entities, specialization options.
- **Read:** PostgreSQL docs, constraints (https://www.postgresql.org/docs/current/ddl-constraints.html); Elmasri & Navathe Ch. 5 and Ch. 9 mapping sections (**optional paid**, by title).
- **Keywords:** relation, tuple, primary/foreign key, referential integrity, NULL semantics.
- **Problems:** 12 — map given ER diagrams; spot integrity violations in sample data.
- **Code:** DDL for asset schema v1 in PostgreSQL; insert valid/invalid rows, watch constraints reject.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Map unseen ER model to schema; predict which inserts fail and why.

### Module 4 — SQL I: Queries
- **Topics:** SELECT/WHERE/ORDER BY/LIMIT, joins (inner/outer/self), aggregation/GROUP BY/HAVING, DISTINCT, string/date functions, NULL logic (three-valued — CS 505 logic returns).
- **Read:** PostgreSQL tutorial, SQL chapters (https://www.postgresql.org/docs/current/tutorial-sql.html); SQLBolt lessons (https://sqlbolt.com/); Elmasri & Navathe Ch. 6–7 (**optional paid**). **Practice:** PGExercises Basic/Aggregates (https://pgexercises.com/) as Gate 1 grader.
- **Keywords:** join, aggregation, grouping, NULL, three-valued logic, alias.
- **Problems:** 16 — query writing on asset/work-order dataset, escalating joins/aggregation.
- **Code:** `.sql` files in repo, each query commented with the question it answers; results checked.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Timed-ish unseen queries on a fresh schema; explain join/NULL behavior back.

### Module 5 — SQL II: Advanced and DDL/DML
- **Topics:** Subqueries (correlated), EXISTS/IN/ANY, set operations, views, CTEs, window functions intro, INSERT/UPDATE/DELETE, DDL with constraints, assertions/triggers idea.
- **Read:** PostgreSQL docs, *Queries* (https://www.postgresql.org/docs/current/queries.html) and window functions (https://www.postgresql.org/docs/current/functions-window.html); Elmasri & Navathe Ch. 7–8 selected (**optional paid**). **Practice:** PGExercises joins/subqueries (https://pgexercises.com/).
- **Keywords:** subquery, correlated, view, CTE, window function, trigger, constraint.
- **Problems:** 16 — nested/CTE/window queries, view design, safe-update exercises.
- **Code:** Reporting views + CTE queries for asset downtime/work-order backlog (synthetic).
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen reporting questions answered with CTE/window SQL; explain-back plan of attack.

### Module 6 — Functional Dependencies and Normalization
- **Topics:** FDs, keys from FDs, Armstrong idea, 1NF/2NF/3NF/BCNF, decomposition (lossless, dependency-preserving), anomalies, 4NF idea, deliberate denormalization.
- **Read:** Elmasri & Navathe Ch. 14–15 (**optional paid**, by title); *Database System Concepts* companion resources (https://db-book.com/).
- **Keywords:** functional dependency, candidate key, normal form, anomaly, decomposition, lossless join.
- **Problems:** 14 — find keys, test normal forms, decompose with justification, anomaly hunts.
- **Code:** Refactor asset schema v1→normalized v2; migration SQL; before/after anomaly demo.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Normalize unseen messy schema cold; defend each decomposition step.

### Module 7 — Relational Algebra and Query Processing Idea
- **Topics:** Selection/projection/join/union/difference, algebra↔SQL translation, query execution idea, `EXPLAIN` reading, cost intuition.
- **Read:** PostgreSQL docs, *Using EXPLAIN* (https://www.postgresql.org/docs/current/using-explain.html); Elmasri & Navathe algebra/query-processing selections (**optional paid**, by title).
- **Keywords:** relational algebra, operator tree, selectivity, query plan, sequential scan.
- **Problems:** 12 — algebra expressions, SQL translations, plan-reading exercises.
- **Code:** `EXPLAIN ANALYZE` on Module 4–5 queries; annotate plans in README.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Predict plan shape for unseen query, run, explain differences.

### Module 8 — Database Application Development (Python)
- **Topics:** psycopg parameterized queries, transactions from the app side, connection pooling idea, ORM survey (SQLAlchemy), migrations idea, testing with a test database, CLI/API-shaped mini-app design.
- **Read:** `psycopg` docs (https://www.psycopg.org/psycopg3/docs/); SQLAlchemy docs survey (https://docs.sqlalchemy.org/).
- **Keywords:** parameterized query, injection, cursor, connection pool, migration, ORM.
- **Problems:** 10 — injection-spotting, transaction-boundary design, test-case design.
- **Code:** Python asset/work-order CLI app: CRUD + reports, parameterized SQL only, tests included.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Add unseen feature to app safely in sitting; explain injection defense back.

### Module 9 — Transactions, Concurrency, Recovery
- **Topics:** ACID, schedules/serializability idea, isolation levels and anomalies, locking, MVCC in PostgreSQL, deadlocks, write-ahead logging, checkpoints, backup/restore.
- **Read:** PostgreSQL docs, MVCC introduction (https://www.postgresql.org/docs/current/mvcc-intro.html), transaction isolation (https://www.postgresql.org/docs/current/transaction-iso.html), backup (https://www.postgresql.org/docs/current/backup.html); Elmasri & Navathe Ch. 20–22 selected (**optional paid**, by title).
- **Keywords:** ACID, isolation level, dirty/nonrepeatable/phantom read, deadlock, WAL, MVCC.
- **Problems:** 12 — schedule analysis, anomaly prediction, isolation-level choice per scenario.
- **Code:** Two-session concurrency experiments in `psql`; deadlock reproduction; backup/restore drill.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Predict unseen concurrent-schedule outcome; run it; explain-back MVCC/locking.

### Module 10 — Indexing and Performance
- **Topics:** B-tree indexes, composite/covering/partial indexes, when indexes hurt, statistics/ANALYZE, vacuum idea, slow-query workflow, data-volume honesty.
- **Read:** PostgreSQL docs, *Indexes* (https://www.postgresql.org/docs/current/indexes.html) and *Performance Tips* (https://www.postgresql.org/docs/current/performance-tips.html); Elmasri & Navathe Ch. 17 selected (**optional paid**, by title).
- **Keywords:** B-tree, composite index, covering index, selectivity, vacuum, analyze.
- **Problems:** 12 — index design per query workload, plan comparisons, write-cost trade-offs.
- **Code:** Generate larger synthetic dataset; benchmark before/after indexes with `EXPLAIN ANALYZE`.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Fix unseen slow query with evidence; defend index choice and its cost.

### Module 11 — Security, Administration, Data Governance
- **Topics:** Users/roles/grants, row-level security idea, injection revisited, encryption in transit/at rest idea, auditing, backup strategy, privacy/sensitive data, schema-change discipline.
- **Read:** PostgreSQL docs, database roles (https://www.postgresql.org/docs/current/user-manag.html) and row security policies (https://www.postgresql.org/docs/current/ddl-rowsecurity.html); Elmasri & Navathe Ch. 24 selected (**optional paid**, by title).
- **Keywords:** role, grant, least privilege, row-level security, audit, encryption.
- **Problems:** 10 — privilege design, breach-scenario analysis, backup-plan critique.
- **Code:** Least-privilege roles for Module 8 app; verify denied actions actually deny.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Secure unseen schema/app spec; demonstrate grants working as designed.

### Module 12 — NoSQL, Distributed Data, Synthesis
- **Topics:** Document/key-value/columnar/graph models, access-pattern design, replication/sharding ideas, CAP/consistency trade-offs, polyglot persistence, choosing honestly; course synthesis.
- **Read:** Elmasri & Navathe NoSQL chapters selected (**optional paid**, by title); SQLite docs for the embedded contrast (https://www.sqlite.org/docs.html); packet names one current survey source, dated and URL-verified at packet time.
- **Keywords:** document store, key-value, sharding, replication, CAP, eventual consistency.
- **Problems:** 10 — model same domain relational vs. document; consistency-scenario verdicts.
- **Code:** Same asset data in SQLite/JSON document shape vs. PostgreSQL; query both, compare honestly.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen system: choose data model(s), defend by access pattern/consistency needs.

## 6. Final Project (GitHub Portfolio)

**Asset & work-order management database system** (synthetic data). ER diagram + data dictionary, normalized PostgreSQL schema with constraints, seed data, reporting views/CTE queries, Python app (parameterized SQL, tests), index/performance evidence, least-privilege roles, backup/restore instructions, README with design decisions and limits. Pushed to GitHub (kennethgizmo1-lgtm). Grows from Modules 2–11 artifacts, scoped at Module 6. Equal-depth alternate domain by agreement; design/integrity/security standard unchanged.

## 7. Assessment — 4-Gate Mastery System

No grades, no papers — but pass/fail is no longer the tutor's judgment. Every module is verified by the 4-Gate system below, and **a module is never marked complete in the same sitting it was taught**: Gates 2–3 run at least **48 hours** after the lesson. Completion is gated, not calendared — the week counts in this syllabus are steering numbers only, and a module that needs another week takes another week.

**Valid statuses:** `NOT STARTED` · `IN PROGRESS` · `ASSISTED` · `UNASSISTED PASS` · `RETAINED (30d)`. Every gate attempt is logged the same day in `progress_log.csv` in the course repository, with columns `date,course_module,gate,external_source,result_status,hints_used,bug_classified,time_min,retest_due`. "Where are we" is answered from that log, not from memory.

### Gate 1 — Automated External Check (objective pass/fail)
SQL modules: queries are graded by an external grader — PGExercises (https://pgexercises.com/) and/or SQLBolt (https://sqlbolt.com/) — with answers committed **before** solutions/grader output are opened. Schema/app modules: DDL and seed SQL rebuild the database from scratch (`psql -f schema.sql -f seed.sql`), constraint/invalid-insert tests and the Python app's `pytest` suite (https://docs.pytest.org/) pass with a **green GitHub Actions CI run** (https://docs.github.com/en/actions). Design modules: the ER diagram/schema is committed before any model solution is opened and mismatches are marked honestly.
Work is committed to GitHub **before** any official answer key, solution, or grader output is opened. A red suite or a key mismatch is a fail to fix and re-run, never a matter of opinion.

### Gate 2 — Adversarial Transfer Test (48+ hours later)
One **unseen** problem from a different source than the lesson (e.g., unseen PGExercises/SQLBolt queries on a fresh schema (https://pgexercises.com/ , https://sqlbolt.com/), or an unseen domain to model/normalize/secure, not used in the lesson), solved in **20–30 minutes, closed-book, zero hints**. Needing a hint records the attempt as `ASSISTED` — not complete — and schedules a fresh unseen problem **3–7 days later**. The per-module "Gate 2/3 seed" lines in Section 5 are the seeds for Gate 2/3 problems; the actual Gate 2 problem is always a variant Kenneth has not seen.

### Gate 3 — Structured Teach-Back and Error Classification
All three, in Kenneth's own words:
1. **Invariant / precondition:** state what must stay true, and what specifically breaks if it is violated.
2. **Error classification:** inspect a short snippet, table, or design containing **1 deliberate flaw** and *label/classify* the flaw and why it fails. Per Kenneth's no-falsehood rule, he is never required to state plainly something false, even as a labeled example — he classifies and labels errors; he does not utter false claims as his own statements.
3. **Industrial anchor:** map the concept to ground he owns — an Eastman asset/work-order schema (synthetic shape only), SAP master-data/transaction integrity, or a PLC interlock as an integrity constraint the system must never violate.

### Gate 4 — Spaced Retention Audit (every 4 weeks)
A **30-minute cold pull**: 3 problems from modules completed **2–8 weeks earlier**, closed-book. Passing moves a module from `UNASSISTED PASS` to `RETAINED (30d)` and pushes the next check out; a miss reopens only that subtopic for one focused review rep, then a retest.

Repetition reps between sittings still run ("no repetition = retention"), but they are practice, not assessment — only the gates change a module's status. The final project is assessed the same way: Gate 1 is its automated test suite green in CI, Gate 2 is an unseen change request against it, Gate 3 is the invariant/flaw/anchor teach-back on its design.


## 8. Instructor Handoff Notes

*Picking this up cold: read Sections 3, 5, 8; write next module packet from its entry before the sitting.*

- **Current position (2026-12-21):** CS 505 Module 2 in progress (Module 1 complete 2026-12-13). **CS 590 not started.** CS 505 sets/relations/logic modules strengthen Modules 3–4; check progress log and bridge explicitly if not yet covered.
- **Prerequisites:** Python functions, Git push/pull, basic file/CSV thinking. SQL assumed near zero until the Step 0 diagnostic (Section 3) proves otherwise — the diagnostic doubles as the SQL ramp placement; PostgreSQL setup is Module 1 work, not homework assumed done.
- **Sequencing:** Model→relational→SQL→normalization→app→transactions/performance/security→NoSQL last, so alternatives are judged against a working relational baseline. Normalization (6) after SQL fluency (4–5) so anomalies are felt, not just defined.
- **Anchors:** Eastman asset/work-order/inspection shapes, synthetic only; SAP master data/transactions (1, 9); PLC discrete states/alarm history + interlock-like constraints (2, 3, 11). Never employer data/systems/credentials.
- **Misconceptions:** Spreadsheet = database; NULL = zero/empty; join duplicates = bug (usually grain); normalization = always split everything; index = free speed; ORM removes SQL knowledge need; NoSQL = modern therefore better. Correct by running the counterexample.
- **"Complete" per module:** Gates 1–3 passed (Section 7) and logged in `progress_log.csv`; Gate 4 audits every 4 weeks move modules to `RETAINED (30d)`. No module completes in the sitting it was taught. Design work is still reviewed by trying to break it (invalid inserts, concurrent sessions, slow queries) — inside Gate 3's flaw-classification, where Kenneth labels the flaw rather than asserting anything false.
- **Tools:** Section 4 setup, one documented PostgreSQL path; schema/seed SQL in repo so any instructor can rebuild the database from scratch (`psql -f schema.sql -f seed.sql`).

## 9. Course Policies

- **Hints, not answers** — instructor shows why; student does the work.
- **Pace is the student's** — slow crawl, gated not calendared; ~5 hrs/week (Tue/Thu sittings + solo practice) steers, never deadlines; school fits around life.
- **Instructor brings the teaching** — Tue/Thu 8:30 PM Central; not lunch, not Sunday morning.
- **Real projects are lessons** — built by Kenneth's hands, taught through, never taken over.
- **Honesty** — modeled-on-standard-curriculum stated plainly; synthetic data only, university internals never invented; paid texts labeled optional paid, free sources primary; every URL in this syllabus was verified live (HTTP 200) at revision time.

*When reached: Step 0 diagnostic (10 SQLBolt/PGExercises queries, 45 min), then Module 1 packet + Section 4 setup check.*
