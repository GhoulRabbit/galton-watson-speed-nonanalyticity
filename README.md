# Nonanalyticity of speed and harmonic dimension on Galton–Watson trees

Zirun Nie · Qiuzhen College, Tsinghua University · Version 1.0, 31 December 2026

[Paper](https://ghoulrabbit.github.io/galton-watson-speed-nonanalyticity/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/galton-watson-speed-nonanalyticity/) · [Version 1.0](https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v1.0)

We answer Question 2.2 of Lyons, Pemantle and Peres in the negative. The speed of biased random walk on a leafless Galton–Watson tree can be smooth and have Taylor radius zero at simple random walk. The same bounded offspring laws give this singularity for the dimension of harmonic measure.

## The original questions

At each vertex, give the edge to the parent weight $\lambda$ and each edge to a child weight one. Let $m>1$ be the mean offspring number.

- Lyons, Pemantle and Peres, [*Biased random walks on Galton–Watson trees*, §6, Question 2](https://rdlyons.pages.iu.edu/pdf/biased7.pdf#page=16), 1996, ask how smooth the speed and dimension are as functions of the bias.
- Their [1997 problem list, p. 229, Question 2.2](https://rdlyons.pages.iu.edu/pdf/opentree7.pdf#page=7) asks whether the speed is real analytic for $0<\lambda<m$. The [authors' errata](https://rdlyons.pages.iu.edu/errata/opentree1.pdf) specify this open interval.

**中文原题**　对没有叶子的 Galton–Watson 随机树，向父节点移动的权重为 $\lambda$，向每个子节点移动的权重为 $1$。假设子代数的均值为 $m>1$。游走速度在 $0<\lambda<m$ 上是否总是实解析？速度和调和测度的维数对偏置参数有多光滑？

**本稿结果**　1997 年问题 2.2 的答案为否。取充分大的整数 $d$，以概率 $p$ 生一个子节点，以概率 $1-p$ 生 $d$ 个。对每个 $0<p<1$，在简单随机游走对应的 $\lambda=1$ 处，速度和调和测度的维数都无限次可微，Taylor 级数的收敛半径均为零。两者的 Borel 变换收敛半径都恰为 $2\pi\log(1/p)$。文中给出高阶导数主项的振幅和相位。

## Main results

For each sufficiently large integer $d$, take an offspring law with one child with probability $p$ and $d$ children with probability $1-p$. For every $0<p<1$, both the speed $v$ and the dimension $h$ satisfy

$$
\limsup_{j\to\infty}\left(\frac{|g^{(j)}(1)|}{(j!)^2}\right)^{1/j}=\frac{1}{2\pi\log(1/p)},\qquad g=v,h.
$$

[Theorems 1.1 and 1.2](paper.pdf#page=1) also give the leading asymptotics of the derivatives and the radial limits of the Borel transforms at the two ends of their imaginary diameters. In logarithmic bias the leading terms occur in odd orders for speed and in even orders for dimension.

## Relation to prior work

[Bowditch and Tokushige](https://arxiv.org/abs/1906.07913) proved differentiability in the central limit regime. A later claim of analyticity was [retracted](https://doi.org/10.1214/21-ECP437). [Shmalo, Theorems 1.1 and 1.3](https://github.com/yspennstate/escape-speed-and-harmonic-dimension-on-galton-watson-trees/tree/349989fdb87fa3601c07d44de6a5fb1d515ca235) obtained sharp lower bounds for the random escape in finite moment norms and upper bounds on the two scalar functions. The scalar lower bounds require control of cancellation in the averages.

The proof expands the stationary formulas of [Aïdékon](https://arxiv.org/abs/1111.4313) and [Lin](https://arxiv.org/abs/1707.01811) by writing each geometric chain length as a whole number of blocks and an independent remainder. This choice makes the expansion parameter small even when $p$ is near one. For fixed endpoint trees all placements of a given number of blocks between the endpoints share the same leading poles. Their residues add with a common leading sign on each relevant parity. A separate estimate controls chains deeper inside the trees. The two random endpoint trees determine the multiplicative constants in the asymptotics.

**Search terms**　Lyons–Pemantle–Peres Question 2.2, analytic speed of biased random walk, Galton–Watson tree without leaves, Bienaymé tree, harmonic measure dimension, Gevrey regularity, Borel radius, 随机树上偏置随机游走的速度是否实解析，调和测度的维数，高阶导数渐近式。

## Reproduction

The proofs are analytic and are given in the paper. Compile `paper.tex` with Times New Roman and TeX Gyre Termes Math installed. Run `xelatex -interaction=nonstopmode -halt-on-error paper.tex` until the references stabilize.

## Galton–Watson 树上游走速度与调和测度维数的非解析性

Lyons、Pemantle 和 Peres 在 1997 年问题 2.2 中询问，无叶 Galton–Watson 树上的游走速度是否在整个暂态区间实解析。答案为否。取充分大的整数 d，让每个节点以概率 p 生一个子节点，以概率 1−p 生 d 个。对每个 0 &lt; p &lt; 1，游走速度和调和测度的维数在父边权重为 1 处都无限次可微，Taylor 级数收敛半径均为零。两者的 Borel 变换收敛半径都恰为 2π log(1/p)。论文求出了高阶导数主项的振幅和相位。

## Citation

Zirun Nie. Nonanalyticity of speed and harmonic dimension on Galton–Watson trees. Preprint, version 1.0, 31 December 2026. https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v1.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@unpublished{Nie2026TreeNonanalyticity,
  author = {Nie, Zirun},
  title = {Nonanalyticity of speed and harmonic dimension on {Galton--Watson} trees},
  year = {2026},
  note = {Preprint, version 1.0, 31 December 2026},
  url = {https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v1.0}
}
```
