# CS 630 — Software Testing and Quality Assurance
## Course Syllabus

**Instructor:** Maya (personal tutor, unaccredited — this course carries no college credit)
**Student:** Kenneth Jeffery
**Modeled on:** CS 630 Software Testing and QA; standard graduate testing curriculum (Myers; ISTQB Foundation/Advanced syllabus; pytest and coverage documentation). what follows is the standard curriculum for a course of this name, built out in full so it can be taught without starting from scratch.
**Format:** One-on-one sittings, slow crawl pace, why before how, problems and code — no papers
**Estimated load:** 12 modules over roughly 12–16 weeks at ~5 hours/week total. **Honest pace:** Tue/Thu 8:30 PM Central sittings plus solo work between them. The week counts below assume that solo work actually happens (~5 hours/week total); with sittings only, the calendar stretches — gates are never waived or compressed into the teaching sitting to catch up (Gates 2–3 are 48+ hours later by design, and Gate 4 audits run every 4 weeks). Slow crawl, gated: school fits around life.

---

## 1. Course Description

CS 600 taught Kenneth to design a system with seams. CS 630 teaches him to prove — as far as proof is possible — that the system does what its requirements say, and to find where it does not before a user does. The course covers testing principles and psychology, test levels and types, black-box test design (equivalence partitioning, boundary value analysis, decision tables, state transition testing), white-box design (statement/branch/path coverage), unit testing with pytest, integration and system testing, test automation strategy (what to automate, the test pyramid, flaky-test discipline), GUI/API testing, performance and security testing at survey depth, defect management, test planning and estimation, and quality metrics.

**Kenneth's direct anchor — read this first.** Kenneth already does test automation professionally: he runs HP UFT (Unified Functional Testing) on his work PC, recording clicks in SAP transactions. That is GUI-level automated regression testing, whether or not anyone at work calls it that. This course starts from that ground truth and builds the theory under it: why a recorded script breaks when a screen changes (brittle selectors, no abstraction layer), why record-and-playback alone cannot scale (maintenance cost, no test design), what the Page Object pattern does for a UFT/Selenium suite, and where GUI tests sit in the pyramid (the expensive top, not the base). His December 2026 UFT/SAP freeze on saving a transaction is used, carefully and only as he directs, as a real defect-reporting exercise: exact sequence, expected vs. actual, environment, reproducibility.

**Where it sits in the degree order.** After CS 600 (design) in the Software Engineering concentration; foundations (CS 505 logic — decision tables and state testing are applied logic; CS 508; CS 590) assumed. **Later courses depend on it:** CS 650 (Full Stack) ships a web application that must be tested at unit, API, and browser levels — the test suite built there uses this course's design techniques; any capstone is judged partly on its test evidence. Professionally, this is the course that converts Kenneth's UFT experience into portable, nameable expertise.

**Decoupled test subject (fallback prepared in advance):** Before Module 1, Maya prepares a standalone benchmark target repo — a small, spec'd Python asset/work-order codebase with seeded defects, a requirements spec, and a hidden defect list — so CS 630 never waits on, or breaks with, the CS 600 codebase. If the CS 600 system exists and is stable when CS 630 starts, Kenneth may test that instead (testing code he designed makes testability lessons land on his own decisions); if it is unfinished, evolving, or skipped, the fallback benchmark repo is the subject, with no schedule penalty. Either way the seeded-defect exercises and Gate 1 suites run against a fixed, known target.

## 2. Learning Expectations (Course Outcomes)

By the end of this course, the student will be able to:

