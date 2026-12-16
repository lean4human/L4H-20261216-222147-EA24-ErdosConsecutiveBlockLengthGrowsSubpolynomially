# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s subpolynomial length conjecture for consecutive blocks with large prime factors

## Original statement

    Is it true that $K(n)=o(n^{\varepsilon})$ as $n\to\infty$ for every real $\varepsilon>0$? Explicitly, for every $\varepsilon>0$ and every real $\delta>0$, do all sufficiently large integers $n$ satisfy the following inequality?
    
    $$
    K(n)<\delta n^{\varepsilon}
    $$

## Source or original work

    Paul Erdős, Extremal problems in number theory (1965), p. 183, item 5 (PDF p. 3).

## Definitions and assumptions

    For a positive integer $k$, call $m+1,\ldots,m+k$ a qualifying block of length $k$ if, for every integer $i$ with $1\le i\le k$, some prime $p>k$ divides $m+i$. The integer $m\ge 0$ is the predecessor of the first term. For a positive integer $n$, let $K(n)$ be the largest such length with $m\le n$, taking $K(n)=0$ if there is no such block. Any qualifying block has $k\le m$. All logarithms are natural.
