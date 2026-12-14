# Matrix multiplication inside relative-error low-rank approximation

**AI-generated research draft for independent review · Low-rank approximation v0.1 · 13 December 2026**

**Can relative-error low-rank approximation beat the matrix multiplication exponent?**

Theorems B and E propose that returning factors has the real matrix multiplication exponent, even on invertible inputs, for a fixed Frobenius error factor greater than one and a target rank proportional to the matrix size and bounded away from full rank by a constant fraction. The result uses a randomised, finite definable real-arithmetic model. It does not establish the same lower bound for estimating the optimal error alone.

**Full proof text** · [Low-rank.tex](Low-rank.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/low-rank-approximation/main/Low-rank.tex)) · [Partial-approximation.tex](Partial-approximation.tex) ([plain text](https://raw.githubusercontent.com/breadslightlystale/low-rank-approximation/main/Partial-approximation.tex))

[Versioned release](https://github.com/breadslightlystale/low-rank-approximation/releases/tag/v0.1) · [Citation](CITATION.cff) · [Research index](https://github.com/breadslightlystale)

[Paper · 16 pages](Low-rank.pdf) · [One-page summary](Low-rank-summary.pdf) · [Companion · 7 pages](Partial-approximation.pdf) · [LaTeX and BibTeX](Low-rank-source.zip) · [Reproducible checks](Low-rank-supplement.zip)

[Referee brief](Low-rank-referee.md) · [Internal review](Low-rank-review.md) · [References](CITATIONS.md) · [Release notes](RELEASE-v0.1.md)

If an algorithm can return two thin matrices whose product is nearly as good as the best rank-$r$ approximation, has it really avoided matrix multiplication? The hard case here allows the algorithm to ignore every singular input and to return factors in any basis.

## Main claim

Fix $K>1$ and a constant $c>0$ with $r,n-r\ge cn$. On each invertible real $n\times n$ input $M$, require success with probability at least $2/3$ for

$$
\lVert M-UV\rVert_F\le K\min_{\operatorname{rank} Z\le r}\lVert M-Z\rVert_F,
\qquad U\in\mathbb R^{n\times r},\quad V\in\mathbb R^{r\times n}.
$$

**Theorem E** proposes that the optimal randomized exponent equals the real matrix multiplication exponent $\omega_{\mathbb R}$. The result also covers all inputs, explicit rank-at-most-$r$ output and an orthonormal basis with a projection guarantee.

**Theorem B** is the key lower bound. On a path, a scalar gate of arity $k$ costs $k$ slots and fixed affine operations are free. For any finite approximation factor and any uniform positive success probability at fixed sizes, twice the worst-path slot budget is at least the real Euclidean border rank of multiplying an $(n-r)\times r$ matrix by an $r\times r$ matrix. Returning factors incurs no charge for forming their product. A finite definable tree is allowed for each fixed draw of the coins.

At $n=2m$ and $r=m$ the tensor is ordinary side-$m$ multiplication. The upper bound uses Gaussian randomness and power iteration. No numerical value for $\omega_{\mathbb R}$ is assumed.

## Reading guide

| Sections | What to look for |
|---|---|
| 1–4 | Locally Lipschitz gates on the rank-$r$ chart, where a relative guarantee forces exact recovery |
| 5–7 and appendix | Invertible inputs, one successful path and the cancellation of a potentially unbounded change of basis |
| 8–8.1 | Dense output and orthonormal output require different derivative arguments |
| 9–9.1 | Extra factor columns on the rank-$r$ promise only |
| 10–11 | Exponent, matching upper bound, related work and limits |

The [companion](Partial-approximation.pdf) studies analytic matrix functions at vanishing absolute tolerance in a fixed definable format. Its second theorem gives an exact-rank lower bound for deterministic residual tests with linear growth away from the graph. Neither result is needed for Theorem E.

Hard matrices may be arbitrarily close to singular. No conclusion about machine precision, uniformly well-conditioned inputs, bit complexity or observed runtime follows. The problem concerns the input matrix itself. A kernel computed from a feature matrix gives a different task.

## Reproduction

Check the [root manifest](SHA256SUMS) in the repository directory. Extract [the supplement](Low-rank-supplement.zip) and run the following inside its folder with Python 3.10 or later and NumPy and SymPy installed.

~~~sh
sha256sum -c SHA256SUMS
sh replay.sh
~~~

On macOS use `shasum -a 256 -c SHA256SUMS`. Each script runs with assertions enabled. The wrapper compares the output to the included logs. The [source archive](Low-rank-source.zip) includes a separate manifest. With pdfLaTeX installed, run `sh build.sh` inside its folder to rebuild all three PDFs.

## Research and review

ChatGPT 6.3 Astra led the research and drafted the proofs. Further AI-assisted work prepared this release. The human coordinator has not independently verified the mathematics. This is an independent research draft. No formal verification, priority or OpenAI endorsement is claimed.

Please report proof objections, prior results and reproducibility issues through GitHub Issues. Include the version, theorem or program and the earliest step you dispute.

## Reuse

Original materials are dedicated under [CC0 1.0 Universal](LICENSE) to the extent permitted by law. Third-party materials and dependencies retain their own terms.

The linked TeX files are exact copies of the paper sources in the published archives. For a local build, use the complete source ZIP for the relevant paper. The checksums on this branch include the added files. For the original release, use the manifest at its tag.
