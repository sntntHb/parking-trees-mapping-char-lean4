# FORM-21022 (Part 2): Exact Structural Characterization of $S(T, m)$ and $S(f, m)$

[![Verify Lean 4](https://github.com/sntntHb/parking-trees-mapping-char-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/parking-trees-mapping-char-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264744.svg)](https://doi.org/10.5281/zenodo.25264744)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234965-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4965)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Target Problem

- **Source Paper:** A. Srakar, *"Short survey of results and open problems for parking problems on random trees"*, [arXiv:2505.15826](https://arxiv.org/abs/2505.15826) / [DOI:10.48550/arXiv.2505.15826](https://doi.org/10.48550/arxiv.2505.15826), Section 3, **Open Problem (1)** (originating in M.-L. Lackner & A. Panholzer, *J. Combin. Theory Ser. A* 142 (2016), 1–28):
  > "Given a tree $T$ or a mapping $f$, is it possible in general to give some simple characterization of the numbers $S(T,m)$ and $S(f,m)$, respectively?"

## Resolution Summary

We establish a complete, exact, structural, algebraic, and polynomial-time characterization of both $S(T, m)$ (for any fixed rooted tree $T$) and $S(f, m)$ (for any fixed mapping $f : [n] \to [n]$), formalized 100% from first principles in standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms).

### Main Formalized Theorems (`TreeMappingParkingChar.lean`)

1. **Operational Equivalence & Abelianness (`parkOneTree_eq_walkParent`, `runTree_swap`):**
   - Structural tree parking coincides identically with step-by-step parent-walking (`walkParentTree`).
   - Swapping any two adjacent drivers preserves both the final occupancy map and total overflow.
2. **Exact Recursive Overflow-Balance Characterization of $S(T, m, k)$ and $S(T, m)$ (`S_tree_ov_eq_dp`, `S_tree_eq_dp`):**
   - Tracking exact root overflow $k$, the counts $S(T, m, k)$ satisfy the exact binomial/additive tree recurrence `dpTree` / `dpForest` (equivalently, bivariate EGF $`P_T(x, y) = \mathcal{D}_y(e^{xy} \prod_{i=1}^d P_{T_i}(x, y))`$ with $`\mathcal{D}_y(F)(y) = F(0) + (F(y) - F(0))/y`$), and $S(T, m) = S(T, m, 0) = \mathrm{dpTree}(T, m, 0)$.
3. **Full-Occupancy & Full-Subtree Characterization of $(n, n)$-Tree Parking Functions (`allOccupied_iff_subtrees`, `isTreePF_full_iff_subtrees`):**
   - For arbitrary $m$, every vertex of $T$ is occupied iff $`|\{j : s_j \in T_v\}| \ge |T_v|`$ for all $v \in V(T)$.
   - For $m = |T|$, $s$ is a tree parking function iff $`|\{j : s_j \in T_v\}| \ge |T_v|`$ for all $v \in V(T)$ (reducing $2^{n-1}$ rooted-subtree inequalities to $n$ vertex inequalities).
4. **Component Factorization for Arbitrary Mappings (`S_mapping_disjointUnion`):**
   - For any disjoint union $`f_1 \sqcup f_2`$ of finite mappings,
     $$S(f_1 \sqcup f_2, m) = \sum_{k=0}^{m} \binom{m}{k} S(f_1, k)\, S(f_2, m - k).$$
5. **Exact Cycle-Contraction Formula, Cycle-Attachment Invariance, and Pure Cycles (`isConnPF_iff`, `S_conn_eq_dp`, `S_conn_attachment_invariant`, `S_pureCycle`):**
   - On any connected mapping $C$ (directed cycle of length $L \ge 1$ with attached non-cycle rooted trees $`T_1, \dots, T_d`$), a sequence $s$ succeeds iff the number of cycle preferences plus the total overflow from attached trees is at most $L$.
   - $`S(C, m) = \mathrm{dpConn}(L, [T_1, \dots, T_d], m) = \sum_{m_0 = 0}^{\min(m, L)} \binom{m}{m_0} L^{m_0} \sum_{k=0}^{L - m_0} \mathrm{dpForest}([T_1, \dots, T_d], m - m_0, k)`$.
   - **Cycle-Attachment Invariance:** $S(C, m)$ depends solely on the cycle length $L$ and the attached tree list $`[T_1, \dots, T_d]`$, and is invariant under how the trees are attached to cycle vertices.
   - **Pure Cycle Closed Form:** For a pure $L$-cycle $`C_L`$, $`S(C_L, m) = L^m`$ for $m \le L$ and $0$ for $m > L$.
6. **Universal Empty-Spot Decomposition for Arbitrary Mappings (`S_mapping_empty_spot_decomp`):**
   - For every $f : \operatorname{Fin} n \to \operatorname{Fin} n$ and every $m \in \mathbb{N}$,
     $$S(f, m) = \sum_{\substack{O \subseteq \operatorname{Fin} n \\ |O| = m}} S_{\mathrm{sub}}(f, O, m),$$
     reducing $S(f, m)$ to full-occupancy counts on induced sub-digraphs $`f|_O`$.

## Files

- `lean-toolchain`: `leanprover/lean4:v4.36.0`
- `TreeMappingParkingChar.lean`: Standalone pure Lean 4 formalization (`3147` lines, `Init`-only).
- `verify_all.py`: Portable Python stdlib-only audit, Lean 4 compilation/axiom check, and exhaustive computational verification.
- `REPORT.md`: Detailed technical report, literature audit through December 2026, and verification logs.

## Verification

```bash
lean TreeMappingParkingChar.lean
python verify_all.py
```
