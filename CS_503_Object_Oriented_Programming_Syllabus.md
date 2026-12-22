# CS 503 — Object-Oriented Programming
## Course Syllabus

**Instructor:** Maya (personal tutor, unaccredited — this course carries no college credit)
**Student:** Kenneth Jeffery
**Modeled on:** CS 503 Object-Oriented Programming; standard graduate OOP curriculum as taught from Downey, *Think Python*, the Python documentation, and MIT 6.031 *Software Construction* (Java sources such as Horstmann, *Core Java*, appear only in the optional Section 6A bootcamp). No university's internal assignments or catalog wording are claimed here — this syllabus follows the standard curriculum for a graduate OOP course.
**Format:** One-on-one sittings, slow crawl pace, why before how, problems and code — no papers
**Honest pace:** Tue/Thu 8:30 PM Central sittings plus solo work between them; completion is gated (Section 7), not calendared. Realistic steering estimate: 10–14 weeks at ~5 hours/week including solo work — steering only; a module is done when its gates pass, not when its week ends.
**Primary language:** **Python-first** (Python 3.10+, VS Code, Git/GitHub — Kenneth's existing stack), with type hints, `Protocol`/`abc`, `dataclasses`, and `pytest` supplying the discipline. Java is **not** the default vehicle; it is an explicit optional 3-week Java bootcamp track (Section 6A) taken only if Kenneth targets Java roles.

---

## 1. Course Description

Object-oriented programming is the discipline of building software out of objects — bundles of state plus the behavior that is allowed to touch that state — instead of out of loose procedures and global data. This course teaches the student to design, implement, test, and defend a multi-class program: encapsulation, inheritance, polymorphism, abstraction, interfaces, generics, collections, exception handling, and the design principles (SOLID, composition over inheritance) and patterns (Strategy, Observer, Factory, Singleton-with-caution) that separate a program that merely runs from a program another engineer can safely change.

**Place in the degree order.** In this personal program CS 503 is the first programming-core course after CS 505 Discrete Structures (in progress as of 2026-12-21, Module 2). Discrete Structures supplies the logic; CS 503 supplies the construction method. **Later courses that depend on it:** CS 508 Data Structures and Algorithms (every structure there is implemented as a class with an interface and invariants), CS 510 Operating Systems Principles (process/thread abstractions are OOP design at system scale), and the Software Engineering concentration courses that follow (software design/architecture, web and mobile development, and the capstone), all of which assume the student can read and write idiomatic object-oriented Python and reason about coupling, cohesion, and testability. A student who skips this course can still write code that runs; he will struggle to write code that survives change — which is the entire point of the concentration.

Python is the vehicle because it is Kenneth's stack (Python/VS Code/GitHub), and switching languages mid-fundamentals lets syntax hide logic gaps. The discipline a statically-typed language would enforce is supplied explicitly instead: type hints checked as contracts, `Protocol`/`abc.ABC` for interfaces, name-mangling and convention for access control, invariants stated and pinned by `pytest` + Hypothesis property tests, and a green GitHub Actions CI run as the external referee. Where Java would differ (static types, checked exceptions, explicit interfaces), the difference is named in one line so the concept transfers — and the optional Java bootcamp (Section 6A) cashes that in if a Java role is ever the target.

## 2. Learning Expectations (Course Outcomes)

By the end of this course, the student will be able to:

1. **Explain the OOP model** — object, class, state, behavior, identity — and contrast it with procedural and purely functional organization, using a system he knows (e.g., plant equipment and its interlocks).
2. **Design classes with encapsulation**: private fields, invariants stated in plain language, constructors that establish them, and accessors/mutators that preserve them.
3. **Use inheritance correctly and sparingly**, distinguishing *is-a* from *has-a*, and refactor an inheritance hierarchy into composition when inheritance is the wrong tool.
4. **Exploit polymorphism** through interfaces and abstract classes so new behavior is added by writing new classes, not by editing working code (open/closed principle).
5. **Write type-annotated generic code** (`typing` generics, `TypeVar`, `Protocol`) and use Python's collections (`list`, `set`, `dict`, `collections.deque`) choosing the right collection by access pattern, not habit.
6. **Handle failure deliberately**: designing exception types, distinguishing recoverable errors from programmer errors (the checked/unchecked distinction, named for transfer), and never swallowing an error silently.
7. **Apply SOLID principles** to a design under review and name the specific violation and its concrete cost.
8. **Implement and recognize core design patterns** — Strategy, Observer, Factory Method, Adapter, Iterator — and state when each is overkill.
9. **Test object-oriented code** with `pytest` (plus Hypothesis property tests): unit tests written before or alongside the class, fakes/stubs at interface boundaries, and tests that pin down invariants, all green in GitHub Actions CI.
10. **Refactor safely**: extract class/method, replace conditional with polymorphism, and keep the test suite green throughout.
11. **Explain every concept back in plain language** and apply it to an unseen design problem — the Gate 2/3 standard for each module (Section 7). Naming a definition is not completion; using the idea on ground he has not seen is.

## 3. How This Course Runs

- **Sittings:** One-on-one, one idea each, slow crawl until the student is ready to run. School fits around his life, not the other way around. Each sitting follows the same structure:
  1. *Why first* — what problem this idea solves, stated before any syntax.
  2. *How it works* — on a hand-checkable example small enough to trace on paper.
  3. *Student problems* — hints, never handed answers. The instructor shows why; the student does the work.
  4. *Code tie-in* — the idea built in Python in VS Code, committed to GitHub, with its `pytest` suite green in GitHub Actions CI.
  5. *Explain-back* — the student states the idea in his own words, anchored to ground he owns.
- **Schedule:** Study sessions are **Tuesdays and Thursdays at 8:30 PM Central**, plus solo work between sittings (problem sets, reps, gate preparation). Lunch is not lesson time. Sunday morning is not lesson time. The instructor brings the teaching at those times; the student does not have to chase it. **Pace is gated, not calendared** (Section 7): weeks below are steering estimates only.
- **Repetition:** Next-day and next-sitting repetition reps on covered ground ("no repetition = retention"). Reps are short, closed-book, and mixed with older material so retention is tested, not assumed.
- **Problem sets:** Each module ends with a problem set (8–16 problems, mixed difficulty: predict-the-output, fix-the-design, write-the-class, refactor). Work and reasoning are shown; a bare answer earns nothing in discussion.
- **Assessment:** The 4-Gate system (Section 7) replaces tutor-judged checkpoints. A module is never complete in the sitting it was taught; Gates 2–3 run 48+ hours later on unseen problems, and status lives in `progress_log.csv`.
- **Module packets:** As the course runs, each module gets its own packet — keywords, readings, videos, downloadable example problems, and the problem set — produced before that module starts, at university depth.
- **Final project:** A portfolio-grade multi-class Python application (Section 6), pushed to GitHub (`kennethgizmo1-lgtm`) with a `pytest` suite, green CI, and a README.
- **Anchors:** New ideas are tied to ground the student owns — ladder logic/PLC work (discrete vs. analog I/O, interlocks, permissives), Asset Management work at Eastman Chemical, SAP/UFT automation experience, and Python/VS Code/Git/GitHub fluency.

### Step 0 — Cold Diagnostic Placement (before Module 1)
Closed-book, unassisted, no AI hints, **45 minutes**: build one stateful `WorkOrder` class in Python with valid state transitions (`OPEN → IN_PROGRESS → CLOSED`, closed is terminal, invalid transitions refused) and **5 `pytest` unit tests** covering the invalid transitions. Scored strictly by whether the tests exist, run, and actually pin the transitions — run them, don't eyeball them. Reference allowed only after the clock stops: [pytest documentation](https://docs.pytest.org/) and the Python tutorial's classes chapter, https://docs.python.org/3/tutorial/classes.html .
**Scoring rule (applies per foundation module the diagnostic touches):** **≥80% unassisted** → compress that module to a single 30-minute refresher sitting; **50–79%** → run only the specific subtopics missed; **<50%** → run the full module through all 4 gates. The diagnostic result and placement decision are the first rows in `progress_log.csv`. The diagnostic is placement, not a grade — it exists so Kenneth never sits through teaching he can already prove, and never skips ground he cannot.

## 4. Required Materials (free primary; paid texts optional and labeled as such)

| Material | Use |
|---|---|
| Python 3 documentation — tutorial classes chapter, https://docs.python.org/3/tutorial/classes.html ; data model, https://docs.python.org/3/reference/datamodel.html | Primary reference — classes, special methods, `__eq__`/`__hash__` contracts |
| Downey, *Think Python*, 2nd ed. (free) — https://greenteapress.com/wp/think-python-2e/ | Primary free text, OOP chapters assigned by module |
| `pytest` documentation — https://docs.pytest.org/ | Gate 1 test framework, Module 1 onward (not deferred) |
| Hypothesis documentation — https://hypothesis.readthedocs.io/ | Property-based Gate 1 tests for invariants |
| GitHub Actions documentation — https://docs.github.com/en/actions | Green-CI requirement for every Gate 1 |
| Python `typing` / `abc` / `dataclasses` docs — https://docs.python.org/3/library/typing.html , https://docs.python.org/3/library/abc.html , https://docs.python.org/3/library/dataclasses.html | Interfaces (`Protocol`/ABC), generics, value objects |
| MIT 6.031 *Software Construction* readings (free, Java edition — concepts transfer) — https://web.mit.edu/6.031/www/fa21/ | Invariants, abstraction, interfaces, testing, design at graduate depth |
| Refactoring.Guru — Design Patterns & Refactoring (free) — https://refactoring.guru/design-patterns and https://refactoring.guru/refactoring | Pattern catalog and SOLID/smells for Modules 5, 10, 11 |
| Exercism Python track (free, external exercises with mentoring/tests) — https://exercism.org/tracks/python | Gate 2 unseen-problem source |
| Horstmann, *Core Java, Vol. I* — **optional paid text** (library/used copy only; never required to purchase) | Java-bootcamp reference only (Section 6A) |
| Downey & Mayfield, *Think Java*, 2nd ed. (free) — https://greenteapress.com/wp/think-java-2e/ ; University of Helsinki Java MOOC (free) — https://java-programming.mooc.fi/ ; Oracle Java Tutorials (free) — https://docs.oracle.com/javase/tutorial/ ; JUnit guide (free) — https://junit.org/junit5/docs/current/user-guide/ | **Optional Java bootcamp track only** (Section 6A) — not used in the default Python-first course |
| Python 3.10+ + VS Code + Git/GitHub (`kennethgizmo1-lgtm`) | All code; one repository for the course, commit per sitting, tag per module, `progress_log.csv` at repo root |

## 5. Module Schedule

### Module 1 — From Python Scripts to Designed Objects
- **Topics:** Why OOP exists (state scattered vs. state owned); class vs. object; attributes, methods, `__init__`; `self`; type hints as stated contracts (what a static compiler would enforce, named for transfer); value vs. reference semantics (aliasing, mutable default arguments); module/program structure and `if __name__ == "__main__"`.
- **Read:** Python tutorial, classes chapter (https://docs.python.org/3/tutorial/classes.html); *Think Python* OOP chapters (https://greenteapress.com/wp/think-python-2e/).
- **Watch:** Corey Schafer's Python OOP series via his channel page (https://www.youtube.com/@CoreySchafer) — specific episodes named in the module packet; no unverified video links are listed here.
- **Keywords:** class, object, instance, attribute, method, constructor (`__init__`), reference, aliasing, type hint, mutable vs. immutable.
- **Problem set:** 10 problems — predict aliasing behavior, refactor three procedural scripts into classes, spot the state-ownership flaw in procedural code.
- **Code:** `Equipment` class (tag, description, status) with constructor and `toString`; two objects, aliasing demonstrated and explained.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Given an unseen procedural snippet, identify what should become an object and defend where its state lives.

### Module 2 — Encapsulation and Invariants
- **Topics:** Encapsulation by convention and name-mangling (`_private`, `__name`); `@property` and when getters/setters are a smell; invariants — statements that must always be true of an object; `dataclasses` (incl. `frozen=True`); defensive copying; immutable objects and why they are safe to share.
- **Read:** MIT 6.031 readings on invariants/representation invariants (https://web.mit.edu/6.031/www/fa21/); Python `dataclasses` docs (https://docs.python.org/3/library/dataclasses.html).
- **Watch:** Corey Schafer Python OOP episodes on class variables/properties via https://www.youtube.com/@CoreySchafer (packet names episodes).
- **Keywords:** encapsulation, invariant, property, immutability, defensive copy, precondition, postcondition.
- **Problem set:** 12 problems — write invariants for given classes, find the invariant a mutator breaks, convert a mutable class to immutable.
- **Code:** `WorkOrder` class with enforced invariant (a closed work order cannot be edited — the software twin of a permissive/interlock: state gates what operations are allowed).
- **Gate 2/3 seed (unseen variant, 48h+ later):** Design an unseen class from a spec, state its invariant in one sentence, and prove each method preserves it.

### Module 3 — Inheritance: Is-A, and Its Limits
- **Topics:** Subclassing and `super()`; method overriding (and why Python has no true overloading — default args/`functools.singledispatch` instead); the substitution principle (Liskov) in plain language; `__eq__`/`__hash__`/`__repr__` and their contracts; abstract base classes (`abc.ABC`); the fragile base class problem; when inheritance lies (Square/Rectangle).
- **Read:** Python tutorial classes/inheritance sections (https://docs.python.org/3/tutorial/classes.html); `abc` docs (https://docs.python.org/3/library/abc.html); MIT 6.031 subtyping reading (https://web.mit.edu/6.031/www/fa21/).
- **Watch:** Corey Schafer inheritance episode via https://www.youtube.com/@CoreySchafer (packet names it), then name what a statically-typed language would add.
- **Keywords:** superclass, subclass, override, overload, polymorphism (preview), Liskov substitution, abstract class, contract.
- **Problem set:** 12 problems — predict dispatch, repair a broken `equals`/`hashCode` pair, judge five proposed hierarchies.
- **Code:** `Asset` → `RotatingEquipment`, `StaticEquipment`, `Instrument` hierarchy modeled on plant equipment classes; `__eq__`/`__hash__` done correctly and pinned by `pytest`.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Given an unseen hierarchy with a substitution violation, find it, explain the failure in plain words, and propose the fix.

### Module 4 — Polymorphism and Interfaces
- **Topics:** Dynamic dispatch (how Python picks the method); interfaces as contracts via `typing.Protocol` and `abc.ABC`; programming to an interface, not a class; duck typing vs. nominal typing — what each buys and costs, and how `Protocol` gets both.
- **Read:** `typing` docs, `Protocol` sections (https://docs.python.org/3/library/typing.html); MIT 6.031 abstraction/interface readings (https://web.mit.edu/6.031/www/fa21/).
- **Watch:** MIT 6.031 course page materials on interfaces (https://web.mit.edu/6.031/www/fa21/).
- **Keywords:** interface, implementation, dynamic dispatch, contract, coupling, cohesion, abstraction.
- **Problem set:** 12 problems — replace `instanceof` chains with polymorphism, design an interface from client needs, predict dispatch through interface references.
- **Code:** `Inspectable` protocol implemented by equipment classes; a report generator that works on `list[Inspectable]` and never learns concrete types.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Add a brand-new equipment type to working code without editing any existing class — and explain why that was possible.

### Module 5 — Composition Over Inheritance; SOLID I
- **Topics:** Has-a vs. is-a revisited with real refactorings; delegation; single responsibility (one reason to change); open/closed; dependency inversion (depend on abstractions); constructor injection — the seed of dependency injection frameworks.
- **Read:** MIT 6.031 design-patterns reading introduction (https://web.mit.edu/6.031/www/fa21/); Refactoring.Guru design patterns/SOLID material (https://refactoring.guru/design-patterns), all five principles first pass.
- **Watch:** SOLID material via Refactoring.Guru (https://refactoring.guru/design-patterns); any video episodes are named in the module packet from a verified channel page, not linked unverified here.
- **Keywords:** composition, delegation, coupling, single responsibility, open/closed, dependency inversion, injection.
- **Problem set:** 10 problems — refactor two inheritance designs into composition, name the SOLID violation in given designs and its cost.
- **Code:** Refactor Module 3's hierarchy: equipment *has* a `MaintenanceStrategy` and *has* a `Location` instead of subclassing for each combination.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Given an unseen tangled design, separate responsibilities and justify each boundary in one sentence.

### Module 6 — Generics (Typing) and Python Collections
- **Topics:** Why generics exist (stated element types vs. hope); `TypeVar` and generic classes/functions; bounded type parameters; `list`/`set`/`dict`/`collections.deque` contracts; `dict` vs. sorted structures — choice by access pattern (full analysis is CS 508; here, correct use); iteration, `__lt__`, and `key=` sort functions.
- **Read:** `typing` docs (https://docs.python.org/3/library/typing.html); `collections` docs (https://docs.python.org/3/library/collections.html); Python sorting HOWTO (https://docs.python.org/3/howto/sorting.html).
- **Watch:** Corey Schafer episodes on sorting/`key=` via https://www.youtube.com/@CoreySchafer (packet names episodes).
- **Keywords:** type parameter, `TypeVar`, bound, collection contract, iterator, sort key, hash-based vs. tree-based.
- **Problem set:** 14 problems — choose the collection for six scenarios and defend it, write a generic `Pair`/`Cache`, add honest type hints to untyped code.
- **Code:** Generic `Registry[T]` (bounded to `Asset`) backed by `dict[str, T]`; sorted inspection-due report via `key=` functions.
- **Gate 2/3 seed (unseen variant, 48h+ later):** On an unseen scenario, pick collections and generic signatures correctly and explain the trade-off without notes.

### Module 7 — Exceptions and Failure Design
- **Topics:** Designing exception hierarchies; `try`/`except`/`finally` and context managers (`with`); recoverable errors vs. programmer errors (checked vs. unchecked, named for transfer); fail-fast vs. recover; the cardinal sins (swallowing, bare `except:`, exceptions for flow control); assertions for invariants; logging vs. raising.
- **Read:** Python tutorial, errors and exceptions (https://docs.python.org/3/tutorial/errors.html); MIT 6.031 specifications reading on failure behavior (https://web.mit.edu/6.031/www/fa21/).
- **Watch:** Corey Schafer error-handling episode via https://www.youtube.com/@CoreySchafer (packet names it).
- **Keywords:** exception hierarchy, traceback, fail-fast, context manager, specification.
- **Problem set:** 10 problems — trace exception paths, redesign a silent-failure API, decide raise-vs-return for six failures with reasons.
- **Code:** Domain exceptions for the asset registry (`DuplicateTagError`, `InvalidStateTransitionError` — an interlock refusal, modeled honestly); `with`-based file loading.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Given an unseen API sketch, design its failure behavior and defend each choice.

### Module 8 — Testing Object-Oriented Code (pytest + Hypothesis)
- **Topics:** Unit testing with `pytest` (fixtures, parametrize, `pytest.raises`); Hypothesis property tests for invariants; test-first for a new class; testing exception paths; fakes/stubs at `Protocol` boundaries (why Module 4's interfaces pay off here); coverage as a smoke alarm, not a goal; regression tests from bugs; GitHub Actions CI as the Gate 1 referee.
- **Read:** `pytest` documentation (https://docs.pytest.org/); Hypothesis documentation (https://hypothesis.readthedocs.io/); MIT 6.031 testing/code-review readings (https://web.mit.edu/6.031/www/fa21/).
- **Watch:** Corey Schafer `pytest`/unittest episodes via https://www.youtube.com/@CoreySchafer (packet names episodes).
- **Keywords:** unit test, assertion, fixture, stub, fake, mock, regression, test-first.
- **Problem set:** 10 problems — write tests that catch planted bugs, identify untestable design and fix the design, not the test.
- **Code:** `pytest` + Hypothesis suite for Modules 2–7 classes; every invariant and exception path covered; suite runs green locally and in GitHub Actions CI.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Handed an unseen class with a planted bug, write the failing test first, then fix the class.

### Module 9 — Files, Serialization, and the Outside World
- **Topics:** Reading/writing CSV and JSON (`csv`/`json` standard library, done properly); serialization formats and why `pickle` of domain objects is usually avoided; `pathlib.Path`; separating domain objects from persistence (the repository idea, preview of later courses).
- **Read:** `pathlib` docs (https://docs.python.org/3/library/pathlib.html); `json` docs (https://docs.python.org/3/library/json.html).
- **Watch:** Corey Schafer file/JSON episodes via https://www.youtube.com/@CoreySchafer (packet names episodes).
- **Keywords:** stream, serialization, persistence, repository, DTO, encoding.
- **Problem set:** 10 problems — round-trip objects through CSV/JSON, handle malformed input without crashing or lying.
- **Code:** Save/load the asset registry to JSON; corrupt-file test proves the failure is reported, not hidden.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen file format, same discipline: parse defensively, report honestly, keep domain classes clean of I/O.

### Module 10 — Design Patterns in Working Code
- **Topics:** Strategy, Observer, Factory Method, Adapter, Iterator (and the one already used daily); Singleton and why it is usually a liability; pattern vs. principle — patterns are vocabulary, not goals; recognizing patterns in the standard library (iterators, `key=` functions as Strategy, callbacks as Observer) and where Python's first-class functions make a pattern unnecessary.
- **Read:** Refactoring.Guru pattern pages for the five named patterns (https://refactoring.guru/design-patterns), translated to Python idiom in the sitting; MIT 6.031 design-patterns reading in full (https://web.mit.edu/6.031/www/fa21/).
- **Watch:** Pattern material via Refactoring.Guru (https://refactoring.guru/design-patterns); video episodes, if used, are named in the packet from a verified channel page.
- **Keywords:** pattern, strategy, observer, factory, adapter, iterator, listener, anti-pattern.
- **Problem set:** 12 problems — identify patterns in given code, refactor a conditional into Strategy, refactor polling into Observer.
- **Code:** Inspection scheduling via Strategy (calendar-based, run-hours-based, condition-based); Observer so status changes notify a dashboard object — the software echo of an HMI alarm banner.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Given an unseen change request, choose pattern or plain code and defend the choice, including "no pattern" when that is right.

### Module 11 — Refactoring and Code Quality
- **Topics:** Code smells (long method, feature envy, primitive obsession, shotgun surgery); safe refactorings with tests as the net; naming as design; package/module structure; docstrings and type hints for public contracts; reading unfamiliar code (a graduate skill in itself); linter/type-checker warnings treated as errors.
- **Read:** Refactoring.Guru refactoring catalog (https://refactoring.guru/refactoring), assigned entries; MIT 6.031 code-review reading revisited (https://web.mit.edu/6.031/www/fa21/).
- **Watch:** Code-review material via the MIT 6.031 course page (https://web.mit.edu/6.031/www/fa21/).
- **Keywords:** smell, refactoring, extract method/class, naming, package, technical debt.
- **Problem set:** 10 problems — smell-hunt in provided code, perform named refactorings with tests green before and after.
- **Code:** Full refactor pass over the course codebase; before/after diff reviewed together in a sitting.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen smelly code: name the smells, refactor safely, explain what got easier to change.

## 6. Final Project — Plant Asset & Work-Order Manager

A portfolio-grade Python application, built across Modules 9–11 and finished as the capstone: a console (optionally simple GUI) asset and work-order manager for a small plant area. Requirements: equipment hierarchy behind interfaces; work orders with state transitions enforced by invariants (open → in progress → closed, closed is terminal — interlock discipline); inspection strategies; observer-based status dashboard; JSON persistence; domain exceptions; a `pytest` + Hypothesis suite covering invariants, transitions, and failure paths, green in GitHub Actions CI; README explaining the design decisions and trade-offs in the student's own words. Pushed to GitHub (`kennethgizmo1-lgtm`) as a public portfolio piece. The domain is deliberately his ground — asset management — so design judgment, not domain confusion, is what gets exercised. A real project he brings instead (e.g., a church website backend) may substitute if it exercises the same outcomes; real projects are lessons, built by his hands.


## 6A. Optional Java Bootcamp Track (3 weeks, only for Java-role targeting)

Java is not the default vehicle for this course. If Kenneth decides to target Java roles, this explicit 3-week bootcamp runs **after** the Python-first course (or after Module 8 at the earliest), translating concepts he already owns rather than re-teaching them: **Week 1** — JDK 21 setup, static types, classes/interfaces, `equals`/`hashCode`, checked exceptions (free text: *Think Java*, https://greenteapress.com/wp/think-java-2e/ ; Oracle Java Tutorials, https://docs.oracle.com/javase/tutorial/); **Week 2** — generics, Collections Framework, streams basics (University of Helsinki Java MOOC, https://java-programming.mooc.fi/); **Week 3** — JUnit 5 (https://junit.org/junit5/docs/current/user-guide/), port the final project's core classes to Java, green CI. *Core Java, Vol. I* is an **optional paid** reference for this track only (library/used; never required). The bootcamp is gated by the same 4-Gate system, with JUnit + CI as Gate 1 and Exercism's Java track (https://exercism.org/tracks/java) as a Gate 2 source. Skipping it costs nothing in this program; CS 508 and later courses are Python-first.

## 7. Assessment — 4-Gate Mastery System

No grades, no papers — but pass/fail is no longer the tutor's judgment. Every module is verified by the 4-Gate system below, and **a module is never marked complete in the same sitting it was taught**: Gates 2–3 run at least **48 hours** after the lesson. Completion is gated, not calendared — the week counts in this syllabus are steering numbers only, and a module that needs another week takes another week.

**Valid statuses:** `NOT STARTED` · `IN PROGRESS` · `ASSISTED` · `UNASSISTED PASS` · `RETAINED (30d)`. Every gate attempt is logged the same day in `progress_log.csv` in the course repository, with columns `date,course_module,gate,external_source,result_status,hints_used,bug_classified,time_min,retest_due`. "Where are we" is answered from that log, not from memory.

### Gate 1 — Automated External Check (objective pass/fail)
Code modules: the module's classes live in the GitHub repo and pass a `pytest` suite — with Hypothesis property tests where an invariant is the point (e.g., no sequence of calls moves a closed `WorkOrder` out of `CLOSED`) — with a **green GitHub Actions CI run** (https://docs.github.com/en/actions). Test-framework references: https://docs.pytest.org/ and https://hypothesis.readthedocs.io/ . Design-only problems: the written design is committed before any model solution or grader output is opened, and mismatches are marked honestly.
Work is committed to GitHub **before** any official answer key, solution, or grader output is opened. A red suite or a key mismatch is a fail to fix and re-run, never a matter of opinion.

### Gate 2 — Adversarial Transfer Test (48+ hours later)
One **unseen** problem from a different source than the lesson (e.g., an Exercism Python exercise (https://exercism.org/tracks/python) or a fresh design spec not used in the lesson), solved in **20–30 minutes, closed-book, zero hints**. Needing a hint records the attempt as `ASSISTED` — not complete — and schedules a fresh unseen problem **3–7 days later**. The per-module "Gate 2/3 seed" lines in Section 5 are the seeds for Gate 2/3 problems; the actual Gate 2 problem is always a variant Kenneth has not seen.

### Gate 3 — Structured Teach-Back and Error Classification
All three, in Kenneth's own words:
1. **Invariant / precondition:** state what must stay true, and what specifically breaks if it is violated.
2. **Error classification:** inspect a short snippet, table, or design containing **1 deliberate flaw** and *label/classify* the flaw and why it fails. Per Kenneth's no-falsehood rule, he is never required to state plainly something false, even as a labeled example — he classifies and labels errors; he does not utter false claims as his own statements.
3. **Industrial anchor:** map the concept to ground he owns — a PLC interlock/permissive (invariant as permissive, invalid transition as refused start), an Eastman asset/work-order state, or an SAP/UFT script's brittle coupling.

### Gate 4 — Spaced Retention Audit (every 4 weeks)
A **30-minute cold pull**: 3 problems from modules completed **2–8 weeks earlier**, closed-book. Passing moves a module from `UNASSISTED PASS` to `RETAINED (30d)` and pushes the next check out; a miss reopens only that subtopic for one focused review rep, then a retest.

Repetition reps between sittings still run ("no repetition = retention"), but they are practice, not assessment — only the gates change a module's status. The final project is assessed the same way: Gate 1 is its automated test suite green in CI, Gate 2 is an unseen change request against it, Gate 3 is the invariant/flaw/anchor teach-back on its design.


## 8. Instructor Handoff Notes

- **Prerequisites:** Python fluency (student has it), VS Code, Git/GitHub basics (has them), CS 505 logic through at least Module 2 (in progress). Step 0 diagnostic (Section 3) runs before Module 1 and may compress early modules. No Java assumed or required; Java appears only in the optional Section 6A bootcamp.
- **Student's current position (2026-12-21):** CS 505 Discrete Structures, Module 2 (Logic I) in progress — sitting 3 (implication, interlocks/permissives) is next. CS 503 is **not started**. Do not begin CS 503 sittings until CS 505 is complete or the student explicitly directs interleaving.
- **Sequencing rationale:** Encapsulation/invariants (M2) before inheritance (M3) so inheritance is learned as a contract tool, not a code-reuse shortcut. Interfaces (M4) before collections (M6) so `List` reads as a contract, not a class. Testing (M8) after exceptions (M7) so failure paths are testable content. Patterns (M10) late, after the student has felt the pain they relieve — patterns taught first become decoration.
- **Common misconceptions to watch for:** (1) "Inheritance = reuse" — counter with composition refactoring (M5). (2) Getters/setters on everything = encapsulation — counter: that is a dict with extra steps; behavior belongs with state. (3) `==` vs. `is` and `__eq__`/`__hash__` contracts — drill early, rep often. (4) Module-level functions and global state everywhere (script habit) — ask "whose state is this?" (5) Bare `except:` to make red text go away — treat as a design failure, kindly and firmly. (6) Designing the class diagram before understanding the behavior — start from messages between objects.
- **What "complete" means per module:** Gates 1–3 passed (Section 7), logged in `progress_log.csv`, with Gate 4 retention audits every 4 weeks moving modules to `RETAINED (30d)`. Attendance and exposure are not completion, and no module completes in the sitting it was taught.
- **Tools/setup (do once, Module 1 sitting 1):** Verify Python 3.10+ and VS Code; create GitHub repo `cs503-oop`; clone locally; `pip install pytest hypothesis`; add a GitHub Actions workflow running `pytest` on push; create `progress_log.csv`; first commit is a hello-world class with one passing test and a green CI run. (JDK/JUnit setup belongs only to the optional Section 6A bootcamp.)
- **Anchors to his ground:** Interlocks/permissives → invariants and state-transition guards (M2, M7, final project). Discrete vs. analog I/O → discrete object states vs. continuous values, and why status is an enum, not a float. SAP/UFT automation → why interfaces and stable contracts matter (he has lived the cost of brittle coupling to a UI). Asset management at Eastman → the running example domain throughout. Ladder logic rungs → methods as guarded behavior. Use these; do not invent new analogies when his own ground carries the idea.
- **Pace notes:** Slow crawl is the method, not a problem; completion is gated, not calendared. If a module takes three weeks, it takes three weeks. Repetition reps are assigned every sitting; an unanswered rep is not chased, but teaching is never left silent for days.

## 9. Course Policies

- **Hints, not answers.** The instructor shows why; the student does the work. A handed answer teaches nothing and will not be given.
- **Pace is the student's.** Slow crawl until ready to run; sittings fit around life. Lunch and Sunday morning are not lesson time. Sessions run Tuesdays and Thursdays, 8:30 PM Central.
- **The instructor brings the teaching.** Lessons are raised by the instructor at fitting times; the student does not have to chase them.
- **Real projects are lessons.** Work the student brings (a church website, work automation, a 3D-printing utility) is taught through and built by his hands — never taken over as a deliverable.
- **No papers, no grades.** The 4 gates (Section 7) are the whole of assessment; statuses are logged in `progress_log.csv`.

---

*Next step when this course opens: Step 0 diagnostic (45-minute `WorkOrder` + 5 `pytest` tests), then Module 1, Sitting 1 — repo/CI setup and the first designed class. The Module 1 packet (keywords, readings, videos, problem set) is produced before that sitting.*
