# Mathematical Proof Status

**Project:** Computational Lifting  
**Author:** Chen Guangzhao  
**Current research version:** V2.9.1  
**Last updated:** December 5, 2026

## 1. Verification Levels

| Level | Definition |
|---|---|
| L0 | Conjecture or open research problem |
| L1 | Precisely formulated mathematical statement |
| L2 | Written mathematical proof |
| L3 | Independent mathematical verification |
| L4 | Lean kernel-verified proof |
| L5 | Independent formal verification and axiom audit |

A written proof is not equivalent to an independently
verified or machine-verified proof.

## 2. Current Mathematical Results

| Result | Level |
|---|---|
| Canonical Exchangeability | L2 |
| Seven-State Compression | L2 |
| Weighted Seven-State Compression | L2 |
| Optimal Representative Reduction | L2 |
| Representative Reduction Optimality | L2 |
| Local Symmetry Defect Repair | L2 |
| Conditional Dimension Algorithms | L2 |
| Bounded-Resolution Exactness | L2 |
| Normalization Idempotence | L2 |
| Conditional Normalization Absorption | L2 |
| Strict Hybrid Separation | L2 |
| Refutation Backdoor Reduction | L2 |
| Revised Theorem 34.2 | L2 |
| Conditional Weight Reconstruction | L2 |

The above classifications reflect the current internal
research record. All results remain subject to
independent review and originality assessment.

## 3. Principal Mathematical Results

### Seven-State Compression

Exact structural compression for normalized 3-CNF
formulas with complete within-block permutation
symmetry.

### Optimal Representative Reduction

Satisfiability-preserving reduction to at most
2w - 1 representative variables per symmetric block.

### Hybrid Separation

Explicit constructions separating static, conditional,
algebraic, and hybrid information dimensions.

### Revised Theorem 34.2

A quantitative upper bound on resolution refutation
width in terms of hybrid information dimension.

### Weighted Seven-State Compression

Exact model counting through weighted truncated
information profiles.

## 4. Open Research Problems

- General hybrid dimension detection complexity.
- W[1]-hardness of width-3 refutation backdoor detection.
- Gaussian elimination lifting.
- General linear measurement lifting.
- Algebraic reconstruction with controlled resources.
- Compositional computational lifting.
- Computationally meaningful topological invariants.

## 5. Formal Verification Roadmap

- [ ] Foundations
- [ ] Exchangeability equivalence
- [ ] Seven-State Compression
- [ ] Profile cardinality
- [ ] Representative Reduction
- [ ] Resolution soundness
- [ ] Normalization exactness
- [ ] Normalization idempotence
- [ ] Hybrid absorption
- [ ] Resolution-width barrier
- [ ] Weighted Seven-State Compression
- [ ] Independent axiom audit

No theorem is currently claimed to have achieved
complete Lean kernel verification.

## 6. Research Integrity

Every new computational transformation must be
evaluated against:

1. Exactness and answer recovery.
2. Computational resource bounds.
3. Compression monotonicity, where claimed.
4. Transfer stability.

External mathematical research claims are not treated
as established assumptions without appropriate
verification.

This project has been developed with substantial
AI assistance.

This project does not claim to have resolved P vs NP.

Independent mathematical criticism and counterexamples
are welcome.
