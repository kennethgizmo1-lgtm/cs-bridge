# CS 505 — Discrete Structures
## Course Syllabus

**Instructor:** Maya (personal tutor, unaccredited — this course carries no college credit)
**Student:** Kenneth Jeffery
**Modeled on:** CS 505 Discrete Structures; standard graduate discrete mathematics curriculum
**Primary text:** *Mathematics for Computer Science* (Lehman, Leighton, Meyer), free via MIT OpenCourseWare 6.042J — see §4
**Format:** One-on-one sittings, Tuesdays and Thursdays at 8:30 PM Central, slow crawl pace, why before how, problems and code — no papers. Lunch and Sunday mornings are not lesson time.
**Pace (honest note):** The Tue/Thu 8:30 PM sittings are the rhythm, not a deadline machine. This is a slow crawl: a module is finished when it passes the 4-Gate standard in §7, not when the calendar says so. No module is ever marked complete in the same sitting it was taught. School fits around life, not the other way around. (A rough steering number is 10–12 weeks at ~5 hours/week; the gates govern, not that number.)

---

## 1. Course Description

Discrete structures are the mathematics of countable things: logic, sets, functions, counting, graphs, and Boolean algebra. This course builds the formal foundation every later course in the degree stands on — data structures and algorithms (CS 508), operating systems (CS 510), databases (CS 590), and advanced algorithms (CS 680) all speak this language. Students learn to reason precisely about statements, prove claims, count possibilities, and model real systems (including industrial control logic) as formal structures, with Python used throughout to test ideas in code.

## 2. Learning Expectations (Course Outcomes)

By the end of this course, the student will be able to:

1. **Distinguish discrete from continuous** quantities and explain why computers operate on discrete representations.
2. **Translate statements into formal logic** (propositional and predicate) and evaluate them with truth tables — under the no-falsehood protocol in §5.
3. **Construct valid arguments** and classify fallacies; prove statements by direct proof, contrapositive, contradiction, and mathematical induction.
4. **Operate on sets** and use set identities; define and analyze functions and relations, including equivalence relations and partial orders.
5. **Apply number theory**: divisibility, modular arithmetic, and Euclid's algorithm, and explain their role in computing and cryptography.
6. **Count** using permutations, combinations, the pigeonhole principle, and recurrence relations.
7. **Model problems as graphs**, and implement graph traversal (BFS/DFS), shortest-path (Dijkstra), and minimum-spanning-tree algorithms in Python — and state plainly what each algorithm does and does not solve.
8. **Simplify Boolean expressions** and relate them to digital circuits and ladder-logic control programs.
9. **Pass each module on external evidence** — automated tests, an unseen transfer problem, a structured teach-back, and a spaced retention audit (§7) — not on the tutor's say-so.

## 3. How This Course Runs

