# Prescribed algebraic numbers as degree Turán densities

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/algebraic-degree-turan-densities/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/algebraic-degree-turan-densities/) · [Version 1.0](https://github.com/GhoulRabbit/algebraic-degree-turan-densities/tree/v1.0)

We prove Tang and Zhou’s Conjecture 6.1 for every k > ℓ ≥ 2. Every real algebraic number in [0,1) is the minimum ℓ-degree Turán density of a finite family of k-graphs, including the codegree case.

## The finite-family degree problem

Can every rational number in [0,1) be realized as the minimum ℓ-degree Turán density of a finite family of k-graphs, even when 2ℓ ≤ k?

Tang and Zhou proved rational realization for 2ℓ > k. When 2ℓ ≤ k, two monochromatic ℓ-sets can occur in the same edge and demand conflicting cyclic tests. Requiring distinct marks on the completing vertices removes the conflict. The proof accounts exactly for the fraction of completions this excludes.

Theorem 1.1 prescribes the number itself. For example, for the same k and ℓ, two finite families realize (2−√2)/4 and (2+√2)/4. The numbers generate the same field. The theorem of Xiao and Yang prescribes a number field with a single forbidden graph. The family here may contain more than one graph.

With at least two completing vertices, bilinear equations for the powers of a root encode an arbitrary algebraic number. With just one completing vertex, clique bounds in graph links give a chain of geometric mean inequalities. A continued fraction estimate gives a bound on the order of the forbidden graphs independent of the degree excess.

The same family gives this value for the independent vertex-set density and every uniformity test system supported on exactly ℓ positions. Li and Liu proved simultaneous realization for real numbers when arbitrary families are allowed.

## 指定实代数数的最小度图兰密度

有限禁图族的最小度图兰密度能否取遍实代数数？对所有 k > ℓ ≥ 2 和区间 [0,1) 内的每个实代数数，定理 1.1 构造了一个有限的 k 一致超图族，使其最小 ℓ 度图兰密度恰为指定值。唐和周的猜想 6.1 针对有理数，原文证明了 2ℓ > k 的情形。这里同时处理 2ℓ ≤ k 的重叠限制和只需补一个顶点的共度情形。同一族还使所有恰好涉及 ℓ 个位置的均匀性测试取得相同密度。单个禁图的要求更强。

## Problem and related results

- [Tang and Zhou, Conjecture 6.1, p. 15](https://arxiv.org/pdf/2609.18927#page=15)
- [Gao, Pikhurko, Rong and Sun, rational codegree densities](https://arxiv.org/abs/2601.00758)
- [Xiao and Yang, Theorems 1.1 and 4.3](https://arxiv.org/abs/2611.41011v2)
- [Li and Liu, Theorem 1.3](https://arxiv.org/abs/2610.07049v3)
- [Xiao and Yang, denseness of single degree spectra](https://arxiv.org/abs/2612.20082)

## Verification

The proofs are in the paper. Version 1.0 has no computational supplement or Lean formalization.

## Citation

Zirun Nie. Prescribed algebraic numbers as degree Turán densities. Preprint, version 1.0, 29 December 2026. https://github.com/GhoulRabbit/algebraic-degree-turan-densities/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)
