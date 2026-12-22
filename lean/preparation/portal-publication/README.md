# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Is the construction of Erdős optimal for every initial interval at threshold two?

## Original statement

    For a positive integer $n$, let $a(n)$ be the largest size of a subset $S$ of $\{1,\ldots,n\}$ such that for every $x,y\in S$ with $y-x\ge2$, the difference $y-x$ does not divide $y$. Is it true for every $n\ge1$ that
    $$a(n)=\left\lceil\frac n2\right\rceil+\left\lceil\frac{\lfloor\log_2 n\rfloor}{2}\right\rceil\,?$$

## Source or original work

    Paul Erdős asked the extremal question and gave the construction. A July report on Erdős Problem a Day suggests this equality. Manuel Lopez explicitly stated the threshold two case in November. Seiichi Manyama recorded it in the December OEIS entry. No priority claim is intended.

## Definitions and assumptions

    Consecutive elements are allowed. There is no requirement to keep all odd numbers. The logarithm has base $2$. Take its floor before dividing by $2$ and rounding up.
