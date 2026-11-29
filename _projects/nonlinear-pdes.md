---
layout: page
title: New Phenomena in Nonlinear PDEs
description: Rogue waves, soliton gases, and universality in large collections of interacting solitons
img: assets/img/nonlinear-pdes/three-soliton-snapshots.png
importance: 0
category: work
math: true
---

What happens when many solitons interact? We are dedicated to the discovery and rigorous mathematical analysis of new nonlinear phenomena such as extreme concentration, deterministic and random soliton gases, and collective transport.

## Extreme Concentration

For multi-soliton solutions of the focusing nonlinear Schrödinger equation

$$
i\psi_t+\frac{1}{2}\psi_{xx}+|\psi|^2\psi=0,
$$

the amplitude satisfies the sharp upper bound

$$
|\psi_N(x,t)|\leq 2\sum_{j=1}^{N}\operatorname{Im}(\lambda_j)
\quad\text{for all }x,t.
$$

Here $$\{\lambda_j\}_{j=1}^{N}\subset\mathbb{C}_+$$ are the discrete eigenvalues of the associated Zakharov–Shabat operator in the upper half-plane (see the first reference below). An $$N$$-soliton solution that attains this bound is called an **extremal $$N$$-soliton solution**.

- [Soliton synchronization](https://arxiv.org/abs/2507.01253) with M. Girotti, T. Grava, R. Jenkins, G. Mazzuca, and M. Yattselev.

  We construct $$N$$-soliton solutions whose component solitons are well separated at $$t=0$$ and tuned to collide at the spatial origin at $$t=1$$.

<figure>
  <a href="{{ '/assets/img/nonlinear-pdes/three-soliton-snapshots.png' | relative_url }}">
    <img
      class="img-fluid"
      src="{{ '/assets/img/nonlinear-pdes/three-soliton-snapshots.png' | relative_url }}"
      alt="Three peaks on the left approach, form one central peak of height 6, and separate into three peaks on the right."
      width="3380"
      height="836"
      loading="lazy"
    >
  </a>
  <figcaption>
    Three solitons before, during, and after collision. The yellow curve is at <i>t</i> = 0.7, the blue curve at <i>t</i> = 1.0, and the red curve
    at <i>t</i> = 1.3.
  </figcaption>
</figure>

<figure>
  <a href="{{ '/assets/img/nonlinear-pdes/fifty-soliton-collision.png' | relative_url }}">
    <img
      class="img-fluid"
      src="{{ '/assets/img/nonlinear-pdes/fifty-soliton-collision.png' | relative_url }}"
      alt="Sharp, regularly spaced blue peaks trace a smooth red envelope centered at zero."
      width="3450"
      height="744"
      loading="lazy"
    >
  </a>
  <figcaption>
    Rescaled amplitude at the collision time <i>t</i> = 1 for 50 solitons with equally spaced velocities. The red curve shows the predicted envelope.
  </figcaption>
</figure>

<figure>
  <a href="{{ '/assets/img/nonlinear-pdes/fifty-soliton-random-collision.png' | relative_url }}">
    <img
      class="img-fluid"
      src="{{ '/assets/img/nonlinear-pdes/fifty-soliton-random-collision.png' | relative_url }}"
      alt="The central blue peak still reaches the red envelope, while the surrounding blue peaks are irregular and mostly smaller."
      width="3182"
      height="824"
      loading="lazy"
    >
  </a>
  <figcaption>
    The same collision at <i>t</i> = 1 with random perturbations to the velocities. The central peak persists while the surrounding peaks change.
  </figcaption>
</figure>

- [Painlevé universality](https://arxiv.org/abs/2602.05101) with A. Gkogkou and G. Mazzuca.

  In this paper, we construct extremal solutions in greater generality and establish two kinds of probabilistic universality. In one spectral regime, the rescaled extremal profiles converge to the Rogue Wave of Infinite Order discovered by D. Bilman, L. Ling, and P. D. Miller ([*Duke Math. J.* **169** (2020), 671–760](https://doi.org/10.1215/00127094-2019-0066)). In a different spectral regime, we discover a new extremal profile governed by Painlevé V. In each regime, the limiting profile is robust to the choice of random spectral distributions within the hypotheses of the paper.

<figure>
  <div class="row">
    <div class="col-md-6">
      <a href="{{ '/assets/img/nonlinear-pdes/painleve-iii-rogue-wave.png' | relative_url }}">
        <img
          class="img-fluid"
          src="{{ '/assets/img/nonlinear-pdes/painleve-iii-rogue-wave.png' | relative_url }}"
          alt="Averaged profiles for 50, 100, and 200 solitons cluster around the dashed Painlevé III rogue-wave profile."
          width="680"
          height="396"
          loading="lazy"
        >
      </a>
    </div>
    <div class="col-md-6">
      <a href="{{ '/assets/img/nonlinear-pdes/painleve-v-rogue-wave.png' | relative_url }}">
        <img
          class="img-fluid"
          src="{{ '/assets/img/nonlinear-pdes/painleve-v-rogue-wave.png' | relative_url }}"
          alt="Averaged profiles for 50, 100, and 200 solitons cluster around the dashed Painlevé V rogue-wave profile."
          width="678"
          height="398"
          loading="lazy"
        >
      </a>
    </div>
  </div>
  <figcaption>
    The Rogue Wave of Infinite Order (Painlevé III) and the Painlevé V rogue wave, each compared with rescaled extremal solutions for 50, 100,
    and 200 solitons averaged over ten realizations. From the top panels of
    <a href="https://arxiv.org/html/2602.05101#S1.F1">Figure 1 of Gkogkou, Mazzuca, and McLaughlin</a> (CC BY 4.0).
  </figcaption>
</figure>

## Deterministic Formation of a Soliton Gas

V. E. Zakharov ([*Sov. Phys. JETP* **33** (1971), 538–541](https://jetp.ras.ru/cgi-bin/dn/e_033_03_0538.pdf)) proposed treating a dilute collection of KdV solitons as a gas. Between collisions, a soliton travels at its own speed. Each pairwise collision shifts its position, and the accumulation of these shifts changes its effective velocity through the gas. Zakharov used this picture to derive a kinetic equation for the evolution of the soliton density. This raises a question for the underlying PDE: how does such a gas arise from a sequence of exact soliton solutions?

- [Rigorous Asymptotics of a KdV Soliton Gas](https://doi.org/10.1007/s00220-021-03942-1) with M. Girotti, T. Grava, and R. Jenkins.

  We construct and analyze a class of KdV solutions first identified by S. Dyachenko, D. Zakharov, and V. Zakharov ([*Physica D* **333** (2016), 148–156](https://doi.org/10.1016/j.physd.2016.04.002)) as primitive potentials. We show that they arise as soliton-gas limits as $$N\to\infty$$, with eigenvalues filling a spectral interval and norming constants of size $$\mathcal{O}(1/N)$$. The subsequent long-time analysis of this limiting gas reveals its modulated elliptic-wave regime.

- [The Formation of a Soliton Gas Condensate for the Focusing Nonlinear Schrödinger Equation](https://doi.org/10.1017/jnw.2025.10016) with A. Gkogkou and G. Mazzuca.

  We construct a deterministic sequence of $$N$$-soliton solutions of the focusing NLS equation with norming constants bounded away from zero. Rather than first letting $$N \to \infty$$ and then using large-time asymptotics to demonstrate the formation of a soliton gas, we show that a dense gas forms on a fixed space-time window and is described by an elliptic-wave profile. In other words, we establish the formation of a soliton gas directly from the accumulation of a large collection of solitons.

## Collective Transport

The gas and condensate above arise as limits of many interacting solitons. How does such a background affect the motion of an additional soliton? In a dense gas for the modified Korteweg–de Vries equation, the passing soliton shifts the phase of the background wave, and its own velocity oscillates as it travels through the gas. Its average velocity satisfies the kinetic velocity equation to leading order, linking the motion of one soliton to a macroscopic law for transport.

- [Soliton versus the gas](https://arxiv.org/abs/2205.02601) with M. Girotti, T. Grava, R. Jenkins, and A. Minakov.

<figure>
  <details>
    <summary>Show the soliton gas animation</summary>
    <img
      class="img-fluid"
      src="{{ '/assets/video/nonlinear-pdes/soliton-gas.gif' | relative_url }}"
      alt="A single tall soliton starts to the left of an oscillating soliton gas and travels through it."
      width="720"
      height="374"
      loading="lazy"
    >
  </details>
  <figcaption>
    A single soliton starts far from a dense soliton gas. The animation follows the soliton as it enters and interacts with the gas.
  </figcaption>
</figure>

## The probabilistic theory of soliton gases

M. Girotti, T. Grava, K. D. McLaughlin, and J. Najnudel, “[Law of Large Numbers and Central Limit Theorem for Random Sets of Solitons of the Focusing Nonlinear Schrödinger Equation](https://doi.org/10.1215/00127094-2025-0050),” *Duke Mathematical Journal* **175**, no. 7 (2026), 1265–1304. [arXiv](https://arxiv.org/abs/2411.17036)

In the focusing nonlinear Schrödinger equation, we build a random solution by sampling the scattering eigenvalues independently from a common distribution. A law of large numbers shows that the wave field and its squared amplitude converge in mean on compact regions of space and time. The limiting wave is a deterministic soliton gas obtained by averaging the spectral data before applying inverse scattering. A central limit theorem describes the Gaussian fluctuations around this limit at the inverse-square-root scale in the number of solitons. We also compute how fluctuations at two points in space and time are correlated.

## Open questions

How rare is a peak whose amplitude grows in proportion to the number of solitons? Given that such a peak occurs, does its waveform have a universal shape? We also ask how random fluctuations affect the transitions between distinct large-scale wave patterns.

The movie below shows what happens when the fastest of three solitons arrives late. The collision still produces a large peak, below the extremal bound.

<figure>
  <video
    class="w-100"
    controls
    playsinline
    preload="none"
    poster="{{ '/assets/img/nonlinear-pdes/three-soliton-comparison-poster.png' | relative_url }}"
    aria-label="Synchronized and slightly desynchronized three-soliton collisions"
    aria-describedby="three-soliton-movie-caption"
  >
    <source src="{{ '/assets/video/nonlinear-pdes/three-soliton-comparison.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption id="three-soliton-movie-caption">
    The solid line shows the synchronized extremal solution. The dashed line shows the solution with the fastest soliton delayed.
    The peak amplitudes in the movie are 6.000 and 3.994, respectively.
  </figcaption>
</figure>
