# Finite orthogonality graphs and transfer for systems of bilinear equations

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 29 December 2026

[Paper](https://ghoulrabbit.github.io/finite-rational-orthogonality/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/finite-rational-orthogonality/) · [Version 1.0](https://github.com/GhoulRabbit/finite-rational-orthogonality/tree/v1.0)

## Finite rational orthogonality graphs

For each pair of integers $k\ge1$ and $\ell>4k$, consider the graph whose vertices are real $k$-planes in $\mathbb R^\ell$, with two vertices adjacent when the planes are orthogonal. The infimum of the independence ratios of finite sets of distinct rational planes equals the largest possible invariant measure of a measurable independent family, interpreted as a supremum. No weights or repetitions are needed. The ordinary chromatic number is the same on the rational graph, on the real graph and for measurable colorings of a full-measure set.

For lines this gives the finite comparison in dimensions five and six. In these dimensions the exact infima are $1-5/(4\sqrt{2})$ and $1/2-4/(3\pi)$, respectively, using the [double-cap theorem](https://arxiv.org/abs/2610.27523). For higher ranks Corollary 6.3 uses separately the sharp measurable inequality of [Nowicki and Eve](https://doi.org/10.5281/zenodo.25199613).

## Systems of bilinear equations

Theorem 1.3 transfers arbitrary rational linear conditions on the entries of $XY^{\mathsf T}$, for matrices with $k$ rows and $\ell>4k$ columns. The same grids work for all systems at the given dimensions. In particular the threshold stays linear in $k$ when all $k^2$ entries must vanish. [Kolpakov’s matrix theorem](https://github.com/sashakolpakov/borsuk-finite/blob/534767be356f19f3dfba5ed9281bce87cfa741ec/manuscript/matrices.pdf) assumes $\ell\ge 7k$, $\ell>4h$ and $\ell>2k+2h+2$ for $h$ equations. His [line theorem](https://hexagonmath.org/pdf/2612.08623v2) covers dimensions at least seven.

The proof uses a lattice count, norm estimates for finite Fourier operators, and normalized incidences at odd primes. At two we compare different orbits and pass first one side and then the other to a common limit. A finite mixture of the orbits can be realized by unweighted residue sets.

## Diameter graphs

The last section applies the comparison to [Korsky’s signed translations](https://hexagonmath.org/pdf/2612.05775v1). It improves the exponent from the finite construction of Kolpakov at each sufficiently large fixed alphabet size of the form $2^a-1$. The exponential-in-dimension question in [Kalai’s Problem 2.1](https://arxiv.org/pdf/1505.04952#page=2) remains open in this approach.

The proofs are in the paper. The source compiles with XeLaTeX, Times New Roman and TeX Gyre Termes Math.

## 有限正交图与双线性方程组的转移定理

有理坐标的有限正交图能否恢复实格拉斯曼流形的可测独立比和色数？当 ℓ &gt; 4k 时，互异有理 k 维子空间的有限无权独立比下确界等于可测独立族的不变测度上确界，普通色数等于几乎处处可测色数。对直线，结合双球冠定理得到五维和六维的精确下确界。对 XYᵀ 的任意有理线性条件组，所需列数与方程数无关。

## Citation

Zirun Nie. Finite orthogonality graphs and transfer for systems of bilinear equations. Preprint, version 1.0, 29 December 2026. https://github.com/GhoulRabbit/finite-rational-orthogonality/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@misc{Nie2026FiniteOrthogonality,
  author = {Nie, Zirun},
  title = {Finite orthogonality graphs and transfer for systems of bilinear equations},
  year = {2026},
  note = {Preprint, version 1.0, 29 December 2026},
  url = {https://github.com/GhoulRabbit/finite-rational-orthogonality/tree/v1.0}
}
```
