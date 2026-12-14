# Low-rank approximation v0.1 · References and proof dependencies

[Main paper](Low-rank.pdf) · [Companion](Partial-approximation.pdf) · [Sources with references.bib](Low-rank-source.zip)

## Approximation algorithms

- C. Musco and C. Musco, [Randomized Block Krylov Methods for Stronger and Faster Approximate Singular Value Decomposition](https://arxiv.org/abs/1504.05477). Theorem 11 is a point of comparison for gap-independent approximation.
- N. Chepurko, K. L. Clarkson, P. Kacham and D. P. Woodruff, [Near-Optimal Algorithms for Linear Algebra in the Current Matrix Multiplication Time](https://arxiv.org/abs/2107.08090). Compare the algorithmic guarantees for factored output. Section 10 supplies its own upper bound.

## Related reductions

- C. Musco and D. P. Woodruff, [Is Input Sparsity Time Possible for Kernel Low-Rank Approximation?](https://arxiv.org/abs/1711.01596). The input in this precedent specifies a kernel through features. Here the algorithm sees the matrix to approximate.
- X. Chen, [Deterministic Verification and Computation of Real Matrix Products Have the Same Arithmetic Exponent](https://arxiv.org/abs/2611.34814), preprint. Compare the use of derivative limits in graph verification with the randomized factor problem and the companion's Lipschitz residual test.

## Mathematical tools

- M. Coste, [An Introduction to O-Minimal Geometry](https://perso.univ-rennes1.fr/michel.coste/polyens/OMIN.pdf). Cell decomposition, definable choice and uniform finiteness in the derivative estimates.
- D. Bini, G. Lotti and F. Romani, [Approximate Solutions for the Bilinear Form Computational Problem](https://doi.org/10.1137/0209053). Background on approximate bilinear computation and arithmetic exponents.

The companion adapts a restriction from the separate draft *The cost of partial information about analytic matrix functions*. The required argument appears in the companion. Neither paper assumes a particular value of the real exponent.

The literature search is incomplete. Please flag missing precedents through GitHub Issues with the relevant theorem or section.
