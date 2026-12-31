# Nonanalyticity of speed and harmonic dimension on Galton–Watson trees

Zirun Nie · Qiuzhen College, Tsinghua University · Version 3.0, 31 December 2026

[Paper](https://ghoulrabbit.github.io/galton-watson-speed-nonanalyticity/paper.pdf) · [Repository PDF](paper.pdf) · [Source](paper.tex) · [Paper page](https://ghoulrabbit.github.io/galton-watson-speed-nonanalyticity/) · [Version 3.0](https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v3.0) · [Version 2.0](https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v2.0) · [Version 1.0](https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v1.0)

We answer Question 2.2 of Lyons, Pemantle and Peres in the negative and characterize analyticity at simple random walk. Conditional on survival, speed, averaged escape and the dimension of harmonic measure are real analytic at parent weight one exactly when the root has probability zero of a single infinite child subtree. The dimension result assumes the logarithmic moment needed for finiteness. We also determine the Taylor radii of the escape on a fixed typical tree, and prove sharp growth estimates for its individual Taylor coefficients, answering Shmalo’s fourth and fifth open problems.

## Problem and results

Is the speed of biased random walk on a leafless Galton–Watson tree real analytic throughout the transient regime? Which offspring laws give analytic speed, averaged escape and dimension of harmonic measure at simple random walk? What are the Taylor radii of the escape probability on a fixed typical tree? How large is each Taylor coefficient of the random escape almost surely and in finite moment norms?

Consider any supercritical Galton–Watson tree conditional on survival. Let p be the conditional probability that the root has exactly one child with infinite descendants. When p &gt; 0, each of the three functions is smooth at parent weight one with Taylor radius zero and Borel radius 2π log(1/p). Speed and escape allow infinite mean. For harmonic dimension the hypothesis is E log(1+Z) &lt; ∞.

On a leafless tree with minimum offspring k, speed is holomorphic for |λ| &lt; k. Harmonic dimension is holomorphic for |λ| &lt; 1. When p &gt; 0 all three Taylor radii at each real center 0 ≤ a &lt; 1 equal 1−a.

The derivative asymptotics give explicit amplitudes and phases. Along the imaginary radii the growth of the Borel transforms is quadratic for speed, linear for dimension and logarithmic for averaged escape. With leaves, the proof computes the contribution of finite excursions to the speed amplitude and the transition from zero to positive speed.

Version 1.0 gave counterexamples supported on one and a sufficiently large integer. Version 2.0 uses a cotangent estimate for series and parallel composition, a trace identity and bounds independent of the offspring cut-off to obtain the general classification.

Version 3.0 determines the Taylor radii of the random escape. For nonconstant reduced offspring with minimum k, almost surely the circle |λ| = k is a natural boundary. The radius is k−|z| at every interior complex center z and zero at every real transient center λ ≥ k.

At each fixed real transient center λ ≥ k with λ &gt; 1, the jth root of the absolute Taylor coefficient divided by log j converges almost surely to 1/(R λ log λ). The same limit holds with any fixed positive moment of order r, raised to the power 1/r, in place of the absolute value. Here R = π for λ &gt; k and R ≈ 4.83236153 at λ = k &gt; 1.

At λ = k = 1, write Xⱼ for the jth Taylor coefficient and α = log(1/p). Almost surely |Xⱼ|^(1/j)/j tends to 1/(4πeα). For any fixed r &gt; 0, (E|Xⱼ|ʳ)^(1/(rj))/j tends to max(r,1/2)/(2πeα). The transition at exponent 1/2 comes from the square of harmonic flow in the derivative along a path.

The moment formulas extend to arbitrary orders rⱼ → ∞. For λ &gt; 1, the jth root of the norm at order rⱼ is asymptotic to log(jrⱼ)/(R λ log λ). At λ = k = 1 it is asymptotic to (jrⱼ)^(1−1/j)/(2πeα).

The paper also determines upper tail rates. Above bias one put Γ = R λ log λ. For y &gt; 1/Γ, the probability that |Xⱼ|^(1/j) ≥ y log j is exp(−j^(Γ y + o(1))). At λ = k = 1, the rate has two thresholds, 1/(4πeα) and 1/(4πα).

## Galton–Watson 树上游走速度与调和测度维数的非解析性

Lyons、Pemantle 和 Peres 在 1997 年问题 2.2 中问，无叶 Galton–Watson 树上的游走速度在整个暂态区间是否总是实解析。答案为否。对任意超临界 Galton–Watson 树，在树存活的条件下，记根节点恰有一棵无限子树的概率为 p。速度、平均逃逸概率和调和测度的维数在简单随机游走处实解析，当且仅当 p=0。若 p&gt;0，三者在这一点无限次可微，Taylor 半径均为零，Borel 半径均为 2π log(1/p)。速度与平均逃逸概率允许子代均值无穷。维数结论要求子代数有有限对数矩。第三版解答了 Shmalo 第四问和第五问。删去有限分枝后，若子代数非常数，最小值为 k，则在同一棵典型树上，逃逸概率的自然边界为圆 |λ|=k，盘内任一复中心 z 的泰勒半径恰为 k−|z|，所有大于等于 k 的暂态实中心半径均为零。对每个给定的暂态实中心 λ≥k 且 λ&gt;1，逃逸概率第 j 阶泰勒系数的绝对值开 j 次方再除以 log j，几乎必然收敛到 1/(R λ log λ)。在 λ&gt;k 时 R=π，在 λ=k&gt;1 时 R≈4.83236153。绝对值换成任一固定有限阶矩范数，极限相同。当 λ=k=1 时，令 α=log(1/p)，记第 j 阶系数为 Xⱼ。几乎必然，|Xⱼ|^(1/j)/j 收敛到 1/(4πeα)。对每个 r&gt;0，(E|Xⱼ|ʳ)^(1/(rj))/j 收敛到 max(r,1/2)/(2πeα)。矩阶在 1/2 处出现转折，来自路径导数中的调和流平方。矩阶随 j 以任意速度趋于无穷时，文中也给出了渐近等价式。在 λ&gt;1 时记 Γ=R λ log λ。若 y&gt;1/Γ，|Xⱼ|^(1/j) 达到 y log j 的概率为 exp(−j^(Γ y + o(1)))。在 λ=k=1 时，右尾概率的指数率在 1/(4πeα) 和 1/(4πα) 处转折。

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
- 随机树上偏置随机游走的速度是否实解析 调和测度的维数
- Galton Watson speed harmonic dimension simple random walk Borel radius
- Galton Watson tree Taylor radius escape probability fixed typical tree Shmalo open problem 4
- quenched escape probability natural boundary Taylor coefficients Galton Watson
- Shmalo open problem 5 individual Taylor coefficient estimates Galton Watson escape probability
- 随机树逃逸概率泰勒系数 几乎处处增长 逐阶精确常数
- Galton Watson biased random walk escape Taylor coefficients upper tail large deviations quenched

## Citation

Zirun Nie. Nonanalyticity of speed and harmonic dimension on Galton–Watson trees. Preprint, version 3.0, 31 December 2026. https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v3.0

[Citation file](CITATION.cff) · [File checksums](SHA256SUMS)

```bibtex
@misc{Nie2026GaltonWatsonSpeedNonanalyticity,
  author = {Nie, Zirun},
  title = {{Nonanalyticity of speed and harmonic dimension on Galton–Watson trees}},
  year = {2026},
  note = {Preprint, version 3.0},
  url = {https://github.com/GhoulRabbit/galton-watson-speed-nonanalyticity/tree/v3.0}
}
```
