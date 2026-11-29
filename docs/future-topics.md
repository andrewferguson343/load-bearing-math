# Future Topics

Planning notes only, not site content. This is the single list of topic ideas that are
off the main roadmap. The roadmap itself is Euler's Method → Eigenvalues → Damped
Oscillators → Metastable Failures; these ideas don't jump ahead of it.

## Rules for course-derived topics

- **Publish only after the matching assignment is graded.** SNHU uses Turnitin; a public
  article overlapping a submitted paper can flag as a match.
- Keep article wording separate from paper wording.
- Draft freely; just hold it out of `public_topics` until the grade is in.

## Build order

Foundations first, since the Point Loads lean on them. Kind maps to collection
(`foundation` → `foundations`, `point_load` → `point_loads`).

| # | Topic | Kind | Tag | Depends on |
|---|---|---|---|---|
| 1 | Logarithms | foundation | TBD | none |
| 2 | Growth Rates / Big-O (via sums) | foundation | TBD | 1 |
| 3 | Birthday Bound | point_load | `probability` | 1 |
| 4 | Shannon Entropy | point_load | `probability` (or new `information_theory`) | 1 |
| 5 | Comparison Sort Lower Bound | point_load | TBD (maybe new `algorithms`) | 1, 2 |
| 6 | PKCE: Why a Random String Is a Lock | point_load | TBD | 3, 4 |
| 7 | Heapify Is Linear | point_load | TBD (maybe new `algorithms`) | 2, 5 |
| 8 | Huffman Codes vs. the Entropy Floor | point_load | `probability` (or `information_theory`) | 4 |
| 9 | AVL Height Bound (the Fibonacci tree) | point_load | TBD (maybe new `algorithms`) | 1 |

## Topics

### 1. Logarithms (foundation)

- **CS 680:** prerequisite for everything below, and for Big-O.
- **Source:** Calculus (exponential/log functions chapter).
- **Notes:** probably first priority.

### 2. Growth Rates / Big-O, via sums (foundation)

- **CS 680:** 2-1, 2-2.
- **Source:** Concrete Mathematics (Sums; Asymptotics).
- **Notes:** n(n+1)/2 → insertion sort.

### 3. Birthday Bound, n ≈ 1.18√N (Point Load)

- **CS 680:** 5-1, 9-1 (SHA-256 record validation).
- **Source:** Concrete Mathematics (Discrete Probability, hashing section).
- **Hooks:** 32-bit IDs collide around 77k items; git short SHAs lengthen in big repos;
  why SHA-256 is fine.

### 4. Shannon Entropy, H = −Σ p log₂ p (Point Load)

- **CS 680:** 7-1, 9-1 (`textstats.py`, Huffman).
- **Source:** nothing on the shelf. Shannon 1948, "A Mathematical Theory of
  Communication" (free); Cover & Thomas, *Elements of Information Theory*.
- **Notes:** entropy is the floor on lossless compression.

### 5. Comparison Sort Lower Bound, log₂(n!) ≈ n log₂ n (Point Load)

- **CS 680:** 2-1 (comparing sorts).
- **Source:** Concrete Mathematics (Asymptotics: Stirling); CLRS sorting lower-bound
  section if wanted.
- **Notes:** the bound holds for every comparison sort, including ones not invented yet.

### 6. PKCE: Why a Random String Is a Lock (Point Load)