- **Sittings:** Tuesdays and Thursdays at 8:30 PM Central, one idea each. Each sitting follows the same structure:
  1. *Why first* — what problem this idea solves.
  2. *How it works* — on a hand-checkable example.
  3. *Student problems* — hints, not handed answers.
  4. *Code tie-in* — a small Python exercise with a `pytest` check (the module's Gate 1 spec, §6).
  5. *Teach-back* — the structured Gate 3 form (§7), never a vague "explain it back."
- **Repetition:** Next-day repetition reps on covered ground. Retention rule: no repetition = no retention.
- **Problem sets:** Each module ends with a written problem set (8–15 problems, mixed difficulty). Work is shown; answers alone earn no credit in discussion. Where an official MIT solution key exists, the written solution is committed (saved/pushed) **before** the key is opened, and every mismatch is marked honestly.
- **Completion:** A module is complete only through the 4-Gate system in §7 — never in the same sitting it was taught, and never on the tutor's praise alone.
- **Final project:** A Python 16-stop route optimizer built correctly in two stages — Dijkstra for pairwise shortest paths, then a Traveling Salesman ordering stage (§6, Final Project).
- **Pace:** Slow crawl until the student is ready to run. Module completion is gated, not calendar-forced.

### Step 0 — Cold Diagnostic (before starting, and for placing remaining modules)

Before a module's teaching begins, placement is checked cold: closed-book, unassisted, no AI hints, scored strictly against the external key or test suite.

- **CS 505 diagnostic:** The first 3–4 problems on propositions, sets, and proof structure from MIT 6.042J Problem Sets 1–2, 45–60 minutes, from the Spring 2015 course site: https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/
- **≥ 80% unassisted:** compress that foundation material to a single 30-minute refresher sitting.
- **50–79% unassisted:** run only the specific subtopics missed.
- **< 50% unassisted:** run the full module through the 4-Gate process.

(Module 1 is already complete and Module 2 is in progress, so the diagnostic's live use now is placing Modules 3–12 as they approach, and re-checking Module 2's remaining ground honestly.)

## 4. Required Materials

The required materials below are free. One optional paid supplement is listed separately and labeled as such — nothing required in this course costs money.

| Material | Cost | Use |
|---|---|---|
| *Mathematics for Computer Science* (Lehman, Leighton, Meyer), via MIT OpenCourseWare 6.042J, Spring 2015 — https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/ | Free | **Primary text.** Readings assigned by chapter; problem sets and official solution keys for Gate 1 |
| MIT OpenCourseWare 6.042J video lectures, Fall 2010 — https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-fall-2010/ | Free | Lecture videos |
| Dr. Trefor Bazett, *Discrete Math* playlist (YouTube) — https://www.youtube.com/playlist?list=PLHXZ9OQGMqxersk8fUxiUMSIx0DBqsKZS | Free | Short concept videos before sittings |
| Khan Academy, Counting, permutations and combinations — https://www.khanacademy.org/math/statistics-probability/counting-permutations-and-combinations | Free | Extra counting practice with instant feedback (Module 8) |
| Python 3 — https://www.python.org/ — with `pytest` (https://docs.pytest.org/) and Hypothesis (https://hypothesis.readthedocs.io/) | Free | All code tie-ins, Gate 1 automated checks, and the final project |
| GitHub account (kennethgizmo1-lgtm) — https://github.com/kennethgizmo1-lgtm — with GitHub Actions CI (https://docs.github.com/en/actions) | Free | Portfolio and objective pass/fail: code pushed per module, CI run green |

**Optional paid supplement (not required):** Rosen, *Discrete Mathematics and Its Applications* (any recent edition). This is a paid textbook. It is a good second explanation and problem source, and optional section references are given per module in §6 for anyone who already owns it — but no reading, problem, or gate in this course depends on it. The free MIT text above is the primary text.

## 5. The No-Falsehood Rule (standing protocol for this course)

Kenneth will not state plainly something false — not even as a labeled textbook example. Saying a false thing in his own voice is lying to him, label or no label. This course honors that rule completely, and **no work in this course will ever require him to utter a false claim**.

That does not make logic unteachable; it changes the *form* of the exercises, not their rigor:

- **Symbols instead of false English sentences.** Propositional work uses symbolic variables `p`, `q`, `r`. A truth table assigns `p` the value FALSE; nobody has asserted a false sentence — a variable has been given a value, the same way a PLC tag is given a state.
- **Sensor / permissive states.** Where a concrete picture helps, statements become sensor or permissive states: HIGH/LOW, TRUE/FALSE, permissive satisfied / not satisfied. "The level switch reads LOW" is a report about a state, not a false claim about the world.
- **Classify and label, don't assert.** Exercises ask Kenneth to *classify* a statement (proposition / not a proposition / open statement / paradox), *label* an error in a flawed proof or truth table, or *identify* which row makes an implication fail — never to produce a false proposition in his own voice. (This is why Module 2's packet question "give a false proposition" was refused on principle and will not be set again in that form; its replacement is classification work on symbolic and sensor-state statements.)

How the hard topics are taught under this rule:

