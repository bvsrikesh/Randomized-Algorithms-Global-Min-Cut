# Randomized Algorithms for Global Minimum Cut

A rigorous, self-contained treatment of three landmark randomized algorithms
for the global minimum cut problem on undirected weighted graphs — from the
elegant 1993 edge-contraction to the 2000 near-linear tree-packing algorithm.

## Algorithms

**Karger 1993 — Random Contraction**
- Core primitive: edge contraction preserves min-cuts not crossed by the
  contracted edge
- Exact success probability 2/n(n−1) derived via a telescoping product using
  the degree lower bound |E| ≥ nλ/2
- Amplification to failure probability 1/n using T = ⌈n(n−1) ln n / 2⌉
  independent trials; total time O(n⁴ log n)

**Karger–Stein 1996 — Recursive Fast Min-Cut**
- Key insight: contraction steps are safe early (large graph) but dangerous
  late (small graph); survival probability to n/√2 vertices is ≥ 1/2
- Recursive branching: contract independently to t = ⌈1 + n/√2⌉, recurse
  twice, return the better cut
- Recurrence T(n) = 2T(n/√2) + O(n²) solves to O(n² log n) via Master
  Theorem; success probability Ω(1/log n) proved by strong induction on the
  recurrence p(n) ≥ p(t) − p(t)²/4
- O(n² log³ n) high-probability algorithm with T = ⌈2 log² n⌉ trials

**Karger 2000 — Near-Linear via Tree Packing**
- Foundation: Tutte–Nash-Williams theorem guarantees ⌊λ/2⌋ edge-disjoint
  spanning trees; semi-duality λ/2 ≤ τ ≤ λ between min-cut and max tree packing
- Structural lemma: the global min-cut is 2-respecting w.r.t. at least one
  tree in a random packing of O(log n) trees, with high probability
- 1-respecting cuts found in O(m) via DFS; 2-respecting cuts in O(m log² n)
  via dynamic programming on the tree using link-cut trees
- Total: O(m log³ n) — near-linear and faster than all deterministic algorithms
  on dense graphs

## Chernoff-bound tail analyses

Both amplified algorithms are analysed via explicit Chernoff bounds:
- Amplified Karger: µ = T · p ≥ ln n → Pr[all fail] ≤ e^{−µ} ≤ 1/n
- Amplified FastCut: µ ≥ log n → same bound; sharper lower-tail at δ = 1/2
  gives Pr[X ≤ µ/2] ≤ n^{−1/8}, tightened to 1/n with T = 16 log² n

## Comparison with deterministic algorithms

| Algorithm | Time | Weighted | Exact |
|-----------|------|----------|-------|
| Karger 1993 | O(n⁴ log n) | Yes | w.h.p. |
| Karger–Stein 1996 | O(n² log³ n) | Yes | w.h.p. |
| Karger 2000 | O(m log³ n) | Yes | w.h.p. |
| Stoer–Wagner 1997 | O(mn + n² log n) | Yes | Always |
| Kawarabayashi–Thorup 2015 | O(m log¹² n) | No | Always |
| Henzinger–Rao–Wang 2017 | O(m log² n) | No | Always |

On dense graphs (m = Θ(n²)): Karger–Stein beats Stoer–Wagner by Θ(n / log³ n).
On sparse graphs (m = Θ(n)): Karger 2000 dominates at O(n log³ n).

## Contents

```
report/   22-page technical report with complete proofs and Chernoff analyses
```
