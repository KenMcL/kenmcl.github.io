---
layout: page
title: Random Matrix Theory and Applications
description: Extreme eigenvalues, universality in quantum dynamics, and phase transitions in complex matrix models
importance: 0
category: work
math: true
---

Which features of a large system survive as its size grows, and which depend on the details of the model? Our group uses asymptotic analysis to study this question in random matrices and in quantum systems whose dynamics follow random matrix laws.

## Largest eigenvalues of unbalanced Jacobi ensembles

- [On the asymptotic distribution of the largest eigenvalue of unbalanced complex Jacobi ensembles](https://arxiv.org/abs/2611.00577) with G. Didier, A. Gkogkou, and J. Lopez Santander.

**Matrix model.** Let $$X$$ and $$Y$$ be independent $$m\times p$$ and $$n\times p$$ matrices with independent standard complex Gaussian entries. Their Gram matrices $$A=X^*X$$ and $$B=Y^*Y$$ are complex Wishart matrices. The Jacobi matrix is

$$
J=(A+B)^{-1}B.
$$

**Joint eigenvalue density.** The eigenvalues $$\theta_1,\ldots,\theta_p$$ of $$J$$ have density on $$(0,1)^p$$ proportional to

$$
\prod_{i=1}^{p}\theta_i^{\,n-p}(1-\theta_i)^{\,m-p}
\prod_{1\le i<j\le p}|\theta_i-\theta_j|^2.
$$

The imbalance appears in the two exponents. For fixed $$a_\infty,b_\infty>0$$, the paper takes

$$
n-p=b_\infty p,\qquad m-p=a_\infty p^{1+\nu},\qquad \nu\geq0.
$$

When $$\nu>0$$, $$Y$$ keeps a fixed aspect ratio while $$X$$ becomes increasingly tall. The bulk spectrum then contracts toward zero. Its upper edge is of order $$p^{-\nu}$$, and the largest eigenvalue fluctuates on the smaller scale $$p^{-\nu-2/3}$$.

**Tracy–Widom law and finite-size correction.** Even in this shrinking spectral interval, the largest eigenvalue has a type-2 Tracy–Widom limit after centering and scaling, confirming Jiang’s conjecture in the regime studied. In the paper’s edge coordinates, Theorem 3.1 gives

$$
\begin{aligned}
\mathbb P\!\left(\theta_{\max}\leq\varphi_p\!\left(\chi_p^{-1}(s)\right)\right)
&=F_2(s)\left[1-2\widehat C_p\,p^{-2/3}v(s)\right]\\
&\quad+\mathcal O(p^{-1}).
\end{aligned}
$$

The remainder is uniform for $$s$$ bounded below. Here $$F_2$$ is the type-2 Tracy–Widom distribution function, $$\varphi_p$$ and $$\chi_p$$ map between the original spectrum and the rescaled edge, and $$\widehat C_p$$ is the explicit coefficient in equation (4.7). The function $$v$$ is given by the Hastings–McLeod solution $$q$$ of Painlevé II:

$$
v(s)=\frac12\left[\left(\int_s^\infty q(t)^2\,dt\right)^2-q(s)^2\right].
$$

<figure>
  <a href="https://arxiv.org/html/2611.00577v1#S3.F2">
    <img
      class="img-fluid"
      src="https://arxiv.org/html/2611.00577v1/Prediction_error.jpg"
      alt="Two panels compare the errors of the Tracy–Widom approximation and its finite-size correction against the simulated distribution."
      loading="lazy"
    >
  </a>
  <figcaption>
    In the paper’s balanced numerical example (ν = 0, p = 100), the correction reduces the error by about an order of magnitude against the
    empirical distribution estimated from ten million simulations. The upper panel shows the uncorrected error and the lower panel shows the
    corrected error. <a href="https://arxiv.org/html/2611.00577v1#S3.F2">Figure 2 from Didier, Gkogkou, Lopez Santander, and McLaughlin</a>.
  </figcaption>
</figure>

## Universality in quantum operator dynamics

Random matrix laws can emerge from many-body quantum systems with deterministic Hamiltonians. We show that the Green’s functions describing fast operator dynamics have a semicircle limit, with Bessel universality governing the low-frequency behavior for certain hydrodynamic observables. These results also give a way to approximate spectral functions from Lanczos coefficients.

- [Emergent random matrix universality in quantum operator dynamics](https://doi.org/10.1103/r9v1-nxj1) with O. Lunt, T. Kriecherbauer, and C. von Keyserlingk.

## Phase transitions in complex matrix models

As a parameter in the complex quartic matrix model varies, the support of the equilibrium measure can split or gain new arcs. We map the transitions between these regimes and use the topological expansion to count graphs on surfaces of different genera. In related work on complex polynomial potentials, we show that regular regimes persist under small changes in the potential.

- [Phase diagram and topological expansion in the complex quartic random matrix model](https://doi.org/10.1002/cpa.22164) with P. Bleher and R. Gharakhloo.
- [Openness of Regular Regimes of Complex Random Matrix Models](https://arxiv.org/abs/2203.11348) with M. Bertola, P. Bleher, R. Gharakhloo, and A. Tovbis.