- **Negation:** ¬p flips a truth value / inverts a sensor state. Practiced on symbols and permissives ("permissive NOT satisfied"), with De Morgan's laws checked by the Module 2 `pytest` truth-table spec.
- **False propositions:** studied as a *classification* — a proposition whose truth value is FALSE, shown with symbols (`p` assigned FALSE) or a sensor reading LOW. Kenneth labels and evaluates; he does not assert.
- **Contradiction and proof by contradiction:** a contradiction is a compound statement that is FALSE under every assignment — a property of the symbol pattern, verified by truth table. In proof by contradiction, the assumption is handled as a labeled hypothesis ("suppose, for the proof, ¬q holds") whose job is to be *discharged* when it collides with a known fact; the conclusion drawn is that the assumption cannot stand. The flawed-step labeling exercise in Gate 3 trains exactly this: find and name the step that breaks.
- **Vacuous truth:** taught through implication on sensor states — if the permissive condition never occurs (antecedent FALSE), the interlock rule `p → q` has no violating row. Kenneth classifies rows of the table; he never has to claim a false antecedent is true in the world.
- **Paradoxes and open statements:** classified and labeled as such (e.g., liar paradox, `x + 2 = 5` before `x` is assigned), which is itself the correct mathematical treatment.

## 6. Module Schedule

Each module lists its **Gate 1 spec** (the automated external check, §7) and its **external verification source**. Readings are from the primary free text, *Mathematics for Computer Science* (MIT 6.042J, Spring 2015); Rosen sections, where given, are the optional paid supplement only.

### Module 1 — What "Discrete" Means ✅ COMPLETE (2026-12-13)
- **Topics:** Discrete vs. continuous; counting states; binary representation; place values.
- **Read:** MIT 6.042J Lecture 1 notes. *(Optional supplement: Rosen §1.1.)*
- **Watch:** Bazett — "What is Discrete Math?"
- **Keywords:** discrete, continuous, bit, binary, state, place value, 2ⁿ.
- **Checkpoint:** Read/write binary fluently; explain where 8-4-2-1 comes from. *(Met.)* Subject to the Gate 4 spaced retention audit like every completed module.

### Module 2 — Logic I: Propositions and Truth Tables 🔄 IN PROGRESS
- **Topics:** Propositions; NOT / AND / OR; truth tables; implication (if–then); biconditional; tautology, contradiction, contingency; logical equivalence; De Morgan's laws. All under the §5 protocol: symbols `p`/`q`/`r` and sensor/permissive states, classification over assertion.
- **Read:** MIT 6.042J Ch. 3. *(Optional supplement: Rosen §1.1–1.3.)*
- **Watch:** Bazett — Propositional Logic; MIT 6.042J Fall 2010 logic lectures.
- **Keywords:** proposition, truth value, negation, conjunction, disjunction, implication, converse, inverse, contrapositive, tautology, equivalence.
- **Problem set:** 12 problems — classify statements, build truth tables, test equivalences, ladder-logic interlock analysis.
- **Gate 1 spec (pytest):** Build `truth_table(expr, vars)`; `pytest` asserts equivalence of ¬(p ∧ q) ↔ ¬p ∨ ¬q and p → q ↔ ¬q → ¬p across all 2ⁿ assignments.
- **External verification:** Bazett Propositional Logic + MIT 6.042J Ch. 3 (official problem-set keys, committed-before-opening rule).
- **Status note:** Sitting 1 retained; Sitting 2 (AND/OR/NOT, truth tables) complete 2026-12-15; next is Sitting 3 — implication (if–then), interlocks and permissives. Module 2 is not complete until Gates 1–3 pass at least 48 hours after the teaching sitting.

