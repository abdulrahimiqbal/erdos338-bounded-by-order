# Erdős Problem #338 (`bounded_by_order`) — Lean 4 + Mathlib Formalization

> **Rolu Labs Research** · Formal Mathematics Catalog: [rolulabs.xyz/research/formal-math](https://rolulabs.xyz/research/formal-math) · Merged upstream: [`google-deepmind/formal-conjectures#10456`](https://github.com/google-deepmind/formal-conjectures/pull/10456)

[![Palomar Mechanical Preflight](https://github.com/abdulrahimiqbal/erdos338-bounded-by-order/actions/workflows/palomar-preflight.yml/badge.svg)](https://github.com/abdulrahimiqbal/erdos338-bounded-by-order/actions/workflows/palomar-preflight.yml)
[![Palomar Registry](https://img.shields.io/badge/Palomar_Registry-PALOMAR--2026--12--16--000018-047857)](https://palomar-registry.org/entry.html?id=PALOMAR-2026-12-16-000018&version=1)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Complete, self-contained **Lean 4 + Mathlib** proof of the boundedness question of Erdős and Graham on restricted order of additive bases ([`erdosproblems.com/338`](https://www.erdosproblems.com/338); `Erdos338.erdos_338.variants.bounded_by_order` in [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/main/FormalConjectures/ErdosProblems/338.lean)), together with Conjecture 1 of Hegyvári, Hennecart, and Plagne (2007) and explicit lower bounds $f(3) \ge 7$ and $f(4) \ge 16$ (improving upon the Hegyvári–Hennecart–Plagne 2007 bounds $4$ and $7$ and Patrick White's July 2026 working report bound $6$ at $h=3$; broader literature-wide priority beyond these cited benchmarks is not claimed).

## Compared Theorems (`Challenge.lean` / `Solution.lean`)

1. **`Erdos338.erdos_338.variants.bounded_by_order`** *(verbatim from `formal-conjectures` `338.lean`)*:
   There exists $f : \mathbb{N} \to \mathbb{N}$ such that every asymptotic basis $A \subseteq \mathbb{N}$ of order at most $h$ possessing a finite restricted order has restricted order at most $f(h)$.
2. **`Erdos338.hhp_2007_conjecture_1`**:
   For every $h \ge 2$, there exists $K_0(h)$ such that every asymptotic basis $A \subseteq \mathbb{N}$ of order at most $h$ has bounded gaps in its exact $K_0(h)$-fold restricted sumset.
3. **`Erdos338.lower_bound_f3`** and **`Erdos338.lower_bound_f4`**:
   Explicit asymptotic bases of exact order $3$ (restricted order $7$) and exact order $4$ (restricted order $16$).

## Proof Structure

Building on the local-to-global framework of Chen, Yang, and Zhao (`arXiv:2611.33191`, November 2026), we eliminate both basis-dependent steps:

- `Erdos338/SupportPeeling.lean`: Elementary six-line Support-Peeling Inequality $|S_h(A) \cap [0, N]| \le 2^h |R_h(A) \cap [0, N]|$, giving $\underline{d}(R_h(A)) \ge 2^{-h}$ uniformly in $A$ (and a quantitative proof of Erdős #339 for $R_h(A)$), plus the lifted finite-group density bound in $\mathbb{Z}/M\mathbb{Z}$.
- `Erdos338/FiniteKneser.lean`: Self-contained formalization of Kneser's Addition Theorem for finite abelian groups (following DeVos, `arXiv:1303.3539`) and its $s$-fold sumset corollary.
- `Erdos338/UniformLocal.lean`: Finite-group disjoint-pairs counting, minimal coset representatives, and Uniform Finite-Group Completeness with an explicit pure-$\mathbb{N}$ bound $H(h)$ depending only on $h$.
- `Erdos338/InfiniteKneser.lean`: Self-contained formalization of the super-unit joint-density specialization of Kneser's 1953 Addition Theorem in $\mathbb{N}$ (*Math. Z.* 58, 459–484), assuming $3 N \le \sum_{X \in \mathrm{Xs}} |X \cap [0, N]|$ for all sufficiently large $N$ and proving that `listSumset Xs` contains an infinite arithmetic progression (`Erdos338.kneser_infinite_ap`).
- `Erdos338/MainCore.lean` & `Erdos338/Main.lean`: Uniform arithmetic progression avoiding arbitrary $b$-element subsets (Lemma 5) and final assembly of `bounded_by_order` and `hhp_2007_conjecture_1`.
- `Erdos338/Records.lean`: Exact proofs for $A_3 = \{3, 10\} \cup \{12q, 12q+1 : q \ge 1\}$ and $A_4 = \{3, 10, 28\} \cup \{30q, 30q+1 : q \ge 1\}$.

Note that the separate open-ended characterization question `erdos_338.variants.eq_order` (characterizing when restricted order equals ordinary order) is not addressed here.

## Verification

```bash
lake exe cache get
lake build
```

All proofs use only the standard axioms `[propext, Classical.choice, Quot.sound]`, with zero `sorry`, zero `admit`, and zero `native_decide`.