1. **State the seven testing principles** (testing shows presence of defects, exhaustive testing is impossible, early testing, defect clustering, pesticide paradox, context dependence, absence-of-errors fallacy) and apply each to a real decision.
2. **Distinguish verification from validation**, QA from QC, and error → defect → failure, and classify any given activity correctly.
3. **Design black-box tests** using equivalence partitioning, boundary value analysis (2- and 3-value), decision tables, and state transition testing, deriving the test count and justifying coverage of the input space.
4. **Design white-box tests** to statement, branch, and path coverage targets; compute cyclomatic complexity and use it to bound basis-path tests.
5. **Write unit tests in pytest** — fixtures, parametrization, mocking/stubbing/fakes, test doubles chosen deliberately — following Arrange-Act-Assert and FIRST principles (Fast, Independent, Repeatable, Self-validating, Timely).
6. **Measure and interpret coverage** (line and branch) with coverage.py, and explain why 100% coverage does not mean correct.
7. **Plan integration and system testing**: big-bang vs. incremental (top-down/bottom-up, stubs/drivers), regression strategy, smoke/sanity, acceptance testing against CS 600-style acceptance criteria.
8. **Design an automation strategy**: test pyramid, what not to automate, Page Object pattern for GUI tests, selector strategy, flaky-test diagnosis and quarantine discipline — explicitly mapped to his UFT/SAP experience.
9. **Write defect reports** a developer can act on without a follow-up question: title, steps, expected vs. actual, environment, severity vs. priority, evidence.
10. **Produce a test plan** (scope, approach, entry/exit criteria, risks, estimation, metrics) for a real system and report results with honest metrics (pass rate, defect density, coverage trend — and their limits).
11. **Explain every concept back in plain language** and apply it to an unseen testing problem — the checkpoint standard for each module. Explain-back means his own words, his own example (plant, SAP/UFT, ladder logic), and where the technique breaks.

## 3. How This Course Runs