- **Origin:** added 2026-11-17, from wanting an OAuth article. Not course-derived.
- **Angle:** the math, not a protocol walkthrough (that's off-brand and crowded). Same
  format as Little's Law.
- **Core:** verifier entropy. Minimum 43 chars from a 66-char alphabet gives
  43 · log₂(66) ≈ 260 bits, so the chance of guessing it before the code expires.
- **Optional:** SHA-256 as a one-way function (why a stolen challenge is useless);
  birthday bound for the `state` parameter.
- **Notes:** applied follow-up to 3 and 4; link back to them instead of re-deriving.
  A full OAuth-flow explainer would need a non-math home the site doesn't have.

## Data structures from CS 680 (7–9)

Andrew expects to know AVL trees, heap sort and Huffman trees well after the course.
The risk is writing step-by-step walkthroughs: every CS textbook and visualizer site
already does that, and it's off-brand for a math-behind-engineering site. The angle that
fits is to anchor each one on a single load-bearing result, then show where it holds up
a real system. That keeps each one Point Load sized; promote to a `:series` only if the
material outgrows one page.

### 7. Heapify Is Linear (Point Load)

- **CS 680:** heaps and heap sort module (fill in number).
- **Core result:** building a heap bottom-up costs O(n), not O(n log n), because most
  nodes sit near the bottom; the cost is a sum over heights that converges.
- **Supporting beats:** heap index math (parent/child by index), folded in here instead
  of its own page. Heap sort as a whole meets the n log n lower bound from 5.
- **Engineering hooks:** priority queues behind timers and schedulers, top-k queries,
  k-way merge in external sorts and LSM compaction. Why heap sort still loses to
  quicksort in practice (cache locality), and why introsort keeps it as the fallback.
- **Interactive:** count sift-down swaps for bottom-up vs. insert-one-at-a-time as n grows.
- **Source:** CLRS heaps chapter; Concrete Mathematics (Sums) for the series.
- **Ties:** natural sequel to 2 (Big-O via sums) and 5 (sort lower bound).

### 8. Huffman Codes vs. the Entropy Floor (Point Load)

- **CS 680:** 7-1, 9-1 (Huffman, `textstats.py`).
- **Core result:** Huffman is an optimal prefix code, and its average length lands
  within one bit of the entropy from 4.
- **Supporting beats:** prefix-free codes and the Kraft inequality; why "within one bit"
  can still be wasteful for skewed alphabets (the opening for arithmetic coding).
- **Engineering hooks:** DEFLATE (gzip, zlib, PNG, HTTP compression), JPEG's entropy
  stage, HPACK static Huffman table in HTTP/2.
- **Interactive:** paste text, build the tree, compare bits/symbol against entropy.
  Reuse `textstats.py` ideas (port to Elixir; don't copy course code verbatim).
- **Source:** CLRS greedy chapter; Cover & Thomas (source coding theorem).
- **Ties:** the payoff for 4. Write 4 first so this page can link to it.

### 9. AVL Height Bound (Point Load)

- **CS 680:** AVL trees module (fill in number).
- **Core result:** the sparsest AVL tree of height h follows a Fibonacci recurrence, so
  height stays under about 1.44 log₂ n. The golden ratio shows up in a balanced tree.
- **Supporting beats:** rotations as the mechanism that keeps the bound true; why the
  bound guarantees O(log n) lookups.
- **Engineering hooks:** the AVL vs. red-black trade-off: stricter balance means faster
  lookups but more rotations on writes. Linux and most standard libraries pick
  red-black; databases skip both for B-trees because disk pages change the cost model.
- **Interactive:** insert keys and watch height vs. log₂ n and the 1.44 log₂ n ceiling;
  optionally show the worst-case (Fibonacci) tree.
- **Source:** Knuth Vol. 3 or CLRS problems on AVL; Concrete Mathematics for Fibonacci
  and the golden ratio.

## Considered and skipped

- Heap index math as its own page: too thin. Folded into 7.
- Plain algorithm walkthroughs of AVL, heap sort or Huffman: see the angle note above.

## Sources not used here

Verify chapters against your editions.

- *Numerical Optimization* and *Algorithms for Optimization*: keep for the optimization series.
- Zill, *Advanced Engineering Mathematics*: fits the ODE/linear algebra topics (Leaky
  Bucket, Damped Oscillators, Euler's Method, Eigenvalues).

## Other ideas

- (add here)
