# CS 508 — Data Structures and Algorithms
## Course Syllabus

**Instructor:** Maya (personal tutor, unaccredited — this course carries no college credit)
**Student:** Kenneth Jeffery
**Modeled on:** CS 508 Data Structures and Algorithms; standard graduate curriculum as taught from Cormen, Leiserson, Rivest & Stein (CLRS), *Introduction to Algorithms*, Sedgewick & Wayne, *Algorithms*, and MIT 6.006 *Introduction to Algorithms*. No university's internal assignments or catalog wording are claimed here — this syllabus follows the standard curriculum.
**Format:** One-on-one sittings, slow crawl pace, why before how, problems and code — no papers
**Honest pace:** Tue/Thu 8:30 PM Central sittings plus solo work between them; completion is gated (Section 7), not calendared. Realistic steering estimate: 14–18 weeks at ~5 hours/week including solo work — this is the heaviest core course; steering only, gated completion governs.
**Language:** **Python-first throughout** (Python 3.10+, `pytest`, Hypothesis, VS Code, Git/GitHub — Kenneth's stack), building on CS 503's OOP discipline. Java is not the implementation vehicle; the optional 3-week Java bootcamp in CS 503 Section 6A is the only Java track, taken only for Java-role targeting.

---

## 1. Course Description

This is the course that separates programmers who can make a computer do something from engineers who can say what it will cost — in time, in memory, and in behavior as data grows from ten records to ten million. The student learns to analyze algorithms (asymptotic notation, recurrences, amortized cost), and to design, implement from scratch, and choose among the core data structures: dynamic arrays, linked lists, stacks, queues, hash tables, binary search trees and balanced variants, heaps and priority queues, tries, and graphs — plus the algorithm families that run on them: sorting, searching, graph traversal, shortest paths, minimum spanning trees, greedy methods, and dynamic programming.

**Place in the degree order.** CS 508 stands on CS 505 Discrete Structures (logic, counting, recurrences, graphs, Big-O introduction — Module 9 there) and CS 503 Object-Oriented Programming (every structure here is a class with an interface, invariants, and tests). In this personal program it follows those two. **Later courses that depend on it:** CS 510 Operating Systems Principles (scheduling queues, page tables as hash/tree structures, file-system trees), databases (B-trees, hashing, query cost), advanced algorithms in the concentration, and any technical interview or design review the student ever sits in — this is the most externally tested material in the degree. It also retroactively explains CS 503 Module 6: why `dict`/`set` and sorted structures behave as they do stops being folklore and becomes mechanism.

Implementation rule for the whole course: **build it before you use it.** Each structure is first implemented from scratch in Python, tested against the standard library as an oracle (`dict`, `bisect`, `heapq`, `collections`, `sorted`), and measured; only then is the library version adopted with understanding.

## 2. Learning Expectations (Course Outcomes)

By the end of this course, the student will be able to:

1. **Analyze running time and memory** with Big-O, Big-Ω, and Big-Θ; state best/average/worst cases honestly and say which one a design must survive.
2. **Solve and bound recurrences** (substitution, recursion tree, Master Theorem) and connect them to divide-and-conquer code he writes.
3. **Implement from scratch**, with tests: dynamic array, singly/doubly linked list, stack, queue, hash table with collision handling, binary search tree, heap/priority queue, and graph with BFS/DFS.
4. **Choose a structure by access pattern** — what operations dominate, what order matters, what the failure mode is — and defend the choice with costs, not preference.
5. **Explain hashing end to end**: hash functions, load factor, chaining vs. open addressing, resizing, and why the `__eq__`/`__hash__` contract (CS 503) is load-bearing.
6. **Sort and search with judgment**: implement merge sort, quicksort (with pivot discipline), heapsort, and counting/radix sort; state stability, in-place-ness, and worst cases; binary search on arrays and on answer spaces.
7. **Run graph algorithms**: BFS, DFS, topological sort, Dijkstra, Bellman–Ford (and when each is required), Prim/Kruskal MST with union–find.
8. **Recognize greedy vs. dynamic programming** problems, prove-or-refute a greedy choice with a counterexample, and build DP solutions from overlapping subproblems with memoization and tabulation.
9. **Measure, don't guess**: benchmark implementations, plot growth, and reconcile measurement with analysis when they disagree.
10. **Explain every concept back in plain language** and apply it to an unseen problem — the Gate 2/3 standard for each module (Section 7), including stating costs unprompted.

## 3. How This Course Runs

- **Sittings:** One-on-one, one idea each, slow crawl until the student is ready to run. School fits around his life. Each sitting:
  1. *Why first* — the problem this structure/algorithm solves, with a cost that hurts if solved naively.
  2. *How it works* — hand-traced on a small example (whiteboard/paper trace before any code).
  3. *Student problems* — hints, never handed answers.
  4. *Code tie-in* — implement in Python, test with `pytest`/Hypothesis against stdlib oracles, measure; commit to GitHub with green GitHub Actions CI.
  5. *Explain-back* — the idea in his own words, including its costs.
- **Schedule:** Study sessions **Tuesdays and Thursdays, 8:30 PM Central**, plus solo work between sittings. Lunch is not lesson time; Sunday morning is not lesson time. The instructor brings the teaching; the student does not chase it. **Pace is gated, not calendared** (Section 7).
- **Repetition:** Next-day/next-sitting reps ("no repetition = retention"), with costs and invariants re-asked cold across modules — e.g., hash-table load factor resurfaces inside the graph module's adjacency choice.
- **Problem sets:** 8–16 problems per module: analysis, hand traces, implementation, and "choose and defend" design questions. Work shown; bare answers earn nothing.
- **Assessment:** The 4-Gate system (Section 7) replaces tutor-judged checkpoints. No module completes in the sitting it was taught; Gates 2–3 run 48+ hours later, costs stated unprompted, status logged in `progress_log.csv`.
- **Module packets:** Produced per module as the course runs — keywords, readings, videos, downloadable example problems, problem set — at university depth.
- **Final project:** A measured, portfolio-grade implementation project (Section 6) on GitHub (`kennethgizmo1-lgtm`).
- **Anchors:** Ladder logic/PLC ground (scan cycle as a loop with a cost; discrete I/O tables as arrays; interlock dependency chains as graphs), Eastman asset data (equipment registries as hash tables/trees; work-order queues as priority queues), SAP/UFT automation (why searching a huge table the naive way times out), Python/VS Code/Git/GitHub.

### Step 0 — Cold Diagnostic Placement (before Module 1)
Closed-book, unassisted, no AI hints, **45 minutes**: implement a hash-map lookup and binary search from scratch in Python, then run randomized checks against Python's `dict` and `bisect` module as oracles. Scored strictly by the randomized checks passing and the stated costs being right. Source and reference (opened only after the clock stops): *Open Data Structures*, https://opendatastructures.org/ , and the `bisect` docs, https://docs.python.org/3/library/bisect.html .
**Scoring rule (applies per foundation module the diagnostic touches):** **≥80% unassisted** → compress that module to a single 30-minute refresher sitting; **50–79%** → run only the specific subtopics missed; **<50%** → run the full module through all 4 gates. The diagnostic result and placement decision are the first rows in `progress_log.csv`. The diagnostic is placement, not a grade — it exists so Kenneth never sits through teaching he can already prove, and never skips ground he cannot.

## 4. Required Materials (free primary; paid texts optional and labeled as such)

| Material | Use |
|---|---|
| Morin, *Open Data Structures* (free; Python edition) — https://opendatastructures.org/ | Primary free text for structures — chapters assigned by module |
| MIT OpenCourseWare 6.006, *Introduction to Algorithms* (free lectures, recitations, problem sets with solutions) — https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ | Lecture videos + Gate 2 unseen problems/official keys |
| Erickson, *Algorithms* (free PDF) — https://jeffe.cs.illinois.edu/teaching/algorithms/ | Free depth on recursion, DP, graphs, greedy |
| Sedgewick & Wayne, *Algorithms* companion site (free) — https://algs4.cs.princeton.edu/home/ | Reference implementations to compare against after building his own (Java on the site; concepts transfer) |
| VisuAlgo (free) — https://visualgo.net/en | Animated traces for sorting, heaps, BST, hash tables, graph algorithms — used in sittings |
| Abdul Bari, *Algorithms* videos via his channel page — https://www.youtube.com/@abdul_bari | Intuition-first videos before sittings; specific episodes named in module packets, no unverified video links listed here |
| Python docs: `heapq` https://docs.python.org/3/library/heapq.html , `collections` https://docs.python.org/3/library/collections.html , `bisect` https://docs.python.org/3/library/bisect.html , sorting HOWTO https://docs.python.org/3/howto/sorting.html | Library counterparts and Gate 1 oracles, read after from-scratch builds |
| `pytest` https://docs.pytest.org/ ; Hypothesis https://hypothesis.readthedocs.io/ ; GitHub Actions https://docs.github.com/en/actions | Gate 1 automated checks and green CI |
| CLRS, *Introduction to Algorithms*, 4th ed. — **optional paid text** (library/used copy only; never required to purchase) | Reference standard — chapters assigned below |
| Sedgewick & Wayne, *Algorithms*, 4th ed. (book) — **optional paid text** (library/used; the companion site above is free) | Optional depth |
| Python 3.10+ + VS Code; Git/GitHub (`kennethgizmo1-lgtm`) | Implementations, tests, benchmarks; `progress_log.csv` at repo root |

## 5. Module Schedule

### Module 1 — Analysis: What It Costs
- **Topics:** RAM model in plain language; Big-O/Ω/Θ as promises about growth; best/average/worst; counting operations on hand-checkable loops; space complexity; why constants matter at small n and stop mattering at large n; empirical measurement vs. analysis.
- **Read:** CLRS ch. 2 (Getting Started), ch. 3 (Growth of Functions); Erickson ch. 0 (Introduction) §§0.1–0.3; *Open Data Structures* §1.3 (mathematical background).
- **Watch:** MIT 6.006 Lecture 1 via the course page (https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/); Abdul Bari asymptotic-notation episode via https://www.youtube.com/@abdul_bari (packet names it).
- **Keywords:** asymptotic, upper/lower/tight bound, worst case, input size, constant factor, growth rate.
- **Problem set:** 14 problems — rank growth rates, analyze loops (nested, halving, dependent bounds), find the input size where the "slower" algorithm wins.
- **Code:** Timing harness in Python: linear vs. binary search, list append vs. insert-at-front, plotted and reconciled with analysis.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen code fragment: state time/space bounds, name the case, defend it line by line.

### Module 2 — Arrays, Dynamic Arrays, Linked Lists
- **Topics:** Contiguous memory and O(1) indexing; dynamic-array growth and amortized O(1) append (doubling argument); insertion/deletion costs; singly/doubly linked lists; pointer manipulation discipline; array vs. list decision table; cache locality at awareness level.
- **Read:** CLRS §10.1–10.2, §17.4 (dynamic tables, amortized); *Open Data Structures* ch. 2 (Array-Based Lists), ch. 3 (Linked Lists); algs4 §1.3 (bags, queues, stacks — list parts).
- **Watch:** MIT 6.006 Lecture 2 via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; Abdul Bari linked-list episode via https://www.youtube.com/@abdul_bari .
- **Keywords:** contiguous, amortized, resizing, node, pointer/reference, head/tail, locality.
- **Problem set:** 12 problems — amortized-cost accounting by hand, pointer-trace exercises, choose-array-or-list scenarios.
- **Code:** Python `DynamicArray` and `SinglyLinkedList` from scratch with `pytest` tests (Hypothesis: contents match a Python `list` oracle under random operations); benchmark append/insert against `list`/`collections.deque`.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen scenario with a stated access pattern: choose, implement the core operation, state costs including the amortized argument.

### Module 3 — Stacks, Queues, Deques; Recursion Revisited
- **Topics:** LIFO/FIFO contracts; array- and list-backed implementations; circular buffer queue; deque; applications (expression evaluation, undo, BFS frontier preview); recursion as an implicit stack — call frames, base cases, tail-recursion honesty in Python; converting recursion to explicit stack.
- **Read:** CLRS §10.1; *Open Data Structures* §2.3–2.5 (stack/queue/deque); Erickson ch. 1 (Recursion) §§1.1–1.4.
- **Watch:** Abdul Bari stack/queue episodes via https://www.youtube.com/@abdul_bari ; MIT 6.006 recitation material via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ .
- **Keywords:** LIFO, FIFO, circular buffer, call stack, stack overflow, base case, frame.
- **Problem set:** 12 problems — trace pushes/pops, evaluate postfix by hand, convert recursive routines to iterative with explicit stack.
- **Code:** Python `Stack`, `CircularQueue`; postfix evaluator; ladder-logic rung evaluator as a stack machine (AND/OR of contacts — his ground, formalized).
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen expression/undo/frontier problem: pick the contract, implement, state costs.

### Module 4 — Sorting I: Comparison Sorts and Their Floor
- **Topics:** Insertion/selection/bubble (and why we still teach them); merge sort; quicksort with pivot choice and worst-case discipline; heapsort preview; stability and in-place-ness; the Ω(n log n) comparison-sort lower bound (decision-tree argument, awareness + statement); Python `sorted`/`list.sort` — what is actually running (Timsort) and why nearly-sorted data is fast.
- **Read:** CLRS ch. 2 (insertion/merge), ch. 7 (Quicksort), §8.1 (lower bound); algs4 §2.1–2.3; Erickson ch. 1 §§ on mergesort/quicksort.
- **Watch:** MIT 6.006 sorting lectures via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; VisuAlgo sorting module (https://visualgo.net/en) in-sitting.
- **Keywords:** stable, in-place, pivot, partition, divide and conquer, comparison sort, lower bound.
- **Problem set:** 14 problems — hand traces, recurrence for merge/quick (average vs. worst), stability judgments, "which sort and why" scenarios.
- **Code:** Python merge sort + quicksort (median-of-three pivot) with `pytest`/Hypothesis tests against `sorted` incl. already-sorted and adversarial inputs; benchmark vs. library sort.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen data profile (nearly sorted / huge / memory-tight): choose sort, defend with costs and stability.

### Module 5 — Recurrences and Divide & Conquer
- **Topics:** Recursion trees; substitution method; Master Theorem with conditions stated, not just applied; binary search (array and answer-space); exponentiation by squaring; closest-pair / max-subarray as D&C exemplars at working depth; when D&C loses to iteration.
- **Read:** CLRS ch. 4 (Divide-and-Conquer, Master Theorem §4.5); Erickson ch. 1 (Recursion) in full.
- **Watch:** MIT 6.006 recurrences lecture via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; Abdul Bari Master Theorem episode via https://www.youtube.com/@abdul_bari .
- **Keywords:** recurrence, recursion tree, Master Theorem, subproblem, combine cost, logarithmic.
- **Problem set:** 12 problems — solve recurrences three ways, set up recurrences from code, binary-search-the-answer problems.
- **Code:** Binary search variants (first/last occurrence) with invariant stated in comments and tests; fast exponentiation measured vs. naive.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen recursive code: write the recurrence, solve it, name the Master Theorem case or say why it does not apply.

### Module 6 — Hash Tables
- **Topics:** Hash functions (division, multiplication, Python `__hash__` practice); chaining; open addressing (linear/quadratic probing, double hashing); load factor and resizing/rehashing; deletion tombstones; hash-flooding awareness; sets and maps as hash-table clients; why iteration order is a `dict` insertion-order promise in Python but not a sorted-order promise.
- **Read:** CLRS ch. 11 (Hash Tables); *Open Data Structures* ch. 5 (Hash Tables); algs4 §3.4 (Hash Tables).
- **Watch:** MIT 6.006 hashing lectures via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; VisuAlgo hash-table module (https://visualgo.net/en).
- **Keywords:** hash function, collision, chaining, probing, load factor, rehash, tombstone, uniform hashing.
- **Problem set:** 14 problems — hand-insert with chaining and probing, compute expected probe lengths, design `__hash__`/`__eq__` for a given class and attack a bad pair.
- **Code:** Python `HashMap` from scratch (chaining, resize at load factor 0.75) with Hypothesis tests against `dict` as oracle; equipment-tag registry rebuilt on it; benchmark vs. `dict`.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen key type + workload: design hash/equals, choose collision strategy, predict behavior under growth.

### Module 7 — Trees and Binary Search Trees
- **Topics:** Tree vocabulary; binary tree traversals (in/pre/post/level order) iterative and recursive; BST invariant and operations; successor/predecessor; deletion cases; degenerate trees and why balance is not optional; tree as sorted-map/set implementation; expression trees (tie to Module 3's evaluator).
- **Read:** CLRS ch. 10 (tree parts), ch. 12 (Binary Search Trees); *Open Data Structures* ch. 6 (Binary Trees) §§6.1–6.2; algs4 §3.2 (BST).
- **Watch:** MIT 6.006 BST lecture via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; VisuAlgo BST module (https://visualgo.net/en).
- **Keywords:** root, leaf, height, traversal, BST invariant, successor, degenerate, balanced.
- **Problem set:** 14 problems — traversal traces, insert/delete sequences, prove height bounds for perfect/degenerate cases, range-query design.
- **Code:** Python `BinarySearchTree` with iterative + recursive traversals, deletion, Hypothesis tests against `sorted(dict)` incl. degenerate input; in-order = sorted output demonstrated.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen operation sequence: draw the tree at each step, state costs as functions of height, say when it breaks.

### Module 8 — Balanced Trees and Heaps
- **Topics:** Rotations; AVL invariant and rebalancing (working depth); red-black trees at recognition depth (what many sorted-map libraries run, and why); B-trees at awareness depth (databases preview, CS 590); binary heap as array; heapify in O(n) with the argument; priority queue contract; heapsort completed; top-k and scheduling applications.
- **Read:** CLRS ch. 6 (Heapsort), ch. 13 (Red-Black, §§13.1–13.2 awareness), ch. 18 (B-Trees, §18.1 awareness); *Open Data Structures* §6.3 (treaps/AVL idea), ch. 10 (Heaps); algs4 §2.4 (Priority Queues), §3.3 (Balanced Search Trees).
- **Watch:** MIT 6.006 heap/balanced-BST lectures via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; Abdul Bari heap/AVL episodes via https://www.youtube.com/@abdul_bari .
- **Keywords:** rotation, balance factor, heap property, heapify, priority queue, augmentation.
- **Problem set:** 12 problems — rotation traces, heap insert/extract traces, build-heap cost argument, priority-queue design scenarios.
- **Code:** Python `BinaryHeap` priority queue from scratch (Hypothesis vs. `heapq` oracle); work-order scheduler (priority + due date) on it; AVL insert with rotations (delete optional stretch).
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen workload needing order statistics or top-k: choose heap vs. balanced tree, implement core, defend costs.

### Module 9 — Sorting II and Searching at Scale
- **Topics:** Counting sort, radix sort, bucket sort — beating the comparison floor by using structure; external sorting awareness (data bigger than memory); selection (quickselect, median-of-medians awareness); string searching preview (naive vs. KMP idea) as a bridge to later courses; choosing among all sorts taught, as one decision table.
- **Read:** CLRS ch. 8 (Sorting in Linear Time), ch. 9 (Medians and Order Statistics, §§9.1–9.2); algs4 §2.5 (sorting applications), §5.1–5.2 (string sorts awareness).
- **Watch:** MIT 6.006 radix/counting-sort lecture via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; Abdul Bari counting/radix episodes via https://www.youtube.com/@abdul_bari .
- **Keywords:** linear-time sort, radix, digit, selection, quickselect, external sort.
- **Problem set:** 10 problems — radix traces by digit, when linear sorts lose, quickselect traces and worst-case discipline.
- **Code:** Radix sort for equipment tags/IDs; quickselect for "10th most overdue work order" without full sort; measured comparison.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen keys (bounded ints, strings, floats): pick sort/search, state what structure of the data the choice exploits.

### Module 10 — Graphs I: Representation and Traversal
- **Topics:** Graph vocabulary (directed/undirected, weighted, cyclic); adjacency list vs. matrix decision; BFS (levels, shortest path in unweighted graphs); DFS (discovery/finish times, cycle detection); topological sort; connected/strongly connected components at working depth; modeling real systems as graphs (interlock dependencies, asset relationships, route networks — CS 505 Module 10–11 ground, now with costs).
- **Read:** CLRS ch. 20 (Elementary Graph Algorithms; 4th-ed. numbering — ch. 22 in 3rd ed.); algs4 §4.1–4.2 (undirected/directed graphs); Erickson ch. 5 (Graph Traversal) §§5.1–5.4.
- **Watch:** MIT 6.006 BFS/DFS lectures via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; VisuAlgo graph module (https://visualgo.net/en).
- **Keywords:** vertex, edge, adjacency, frontier, visited, topological order, component, DAG.
- **Problem set:** 14 problems — BFS/DFS traces with queues/stacks shown, model three systems as graphs, representation choice with memory math.
- **Code:** Python `Graph` (adjacency list) with BFS/DFS/topological sort, `pytest` tests (cross-checked against `graphlib.TopologicalSorter`, https://docs.python.org/3/library/graphlib.html); interlock-dependency graph: "what must be true before this equipment starts" as topological order.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen system description: model it as a graph, pick traversal, state cost in V and E, explain what the output means in the system's own terms.

### Module 11 — Graphs II: Shortest Paths and Spanning Trees
- **Topics:** Dijkstra with priority queue (and the non-negative-weight condition, with counterexample); Bellman–Ford and negative edges/cycles; Floyd–Warshall awareness; MST: cut property in plain language, Kruskal with union–find (path compression, union by rank), Prim; applications (routing, network design, route optimizer revisited from CS 505 with real costs).
- **Read:** CLRS ch. 21 (MST; 3rd ed. ch. 23), ch. 22 (Single-Source Shortest Paths; 3rd ed. ch. 24); algs4 §4.3–4.4; Erickson ch. 8 (Shortest Paths) §§8.1–8.5.
- **Watch:** MIT 6.006 shortest-path lectures via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; Abdul Bari Dijkstra/Kruskal/Prim episodes via https://www.youtube.com/@abdul_bari .
- **Keywords:** relaxation, shortest path, negative cycle, spanning tree, cut property, union–find, path compression.
- **Problem set:** 14 problems — Dijkstra/Bellman–Ford traces, break Dijkstra with a counterexample, MST traces both ways, union–find cost argument.
- **Code:** Dijkstra + Kruskal/Prim in Python on the Module 10 graph (Hypothesis: Dijkstra matches Bellman–Ford on random non-negative graphs; Prim MST weight equals Kruskal's); CS 505 route optimizer rebuilt with measured performance; union–find from scratch.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen weighted-graph problem: choose algorithm, name the condition that licenses it, trace it, state cost.

### Module 12 — Greedy and Dynamic Programming
- **Topics:** Greedy choice property and optimal substructure; activity selection, Huffman coding; refuting greedy with counterexamples; DP: overlapping subproblems, memoization vs. tabulation, state definition as the whole game; knapsack, edit distance, longest common subsequence, rod cutting; reconstructing solutions, not just values; space optimization.
- **Read:** CLRS ch. 14 (Dynamic Programming; 3rd ed. ch. 15), ch. 15 (Greedy; 3rd ed. ch. 16); Erickson ch. 3 (Dynamic Programming) §§3.1–3.6.
- **Watch:** MIT 6.006 DP lectures via https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/ ; Abdul Bari DP/knapsack episodes via https://www.youtube.com/@abdul_bari .
- **Keywords:** optimal substructure, overlapping subproblems, memoization, tabulation, state, transition, greedy choice.
- **Problem set:** 14 problems — greedy prove-or-refute set, DP state definitions before code, table fills by hand, solution reconstruction.
- **Code:** Memoized + tabulated edit distance and knapsack in Python, verified against brute-force oracles on small inputs; maintenance-budget knapsack (which work orders fit this shutdown window) as the applied piece.
- **Gate 2/3 seed (unseen variant, 48h+ later):** Unseen optimization problem: classify greedy/DP/neither, define state or greedy rule, defend with counterexample or substructure argument, implement.

## 6. Final Project — Measured Structures Library + Applied Analyzer

Two parts, one GitHub repository (`kennethgizmo1-lgtm`), portfolio-grade. **Part A — library:** the from-scratch Python implementations (dynamic array, linked list, stack, queue, hash map, BST, heap, graph + Dijkstra/MST, union–find) cleaned into one `pytest`/Hypothesis-tested package, green in GitHub Actions CI, with a README stating each structure's costs and when to choose it, in the student's own words. **Part B — applied analyzer:** one real-shaped problem solved with the library and measured — default: an equipment/work-order analyzer (hash registry lookup, priority-queue scheduling, dependency-graph topological order, shortest-path routing between plant areas) with benchmark tables showing measured growth vs. predicted bounds at three input scales. A real project he brings may substitute for Part B if it exercises the same outcomes; real projects are lessons, built by his hands.

## 7. Assessment — 4-Gate Mastery System

No grades, no papers — but pass/fail is no longer the tutor's judgment. Every module is verified by the 4-Gate system below, and **a module is never marked complete in the same sitting it was taught**: Gates 2–3 run at least **48 hours** after the lesson. Completion is gated, not calendared — the week counts in this syllabus are steering numbers only, and a module that needs another week takes another week.

**Valid statuses:** `NOT STARTED` · `IN PROGRESS` · `ASSISTED` · `UNASSISTED PASS` · `RETAINED (30d)`. Every gate attempt is logged the same day in `progress_log.csv` in the course repository, with columns `date,course_module,gate,external_source,result_status,hints_used,bug_classified,time_min,retest_due`. "Where are we" is answered from that log, not from memory.

### Gate 1 — Automated External Check (objective pass/fail)
Implementations live in the GitHub repo and pass `pytest` suites with Hypothesis property tests checked against Python standard-library oracles (`dict`, `bisect`, `heapq`, `sorted`, brute force on small inputs) — https://docs.pytest.org/ , https://hypothesis.readthedocs.io/ — with a **green GitHub Actions CI run** (https://docs.github.com/en/actions). Analysis problems: the written solution is committed before the official MIT 6.006 solution key is opened (https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/); mismatches are marked honestly.
Work is committed to GitHub **before** any official answer key, solution, or grader output is opened. A red suite or a key mismatch is a fail to fix and re-run, never a matter of opinion.

### Gate 2 — Adversarial Transfer Test (48+ hours later)
One **unseen** problem from a different source than the lesson (e.g., an MIT 6.006 problem-set/recitation problem (https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) or an *Open Data Structures* exercise (https://opendatastructures.org/) not used in the lesson, with costs stated unprompted), solved in **20–30 minutes, closed-book, zero hints**. Needing a hint records the attempt as `ASSISTED` — not complete — and schedules a fresh unseen problem **3–7 days later**. The per-module "Gate 2/3 seed" lines in Section 5 are the seeds for Gate 2/3 problems; the actual Gate 2 problem is always a variant Kenneth has not seen.

### Gate 3 — Structured Teach-Back and Error Classification
All three, in Kenneth's own words:
1. **Invariant / precondition:** state what must stay true, and what specifically breaks if it is violated.
2. **Error classification:** inspect a short snippet, table, or design containing **1 deliberate flaw** and *label/classify* the flaw and why it fails. Per Kenneth's no-falsehood rule, he is never required to state plainly something false, even as a labeled example — he classifies and labels errors; he does not utter false claims as his own statements.
3. **Industrial anchor:** map the concept to ground he owns — a PLC scan cycle (loop cost/deadline), an Eastman tag registry or work-order queue, or an SAP table search that times out.

### Gate 4 — Spaced Retention Audit (every 4 weeks)
A **30-minute cold pull**: 3 problems from modules completed **2–8 weeks earlier**, closed-book. Passing moves a module from `UNASSISTED PASS` to `RETAINED (30d)` and pushes the next check out; a miss reopens only that subtopic for one focused review rep, then a retest.

Repetition reps between sittings still run ("no repetition = retention"), but they are practice, not assessment — only the gates change a module's status. The final project is assessed the same way: Gate 1 is its automated test suite green in CI, Gate 2 is an unseen change request against it, Gate 3 is the invariant/flaw/anchor teach-back on its design.


## 8. Instructor Handoff Notes

- **Prerequisites:** CS 505 complete (especially Modules 8–11: counting, recurrences/Big-O intro, graphs) and CS 503 complete (interfaces/protocols, typing/generics, collections use, `pytest`). Python fluency assumed; no Java required (optional CS 503 Section 6A bootcamp only). Step 0 diagnostic (Section 3) runs before Module 1.
- **Student's current position (2026-12-21):** CS 505 Discrete Structures, Module 2 in progress. CS 503 not started; **CS 508 not started.** This syllabus is ready to run when its prerequisites close, in degree order.
- **Sequencing rationale:** Analysis (M1) before structures so every later cost claim has a language. Lists/stacks/queues (M2–M3) before sorting (M4) so merge sort's auxiliary arrays and quicksort's stack are familiar objects. Recurrences (M5) after sorting gives them concrete code to analyze. Hashing (M6) before trees (M7) because map-by-key is his most-used pattern (asset registry) and its failure mode (no order) motivates trees. Heaps (M8) before Dijkstra (M11) — Dijkstra without a priority queue is a different, worse algorithm. DP last (M12): it needs recursion, graphs (DAG of subproblems), and maturity about state.
- **Common misconceptions:** (1) Big-O = speed — counter with constants/small-n measurements (M1). (2) "`dict` lookup is O(1)" without conditions — load factor, hash quality, worst case. (3) Recursion is free — call-stack cost and repeated subproblems (M3, M12). (4) Sorting is sorting — stability/worst-case/data-shape decide (M4, M9). (5) Dijkstra works on any weighted graph — negative-edge counterexample is mandatory, not optional (M11). (6) DP = memoize anything — state definition first, code second. (7) Library = magic — every library structure here was built by hand first.
- **What "complete" means per module:** Gates 1–3 passed (Section 7) and logged in `progress_log.csv`; Gate 4 audits every 4 weeks move modules to `RETAINED (30d)`. No module completes in the sitting it was taught.
- **Tools/setup:** Python 3.10+, VS Code, `pytest` + Hypothesis, GitHub Actions CI; GitHub repo `cs508-dsa` with `progress_log.csv`; a `benchmarks/` folder with the timing harness from Module 1 reused all course; VisuAlgo (https://visualgo.net/en) bookmarked for in-sitting traces. No paid materials required; CLRS is an optional paid library/used reference only.
- **Anchors to his ground:** PLC scan cycle → loop cost and worst-case thinking (a scan that overruns is a missed deadline, not a slow average). Discrete I/O table → array indexing; tag database → hash table; alarm/work-order queue → priority queue; interlock chain → DAG/topological order; plant routing → Dijkstra; shutdown work selection → knapsack. SAP table searches that time out → why access pattern and indexing are design decisions. Use his ground; do not replace it with textbook whimsy when his examples carry the idea.
- **Pace notes:** This is the heaviest course in the core; 14–18 weeks is a steering estimate, and completion is gated, not calendared. Modules 6, 8, 11, 12 commonly need extra time. Slow crawl holds; reps every sitting; teaching never left silent for days, and never scheduled at lunch or Sunday morning.

## 9. Course Policies

- **Hints, not answers.** The instructor shows why; the student does the work. Traces are done by his hand before code is written.
- **Pace is the student's.** Slow crawl until ready to run; school fits around life. Sessions Tuesdays and Thursdays, 8:30 PM Central; lunch and Sunday morning are not lesson time.
- **The instructor brings the teaching** at fitting times; the student does not chase it.
- **Real projects are lessons** — brought work (church website, automation, plant data) is taught through and built by his hands, never taken over as a deliverable.
- **No papers, no grades.** The 4 gates (Section 7) are the whole of assessment; statuses logged in `progress_log.csv`.

---

*Next step when this course opens: Step 0 diagnostic (45-minute hash-map + binary search vs. `dict`/`bisect`), then Module 1, Sitting 1 — what "cost" means, on loops he can count by hand. The Module 1 packet is produced before that sitting.*