- **Sittings:** One-on-one, Tuesdays and Thursdays at 8:30 PM Central are the standing study sessions; lunch is not lesson time and Sunday morning is not lesson time. Slow crawl until he's ready to run; school fits around his life.
- **Each sitting:** (1) *Why first* — the failure this technique prevents, ideally a real one; (2) *How it works* — on a hand-checkable example (a 3-rule decision table before a 32-rule one); (3) *Student problems* — hints, never handed answers; (4) *Code tie-in* — pytest work in VS Code, committed to GitHub; (5) *Explain-back* in his own words.
- **Repetition reps:** Next-day/next-sitting reps plus a warm-up rep opening each sitting. No repetition = no retention (Kenneth's rule). Unanswered reps return next sitting, unchased.
- **Module packets:** Maya produces each module's packet as it starts — keywords, readings by section, named videos, worked examples, problem set (8–16 problems) — downloadable for between-sitting work.
- **Problem sets:** Test-design problems show the derivation (partitions listed, boundaries enumerated, table built), not just final test cases. No papers; a test plan is a working document, not an essay.
- **Checkpoints:** The 4-Gate standard in §6 governs every module — automated external check, adversarial transfer 48+ hours later, teach-back with flaw classification, 4-weekly retention audit. Reading finished ≠ module complete; nothing completes in its teaching sitting.
- **Anchors:** UFT/SAP automation (GUI testing, brittleness, Page Objects), ladder logic/PLC (state transition testing is interlock testing with a new name; boundary values are alarm trip points), asset management at Eastman (acceptance criteria, defect severity in a plant context), Python/VS Code/Git/GitHub.

## 4. Required Materials (free-first; paid items labeled honestly)

| Material | Use |
|---|---|
| **PAID (optional primary text):** Myers, Sandler & Badgett, *The Art of Software Testing* (3rd ed.) — Ch. 1–2 (psychology/economics, principles), Ch. 4 (test case design: equivalence, boundary, decision, state), Ch. 5 (module/unit), Ch. 6 (higher-order/system), Ch. 7 (usability/accessibility survey) | The classic black-/white-box design source. **Paid book — buy/library/used only if Kenneth chooses; the course is fully teachable without it** from the free sources below, and module readings name the free equivalent alongside it. |
| [ISTQB](https://www.istqb.org/) Foundation Level Syllabus (free PDF from istqb.org) — Ch. 1 (fundamentals), 2 (SDLC), 4 (test analysis & design), 5 (managing test activities) | **Free alternative / vocabulary spine:** industry-standard technique definitions; Kenneth's UFT work maps onto this language. No certification is required or promised. |
| [pytest documentation](https://docs.pytest.org/) — Getting Started, fixtures, parametrize, monkeypatch, approx, markers | Free. The unit-test tool reference; read in the browser, applied same sitting. |
| [coverage.py documentation](https://coverage.readthedocs.io/) — branch coverage, exclusions, reporting | Free. Coverage measurement and interpretation. |
| [unittest.mock documentation](https://docs.python.org/3/library/unittest.mock.html) | Free. Test doubles in Python. |
| [Hypothesis documentation](https://hypothesis.readthedocs.io/) | Free. Property-based tests where a module calls for them. |
| [Playwright (Python) documentation](https://playwright.dev/python/) | Free. Modern GUI automation contrasted with UFT record/playback (Module 9). |
| [OWASP Top 10](https://owasp.org/www-project-top-ten/) | Free. Security-testing survey (Module 10). |
| [Martin Fowler — Test Pyramid](https://martinfowler.com/bliki/TestPyramid.html), [Page Object](https://martinfowler.com/bliki/PageObject.html), [Mocks Aren't Stubs](https://martinfowler.com/articles/mocksArentStubs.html); [Google Testing Blog](https://testing.googleblog.com/) | Free. Automation strategy, GUI abstraction, doubles, flaky-test practice. |
| [GitHub Actions documentation](https://docs.github.com/en/actions) | Free. Gate 1 CI: every suite green on push, not just locally. |
| Python 3 + VS Code; Git + GitHub (kennethgizmo1-lgtm); pytest + pytest-cov in a venv; standalone fallback benchmark target repo (prepared before Module 1, §1) | All hands-on work. |

## 5. Module Schedule

### Step 0 — Cold Diagnostic (before Module 1, one sitting, closed-book, unassisted, no AI hints)

**Task (60 minutes):** Given the fallback benchmark repo's spec and one deliberately buggy function (bugs seeded, count undisclosed), Kenneth writes a pytest suite for that function from the spec alone, runs it, and lists every seeded bug his suite exposes plus any he suspects but cannot yet prove. Scored as: seeded bugs found by his tests ÷ seeded bugs planted, with test-design quality (partitions/boundaries named) as the tiebreaker. Score it strictly against the prepared spec/answer key or automated suite — not by feel. **Scoring rule:** **≥80% unassisted** → compress the foundation material it covers to a single 30-minute refresher sitting; **50–79%** → run only the specific subtopics missed; **<50%** → run the full module sequence under the 4-Gate standard (§6). His UFT/SAP experience may well place him high on automation concepts and lower on formal test design — the diagnostic measures both separately, and compression applies per subtopic, not to the whole course on one score. Record the result and the resulting placement in `progress_log.csv` before Module 1 begins.

### Module 1 — Why Testing; Principles and Vocabulary
- **Topics:** Error/defect/failure; verification vs. validation; QA vs. QC; seven principles; testing psychology (confirmation bias, "my code works"); cost of late defects; Kenneth's UFT work classified in ISTQB terms — what level/type is a recorded SAP transaction test, honestly?
- **Read:** Myers Ch. 1–2; ISTQB Foundation §1.1–1.5.
- **Watch:** Instructor-named ISTQB-principles overview (packet); MIT 6.005 testing reading intro.
- **Keywords:** defect, failure, verification, validation, regression, pesticide paradox, absence-of-errors fallacy.
- **Problem set:** 10 problems — classify 12 activities; apply each principle to a scenario; defect-cost curve reasoning; classify his own UFT suite.
- **Code:** Course repo + venv + pytest smoke test running green; GitHub Actions workflow running the suite green on push from Module 1 (Gate 1 infrastructure, not optional).
- **Checkpoint:** Given an unseen project story, name which principles are being violated and what it will cost.

### Module 2 — Test Levels, Types, and the Life Cycle
- **Topics:** Unit/component, integration, system, acceptance levels; functional vs. non-functional types (performance, usability, security, compatibility — survey here, depth in Module 10); confirmation vs. regression testing; shift-left; testing in Agile (definition of done, test quadrants); entry/exit criteria.
- **Read:** ISTQB §2.1–2.3, §5.2; Myers Ch. 6 (survey).
- **Watch:** Instructor-named test-quadrants / Agile-testing talk (packet).
- **Keywords:** level, type, smoke, sanity, regression, acceptance, shift-left, exit criteria.
- **Problem set:** 10 problems — assign 15 test ideas to level+type; write entry/exit criteria for the asset system; quadrant-map a feature set.
- **Code:** Test folder structure for the asset codebase (`tests/unit`, `tests/integration`) with markers registered in `pytest.ini`/`pyproject.toml`.
- **Checkpoint:** Unseen feature brief → level/type test outline with criteria, defended.

### Module 3 — Black-Box Design I: Equivalence Partitioning & Boundary Values
- **Topics:** Valid/invalid partitions; boundary value analysis 2-value and 3-value; robust testing; combining partitions without combinatorial explosion; anchor: alarm setpoints and interlock trip values are boundary problems Kenneth already respects — a pump that trips at 100 psi is tested at 99/100/101.
- **Read:** Myers §4.1–4.3; ISTQB §4.2.1–4.2.2.
- **Watch:** Instructor-named BVA/EP worked-example video (packet).
- **Keywords:** partition, boundary, on/off point, robust, valid/invalid class.
- **Problem set:** 14 problems — partition + boundary sets for input fields, date ranges, discount tiers, sensor ranges; count justification each time.
- **Code:** Parametrize pytest tests from a boundary table for an asset-system validation function; watch a seeded off-by-one defect get caught.
- **Checkpoint:** Unseen input spec → minimal, justified test set; seeded boundary defect found.

### Module 4 — Black-Box Design II: Decision Tables
- **Topics:** Conditions/actions; rule construction; collapsing don't-care rules; contradictions and redundancy; anchor: ladder-logic interlock/permissive chains and CS 505 truth tables are decision tables — this module is that ground with test cases attached. Work-order approval rules as the running example.
- **Read:** Myers §4.4 (decision-table testing); ISTQB §4.2.3.
- **Watch:** Instructor-named decision-table worked example (packet).
- **Keywords:** condition, action, rule, don't-care, collapsed table, contradiction.
- **Problem set:** 12 problems — build tables from prose rules (insurance, approvals, interlocks), collapse, derive tests; find the contradictory rule set.
- **Code:** Decision table → parametrized pytest suite for work-order approval logic.
- **Checkpoint:** Unseen rule prose → collapsed table + tests; no rule untested, no test unjustified.

### Module 5 — Black-Box Design III: State Transition & Use-Case Testing
- **Topics:** State diagrams as test models (states, events, transitions, guards — CS 600 Module 3 reused); 0-switch and 1-switch coverage; invalid transitions; use-case/scenario testing; anchor: machine states (idle/running/faulted/e-stop) and work-order lifecycle (draft → approved → in progress → complete → closed, with illegal jumps).
- **Read:** ISTQB §4.2.4–4.2.5; Myers §4.5 (state-based, as edition allows).
- **Watch:** Instructor-named state-transition testing video (packet).
- **Keywords:** state, event, transition, guard, 0-switch, invalid transition, scenario.
- **Problem set:** 12 problems — transition tables, 0/1-switch test paths, invalid-transition probes for 3 systems.
- **Code:** State-machine tests for the work-order lifecycle, including illegal-transition rejection tests.
- **Checkpoint:** Unseen lifecycle → transition table + switch-coverage tests that catch a seeded illegal transition.

### Module 6 — White-Box Design: Coverage and Complexity
- **Topics:** Statement, branch/decision, condition, path coverage; control-flow graphs; cyclomatic complexity V(G) = E − N + 2 and basis-path testing; data-flow testing at survey level; coverage illusions (executed ≠ checked — the assertion problem).
- **Read:** Myers §4.6–4.8 (logic coverage); ISTQB §4.3.
- **Watch:** MIT 6.005 coverage reading; instructor-named cyclomatic-complexity worked example.
- **Keywords:** statement/branch/path coverage, CFG, cyclomatic complexity, basis path, oracle.
- **Problem set:** 12 problems — CFG drawing, V(G) computation, basis-path sets, coverage-percentage calculations by hand.
- **Code:** coverage.py with branch coverage on the asset codebase; raise a module from its baseline to an agreed target with meaningful assertions; identify one uncovered branch that matters and one that doesn't.
- **Checkpoint:** Unseen function → CFG, V(G), basis tests, and a coverage claim Kenneth can defend line by line.

### Module 7 — Unit Testing in pytest, Properly
- **Topics:** Arrange-Act-Assert; FIRST; fixtures (scope, yield, conftest); parametrization; markers and selection; approx for floats; exception testing; test naming as documentation; one assert concept per test (not one assert); test smells (eager test, mystery guest, conditional logic in tests).
- **Read:** pytest docs — fixtures, parametrize, markers sections in full; Myers Ch. 5.
- **Watch:** Instructor-named pytest fixtures talk (packet; e.g., a PyCon pytest talk, verified current in packet).
- **Keywords:** fixture, parametrize, marker, AAA, FIRST, test smell, oracle.
- **Problem set:** 10 problems — refactor bad tests, design fixture hierarchies, parametrize-or-not judgments.
- **Code:** Full unit suite for one asset-system module built to standard; suite runs in seconds; `pytest -q` green in a clean clone.
- **Checkpoint:** Unseen module + spec → unit suite that catches 3 seeded mutations (mutation idea introduced informally).

### Module 8 — Test Doubles: Stubs, Mocks, Fakes
- **Topics:** Dummy/stub/spy/mock/fake distinguished; unittest.mock (patch, MagicMock, call assertions); dependency injection as the design seam (CS 600 DIP pays off here); over-mocking and testing the mock; contract testing at survey level; anchor: stubbing SAP — testing the logic around a transaction without a live SAP system, which is exactly what UFT cannot do.
- **Read:** unittest.mock docs (patch, MagicMock sections); Fowler, "Mocks Aren't Stubs" (free).
- **Watch:** Instructor-named mocking pitfalls video (packet).
- **Keywords:** stub, mock, fake, spy, patch, seam, contract.
- **Problem set:** 10 problems — choose-the-double scenarios; spot the over-mocked test; design a fake repository.
- **Code:** Asset service tested against a fake repository and a mocked notifier; one integration test against the real thing for contrast.
- **Checkpoint:** Unseen collaborator-heavy code tested with doubles chosen and justified; no assertion on implementation trivia.

### Module 9 — Test Automation Strategy; GUI Testing and the UFT Bridge
- **Topics:** Test pyramid (unit > integration > GUI); what not to automate (one-offs, unstable UI, exploratory); record-and-playback economics — why Kenneth's UFT scripts break and what maintenance really costs; Page Object pattern; selector strategy (stable IDs > text > XPath position); waits and flakiness (the #1 GUI-test killer); Selenium/Playwright survey vs. UFT (object repository ≈ page objects, checkpoints ≈ assertions); API testing as the middle layer (requests/httpx against a local service).
- **Read:** Fowler, "Test Pyramid" + "Page Object"; Google Testing Blog flaky-test posts; Playwright docs intro (survey).
- **Watch:** Instructor-named Page Object / flaky-test talk (packet).
- **Keywords:** pyramid, Page Object, selector, flaky, quarantine, wait strategy, checkpoint.
- **Problem set:** 10 problems — pyramid-rebalance a GUI-heavy suite (modeled on a UFT suite); selector robustness ranking; flaky-test triage scenarios; automate-or-not judgments with cost math.
- **Code:** A small Playwright suite ([Playwright Python docs](https://playwright.dev/python/)) against a local page with Page Objects, run in CI, plus an API test layer. No recorded coordinates, no sleep-based waits. If browser tooling genuinely will not install that week, the module stays `IN PROGRESS`/`ASSISTED` until the Playwright suite runs — the API layer alone does not pass Gate 1 for this module.
- **Checkpoint:** Unseen GUI feature → automation plan (layer, selectors, waits, data) that would survive a screen redesign; flaky scenario diagnosed.

### Module 10 — Non-Functional Testing Survey
- **Topics:** Performance (load/stress/soak, response-time percentiles — averages lie); usability testing basics; security testing basics (OWASP Top 10 awareness, input validation, auth checks — awareness level, not pen-testing); compatibility; accessibility checks (WCAG survey). Depth is deliberately survey; the skill is knowing what to ask for.
- **Read:** Myers Ch. 6–7 (system/usability, survey); OWASP Top 10 summary (owasp.org, free).
- **Watch:** Instructor-named performance-testing intro (packet).
- **Keywords:** load, stress, percentile, p95, OWASP, WCAG, soak.
- **Problem set:** 8 problems — interpret a load-test report; percentile reasoning; map 10 defects to OWASP categories; accessibility checklist audit of a sample page.
- **Code:** A timing/percentile harness over an asset-system operation; results reported as p50/p95/max, not a bare average.
- **Checkpoint:** Unseen performance claim ("it's fast") converted into a testable non-functional requirement + test outline.

### Module 11 — Defect Management, Test Planning, and Metrics
- **Topics:** Defect life cycle; severity vs. priority; defect report anatomy; triage; test plan structure (IEEE 829 at survey level — structure borrowed, paperwork not worshipped); estimation (three-point, risk-based prioritization); metrics that inform vs. metrics that game (pass rate, defect density, coverage trend, escaped defects); entry/exit criteria enforced.
- **Read:** ISTQB §5.1–5.6; Myers Ch. 6 (planning sections).
- **Watch:** Instructor-named test-planning/metrics talk (packet).
- **Keywords:** severity, priority, triage, test plan, risk-based testing, escaped defect, exit criteria.
- **Problem set:** 10 problems — rewrite 4 bad defect reports; severity/priority matrix calls; risk-rank a feature list and allocate a fixed test budget; metrics-interpretation traps.
- **Code:** Defect log as a structured file in the repo (Markdown table or GitHub Issues — Kenneth's pick); one real defect from his own codebase reported to standard. (The UFT/SAP freeze may be written up here only if Kenneth brings it; Maya does not assign his work problems as homework unasked.)
- **Checkpoint:** Unseen failing scenario → defect report Maya could act on cold, plus a one-page test plan for a named feature.

### Module 12 — Integration: Full Test Effort on a Real System
- **Topics:** End-to-end: risk analysis → test design (black + white box) → automation layers → execution → defect cycle → exit report; regression suite curation (what stays, what retires); handoff to CS 650 (the web app's test strategy sketched); career mapping — naming UFT experience in ISTQB/industry language for a résumé, honestly.
- **Read:** Re-read own test plan; ISTQB Ch. 5 review.
- **Watch:** None new.
- **Keywords:** regression suite, exit report, risk register, test summary.
- **Problem set:** 8 problems — traceability audit (requirement → test → result); regression-set selection under a time budget; exit-criteria go/no-go call with incomplete data.
- **Code:** Final project execution (below).
- **Checkpoint:** Test summary review: every requirement traces to a test or an explicit accepted risk; metrics reported without decoration.

### Final Project — Test Suite & QA Package for the Target System (portfolio piece)
A complete, runnable QA package in GitHub (kennethgizmo1-lgtm) for the chosen target — the standalone fallback benchmark repo, or the CS 600 asset system if it was ready and chosen (§1): test plan, black-box design artifacts (partitions, decision tables, state tables), pytest unit + integration suite with fixtures/doubles, coverage report with branch coverage and a written interpretation, GUI/API layer per Module 9, defect log with at least the defects actually found during the course, and a test summary report with go/no-go reasoning. The suite must run green from a clean clone with one documented command. Portfolio value: it demonstrates, next to the CS 600 design repo, that Kenneth designs *and* verifies — the UFT experience made legible.

## 6. Assessment — 4-Gate Mastery Standard (replaces tutor-decided checkpoints)

No grades, no papers — and no self-grading. A module is **never marked complete in the same sitting it was taught**. At least 48 hours separate the lesson from Gates 2–3. Statuses, used exactly: `NOT STARTED` · `IN PROGRESS` · `ASSISTED` · `UNASSISTED PASS` · `RETAINED (30d)`. Every attempt is logged in `progress_log.csv` in the course repo (`date,course_module,gate,external_source,result_status,hints_used,bug_classified,time_min,retest_due`).

- **Gate 1 — Automated external check (objective pass/fail).** Code modules: pytest suite (plus coverage.py branch-coverage report where the module sets a target, and Playwright for GUI work in Module 9) pushed to GitHub with a green GitHub Actions run. Seeded-defect exercises are core Gate 1 evidence: Maya plants defects in the target repo; Kenneth's suite either catches them in CI or the gap is the lesson. Design-only modules commit the design artifact (partitions/table/state model) plus the parametrized tests derived from it. A green GitHub Actions run ([GitHub Actions docs](https://docs.github.com/en/actions)) on the pushed commit is the evidence, not a claim that it passed locally.
- **Gate 2 — Adversarial transfer (48+ hours later).** One unseen problem from a **different source** than the lesson/packet (not written by the same AI lesson), 20–30 minutes, closed-book, zero hints. Example shape: an unseen input spec, rule set, or lifecycle from ISTQB-style exercises or another external source, designed and tested in 20–30 minutes. Needing a hint records the attempt as `ASSISTED` — not complete — and a fresh unseen problem is retested 3–7 days later.
- **Gate 3 — Teach-back + error classification.** All three: (1) state the invariant/precondition and what specifically breaks if it is violated; (2) **classify/label** one deliberate flaw in a supplied snippet/table/proof and say why it fails — classification only, never asserting a false claim as his own statement (Kenneth's no-falsehood rule: he will not state plainly something false even as a labeled example, so no exercise may require that); (3) industrial anchor — map the concept to PLC ladder logic / Eastman asset work / SAP-UFT automation. **Anchor for this course is Kenneth's own UFT/SAP experience first** (recorded SAP transaction scripts = GUI regression tests; brittleness, checkpoints-as-assertions, why stubbing SAP is the move UFT cannot make), then PLC interlocks (state/boundary) and Eastman severity/acceptance.
- **Gate 4 — Spaced retention audit (every 4 weeks).** A 30-minute cold pull: 3 random problems from modules completed 2–8 weeks earlier, closed-book. Passing moves `UNASSISTED PASS` → `RETAINED (30d)`; a miss reopens only that subtopic for one review rep and a later re-audit.

Passing Gates 1–3 earns `UNASSISTED PASS`; only Gate 4 earns `RETAINED (30d)`. Repetition reps between sittings are practice toward these gates, not a substitute for them. The final project is assessed the same way: its automated suite/CI (Gate 1), an unseen variant or seeded-fault exercise 48+ hours after build (Gate 2), teach-back with one classified flaw (Gate 3), and inclusion in later cold pulls (Gate 4).

## 7. Instructor Handoff Notes

- **Kenneth's position at writing (2026-12-21):** CS 505 Discrete Structures, Module 2 in progress. CS 630 not started; sequence after CS 600 unless Kenneth directs otherwise. His UFT/SAP automation experience is current and real — treat him as a practitioner learning theory, not a beginner learning that testing exists.
- **Prerequisites:** CS 505 logic (decision tables, guards), Python + Git fluency, pytest basics installed. CS 600 design (seams, DIP, state diagrams) helps but is **not a dependency**: the standalone fallback benchmark target repo is prepared in advance (§1); if CS 600 was skipped, reordered, or is still evolving, test the fallback and teach seams explicitly in Module 8.
- **Sequencing rationale:** Principles → levels → black-box design (EP/BVA → decision → state) → white-box → pytest craft → doubles → automation strategy → non-functional survey → management/metrics → integration. Design techniques before tool craft, so pytest serves a design instead of replacing one. The UFT bridge sits in Module 9, after he has the vocabulary to analyze his own suite.
- **Common misconceptions:** (1) Coverage % = quality. (2) GUI tests as the main safety net (inverted pyramid — likely his workplace norm; handle with respect, it's the water he swims in). (3) Recorded script = designed test. (4) Mocking everything. (5) Severity = priority. (6) Flaky = "rerun it." (7) Testing as a phase after coding.
- **What "complete" means per module:** Gates 1–3 passed (`UNASSISTED PASS`), then Gate 4 for `RETAINED (30d)` — see §6. Log every attempt in `progress_log.csv`.
- **Tools/setup:** Python 3 venv, `pip install pytest pytest-cov`, VS Code test explorer configured, Git/GitHub kennethgizmo1-lgtm. Playwright in Module 9 is required Gate 1 evidence (Selenium surveyed for contrast); if install fails that week the module stays IN PROGRESS/ASSISTED until the Playwright suite runs in CI — the API layer is additional, not a substitute. No work systems, no SAP access, no employer data in coursework — ever; UFT discussion is concepts and his own descriptions only.
- **Anchors:** UFT/SAP (Modules 1, 8, 9 — his expertise, invite him to teach Maya the UFT side; it builds the explain-back muscle), ladder logic (state/boundary), Eastman asset work (severity, acceptance), CS 505/600 artifacts reused.
- **Pace guardrails:** ~5 hrs/week steering; Tue/Thu 8:30 PM Central; lunch/Sunday morning not lesson time; hints not answers; shrink step size on repeated checkpoint failure, never lower the standard.

## 8. Course Policies

- **Hints, not answers.** Maya shows why; Kenneth designs the tests. Seeded defects are never revealed before his suite runs.
- **Pace is the student's.** Slow crawl until ready to run; school fits around his life.
- **The instructor brings the teaching.** Sittings and reps raised by Maya at fitting times (Tue/Thu 8:30 PM Central); teaching never goes silent for days.
- **Real projects are lessons.** Work Kenneth brings is taught through, built by his hands — instructor teaches, never takes over. His employer's systems and data stay out of coursework.
- **No papers, no grades.** Test designs, suites green in CI, defect reports, and 4-Gate evidence are the record. **No-falsehood rule:** flaw exercises are classify/label only (§6, Gate 3).
- **Honesty about modeling.** Standard graduate curriculum modeled here; no university's internal assignments/texts are claimed. ISTQB material is used for vocabulary; no certification is promised.
