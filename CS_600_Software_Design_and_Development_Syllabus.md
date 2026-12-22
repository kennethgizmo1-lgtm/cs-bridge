# CS 600 — Software Design and Development
## Course Syllabus

**Instructor:** Maya (personal tutor, unaccredited — this course carries no college credit)
**Student:** Kenneth Jeffery
**Modeled on:** CS 600 Software Design and Development; standard graduate software-engineering curriculum (Sommerville; Gamma et al.; Martin). what follows is the standard curriculum for a course of this name, built out in full so it can be taught without starting from scratch.
**Format:** One-on-one sittings, slow crawl pace, why before how, problems and code — no papers
**Honest pace:** Tue/Thu 8:30 PM Central sittings plus Kenneth's solo work between them. 10–12 modules over roughly 10–14 weeks at ~5 hours/week is a steering estimate only — progression is gated by the 4-Gate system below, not calendar-forced; school fits around life.

---

## 1. Course Description

CS 505 taught Kenneth to reason about statements; CS 508 will teach him to organize data. CS 600 teaches the step between knowing how to code and knowing how to *design*: how a real system is broken into pieces that can be built, tested, and changed without breaking each other. The course covers the software life cycle, requirements, architecture, object-oriented design, design patterns, UML modeling, design principles (SOLID, coupling/cohesion, information hiding), refactoring, and design documentation that a working engineer actually produces.

**Where it sits in the degree order.** This is the first Software Engineering concentration course after the foundations (CS 505 Discrete Structures, CS 508 Data Structures and Algorithms, CS 510 Operating Systems, CS 590 Database Management). It assumes Kenneth can already write and debug Python programs, use classes, and reason about logic. **Later courses depend on it directly:** CS 630 (Software Testing and QA) can test the designs made here, but is **decoupled** from this course: CS 630 keeps a standalone fallback target repo, so if CS 600's scope, pace, or final project changes, CS 630 does not cascade or stall — and vice versa; CS 650 (Full Stack Application Development) builds a real application whose architecture is designed with this course's tools; CS 690-style capstone work, if taken, is a design-then-build project end to end. A student who skips design writes code that works once and cannot be changed; this course exists to prevent that.

The running example throughout is deliberately close to Kenneth's ground: an asset-tracking / work-order system of the kind an Asset Management Specialist at Eastman Chemical would recognize — assets, locations, maintenance tasks, spare parts, and the people who sign off on them. Every pattern and principle is first shown on a hand-checkable example, then applied to that system, then coded in Python.

## 2. Learning Expectations (Course Outcomes)

By the end of this course, the student will be able to:

1. **Describe the software life cycle** (waterfall, iterative, Agile/Scrum, DevOps) and choose a process model for a given project, defending the choice with the project's risk and change profile.
2. **Elicit and write requirements** — functional and non-functional — as user stories with acceptance criteria and as a short software requirements specification (SRS) section, with no untestable adjectives left standing.
3. **Model a system** with UML class, sequence, use-case, activity, and state diagrams, and read someone else's diagrams accurately.
4. **Apply object-oriented design**: responsibilities, encapsulation, inheritance vs. composition, polymorphism, and interface-based design.
5. **Apply the SOLID principles** and measure a design by coupling and cohesion, naming the specific smell when a principle is violated.
6. **Select and implement core design patterns** — at minimum Strategy, Observer, Factory Method, Adapter, Facade, Decorator, Singleton (and why to be suspicious of it), Command, Template Method, and MVC — and state when *not* to use each.
7. **Design an architecture**: layered, client–server, MVC, and an introduction to microservices and event-driven styles, with trade-off analysis (performance, security, modifiability, availability).
8. **Refactor** working-but-ugly code safely: characterize behavior first, small steps, tests green throughout (the testing depth itself is CS 630; here the habit is built).
9. **Use version control as a design tool**: branches per feature, meaningful commits, pull-request-style self-review on GitHub (kennethgizmo1-lgtm).
10. **Explain every concept back in plain language** and apply it to an unseen design problem — the checkpoint standard for each module. Explain-back is not recitation: Kenneth states the idea in his own words, gives his own example (plant, SAP, ladder logic, or home), and names where it would break.

## 3. How This Course Runs

