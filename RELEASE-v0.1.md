# Low-rank approximation v0.1 · Matrix multiplication inside relative-error low-rank approximation

**13 December 2026 · Research draft for independent review**

For proportional target rank and fixed relative Frobenius factor greater than one, the draft proposes equality between the optimal randomized real arithmetic exponent for low-rank approximation and the real matrix multiplication exponent. The claim extends to invertible inputs alone. Theorem B is the main argument to test. It allows factors to become unbounded near rank deficiency.

The proof uses a finite definable tree for fixed coins. The upper bound uses ideal real Gaussian randomness. No numerical exponent, stable implementation or finite-precision lower bound is asserted. The companion treats vanishing absolute tolerance and a separate deterministic residual problem.

## Reading and checking the release

Read **Low-rank-summary.pdf** or the 16-page **Low-rank.pdf** first. **Partial-approximation.pdf** is the 7-page companion. **Low-rank-source.zip** contains the LaTeX, bibliography and build script. **Low-rank-supplement.zip** includes 4 diagnostic programs, expected transcripts and a replay script. **SHA256SUMS** covers the repository files. Both archives have their own manifests.

The referee brief and internal review identify the main points to check. Proof objections, relevant literature and reproduction reports are welcome through GitHub Issues.

ChatGPT 6.3 Astra led the research and drafted the proofs. Further AI-assisted work prepared this release. The human coordinator has not independently verified the mathematics. This is an independent research draft. No formal verification, priority or OpenAI endorsement is claimed. Original material is offered under CC0 1.0 Universal.
