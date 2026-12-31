# Nonanalyticity of speed and harmonic dimension on Galton–Watson trees

Zirun Nie · Qiuzhen College, Tsinghua University · Version 2.0, 31 December 2026

[Paper](https://ghoulrabbit.github.io/galton-watson-speed-nonanalyticity/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/galton-watson-speed-nonanalyticity/) · [Version 2.0](https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v2.0) · [Version 1.0](https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v1.0)

We answer Question 2.2 of Lyons, Pemantle and Peres in the negative and characterize analyticity at simple random walk. Conditional on survival, speed, averaged escape and the dimension of harmonic measure are real analytic at parent weight one exactly when the root has probability zero of a single infinite child subtree. The dimension result assumes the logarithmic moment needed for finiteness.

## Problem and results

Is the speed of biased random walk on a leafless Galton–Watson tree real analytic throughout the transient regime? Which offspring laws give analytic speed, averaged escape and dimension of harmonic measure at simple random walk?

Consider any supercritical Galton–Watson tree conditional on survival. Let p be the conditional probability that the root has exactly one child with infinite descendants. When p &gt; 0, each of the three functions is smooth at parent weight one with Taylor radius zero and Borel radius 2π log(1/p). Speed and escape allow infinite mean. For harmonic dimension the hypothesis is E log(1+Z) &lt; ∞.

On a leafless tree with minimum offspring k, speed is holomorphic for |λ| &lt; k. Harmonic dimension is holomorphic for |λ| &lt; 1. When p &gt; 0 all three Taylor radii at each real center 0 ≤ a &lt; 1 equal 1−a.

The derivative asymptotics give explicit amplitudes and phases. Along the imaginary radii the growth of the Borel transforms is quadratic for speed, linear for dimension and logarithmic for averaged escape. With leaves, the proof computes the contribution of finite excursions to the speed amplitude and the transition from zero to positive speed.

Version 1.0 gave counterexamples supported on one and a sufficiently large integer. Version 2.0 uses a cotangent estimate for series and parallel composition, a trace identity and bounds independent of the offspring cut-off to obtain the general classification.

## Galton–Watson 树上游走速度与调和测度维数的非解析性

Lyons、Pemantle 和 Peres 在 1997 年问题 2.2 中问，无叶 Galton–Watson 树上的游走速度在整个暂态区间是否总是实解析。答案为否。对任意超临界 Galton–Watson 树，在树存活的条件下，记根节点恰有一棵无限子树的概率为 p。速度、平均逃逸概率和调和测度的维数在简单随机游走处实解析，当且仅当 p=0。若 p&gt;0，三者在这一点无限次可微，Taylor 半径均为零，Borel 半径均为 2π log(1/p)。速度与平均逃逸概率允许子代均值无穷。维数结论要求子代数有有限对数矩。

## Problem sources and related work

- [Lyons, Pemantle and Peres, 1997, Question 2.2, p. 229](https://rdlyons.pages.iu.edu/pdf/opentree7.pdf#page=7)
- [Authors’ correction of the bias interval in Question 2.2](https://rdlyons.pages.iu.edu/errata/opentree1.pdf)
- [Lyons, Pemantle and Peres, 1996, §6, Question 2](https://rdlyons.pages.iu.edu/pdf/biased7.pdf#page=16)
- [Bowditch and Tokushige, differentiability of the speed](https://arxiv.org/abs/1906.07913)
- [Bowditch and Tokushige, 2021 retraction of the analyticity claim](https://doi.org/10.1214/21-ECP437)
- [Shmalo, Escape, speed and harmonic dimension on Galton–Watson trees, Theorems 1.1 and 1.3](https://github.com/yspennstate/escape-speed-and-harmonic-dimension-on-galton-watson-trees/tree/349989fdb87fa3601c07d44de6a5fb1d515ca235)
- [Aïdékon, stationary formula for speed, Theorem 1.1](https://arxiv.org/abs/1111.4313)
- [Lin, harmonic measure, equations (7) and (8)](https://arxiv.org/abs/1707.01811)
- [Shmalo, analyticity of harmonic dimension, Open problem 1](https://github.com/yspennstate/the-dimension-of-harmonic-measure-on-galton-watson-trees-increases-strictly-with-the-bias/tree/0ccfc44d2cd17127de65494492062098b432c664)
- [Nie, speed formula without a moment condition, Proposition 2.1](https://github.com/GhoulRabbit/galton-watson-speed-offspring-comparisons/tree/2a2df912686006bee8c3b0793e7e5bee0ef219a5)

## Verification

The paper gives analytic proofs. The estimates cover arbitrary finite offspring counts without a uniform bound and include cancellation in the scalar averages. No formal proof assistant verification is included.

## Search terms

- Lyons Pemantle Peres question 2.2 speed analytic Galton Watson tree
- biased random walk on a Galton Watson tree analyticity speed
- harmonic measure dimension bias smoothness Gevrey regularity
- 随机树上偏置随机游走的速度是否实解析 调和测度的维数
- Galton Watson averaged escape probability Taylor series single child
- Galton Watson speed harmonic dimension simple random walk Borel radius
- Galton–Watson 树平均逃逸概率解析性 速度 调和测度维数

## Citation

Zirun Nie. Nonanalyticity of speed and harmonic dimension on Galton–Watson trees. Preprint, version 2.0, 31 December 2026. https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v2.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@misc{Nie2026GaltonWatsonSpeedNonanalyticity,
  author = {Nie, Zirun},
  title = {{Nonanalyticity of speed and harmonic dimension on Galton–Watson trees}},
  year = {2026},
  note = {Preprint, version 2.0},
  url = {https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v2.0}
}
```