### Module 3 — Logic II: Predicates and Quantifiers
- **Topics:** Predicates; universal (∀) and existential (∃) quantifiers; nested quantifiers; translating between English and logic (classification form, §5); rules of inference.
- **Read:** MIT 6.042J Ch. 3 (Predicate Logic). *(Optional supplement: Rosen §1.4–1.6.)*
- **Watch:** Bazett — Predicate Logic; MIT 6.042J Fall 2010.
- **Keywords:** predicate, domain, quantifier, counterexample, modus ponens, modus tollens, syllogism.
- **Problem set:** 12 problems.
- **Gate 1 spec (pytest + Hypothesis):** Build a finite-domain checker `forall(pred, domain)` / `exists(pred, domain)`; assert De Morgan's quantifier-negation identities on generated integer lists with Hypothesis.
- **External verification:** MIT 6.042J Ch. 3 (Predicate Logic), official keys.

### Module 4 — Proof, Including Induction
- **Topics:** Direct proof; proof by contrapositive; proof by contradiction (labeled-hypothesis form, §5); proof by cases; mathematical induction; strong induction.
- **Read:** MIT 6.042J Ch. 1–2 and Ch. 5. *(Optional supplement: Rosen §1.7–1.8, §5.1–5.2.)*
- **Watch:** MIT 6.042J Fall 2010 induction lectures; Bazett — Proof by Induction.
- **Keywords:** theorem, lemma, corollary, hypothesis, inductive step, base case.
- **Problem set:** 10 proofs, written out in full.
- **Gate 1 spec (pytest):** Write a computational pre-check script testing the base case plus n ∈ [1..1000] before writing the formal proof on paper; label 1 invalid induction step (e.g., a broken base case) — classification, not assertion (§5).
- **External verification:** MIT 6.042J Ch. 1–2 & Ch. 5, official keys committed before opening.

### Module 5 — Sets
- **Topics:** Set notation; subsets; power sets; union/intersection/complement; set identities; Cartesian products; cardinality.
- **Read:** MIT 6.042J Ch. 4. *(Optional supplement: Rosen §2.1–2.2.)*
- **Watch:** Bazett — Set Theory.
- **Keywords:** element, subset, power set, Venn diagram, cardinality, empty set.
- **Problem set:** 12 problems.
- **Gate 1 spec (pytest + Hypothesis):** Implement `power_set(s)`; Hypothesis asserts `len(power_set(s)) == 2**len(s)` and the De Morgan set identities on random finite sets (|s| ≤ 10).
- **External verification:** MIT 6.042J Ch. 4, official keys.

### Module 6 — Functions and Relations
- **Topics:** Functions (injective, surjective, bijective); inverse and composition; relations; equivalence relations; partial orders; Hasse diagrams.
- **Read:** MIT 6.042J Ch. 4 and Ch. 9. *(Optional supplement: Rosen §2.3, §9.1, §9.5–9.6.)*
- **Watch:** Bazett — Functions and Relations.
- **Keywords:** domain, codomain, range, one-to-one, onto, equivalence class, partial order.
- **Problem set:** 12 problems.
- **Gate 1 spec (pytest):** Build a property checker — `is_injective`, `is_surjective`, `is_equivalence_relation` — tested with `pytest.mark.parametrize` on known counterexamples (missing symmetry vs. missing transitivity).
- **External verification:** MIT 6.042J Ch. 4 & Ch. 9, official keys.

### Module 7 — Number Theory
- **Topics:** Divisibility; prime numbers; GCD and Euclid's algorithm; modular arithmetic; congruences; applications to hashing and cryptography.
- **Read:** MIT 6.042J Ch. 8. *(Optional supplement: Rosen §4.1–4.3.)*
- **Watch:** MIT 6.042J Fall 2010 number-theory lectures; Bazett — Modular Arithmetic.
- **Keywords:** divisor, prime, gcd, congruence, modulo, inverse.
- **Problem set:** 12 problems.
- **Gate 1 spec (pytest + Hypothesis):** Implement `gcd(a, b)` and `mod_exp(base, exp, mod)`; Hypothesis asserts `gcd(a, b) == math.gcd(a, b)` and `mod_exp(a, e, m) == pow(a, e, m)` for m ≥ 1. (Starter template in the Appendix.)
- **External verification:** MIT 6.042J Ch. 8, official keys; Python standard library as the automated oracle.

