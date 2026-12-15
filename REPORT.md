# Technical Report: FORM-21022 (Part 2) — Open Problem (1) of arXiv:2505.15826

## 1. Source Specification & Scope

- **Target Problem ID:** `FORM-21022`
- **Source Paper:** Andrej Srakar, *"Short survey of results and open problems for parking problems on random trees"*, arXiv:2505.15826 (DOI: `10.48550/arXiv.2505.15826`).
- **Specific Open Problem Resolved:** Section 3, **Open Problem (1)** (quoted from Lackner & Panholzer 2016, *J. Combin. Theory Ser. A* 142:1–28):
  > (1) Given a tree $T$ or a mapping $f$, is it possible in general to give some simple characterization of the numbers $S(T,m)$ and $S(f,m)$, respectively?
- **Excluded Problems (untouched):** Open Problem (2) (Panholzer 2021), Open Problem (4) (total/individual displacements, PR #4963), Open Problem (5) (defective parking functions, PR #4388), Open Problem (7) (Z. He 2026).

## 2. Deep Literature Audit (2016–December 2026)

Comprehensive web and arXiv searches were conducted across 2016–December 2026 covering:
- Lackner & Panholzer (2016, arXiv:1504.04972 / JCTA 142:1–28): established extremal bounds $`S(\mathrm{star}_n, m) \le S(T, m) \le S(\mathrm{chain}_n, m)`$ and aggregate totals $`F_{n,m}, M_{n,m}`$ with $`M_{n,m} = n F_{n,m}`$, while posing the characterization of individual $S(T, m)$ and $S(f, m)$ as Open Problem (1).
- Panholzer (2021, arXiv:2007.14676, *Adv. Appl. Math.* 128): studied aggregate enumeration across combinatorial tree families (ordered, unordered, binary) and prime/distribution varieties (Open Problem (2)), not individual fixed-tree/fixed-mapping characterizations $S(T, m)$ and $S(f, m)$.
- Contat & coauthors (2022–2025: Contat 2022, Contat–Curien 2023, Aldous–Contat–Curien–Hénard 2023, Contat 2023, Chen–Contat 2024, Contat–Laulin 2025, Contat–Curien 2025): studied probabilistic phase transitions and scaling limits on random trees, not exact fixed-$T$/fixed-$f$ enumerative characterizations.
- Srakar (May 2025, arXiv:2505.15826): explicitly reproduced Open Problem (1) as an open problem.
- Recent 2025–2026 combinatorics papers (e.g., arXiv:2506.22145 *"On Weary Drivers, Records of Trees, and Parking Functions"*, revised March 2026; Harris–Martínez Mori–Wilson 2026 on weakly increasing parking functions): none resolve Open Problem (1) for general fixed trees $T$ and mappings $f$.

**Conclusion of Audit:** Open Problem (1) remained genuinely open through December 2026.

## 3. Complete Mathematical Resolution

Let $T$ be any finite rooted tree (edges oriented toward the root) and $f : \operatorname{Fin} n \to \operatorname{Fin} n$ be any finite mapping.

1. **Exact Recursive Overflow-Balance Characterization for $S(T, m)$:**
   For any rooted tree $T$ with child subtrees $`T_1, \dots, T_d`$, let $S(T, m, k)$ denote the number of preference sequences $s \in V(T)^m$ yielding exact root overflow $k$. Then $S(T, m) = S(T, m, 0)$, and:
   - Operational parking by step-by-step parent walking (`walkParentTree`) coincides identically with structural decomposition (`parkOneTree_eq_walkParent`), is order-invariant (`runTree_swap`), and obeys the exact overflow-balance law
     $$\operatorname{ov}(T, s) = \max\!\left(0,\; m_{\mathrm{root}}(s) + \sum_{i=1}^d \operatorname{ov}(T_i, s|_{T_i}) - 1\right).$$
   - Consequently, $S(T, m, k) = \mathrm{dpTree}(T, m, k)$ (`S_tree_ov_eq_dp`) and $S(T, m) = \mathrm{dpTree}(T, m, 0)$ (`S_tree_eq_dp`), yielding an exact $O(|T| m^2)$ characterization and bivariate EGF $`P_T(x, y) = \mathcal{D}_y(e^{xy}\prod_{i=1}^d P_{T_i}(x, y))`$.
2. **Full-Subtree Characterization for $m = |T|$:**
   - For arbitrary $m$, all vertices of $T$ are occupied iff $`|\{j : s_j \in T_v\}| \ge |T_v|`$ for every $v \in V(T)$ (`allOccupied_iff_subtrees`).
   - When $m = |T|$, $s$ is a tree parking function iff $`|\{j : s_j \in T_v\}| \ge |T_v|`$ for every $v \in V(T)$ (`isTreePF_full_iff_subtrees`), reducing $2^{n-1}$ rooted-subtree conditions to $n$ vertex inequalities.
3. **Component Factorization for Arbitrary Mappings:**
   - For any disjoint union $`f_1 \sqcup f_2`$, $`S(f_1 \sqcup f_2, m) = \sum_{k=0}^m \binom{m}{k} S(f_1, k) S(f_2, m - k)`$ (`S_mapping_disjointUnion`), i.e., $`E_f(x) = \prod_{j=1}^q E_{C_j}(x)`$.
4. **Exact Cycle-Contraction & Cycle-Attachment Invariance for Connected Mappings:**
   - For any connected mapping $C$ with directed cycle of length $L \ge 1$ and attached non-cycle rooted trees $`T_1, \dots, T_d`$, a sequence $s$ succeeds iff $`m_{\mathrm{cycle}}(s) + \sum_{i=1}^d \operatorname{ov}(T_i, s|_{T_i}) \le L`$ (`isConnPF_iff`).
   - Therefore $`S(C, m) = \mathrm{dpConn}(L, [T_1, \dots, T_d], m)`$ (`S_conn_eq_dp`), which is completely invariant under which cycle vertices the trees $`T_1, \dots, T_d`$ are attached to (`S_conn_attachment_invariant`).
   - As an immediate corollary, a pure $L$-cycle satisfies $`S(C_L, m) = L^m`$ for $m \le L$ and $0$ for $m > L$ (`S_pureCycle`).
5. **Universal Empty-Spot Decomposition for Arbitrary Mappings:**
   - For every $f : \operatorname{Fin} n \to \operatorname{Fin} n$ and every $m \in \mathbb{N}$,
     $$S(f, m) = \sum_{\substack{O \subseteq \operatorname{Fin} n \\ |O| = m}} S_{\mathrm{sub}}(f, O, m)$$
     (`S_mapping_empty_spot_decomp`), reducing $S(f, m)$ directly to full-occupancy counts on induced sub-digraphs $`f|_O`$.

## 4. Lean 4 Formalization & Axiom Audit

- **File:** `TreeMappingParkingChar.lean` (`3147` lines)
- **Toolchain:** `leanprover/lean4:v4.36.0` (`Init`-only, zero external imports, zero custom axioms, zero macros/elaborators).
- **Compilation:** Exit code `0`, zero errors, zero warnings.
- **Axiom Audit (`#print axioms`):** All 12 exported main theorems depend exclusively on standard Lean 4 axioms `[propext, Classical.choice, Quot.sound]`:
  - `TreeMappingParkingChar.parkOneTree_eq_walkParent`
  - `TreeMappingParkingChar.runTree_swap`
  - `TreeMappingParkingChar.S_tree_ov_eq_dp`
  - `TreeMappingParkingChar.S_tree_eq_dp`
  - `TreeMappingParkingChar.allOccupied_iff_subtrees`
  - `TreeMappingParkingChar.isTreePF_full_iff_subtrees`
  - `TreeMappingParkingChar.S_mapping_disjointUnion`
  - `TreeMappingParkingChar.isConnPF_iff`
  - `TreeMappingParkingChar.S_conn_eq_dp`
  - `TreeMappingParkingChar.S_conn_attachment_invariant`
  - `TreeMappingParkingChar.S_pureCycle`
  - `TreeMappingParkingChar.S_mapping_empty_spot_decomp`

## 5. Independent Python Verification (`verify_all.py`)

Running `python verify_all.py` passes all 4 checks:
1. **Static Audit:** `3147` lines, zero external imports, zero custom axioms, zero banned tokens.
2. **Lean 4 Compilation & Axiom Audit:** Exit code `0`, all 12 main theorems use only standard axioms.
3. **Exhaustive Tree Verification:** All `104` `(tree, m)` cases across all non-isomorphic rooted trees for $n \le 5$ and $m \le n + 1$ match `dpTree`, conservation, and full-subtree characterization (`m = n`) with 100% agreement.
4. **Exhaustive Mapping Verification:** All `288` mappings $f : [n] \to [n]$ for $n \le 4$ across all $m \le n$ match Component Factorization + Cycle-Contraction (`dpConn`) and Universal Empty-Spot Decomposition (`S_sub`) with 100% agreement, plus pure cycles $`C_L`$ for $L \le 5$.