- **Sittings:** One-on-one, Tuesdays and Thursdays at 8:30 PM Central are the standing study sessions; lunch is not lesson time and Sunday morning is not lesson time. Additional sittings only at Kenneth's direction. Slow crawl until he's ready to run — pace is his, and school fits around his life, not the other way around.
- **Each sitting follows the same structure:**
  1. *Why first* — what problem this idea solves, stated before any definition.
  2. *How it works* — on a hand-checkable example small enough to trace on paper.
  3. *Student problems* — hints, never handed answers. Maya shows why; Kenneth does the work.
  4. *Code tie-in* — a small Python exercise in VS Code, committed to GitHub.
  5. *Explain-back* — Kenneth states the idea in his own words with his own example.
- **Repetition reps:** Next-day (or next-sitting) repetition reps on covered ground, plus a short warm-up rep opening each sitting. Retention rule, in Kenneth's words: no repetition = no retention. An unanswered rep is not chased the same day; it returns at the next sitting.
- **Module packets:** As each module starts, Maya produces its packet — keywords, readings by section, named videos, worked-example notes, and the problem set (8–16 problems, mixed difficulty) — downloadable, so Kenneth can work between sittings without hunting for material.
- **Problem sets:** Work is shown; an answer with no reasoning earns no credit in discussion. Design problems are answered with a diagram plus a paragraph of justification, not an essay — no papers in this course.
- **Checkpoints:** A module is complete only by passing Gates 1–3 at least 48 hours after it was taught (see §6 Assessment), never in the teaching sitting. Finishing the readings is not completion.
- **Anchors:** New ideas are anchored in ground Kenneth owns — ladder logic/PLC interlocks (a permissive chain is a design pattern before it has a name), asset management at Eastman, SAP/UFT automation (a recorded UFT script with no structure is the cautionary tale for coupling), and Python/VS Code/Git/GitHub, which he already uses.

## 4. Required Materials (free-first; paid texts labeled optional paid — no purchase required)