### Module 8 — Counting
- **Topics:** Sum and product rules; pigeonhole principle; permutations; combinations; binomial theorem; inclusion–exclusion.
- **Read:** MIT 6.042J Ch. 14–15. *(Optional supplement: Rosen §6.1–6.5, §8.5.)*
- **Watch:** Bazett — Counting series; Khan Academy counting unit (§4).
- **Keywords:** permutation, combination, factorial, pigeonhole, binomial coefficient.
- **Problem set:** 15 problems.
- **Gate 1 spec (pytest):** Brute-force enumeration oracle for small n; assert the closed-form formula matches `itertools.permutations` / `itertools.combinations` counts identically.
- **External verification:** MIT 6.042J Ch. 14–15, official keys; Khan Academy practice as a second source.

### Module 9 — Sequences and Recurrence
- **Topics:** Sequences; summations; recurrence relations; solving linear recurrences; Fibonacci; growth of functions (Big-O introduction).
- **Read:** MIT 6.042J Ch. 13 and Ch. 21. *(Optional supplement: Rosen §2.4, §3.2, §8.1–8.2.)*
- **Watch:** MIT 6.042J Fall 2010; Bazett — Recurrence Relations.
- **Keywords:** sequence, recurrence, closed form, Big-O, growth rate.
- **Problem set:** 10 problems.
- **Gate 1 spec (pytest):** Compare closed-form vs. recursive vs. iterative Fibonacci; assert equality for n ∈ [0..35] and assert the timing growth ratio of naive recursion vs. iterative.
- **External verification:** MIT 6.042J Ch. 13 & Ch. 21, official keys.

### Module 10 — Graphs I
- **Topics:** Graph terminology; degree; paths and cycles; connectivity; trees; bipartite graphs; graph representation (adjacency matrix/list).
- **Read:** MIT 6.042J Ch. 11. *(Optional supplement: Rosen §10.1–10.3, §11.1.)*
- **Watch:** Bazett — Graph Theory.
- **Keywords:** vertex, edge, degree, path, cycle, tree, adjacency.
- **Problem set:** 12 problems.
- **Gate 1 spec (pytest + Hypothesis):** Implement a `Graph` class (adjacency list + matrix); assert the Handshaking Lemma (Σ deg(v) = 2|E|) holds for every generated undirected graph via Hypothesis.
- **External verification:** MIT 6.042J Ch. 11, official keys.

### Module 11 — Graphs II: Algorithms
- **Topics:** Breadth-first and depth-first search; shortest paths; Dijkstra's algorithm; minimum spanning trees (Prim/Kruskal). Including the honest boundary: Dijkstra finds shortest paths from one source — it does not order a multi-stop route (that is the final project's Stage 2).
- **Read:** MIT 6.042J Ch. 11–12. *(Optional supplement: Rosen §10.6, §11.4–11.5.)*
- **Watch:** MIT 6.042J Fall 2010 graph lectures; Bazett — Dijkstra's Algorithm.
- **Keywords:** traversal, weighted graph, shortest path, spanning tree.
- **Problem set:** 10 problems.
- **Gate 1 spec (pytest + Hypothesis):** Implement BFS, DFS, Dijkstra, and Kruskal from scratch; assert Dijkstra matches Bellman-Ford on random graphs with **non-negative** weights, and assert `mst_weight(Prim) == mst_weight(Kruskal)` on connected graphs.
- **External verification:** MIT 6.042J Ch. 11–12, official keys; Bellman-Ford as the automated oracle.

