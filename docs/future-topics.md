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

## Considered and skipped

- Heap index math: too thin for a page.
- AVL trees, heap sort, Huffman trees: algorithm walkthroughs. Better as full `:series`
  articles later, if at all.

## Sources not used here

Verify chapters against your editions.

- *Numerical Optimization* and *Algorithms for Optimization*: keep for the optimization series.
- Zill, *Advanced Engineering Mathematics*: fits the ODE/linear algebra topics (Leaky
  Bucket, Damped Oscillators, Euler's Method, Eigenvalues).

## Other ideas

- (add here)
