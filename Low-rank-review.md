# Low-rank approximation v0.1 · Internal review notes

**13 December 2026 · AI-assisted checks and outstanding questions**

[Paper](Low-rank.pdf) · [Companion](Partial-approximation.pdf) · [Referee brief](Low-rank-referee.md) · [Programs and transcripts](Low-rank-supplement.zip)

This record describes the scope of the arguments and tests. The draft awaits independent specialist scrutiny. The human coordinator has not certified the proof.

## What can go wrong

**Exact recovery on a singular input.** A relative guarantee forces equality at a rank-$r$ input. This proves too little for the invertible-only promise. Section 5 instead uses an invertible block $tD$ for every positive $t$. The chart must have full dimension before any limit is taken. Theorem B depends on that distinction.

**A successful branch can move.** The argument fixes a random draw with positive limsup of success volume, then a path along a subsequence, at fixed $n,r$. It does not give one draw that works at every scale. A path whose complexity grows without bound as $t$ shrinks would require another argument.

**Differentiating a small error.** Small values alone do not control derivatives. Lemma 2 uses definability to bound the number of monotone intervals on each slice. Uniformity in the family and the order of the two limits are the vulnerable points. The subsequent restriction to successful pieces requires enough remaining volume.

**A bounded product can conceal unstable factors.** The appendix makes this failure concrete. The successful argument cancels the basis before taking the limit and freezes the output subspaces at the derivative point. The unaligned control has a coefficient tending to negative infinity where the desired limit is one. This is a test for a specific mistake.

**Cost and interpretation.** Theorem E equates exponents, allowing factors in the operation count that are smaller than every positive power of the size. It gives neither a common leading constant nor a numerical lower bound for a prescribed precision. The widened output in Theorem D requires the exact rank promise.

## Reproduction record

The modular checks reproduced 2,568 paired coefficients, 45 widened examples and 80 Jordan sums. The three additional algebraic families gave 100 tests each. The symbolic example recovered all 16 limiting coefficients after freezing and reproduced the divergent control. The power iteration tests gave 384 numerical checks.

The scripts cannot test uniform definability, measure arguments, the limiting tensor construction for every circuit, or optimality of the exponent. Those remain reading tasks for a referee.
