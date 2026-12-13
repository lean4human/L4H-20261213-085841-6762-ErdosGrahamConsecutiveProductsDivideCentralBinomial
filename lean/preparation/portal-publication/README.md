# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős–Graham’s question on consecutive products dividing central binomial coefficients (E396)

## Original statement

    For every nonnegative integer $k$, is there an integer $n>k$ such that the product of the $k+1$ consecutive integers ending at $n$ divides the central binomial coefficient?
    
    \[
    \prod_{i=0}^{k}(n-i)\mid\binom{2n}{n}.
    \]

## Source or original work

    Paul Erdős and Ronald L. Graham, Old and new problems and results in combinatorial number theory, Monographies de L’Enseignement Mathématique 28 (1980), §8, p. 76.

## Definitions and assumptions

    The integer $n$ may depend on $k$. The condition $n>k$ makes every factor positive. When $k=0$, the product consists only of $n$.

## Source attribution

Authors: Paul Erdős, Ronald L. Graham

Location: Section 8, printed p. 76, final displayed question. The accompanying remark continues at the top of p. 77.

Paul Erdős and Ronald L. Graham posed the question. Carl Pomerance proved results for individual offsets and for products above the index. Kevin Ford and Sergei Konyagin determined the positive density for divisibility by fixed powers of the index. Ralf Stephan created the OEIS witness entry, with later extensions by several contributors. Justin Dehorty formalized the small-prime barrier. The Formal Conjectures Authors formalized the question.

Previous manuscript commit: `7d8b0ea608f965e177ed6ff262cd5f8e9e3c58c0`

## 中文题名

Erdős–Graham 关于连续整数连乘积整除中心二项式系数的问题（E396）

## 中文题面

对每个非负整数 $k$，是否存在整数 $n>k$，使以 $n$ 结尾的 $k+1$ 个连续整数之积整除中心二项式系数？

\[
\prod_{i=0}^{k}(n-i)\mid\binom{2n}{n}.
\]

## 中文假设

整数 $n$ 可依赖于 $k$。条件 $n>k$ 保证每个因子都是正整数。当 $k=0$ 时，乘积只有因子 $n$。

## 中文来源说明

Paul Erdős 与 Ronald L. Graham，《组合数论中的新旧问题与结果》，Monographies de L’Enseignement Mathématique 第 28 卷（1980 年），第 8 节第 76 页。