### Module 12 — Boolean Algebra and Circuits
- **Topics:** Boolean functions; logic gates; simplification; Karnaugh maps; from Boolean expressions to circuits — and back to ladder logic.
- **Read:** MIT 6.042J Boolean-algebra material via the Spring 2015 site (§4). *(Optional supplement: Rosen §12.1–12.4.)*
- **Watch:** Bazett — Boolean Algebra.
- **Keywords:** Boolean function, gate, sum of products, Karnaugh map, minimization.
- **Problem set:** 12 problems, including simplifying real interlock logic.
- **Gate 1 spec (pytest):** Build `simplify_check(expr1, expr2, vars)`; assert exhaustive truth-table equality before and after simplifying a realistic industrial interlock/permissive rung.
- **External verification:** Bazett Boolean Logic; exhaustive truth-table equality as the automated oracle.

### Final Project — 16-Stop Delivery Route Optimizer (capstone)

Stated plainly first, because the original framing got this wrong: **Dijkstra's algorithm alone does not order stops.** Dijkstra finds the shortest path between nodes (single-source shortest path). Ordering 16 stops into the shortest round trip is the **Traveling Salesman Problem (TSP), which is NP-hard** — no known algorithm guarantees the optimum in polynomial time, which is exactly why the project compares heuristics against a baseline (and, optionally, against the exact optimum).

The project is therefore built in two stages:

- **Stage 1 — Shortest-path distance matrix (Dijkstra).** Model the road network as a weighted graph. Run Dijkstra **from each of the 16 stops** to build the 16×16 matrix `D[i][j]` of true shortest-path distances between every pair of stops.
- **Stage 2 — Route ordering (TSP).** On that distance matrix:
  1. **Fixed-order baseline:** total distance of the route in its given input order.
  2. **Nearest neighbor:** greedy ordering starting from the depot (stop 0).
  3. **2-opt local search:** repeatedly reverse tour segments whenever doing so strictly reduces total tour length, until a local minimum is reached.
  4. **Optional exact stretch — Held-Karp dynamic programming, O(n² 2ⁿ):** for n = 16, 2¹⁶ = 65,536 subsets is solvable in Python in seconds, letting the code prove how close 2-opt gets to the true optimum.

**Required `pytest` checks (Gate 1 for the capstone; CI green on GitHub Actions):**

- Triangle inequality holds on the Dijkstra distance matrix: `D[i][k] <= D[i][j] + D[j][k]` for all i, j, k.
- Every returned tour is valid: starts and ends at depot `0`, and visits each of the 16 stops **exactly once** (`len(set(tour)) == 16` on the stops before the return to depot).
- `cost(two_opt_tour) <= cost(nearest_neighbor_tour)`, and the reported total distance equals the sum of matrix edges along the tour.
- Brute-force sanity check on a 6-stop subset confirms Held-Karp / 2-opt matches the optimal 6-stop route.

Results are presented as distances and time saved versus the fixed-order baseline, and pushed to GitHub as a portfolio piece. The capstone passes through the same 4 gates as every module (§7).

## 7. Assessment — The 4-Gate Mastery Standard

No grades, no papers — and no self-graded checkpoints. Every pass/fail decision rests on an automated test suite, an official answer key, or a timed unseen transfer task, never on the tutor's praise. **A module is never marked complete during the same sitting it was taught; at least 48 hours separate the lesson from Gates 2–3.**

**Status labels (the only ones used):** `NOT STARTED` · `IN PROGRESS` · `ASSISTED` · `UNASSISTED PASS` · `RETAINED (30d)`

