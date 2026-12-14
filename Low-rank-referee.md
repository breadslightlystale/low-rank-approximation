# Low-rank approximation v0.1 · Referee brief

[Main paper](Low-rank.pdf) · [Companion](Partial-approximation.pdf) · [Checks](Low-rank-supplement.zip) · [References](CITATIONS.md)

**Start with Theorem B, Sections 5–7 and the appendix.** The central question is whether a factor circuit that succeeds only on invertible data still yields the claimed border-rank decomposition. A counterexample could have a bounded product but an arbitrarily ill-conditioned choice of factor coordinates.

1. **Randomness and volume.** For each positive chart parameter check invertibility and full ambient dimension. Derive the success-volume bound for one random seed on a subsequence. Track which finite path and which smooth pieces are used. Can the exceptional sets absorb the whole successful subset?
2. **Uniform differentiation.** Reconstruct (4) by slicing. Check uniform finiteness when thresholds and success sets move. Verify every application to a derivative of a coefficient and the limits of products of families that are merely bounded in measure.
3. **Factor coordinates.** Derive the two ambient directions from scratch. Identify what survives the cancellation of the two factor bases. In (7) verify that the output coordinates are held stationary at the selected point. Try an increasingly ill-conditioned internal basis. Compare with the appendix's failed alternative.
4. **Rank budget.** Recover the rank-one expansion with at most $2s$ terms. Check whether either outside contraction depends on the differentiated direction. Recover the real Euclidean limit and verify the exponent argument with padding and interpolation.
5. **Theorem E.** Examine small fixed $K-1$, the probability and tail estimates for Gaussian iteration, rank deficiency, completion of the basis and the cost on all paths. Keep the dense and orthonormal output bounds in Theorem C separate.
6. **Other promises.** In Theorem A test the choice of a generic point after freezing the data directions. In Theorem D check the accounting for excess columns, the Jordan sum and endpoints where the extracted side is zero.
7. **Companion.** Audit the uniform volume assumption and definable selection as tolerance vanishes. For Theorem 2 verify that the tangent witnesses can differ from gate to gate. Look for any implicit differentiability assumption on the residual graph.

For priority, the closest comparison sought is a previous reduction for the raw matrix, randomized relative error, arbitrary output bases and the invertible-only promise. Please distinguish reductions involving an explicitly formed kernel or an extra product to decode the answer.

## Reporting a finding

Please identify the file, section and earliest invalid inference. Give a counterexample or the missing hypothesis where possible. For an earlier result, a theorem number and a short comparison of models would help. Reports on individual lemmas are welcome.
