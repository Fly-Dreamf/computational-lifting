# Computational Lifting
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24883433.svg)](https://doi.org/10.5281/zenodo.24883433)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--9767--9976-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0004-9767-9976)

### A Structural and Algebraic Approach to Computational Complexity

**Author:** Chen Guangzhao  
**Research initiated:** 2024  
**Current research version:** V2.9.1  
**Status:** Independent mathematical research — ongoing

---

## 1. Research Overview

Computational Lifting is an independent mathematical
research project motivated by the P versus NP problem.

The project investigates whether alternative mathematical
representations can reveal hidden computational structures,
reduce effective information dimensions, and enable
exact computational compression.

The original conceptual framework was initiated in 2024
under the title:

*Collapsing NP into P: A Multidimensional and Quantum
Computational Hypothesis.*

The research has since evolved into a more rigorous
investigation of combinatorics, group theory, Boolean
logic, algebraic normalization, parameterized complexity,
and proof complexity.

## 2. Current Mathematical Results

| Research Result | Status |
|---|---|
| Seven-State Compression | Written proof |
| Weighted Seven-State Compression | Written proof |
| Optimal Representative Reduction | Written proof |
| Local Symmetry Defect Repair | Written proof |
| Conditional Information Dimension | Written proof |
| Bounded-Resolution Normalization | Written proof |
| Hybrid Compression Separation | Written proof |
| Resolution-Width Barrier | Written proof |
| Lean 4 Formal Verification | Planned / preliminary drafts |

### Seven-State Compression

For normalized 3-CNF formulas with complete
within-block permutation symmetry, each variable
block has at most seven effective information states.

$$
|\Omega_{\mathrm{eff}}| \leq 7^k
$$

### Weighted Seven-State Compression

The framework extends from satisfiability to exact
model counting through weighted information profiles.

$$
\#\mathrm{SAT}(F)
=
\sum_{\mathbf p}
I_F(\mathbf p)\prod_i\omega_i(p_i)
$$

### Optimal Representative Reduction

For block-symmetric CNF formulas of maximum clause
width $w \geq 1$, satisfiability is preserved by
retaining at most $2w-1$ representative variables
per block.

$$
|R_i|=\min(|A_i|,2w-1)
$$

### Resolution-Width Barrier

For unsatisfiable normalized 3-CNF formulas, the
proposed hybrid information dimension satisfies:

$$
W(F)\leq
\max\{\mathfrak{H}_3(F)+3,2\mathfrak{H}_3(F)\}
$$

These results are subject to independent mathematical
review and originality assessment.

## 3. Research Principles

Every proposed computational transformation must
satisfy clearly stated mathematical requirements:

1. Exactness and answer recovery.
2. Explicit computational resource bounds.
3. Compression monotonicity, where claimed.
4. Transfer stability.

Mathematical conjectures, written proofs, computational
experiments, and machine-verified theorems are
explicitly distinguished.

## 4. Research Roadmap

- Structural and weighted symmetry compression
- Conditional computational lifting
- Algebraic normalization
- Hybrid information dimension
- Parameterized complexity and detection barriers
- Algebraic reconstruction
- Linear measurement lifting
- Compositional computational lifting
- Lean 4 formal verification

General algebraic reconstruction, computational gluing,
and topological lifting remain research directions
rather than established general-purpose algorithms.

## 5. Research Manuscripts

Research manuscripts, theorem statements, proof
documentation, and verification materials will be
archived in this repository.

### Published Preprint

Chen, G. (2026). *Computational Lifting: Effective
Information Dimension, Hybrid Compression, and
Proof-System Barriers*. Zenodo.

- **Publication date:** December 5, 2026
- **Research version:** V2.8
- **Zenodo version:** v1
- **DOI:** [10.5281/zenodo.24883433](https://doi.org/10.5281/zenodo.24883433)
- **Status:** Preprint, pending independent mathematical review
- **Copyright:** All Rights Reserved

[Read the published preprint](https://doi.org/10.5281/zenodo.24883433)

## 6. Mathematical Verification

The project adopts a statement-first approach to
formal verification, with an emphasis on:

- Precise mathematical definitions
- Explicit proof dependencies
- Counterexample analysis
- Reproducible computational experiments
- Lean 4 kernel verification
- Axiom auditing
- Independent mathematical review

## 7. Current Limitations

**This project does not claim to have resolved P vs NP.**

The present research investigates structural
compression mechanisms and their mathematical
limitations.

The originality and correctness of the proposed
results remain subject to independent assessment.

The research has been developed with substantial
AI assistance. External AI-generated mathematical
research claims are not treated as established
assumptions without appropriate verification.

## 8. Academic Collaboration

Constructive criticism, counterexamples, independent
proof verification, and mathematical collaboration
are welcome.

---

**Chen Guangzhao**

Independent Researcher

Computational Lifting Research Project

Established 2024