### Gate 1 — Automated external check (objective pass/fail)
- **Code modules:** code lives in GitHub and passes its automated test suite — `pytest` (https://docs.pytest.org/), plus property-based tests via Hypothesis (https://hypothesis.readthedocs.io/) where the module's Gate 1 spec calls for them — with a green GitHub Actions CI run (https://docs.github.com/en/actions).
- **Math/theory modules:** the written solution is committed (saved/pushed) **before** opening the official MIT solution key. Every mismatch is marked honestly.

### Gate 2 — Adversarial transfer test (48+ hours later)
- Solve **1 unseen problem from a different source** (not written by the same lesson) within **20–30 minutes**, closed-book, zero hints.
- Needing a hint records the attempt as `ASSISTED` — the module is **not** complete. Re-test with a fresh problem **3–7 days later**.

### Gate 3 — Structured teach-back (no-falsehood friendly)
All three checks, in place of an open-ended "explain it back":
1. **Invariant / precondition:** state what must stay true, and what specifically breaks if that condition is violated.
2. **Error classification (not assertion):** inspect a short snippet, truth table, or proof containing **1 deliberate flaw** and *label* the flaw and why it fails. This aligns with the §5 rule: invalid claims are identified and classified, never asserted as Kenneth's own statements.
3. **Industrial anchor:** map the concept cleanly to one system Kenneth already knows — a PLC interlock/permissive, the Eastman asset hierarchy, or an SAP/UFT script.

### Gate 4 — Spaced retention audit (every 4 weeks)
- A **30-minute cold pull** mixing **3 random problems** from modules completed **2–8 weeks earlier**, closed-book.
- Passing moves a module from `UNASSISTED PASS` to `RETAINED (30d)`. Missing a problem reopens just that subtopic for one focused review rep — not the whole module.

A running progress log is kept (date, module, gate, external source, status, hints used, time, retest due), so "where are we" can be answered at any time with evidence, not impressions. Repetition reps remain part of assessment — retention is tested, not assumed.

## 8. Course Policies

- **Hints, not answers.** The instructor shows why; the student does the work. A hint during Gate 2 is recorded as `ASSISTED`, honestly and without penalty beyond the retest.
- **Pace is the student's.** Tue/Thu 8:30 PM Central sittings, slow crawl until ready to run; completion is gated (§7), not calendar-forced; sittings fit around life. Lunch and Sunday mornings are not lesson time.
- **The instructor brings the teaching.** Lessons are raised by the instructor at fitting times; the student does not have to chase them.
- **The no-falsehood rule (§5) governs every exercise.** No assignment will require stating plainly something false, even as a labeled example.
- **Real projects are lessons.** Work the student brings (e.g., a church website, work automation) is taught through, built by the student's hands — never taken over as a deliverable.

---

## Appendix — Gate 1 `pytest` Starter Template

Drop this into the CS 505 repo so local `pytest` (and GitHub Actions CI) gives an objective pass/fail signal from Module 2 onward:

```python
import math
import pytest
from hypothesis import given, strategies as st

# Example Gate 1 check (Module 7 — Euclid's GCD)
def my_gcd(a: int, b: int) -> int:
    a, b = abs(a), abs(b)
    while b:
        a, b = b, a % b
    return a

@given(
    a=st.integers(min_value=-10_000, max_value=10_000),
    b=st.integers(min_value=-10_000, max_value=10_000),
)
def test_gcd_matches_stdlib(a: int, b: int) -> None:
    assert my_gcd(a, b) == math.gcd(a, b)

# Example Gate 1 check (Module 11 / Capstone — TSP tour validity)
def is_valid_tour(tour: list[int], n_stops: int, depot: int = 0) -> bool:
    return (
        len(tour) == n_stops + 1
        and tour[0] == depot
        and tour[-1] == depot
        and set(tour[:-1]) == set(range(n_stops))
    )

def test_valid_tour_checker() -> None:
    assert is_valid_tour([0, 2, 1, 3, 0], n_stops=4)
    assert not is_valid_tour([0, 2, 2, 3, 0], n_stops=4)  # missed stop 1
    assert not is_valid_tour([0, 1, 2, 3], n_stops=4)     # didn't return to depot
```

Run locally with `pytest -v`. Docs: https://docs.pytest.org/ and https://hypothesis.readthedocs.io/

---

*Next: Module 2, Sitting 3 — Implication (if–then), interlocks and permissives, taught under the §5 protocol. Problem Set 2 and the Module 2 reading/video packet accompany this syllabus; Module 2 completes only through Gates 1–3, at least 48 hours after its teaching sitting.*