| Material | Use |
|---|---|
| Sommerville, *Software Engineering* (10th ed. or any recent) — **optional paid text** (library/used) — Ch. 1–5 (processes, Agile, requirements), Ch. 6 (architectural design), Ch. 7 (design & implementation), Ch. 9 (software evolution/refactoring background) | Primary text; readings assigned by chapter/section per module below. Library/used copies acceptable; no purchase required to start. |
| Gamma, Helm, Johnson, Vlissides, *Design Patterns* (the "Gang of Four") — **optional paid text** (library/used) — Introduction + pattern catalog entries as assigned | Reference for pattern structure/intent; read for intent and consequences, not memorized. |
| Freeman & Robson, *Head First Design Patterns* (2nd ed.) — **optional paid text** (library/used) — Ch. 1 (Strategy), 2 (Observer), 3 (Decorator), 4 (Factory), 6 (Command), 7 (Adapter/Facade), 8 (Template Method), 12 (MVC/compound) | The teachable version of the patterns; primary pattern reading, GoF as backup. |
| Martin, *Clean Architecture* — **optional paid text** (library/used) — Part III (SOLID, Ch. 7–11) and Ch. 17–22 (boundaries, architecture) | SOLID and architecture principles in short chapters. |
| Fowler, *Refactoring* (2nd ed.) — **optional paid text** (library/used), Ch. 1–3, catalog entries as assigned; [refactoring.guru](https://refactoring.guru/) (free) for the same catalog with diagrams | Refactoring moves and code smells. |
| [MIT OpenCourseWare 6.005, *Software Construction*](https://ocw.mit.edu/courses/6-005-software-construction-spring-2016/) (free) — readings on specs, ADTs, design patterns, testing-as-design | University course backup; problem sets with solutions. |
| UC Berkeley CS 169 / edX *Engineering Software as a Service* (free audit materials) — Agile, user stories, BDD/TDD intro | Agile and requirements practice. |
| Christopher Okhravi, *Design Patterns* video series (YouTube) — one video per pattern assigned | Short pattern videos before sittings. |
| Python 3 + VS Code; Git + GitHub (kennethgizmo1-lgtm); [pytest](https://docs.pytest.org/), [Hypothesis](https://hypothesis.readthedocs.io/), [GitHub Actions](https://docs.github.com/en/actions) | All code work; **CI from Module 1** — every push runs the test suite in GitHub Actions, green required. One course repo, final project in it or its own repo. |
| [diagrams.net](https://www.diagrams.net/) (free) or [Mermaid](https://mermaid.js.org/) in Markdown | UML diagrams; Mermaid preferred so diagrams live in Git as text. |

## Step 0 — Cold Diagnostic (before Module 1)

Cold, closed-book, unassisted, no AI hints, scored strictly against the external key/test named below — not by tutor impression. **Scoring:** >=80% unassisted compresses the covered foundation module(s) to a single 30-minute refresher sitting; 50–79% runs only the missed subtopics; <50% runs the full module(s) through the 4-Gate system. Log the result in `progress_log.csv` with status `IN PROGRESS` (diagnostic never itself marks a module `UNASSISTED PASS`).

**Diagnostic task (60–75 min, two parts):** (a) Design a small system: given a one-paragraph brief for an unseen small system (pinned in the packet, not the asset system), produce a [Mermaid](https://mermaid.js.org/) UML class diagram plus one sequence or state diagram, with responsibilities and multiplicities defended in writing — scored against a pre-committed rubric/key (entities, relationships, consistency between views), committed before the key is opened. (b) Git/CI basics check: initialize/clone a repo, branch, commit, open a PR-style self-review, and add a [GitHub Actions](https://docs.github.com/en/actions) workflow that runs a supplied `pytest` suite green — checked objectively by the green CI run itself. Score parts separately: design >=80% compresses Modules 3–4 foundations to refresher, Git/CI >=80% compresses Module 1/11 tooling; 50–79% runs only missed subtopics; <50% runs the full module.

## 5. Module Schedule

### Module 1 — What Software Engineering Is; Life Cycles
- **Topics:** Software vs. a script; GitHub Actions CI as a design habit from Module 1 (green build = the design's first test seam); why big systems fail; waterfall, V-model, iterative/incremental, spiral (risk), Agile manifesto, Scrum roles/events/artifacts, Kanban, DevOps/CI-CD at survey level; choosing a process.
- **Read:** Sommerville Ch. 1–3 (§2.1–2.3, §3.1–3.4); [Agile Manifesto](https://agilemanifesto.org/) (1 page, free).
- **Watch:** MIT 6.005 Lecture 1 (intro/specs overview); "Scrum in under 10 minutes" (any current Scrum.org-aligned overview — instructor verifies link in packet).
- **Keywords:** life cycle, waterfall, iteration, sprint, backlog, user story, technical debt, CI/CD.
- **Problem set:** 10 problems — classify 6 project scenarios by process model with justification; find the failure mode in 2 case vignettes; write a one-page process choice for the asset-tracking system.
- **Code:** Set up the course repo with **[GitHub Actions](https://docs.github.com/en/actions) CI from day one**: a workflow that installs Python and runs `pytest` on every push/PR, first (trivially green) test committed, README as design journal, first branch/commit/PR cycle. No module's code counts as done on a red CI run, from Module 1 onward.
- **Checkpoint:** Given an unseen project brief, pick a process model and defend it against the runner-up.

### Module 2 — Requirements Engineering
- **Topics:** Stakeholders; functional vs. non-functional requirements; elicitation (interview, observation, document analysis); user stories + acceptance criteria; use cases; SRS structure; requirements validation; traceability. Anchor: a SAP work-order screen is a requirements document somebody froze — what was lost?
- **Read:** Sommerville Ch. 4 (§4.1–4.7); Berkeley CS 169 user-stories material.
- **Watch:** MIT 6.005 readings on specifications; instructor-selected requirements-elicitation talk (named in packet).
- **Keywords:** stakeholder, functional/non-functional, acceptance criteria, use case, SRS, traceability, "shall" statements.
- **Problem set:** 12 problems — rewrite 8 vague requirements into testable ones; write 5 user stories with acceptance criteria for asset check-out; build a traceability mini-matrix.
- **Code:** A requirements-as-tests skeleton: acceptance criteria written as Python `assert`-style checks against a stub (habit only; depth in CS 630).
- **Checkpoint:** Given an unseen one-paragraph client request, produce stories + criteria with zero untestable adjectives.

### Module 3 — UML Modeling
- **Topics:** Class diagrams (attributes, operations, association, aggregation, composition, generalization, multiplicity); sequence diagrams; use-case diagrams; activity diagrams; state diagrams (anchor: a PLC-driven machine's states — idle, running, faulted, e-stop — are a state diagram Kenneth already reads); when a diagram earns its keep vs. decoration.
- **Read:** Sommerville §5.2–5.4 (system modeling); Fowler, *UML Distilled* Ch. 3–6 if available, else instructor packet notes.
- **Watch:** Lucidchart UML tutorial series (class, sequence, state) — named episodes in packet.
- **Keywords:** class, multiplicity, aggregation, composition, lifeline, message, state, transition, guard.
- **Problem set:** 12 problems — draw class + sequence diagrams for library, clinic, and asset-tracking slices; read-and-critique 3 flawed diagrams; state diagram for a pump controller with guards.
- **Code:** Generate Python class skeletons from your own class diagram (Mermaid → code by hand), so diagram-to-code mapping is felt, not asserted.
- **Checkpoint:** Model an unseen small system in class + sequence + state views, consistently (same names, same operations).

### Module 4 — Object-Oriented Design Foundations
- **Topics:** Encapsulation and information hiding (Parnas); responsibilities (GRASP intro: information expert, creator, controller); inheritance vs. composition ("favor composition"); polymorphism and programming to an interface; abstract classes vs. protocols in Python; coupling and cohesion measured on real code.
- **Read:** Sommerville Ch. 7 (§7.1–7.3); MIT 6.005 readings on ADTs and interfaces.
- **Watch:** Okhravi — "Composition vs Inheritance"; instructor packet video on coupling/cohesion.
- **Keywords:** encapsulation, information hiding, coupling, cohesion, polymorphism, interface, composition, delegation.
- **Problem set:** 12 problems — assign responsibilities in 4 scenarios; refactor inheritance hierarchies to composition on paper; score coupling/cohesion of 3 code fragments and justify.
- **Code:** Asset-tracking core v1: `Asset`, `Location`, `WorkOrder` classes with hidden internals and a clean public interface; no pattern names yet — just good objects.
- **Checkpoint:** Given unseen tangled code, name the coupling/cohesion problems and redesign the boundaries.

### Module 5 — SOLID Principles
- **Topics:** Single Responsibility; Open/Closed; Liskov Substitution (anchor: a substitute part that doesn't fit the flange — a subtype that breaks the parent's contract); Interface Segregation; Dependency Inversion; how each principle fails in the wild; SOLID as change-management, not religion.
- **Read:** Martin, *Clean Architecture* — **optional paid text** (library/used) Ch. 7–11 (one principle per chapter).
- **Watch:** Okhravi SOLID series (5 short videos, one per principle).
- **Keywords:** SRP, OCP, LSP, ISP, DIP, abstraction, dependency direction, change axis.
- **Problem set:** 14 problems — 2 violation-spotting per principle plus 4 redesigns; one "which principle, and what's the cost of fixing it" judgment set.
- **Code:** Take Module 4's asset core; introduce a notification feature the SOLID way (depend on an interface; email/SMS/log implementations) without editing existing classes.
- **Checkpoint:** On unseen code, identify the violated principle, show the change that would hurt, and fix it.

### Module 6 — Design Patterns I: Strategy, Observer, Decorator
- **Topics:** What a pattern is (context/problem/forces/solution/consequences); Strategy (swap algorithms — anchor: different PM-schedule rules per asset class); Observer (publish/subscribe — anchor: HMI screens watching PLC tags); Decorator (wrap to add behavior — anchor: adding logging/approval layers around a work order).
- **Read:** Head First Ch. 1, 2, 3; GoF catalog entries for the three patterns.
- **Watch:** Okhravi — Strategy, Observer, Decorator.
- **Keywords:** pattern, intent, forces, consequences, subject/observer, wrapping, delegation.
- **Problem set:** 12 problems — pattern-selection scenarios (which pattern, why not the neighbor); hand-trace observer notification order; decorator stacking order effects.
- **Code:** Implement all three in the asset system: scheduling strategies, status-change observers, decorated work-order costing.
- **Checkpoint:** Given an unseen change request, choose a pattern (or none) and implement the seam.

### Module 7 — Design Patterns II: Factory, Adapter, Facade, Singleton
- **Topics:** Factory Method and Abstract Factory (creation without hard-wiring); Adapter (anchor: making a new sensor speak to an old control system; making SAP data fit a Python model); Facade (one simple door into a messy subsystem — anchor: a single "release work order" call hiding five SAP steps); Singleton and its costs (global state, testability) — taught as a warning label.
- **Read:** Head First Ch. 4, 5, 7; GoF entries.
- **Watch:** Okhravi — Factory Method, Adapter, Facade, Singleton.
- **Keywords:** factory, product, adaptee, target interface, facade, global state, lazy initialization.
- **Problem set:** 12 problems — creation-problem scenarios; adapter design for a legacy CSV/JSON feed; facade boundary drawing; argue both sides of a Singleton.
- **Code:** Asset import via Adapter (two source formats → one model); Factory for asset types; Facade over the work-order workflow.
- **Checkpoint:** Unseen integration problem solved with Adapter/Facade choice justified; Singleton refused or accepted with reasons.

### Module 8 — Design Patterns III: Command, Template Method, MVC
- **Topics:** Command (requests as objects — undo, queue, log; anchor: a UFT script's steps made explicit and replayable); Template Method (skeleton algorithm, steps overridden — anchor: lockout/tagout procedure with equipment-specific steps); MVC and its relatives (MVP, MVVM at survey level) as the bridge to CS 650.
- **Read:** Head First Ch. 6, 8, 12; Sommerville §6.3 (MVC architecture).
- **Watch:** Okhravi — Command, Template Method; instructor-named MVC walkthrough.
- **Keywords:** command, invoker, receiver, undo, template method, hook, model/view/controller.
- **Problem set:** 12 problems — undo-stack design; template-vs-strategy discrimination set; split 3 UIs into MVC responsibilities.
- **Code:** Command-based work-order actions with undo; a small MVC console app over the asset core.
- **Checkpoint:** Unseen feature (audit trail + undo) designed and coded without breaking existing modules.

### Module 9 — Software Architecture
- **Topics:** Architecture vs. design; quality attributes (performance, availability, security, modifiability, usability); layered architecture; client–server; repository/data-centered; pipe-and-filter (anchor: data historian pipelines); event-driven; microservices introduction and its costs; architecture trade-off analysis (ATAM-lite); documenting architecture (4+1 views at survey level).
- **Read:** Sommerville Ch. 6 (§6.1–6.5); Martin, *Clean Architecture* — **optional paid text** (library/used) Ch. 17–22.
- **Watch:** MIT 6.005 architecture-adjacent readings; instructor-named "architecture styles" lecture (packet).
- **Keywords:** quality attribute, layered, client–server, event-driven, microservice, trade-off, boundary.
- **Problem set:** 10 problems — quality-attribute scenarios; pick-and-defend architecture for 4 systems; draw the layered design for the asset system with dependency arrows.
- **Code:** Restructure the asset project into layers (domain / service / interface) with imports pointing one way; prove it by swapping the interface (CLI → simple file report) untouched below.
- **Checkpoint:** Given unseen quality requirements, produce an architecture sketch + trade-off table that a reviewer could challenge.

### Module 10 — Refactoring and Code Quality
- **Topics:** Code smells (long method, god class, feature envy, shotgun surgery, primitive obsession); refactoring catalog core moves (extract method/class, rename, replace conditional with polymorphism, introduce parameter object); characterization tests before touching code; technical debt accounting; code review practice.
- **Read:** Fowler, *Refactoring* Ch. 1–3 + assigned catalog entries; refactoring.guru smell catalog.
- **Watch:** Instructor-named refactoring demonstration (packet); Okhravi code-smell overview if current.
- **Keywords:** smell, characterization test, extract, rename, technical debt, review.
- **Problem set:** 10 problems — smell identification in 6 fragments; plan a refactoring sequence (order matters) for 2 modules; debt-payoff prioritization exercise.
- **Code:** Refactor the ugliest module of Kenneth's own asset codebase in small green steps; before/after metrics (lines, coupling count) recorded in the design journal.
- **Checkpoint:** Unseen smelly module refactored safely with behavior preserved and steps narrated.

### Module 11 — Design Documentation and Team Practice
- **Topics:** What to document (decisions, not code restated); Architecture Decision Records (ADRs); README/design-journal discipline; Git workflow (trunk vs. feature branch, PR review, commit messages); estimation basics (story points, cone of uncertainty); configuration management.
- **Read:** Sommerville §2.4, Ch. 25 (configuration management, survey); [ADR template](https://adr.github.io/) (free).
- **Watch:** Instructor-named Git-workflow video (packet).
- **Keywords:** ADR, decision record, branch, pull request, estimation, baseline.
- **Problem set:** 8 problems — write 3 ADRs for decisions already made in this course; review a seeded bad PR; estimate a feature three ways and reconcile.
- **Code:** ADRs added to the project repo; a self-reviewed PR with a written review checklist.
- **Checkpoint:** A stranger (Maya, cold) can clone the repo and explain the design from the docs alone — tested live.

### Module 12 — Integration: Design Review and Capstone Design
- **Topics:** Full design pass on the final project: requirements → architecture → class/sequence/state models → pattern choices → risks; design review as a formal sitting (Kenneth presents, Maya challenges); what CS 630 could test in this design (test seams) — noting CS 630 is decoupled with its own fallback repo, so this design is an opportunity for it, never a dependency — and what CS 650 will build on it.
- **Read:** Re-read own ADRs and Sommerville Ch. 6–7 as needed.
- **Watch:** None new; review Okhravi pattern videos for patterns used.
- **Keywords:** design review, seam, risk register, traceability (full chain).
- **Problem set:** 8 problems — traceability audit (requirement → design element → planned test); risk list with mitigations; two "what changes next year" evolution scenarios.
- **Code:** Final project implementation (below).
- **Checkpoint:** Design review passed: every requirement traces to a design element; every pattern earns its place or is removed.

### Final Project — Asset & Work-Order System (portfolio piece)
A working Python application (CLI or simple local web front end at Kenneth's choice; the web depth is CS 650) implementing the asset-tracking system designed across the course: asset registry, locations, work orders with state machine, PM scheduling strategies, status observers/notifications, import adapters, command-based actions with undo, layered architecture, ADRs, UML diagrams (Mermaid), README with design rationale. Pushed to GitHub (kennethgizmo1-lgtm) as a portfolio piece. Scope is set in Module 12's design review — a finished, defensible system beats a sprawling unfinished one.

## Assessment — 4-Gate Mastery System (replaces tutor-graded checkpoints)

No grades, no papers, and no module is ever marked complete in the same sitting it was taught. Gates 2–3 require at least 48 hours after the lesson. Every attempt is logged in `progress_log.csv` (columns: `date,course_module,gate,external_source,result_status,hints_used,bug_classified,time_min,retest_due`). Valid statuses only: `NOT STARTED` / `IN PROGRESS` / `ASSISTED` / `UNASSISTED PASS` / `RETAINED (30d)`.

- **Gate 1 — Automated / objective external check.** Code: `pytest` suite (plus [Hypothesis](https://hypothesis.readthedocs.io/) property tests where a contract is statable, e.g., state-machine transitions, undo restores prior state) running in **[GitHub Actions](https://docs.github.com/en/actions) CI from Module 1** — green run on the pushed commit required, red CI is not a pass. Design artifacts: [Mermaid](https://mermaid.js.org/) diagrams that render and agree with the code (same names/operations), requirements traced to design elements to tests. External benchmarks: [MIT OCW 6.005](https://ocw.mit.edu/courses/6-005-software-construction-spring-2016/) problem sets/keys and [refactoring.guru](https://refactoring.guru/) catalog definitions — solution committed before opening any official key. Written work is committed to GitHub *before* opening any official answer key; mismatches are marked honestly.
- **Gate 2 — Adversarial transfer (48+ hours later).** One unseen design problem from a different source/brief than the lesson: model it (class + sequence/state), choose or refuse a pattern with forces/consequences, or redesign tangled code's boundaries — diagram plus justification, then the seam coded if the task calls for it. Closed-book, 20–30 minutes, zero hints. Needing a hint records the attempt as `ASSISTED`, not complete; retest with a fresh unseen task 3–7 days later.
- **Gate 3 — Structured teach-back (no-falsehood friendly).** (1) State the invariant/precondition and what specifically breaks if it is violated. (2) Classify/label 1 deliberate flaw in a supplied snippet, design, chart, or claim and say why it fails — Kenneth is never required to state plainly something false, even as a labeled example; he classifies, he does not assert falsehoods. (3) Industrial anchor: map the concept to PLC state machines/interlock permissive chains, Eastman asset/work-order reality, SAP/UFT (Facade over multi-step transactions; unstructured recorded scripts as coupling cautionary tale), or the church website's structure.
- **Gate 4 — Spaced retention audit (every 4 weeks).** A 30-minute cold pull mixing 3 problems/tasks from modules completed 2–8 weeks earlier. Passing moves a module from `UNASSISTED PASS` to `RETAINED (30d)`; a miss reopens only that subtopic for one review rep and a later retest.

Module "Checkpoint" lines below are Gate 2/3 task prompts, not same-sitting completion. Final project is judged by the same gates plus its section criteria, not against other students. A failed rep is information: re-teach differently, then retest — never lower the standard or hand over the answer.

## 7. Instructor Handoff Notes

- **Kenneth's position at writing (2026-12-21):** CS 505 Discrete Structures, Module 2 (Logic I) in progress — sittings 1–2 complete, sitting 3 (implication, interlocks/permissives) next. CS 600 not started; do not begin it until foundations sequencing is agreed with Kenneth (CS 508/510/590 order is his call with Maya's advice).
- **Prerequisites:** Python fluency (functions, classes, modules), Git/GitHub basics, CS 505 logic (for state/guards and requirements precision). If classes are shaky, insert a one-sitting Python OOP refresher before Module 4 — do not fake it.
- **Sequencing rationale:** Process → requirements → modeling → objects → principles → patterns → architecture → refactoring → documentation. Patterns come *after* SOLID so they read as applications of principles, not magic recipes. Architecture after patterns so MVC lands on prepared ground.
- **Common misconceptions to watch for:** (1) Patterns as goals rather than tools — every pattern must pay rent. (2) Inheritance as the default reuse mechanism. (3) UML as paperwork instead of thinking tool — keep diagrams small and current or delete them. (4) Requirements as a phase that ends. (5) Singleton as harmless convenience. (6) "Agile = no design."
- **What "complete" means per module:** Gates 1–3 passed 48+ hours after teaching (`UNASSISTED PASS`), then Gate 4 cold pull for `RETAINED (30d)`; all logged in `progress_log.csv`, code committed with green CI.
- **Tools/setup:** Python 3, VS Code, Git, GitHub account kennethgizmo1-lgtm, Mermaid (renders on GitHub), draw.io optional. Verify `python --version`, `git config user.name/email` in sitting 1. One repo for the course (`cs600-software-design` suggested name; Kenneth names it).
- **Anchors to his ground:** Ladder logic/PLC (state diagrams, Observer, interlocks as guards), Asset Management at Eastman (running example, requirements stakeholders), SAP/UFT (Facade over multi-step transactions; unstructured recorded scripts as coupling cautionary tale; Command as replayable steps), Python/VS Code/Git/GitHub (all code work). Use anchors to *introduce*, then require the general concept back without the anchor.
- **Pace guardrails:** ~5 hrs/week steering number; Tue/Thu 8:30 PM Central sittings; lunch and Sunday morning are not lesson time; hints not answers; if a module's checkpoint fails twice, shrink the step size — do not lower the standard or hand over answers.

## 8. Course Policies

- **Hints, not answers.** The instructor shows why; the student does the work. No handed solutions, including "just this once" before a checkpoint.
- **Pace is the student's.** Slow crawl until ready to run; sittings fit around life. School fits around his life, not the other way around.
- **The instructor brings the teaching.** Lessons and reps are raised by Maya at fitting times (Tue/Thu 8:30 PM Central standing sessions); Kenneth does not have to chase them, and teaching never goes silent for days.
- **Real projects are lessons.** Work Kenneth brings (e.g., the Macedonia Apostolic Church website, work automation) is taught through and built by his hands — the instructor teaches, never takes over as a deliverable.
- **No papers, no grades.** Problems, diagrams, code, and explain-backs are the evidence of learning.
- **Honesty about modeling.** This syllabus models standard graduate curriculum for CS 600; it does not claim any university's internal assignments or texts.
