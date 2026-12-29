# Finite orthogonality graphs and transfer for systems of bilinear equations

Zirun Nie · Qiuzhen College, Tsinghua University · Version 2.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/finite-rational-orthogonality/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/finite-rational-orthogonality/) · [Version 2.0](https://github.com/GhoulRabbit/finite-rational-orthogonality/tree/v2.0) · [Version 1.0](https://github.com/GhoulRabbit/finite-rational-orthogonality/tree/v1.0)

In every dimension, the infimum of the independence ratios of finite sets of distinct real lines is the double-cap measure. In dimension four the orthogonality graph has chromatic number eight. The rational matrix transfer requires only ℓ &gt; 4k columns.

## Problem and results

What is the sharp independence ratio for finite sets of real lines avoiding orthogonal pairs? What is the chromatic number of orthogonality in four dimensions? Do finite rational configurations recover continuous Grassmannian bounds?

In all dimensions ℓ ≥ 2 the finite independence ratio equals the double-cap measure, and the finite fractional chromatic number is its reciprocal. In dimensions three and four the ratios are 1 − 1/√2 and 1/2 − 1/π. Coordinates in ℚ(√2) suffice.

For real lines the ordinary chromatic number equals the measurable covering number on a set of full measure. In dimension four both are eight. The proof compares octahedral colorings over a continuum of incident planes.

For ℓ &gt; 4k the infimum for finite sets of distinct rational k-planes is the measurable independence supremum on the real Grassmannian. The ordinary chromatic numbers on the rational and real graphs both equal the almost everywhere measurable number.

The matrix transfer works for any number h of independent rational linear conditions on the entries of XYᵀ. It reduces a quadratic column requirement to a linear one for h = k². The final application improves the exponent for finite diameter graphs from the signed translations of Korsky.

## 有限正交图与双线性方程组的转移定理

任意维数的实直线正交图中，互异有限点集的独立比下确界等于双球冠测度，有限分数色数上确界为其倒数。三、四维的独立比分别为 1 − 1/√2、1/2 − 1/π。四维的普通色数和几乎处处可测色数均为八。对 ℓ &gt; 4k 的有理 k 维子空间，两项转移也成立。

## Problem sources and related work

- [Kolpakov, Theorem 1 for systems of bilinear equations](https://github.com/sashakolpakov/borsuk-finite/blob/534767be356f19f3dfba5ed9281bce87cfa741ec/manuscript/matrices.pdf)
- [Kolpakov, Theorem 3 and Corollary 13 for lines](https://hexagonmath.org/pdf/2612.08623v2)
- [Ibiapina, Gomes, Pio, Belo and Ferreira, double-cap theorem](https://arxiv.org/abs/2610.27523)
- [Nowicki and Eve, Theorem 10 and Corollary 12](https://doi.org/10.5281/zenodo.25199613)
- [Korsky, signed translations](https://hexagonmath.org/pdf/2612.05775v1)
- [Kalai, Problems 2.1 and 2.2](https://arxiv.org/pdf/1505.04952#page=2)
- [Holmsen and Lee, Theorem 1 on orthogonal four-colorings](https://arxiv.org/abs/1505.02514)

## Verification

The proofs are in the paper. The numerical values use the cited measurable double-cap and Grassmannian inequalities. This edition has no Lean formalization.

## Search terms

- Witsenhausen double cap finite sets independent lines fractional chromatic number
- four dimensional real orthogonal lines chromatic number projective space
- Grassmannian orthogonality graph finite rational independence ratio measurable coloring
- Borsuk finite sets bilinear orthogonality signed translations
- 三维 四维 直线 正交图 有限独立比 双球冠

## Citation

Zirun Nie. Finite orthogonality graphs and transfer for systems of bilinear equations. Preprint, version 2.0, 29 December 2026. https://github.com/GhoulRabbit/finite-rational-orthogonality/tree/v2.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@misc{Nie2026FiniteRationalOrthogonality,
  author = {Nie, Zirun},
  title = {{Finite orthogonality graphs and transfer for systems of bilinear equations}},
  year = {2026},
  note = {Preprint, version 2.0},
  url = {https://github.com/GhoulRabbit/finite-rational-orthogonality/tree/v2.0}
}
```
