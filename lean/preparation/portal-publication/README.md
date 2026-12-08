# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Sharp lower bound for the product of winding-current skewness and kurtosis in Ptaszyński’s unidirectional cycles

## Original statement

    Consider a finite unidirectional Markov cycle with $n\ge 2$ states. For its positive forward rates $k=(k_0,\ldots,k_{n-1})$, let $R_j=\sum_{i=0}^{n-1}k_i^{-j}$. The normalized winding-current skewness and kurtosis in Eqs. (3) and (4) are
    $$
    \mathcal{S}(k)=\frac{3R_2^2}{R_1^4}-\frac{2R_3}{R_1^3},
    \qquad
    \mathcal{K}(k)=\frac{15R_2^2}{R_1^4}-\frac{20R_3}{R_1^3}
    +\frac{6R_4}{R_1^2R_2}.
    $$
    Let
    $$
    E(A)=\frac{1-10A+22A^2-12A^3}{(1+A)^8},
    \qquad C=\inf\{E(A):A>0\}.
    $$
    Prove that $\mathcal{S}(k)\mathcal{K}(k)>C$ for every such $n$ and every strictly positive rate vector $k$. Prove that $C$ is the greatest lower bound over all these products as $n$ and $k$ vary. Equivalently, given the strict bound, show that for every $\varepsilon>0$ there are an admissible $n$ and $k$ with $C<\mathcal{S}(k)\mathcal{K}(k)<C+\varepsilon$.
    
    Section III E 1 derives $E(A)$ in the limit $n\to\infty$ from the family $(ab,b,\ldots,b)$ with $b>0$ and $a=A/n$. The paper inferred this shape for extremal rate vectors from numerical optimization, with $a$ depending on the objective and the number of states. Equation (80) reports the approximate lower endpoint $-0.054$ at $A\approx 0.23$. Equation (81) supplies the exact expression used here.

## Source or original work

    Krzysztof Ptaszyński, Bounds on skewness and kurtosis of steady state currents, arXiv:2204.08421v4 (2022), Phys. Rev. E 106, 024119, DOI 10.1103/PhysRevE.106.024119.

## Definitions and assumptions

    Each state has one allowed forward transition to its successor modulo $n$, as in Eq. (75). All forward rates are strictly positive and may repeat. Both factors use the same rate vector. At $n=2$, the two forward jumps form a two-stage cycle with one marked jump per winding. The parameter $A>0$ in Eq. (81) comes from the scaling $a=A/n$.
