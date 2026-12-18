---
author: 'Lior Isthmus\textsuperscript{1}'
short-author: Lior Isthmus
date: '18 December 2026 (Overview v1.0)'
lang: en
status: Companion overview
overview-version: '1.0'
manuscript-version: '1.1'
bibliography: references.json
link-citations: true
---

<div id="sec:overview-title"></div>

# From hypersurface twistor classes to smooth vacuum germs

Theorem and section numbers refer to [*A two-chirality twistor correspondence for smooth Lorentzian Ricci-flat germs*](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.pdf), version 1.1.

\footnotetext[1]{Email: \href{mailto:lioristhmus@proton.me}{\nolinkurl{lioristhmus@proton.me}}}
\setcounter{footnote}{1}

```{=latex}
% Suppress temporary source paths in the imported figure dictionaries.
\ifdefined\pdfsuppressptexinfo
\pdfsuppressptexinfo=2\relax
\fi
```

\tableofcontents

<div id="sec:smooth-googly"></div>

## 1. The smooth googly problem

Penrose's nonlinear graviton encodes one Weyl chirality [@Penrose1976]. The googly problem asks how both can interact in one twistor construction [@Penrose2015]. A smooth field may vanish to every order at a point and still be nonzero arbitrarily close by. What can replace the Taylor series?

Take two ordinary CR cohomology classes of weights $2$ and $-6$ on the flat hypersurface twistor space. In a weighted domain, coupled reality gives real seeds on $\mathbb R^3$. Three successive contact responses yield the flat scalar and vector inverses. Nonlinear transport solves the constraints with these inverses. Classical Einstein evolution develops the data. No spacetime metric is supplied.

Smallness is required only of the normalized data. By rescaling and extension, every smooth pointed, oriented and time-oriented Lorentzian Ricci-flat four-germ with spin admits a presentation at its physical scale ($\Lambda=0$, Theorem 1.1). Different slices or extensions can give different pairs. The inverse recovers their local comparison class.

\newpage

<div id="sec:cr-classes"></div>

## 2. Two CR classes and the Cauchy seeds

The unit sphere bundle of an oriented Riemannian three-manifold carries a CR structure that records the conformal metric [@LeBrun1984]. Hypersurface twistor geometry also sees the trace-free second fundamental form [@Mason1989; @MasonPenrose1989]. We keep the input space flat. On the marked space

$$
N_0=\mathbb R^3_x\times\mathbb{CP}^1,\qquad
z(s,t)=(s^2-t^2,i(s^2+t^2),2st),
$$

the spin direction $[s:t]$ gives the complex null line spanned by $z$. Put $D=z\cdot\partial_x$. The weight-$m$ tangential Cauchy–Riemann complex $\mathscr E_m^\bullet$ has differentials

$$
d^0u=(\bar\partial u,Du),\qquad
d^1(\alpha,\beta)=\bar\partial\beta-D\alpha,
$$

where $\bar\partial$ acts on the sphere. Its coefficients are smooth with controlled polynomial growth in $x$. Since $z$ is quadratic, the horizontal component $\beta$ has weight $m+2$. The free input is an admitted pair

$$
c=(c_+,c_-)\in
H^1(\mathscr E_2^\bullet)\oplus H^1(\mathscr E_{-6}^\bullet).
$$

At spatial frequency $\xi\ne0$, $D$ becomes multiplication by $i\xi\cdot z$. Its two simple zeros correspond to $\varepsilon n$, where $\rho=|\xi|$, $n=\xi/\rho$ and $\varepsilon=\pm1$. The horizontal component of a coboundary vanishes at each root. The two root values determine the class modulo spatial polynomials (Theorem 3.3).

The lines of weights $4$ and $-4$ at $\varepsilon n$ give transverse trace-free (TT) tensors $U^+_\varepsilon,U^-_\varepsilon$ of helicities $\varepsilon,-\varepsilon$, respectively. With the contour normalization of §3.3 set

$$
\begin{aligned}
 A_\varepsilon&=4i\varepsilon\rho\,U^+_\varepsilon+
             \frac{i\varepsilon}{4\rho^3}U^-_\varepsilon,\\
 \widehat q&=A_++A_-,\qquad
 \widehat p=-\frac{i\rho}{2}(A_+-A_-).
\end{aligned}
$$

The two weights obey the coupled reality condition

$$
\frac{U^-_\varepsilon(\xi)}{16\rho^4}
=\overline{U^+_{-\varepsilon}(-\xi)}.
$$

It gives $A_-(\xi)=\overline{A_+(-\xi)}$. Both classes contribute to each real seed, $q$ for the metric and $p$ for momentum. The inverse separates the helicities of $\widehat q/2+i\varepsilon\widehat p/\rho$ (Theorem 3.6).

Fix $-1<\gamma<-1/2$. For root data $b\in\mathscr W_\gamma$ (Definition 3.5), use the locally integrable Fourier extension at zero. The seeds $q,p$ have spatial orders $\gamma,\gamma-1$, with each derivative lowering the order by one.

Root values miss polynomial classes. Let $e$ be a closed cochain pair with root data $b\in\mathscr W_\gamma$. By Theorem 3.10, $e$ differs from the canonical lift of $b$ by an actual coboundary $d^0u$ if and only if $\kappa_+(e)=\kappa_-(e)=0$. Test $\kappa_+$ in its polynomial quotient. Admission requires both obstructions to vanish and the seeds to be small in a fixed finite set of weighted norms (Definition 3.11).

\newpage

<div id="sec:response"></div>

## 3. Three contact responses and the constraint inverses

How can a response on TT tensors produce even the longitudinal part of a vector inverse?

Take a TT tensor $B$ of spatial order $\gamma-2$. Its harmonic fiber representative and horizontal correction give a closed cochain of weight $-6$. Dualize to weight $2$ on the conjugate sphere. Read the tensor $\mathcal N_- B$ from the conic part of the normalized contact graph. For symmetric curl $\mathsf C$ and dual tensor $T$, at $\xi\ne0$ we have

$$
\widehat T=\frac{i}{8\rho^4}\mathsf C(\xi)\widehat B,\qquad
\widehat{\mathcal N_- B}=4i\mathsf C(\xi)\widehat T
=-\frac{\widehat B}{2\rho^2},
$$

since $\mathsf C(\xi)^2=\rho^2I$ on TT tensors. This auxiliary response is complex-linear and real on real inputs (Proposition 4.10).

<div id="overview:responses-top"></div>

![Three negative responses for each $E_A$. The normalized scalar contraction gives $\Delta^{-1}$. Combining it componentwise with the partial trace gives the York inverse $\Delta_L^{-1}$ (Lemma 4.11 and Theorem 4.12).](figures/three-contact-responses.png){#fig:responses width=96%}

Let $E_1,\ldots,E_5$ be an orthonormal basis of trace-free symmetric tensors. With $\Pi$ the TT projector, $\rho^4\Pi(\xi)$ is polynomial. The corresponding differential operator $\mathcal R_4$ starts each chain in [Figure 1](#overview:responses-top). For a scalar $g$ of spatial order $\gamma-2$ the successive tensors satisfy

$$
\widehat F_A^{(j)}=\left(-\tfrac12\right)^j
\rho^{4-2j}\Pi(\xi)E_A\widehat g,\qquad 0\le j\le3.
$$

Three steps take the Fourier order from $4$ to $-2$. The low-frequency bounds give spatial orders $\gamma-6+2j$, so each new input is admissible. Decay removes the polynomial ambiguity at zero.

Since $\operatorname{tr}\Pi=2$, the contraction $4\sum_A E_A:F_A^{(3)}$ has multiplier $-\rho^{-2}$. The partial trace $\sum_j\Pi_{ij,kj}=(I-n\otimes n)_{ik}$ gives the multiplier $-(I-n\otimes n)/(8\rho^2)$. Taking twice this term plus $3/4$ of the scalar multiplier times $I$ yields $-\rho^{-2}(I-\tfrac14 n\otimes n)$, including the longitudinal coefficient. Theorem 4.12 gives the decaying inverse

$$
\mathsf G_0^{\mathrm{src}}=
\operatorname{diag}(-\tfrac12\Delta^{-1},\Delta_L^{-1}),
\qquad \Delta_L=\Delta+\tfrac13\nabla\operatorname{div}.
$$

\newpage

<div id="sec:constraints"></div>

## 4. From the constraints to a vacuum spacetime

The seeds are divergence-free and trace-free for the Euclidean metric $\delta$. The vacuum constraints use the unknown metric $h$. Correct the seed $s=(q,p)$ by a scalar and a vector $y=(u,W)$, setting

$$
h=\delta+q+u\delta,\qquad K=\operatorname{TF}_h(p+L_0W).
$$

Here $L_0W=\operatorname{TF}_\delta\mathcal L_W\delta$ and $\operatorname{div}_\delta L_0=\Delta_L$. This enforces the spatial gauge $\operatorname{div}_\delta\operatorname{TF}_\delta h=0$ and maximality $\operatorname{tr}_hK=0$. For $Z=(s,y)$ the constraints are

$$
\mathcal F(Z)=\bigl(R(h)-|K|_h^2,\operatorname{div}_hK\bigr)=0.
$$

Why $\Lambda=0$? The [Einstein constraint](https://github.com/lioristhmus/global-twistor-sources/blob/v1.0.1/paper/manuscript.md?plain=1#L690-L696) on a maximal slice is $R(h)-|K|_h^2=-2\Lambda$. On the auxiliary $\mathbb R^3$, the [weighted decay](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L7297-L7308) of $h-\delta$ and $K$ makes the left side tend to zero at infinity.

Write $\mathsf A_Z=D_y\mathcal F_Z$ and $\mathsf B_Z=D_s\mathcal F_Z$. At the flat state $\mathsf A_0=\operatorname{diag}(-2\Delta,\Delta_L)$. The contractions in [Figure 1](#overview:responses-top) give its exact inverse on weighted smooth fields. This identity defines a bounded composite on the base Hölder spaces even though the encoder takes four derivatives. For small $Z$ the norm of $\mathsf G_0^{\mathrm{src}}(\mathsf A_Z-\mathsf A_0)$ there is below $1/2$. A Neumann series gives $\mathsf A_Z^{-1}$.

Let $s(\tau)$ run from zero to the desired seed. Starting at $y(0)=0$, cancel the change in the constraint defect by solving

$$
\dot y=-\mathsf A_Z^{-1}\mathsf B_Z\dot s,\qquad
\frac{\mathrm d}{\mathrm d\tau}\mathcal F(Z)=
\mathsf B_Z\dot s+\mathsf A_Z\dot y=0.
$$

The initial defect vanishes. Picard iteration on the radial path converges at the base order (Theorem A.14). Its limit solves the constraints and satisfies the higher estimates. Finite iterates may have a defect. Piecewise $C^1$ paths in the seed ball with the same endpoints give the same solution.

Each state also defines two chiral spin gradients. Let $\Theta$ identify the spatial tangent bundle with the orthogonal complement of the normal and $P$ denote the spin connection. In an $h$-orthonormal frame $e_a$ the gradients are

$$
\mathbb D_\pm\psi=\sum_{a=1}^3\Theta(e_a)\otimes P^\pm_{e_a}\psi.
$$

Their common symbol determines $h$. The induced Lorentz connection $D$ recovers $K$ from the future normal $N$ by $D_XN=\Theta(K^\sharp X)$. Curvature commutators of $P$ yield $\mathcal F$ even off the constraint surface. Thus the same transport corrects the operators while retaining the prescribed seed (Propositions 4.16–4.17). Theorem 4.18 recovers the original classes from the resulting gradients. No separately solved initial datum enters this construction.

Physical time $t$ now enters. Classical Einstein Cauchy theory develops the data [@Sbierski2016]. In Gaussian coordinates $g=\mathrm dt^2-h_t$ and $K=\tfrac12\partial_t h_t|_{t=0}$. The initialized Cartan equations recover the coframe, connection and Weyl curvature on a collar. The gradients already determine the curvature at $t=0$ (Theorem 2.9).

\newpage

<div id="sec:coverage"></div>

## 5. Why every smooth vacuum germ is covered

How can small decaying data on $\mathbb R^3$ present any vacuum germ $g_*$? At the marked point $x_*$ fix a spacelike tangent plane, an adapted frame $e$ and its spin lift. Set

$$
\phi_r(z)=\exp_{x_*}^{g_*}(r e z),\qquad g_r=r^{-2}\phi_r^*g_*,\quad r>0.
$$

On a fixed cylinder $g_r$ is Minkowskian up to $O(r^2)$. Seek a maximal graph over $B_2$ through the origin with horizontal tangent. Mean curvature linearizes to $\Delta$ at the flat graph. Free affine boundary values let us fix the value and gradient at the center (Theorem 5.2). On $B_{7/4}$ the induced data $(\bar h,\bar K)$ differ from $(\delta,0)$ by $O(r^2)$. One small $r$ meets all base estimates.

<div id="overview:disk-top"></div>

![A protected disk and its local development. Extension preserves the data on $B_1$. The dashed arrow compares the shaded spacetime regions schematically (Lemma 5.4 and Theorem 5.7).](figures/protected-disk.png){#fig:disk width=92%}

Multiply $\bar h-\delta$ and $\bar K$ by a cutoff supported in $B_{3/2}$ and equal to one near $\overline B_1$. Take the trace-free part of the cut-off $\bar K$ in the new metric. The constraints can still fail outside $B_1$. Lemma B.2 adapts the exterior right inverses of @Czimek2018 to a fixed weight $\gamma$ just below $-1/2$ by conjugation and a Neumann series correction. Theorem B.1 then repairs the constraints without changing either tensor on $B_1$ ([Figure 2](#overview:disk-top)).

Put the data in spatial gauge by a diffeomorphism fixing the origin and match the spin frames. Decode the whole extension by Theorem 3.13. The pair regenerates the given data on a smaller patch mapped into $B_1$. Cauchy uniqueness identifies the normalized metrics on a common domain of dependence. The generated metric $g$ returns to physical scale by

$$
g^{[r]}=r^2g,\qquad h^{[r]}=r^2h,\qquad K^{[r]}=rK,\qquad
\mathbb D_\pm^{[r]}=r^{-1}\mathbb D_\pm.
$$

This gives a local spin isometry to $g_*$. Only the display requires smallness and decay. The germ can have any Weyl type.

\newpage

<div id="sec:carriers"></div>

## 6. Comparing different spacelike slices

Two presentations of one germ may use different slices. How do we compare operators and point evaluations without choosing a preferred slice? In Minkowski space take a null covector at the origin and two spacelike hyperplanes through it with relative rapidity $\theta\ne0$. In boost coordinates the spatial frequencies $\rho_i=|\xi_i|$ satisfy

$$
J=\frac{\rho_1}{\rho_0}
=\cosh\theta-\sinh\theta\,\frac{(\xi_0)_1}{\rho_0}.
$$

Fourier half-density transport contributes $J^{-1/2}$. Suppressing common constants gives the degree-zero and degree-one laws

$$
J^{-1/2}\rho_0^{-3/2}=J\rho_1^{-3/2},
\qquad
J^{-1/2}\rho_0^{-1/2}=\rho_1^{-1/2}.
$$

The degree-zero metric amplitude retains a factor varying over the sky, the sphere of light rays through one event. No scalar at the point removes it. The degree-one wave evaluation transforms exactly. The degrees refer to the shifted filtration of the sky module.

In a curved collar choose spacelike slices, or carriers, which can differ from the initial disk. Every direction over the retained points must give a ray meeting each carrier once, transversely and away from its boundary. Keep the points, hits and joining null segments in one causally convex, globally hyperbolic neighborhood.

A pseudodifferential factorization of the wave equation [@gerard-wrochna2014] selects the positive branch. Klein–Gordon normalization gives a scalar kernel $\Lambda_g^+$. Modulo jointly smooth kernels it solves the wave equation in both slots and satisfies

$$
\Lambda_g^+-(\Lambda_g^+)^T=-iE_g,
\qquad
\operatorname{WF}'(\Lambda_g^+)\subset\mathcal C_g^+,
$$

where $E_g$ is retarded minus advanced and $\mathcal C_g^+$ pairs covectors on one null bicharacteristic. The prime reverses the second covector. The first has temporal component $-|\xi|_h$ in future Gaussian coordinates. The difference of two such kernels is symmetric modulo smoothing. Transposition exchanges the disjoint frequency branches, so this difference has empty wavefront set. Theorem 6.10 fixes the singular part to all orders. An exact quantum state requires further data.

Write $C_{ab}$ for the trace on carriers $a,b$ with half-density factors, and $C_{ap}$ for the trace with the second point $p$ left scalar. Set $W_a=C_{aa}^{-1/2}$ with positive principal symbol. The normalized traces give

$$
\begin{aligned}
T_{ab}&=W_aC_{ab}W_b,& e_a(p)&=W_aC_{ap},\\
T_{ab}T_{bc}&=T_{ac},& T_{ab}e_b(p)&=e_a(p).
\end{aligned}
$$

On a fixed carrier, differentiation in $p$ defines a flat connection on the moving modules. The discarded remainders are jointly smooth in point, carrier and family variables. The Fourier integral operator $T_{ab}$ is independent of $p$, so it intertwines the connection in every direction.

\newpage

<div id="sec:inverses"></div>

## 7. What the inverse recovers

In the selected gauge domain, maximal vacuum data on all of $\mathbb R^3$ determine exactly one ordinary pair. Proposition A.4 recovers the seeds

$$
\begin{aligned}
 q&=\operatorname{TF}_\delta h,\qquad
 \kappa=K-\frac{\operatorname{tr}_\delta K}{\operatorname{tr}_\delta h}\,h,\\
 p&=\kappa-L_0\Delta_L^{-1}\operatorname{div}_\delta\kappa.
\end{aligned}
$$

Once these seeds are known, the inverse helicity transform and the canonical lift recover the classes. A spacetime germ does not specify the exterior used in [Figure 2](#overview:disk-top). It need not even single out a maximal disk.

A *display* retains the whole pair, a positive scale, a pointed initial patch and a spin marking. Its marked spacetime point may lie off the slice. Execute the pair before restricting its output. An arrow compares the resulting sources near the marked point. Theorems 1.1 and 8.3 give equivalences

$$
\mathsf{WavePair}^{\mathrm{loc}}_0
\xrightarrow{\ E\ }\mathsf{WaveSrc}^{\mathrm{loc}}_0
\xrightarrow{\ R\ }\mathsf{Vac}^{\mathrm{loc}}_0.
$$

Execution $E$ is fully faithful by the definition of arrows. The middle groupoid tests sources independently by equations on the gradients, Cartan collar, ray incidence, optical and spin fields, wave kernel and operator modules. Recognition $R$ reads the metric and spin structure. Why does it recover exactly the physical arrows?

A contact comparison of the full family of skies carries the null cones to one another, so $f^*g_1=c_0g_0$ with $c_0>0$. The volume density changes by $c_0^2$ in dimension four. Preserving it forces $c_0=1$ (Theorem 7.3).

Conversely, fix a pointed isometry $f$ preserving both orientations and specify its spin lift. Even if $f$ is undefined on the stored carriers, choose a disk $D$ inside its domain. Transport to $D$, push half-densities to $f(D)$, then transport to the target carrier. The cocycle removes the choice of disk. The point connection makes the residual module scalar constant. Testing the evaluation on an open family of whole skies then fixes both the scalar and the normalized operator (Theorem 7.11).

Thus each physical arrow lifts uniquely up to normalized changes of presentation. Opposite spin lifts stay distinct. Two displays identified with the same germ compare by lifting one identification followed by the inverse of the other. Uniqueness makes these comparisons compose. Applying this to a display of any recognized germ also recovers the independently supplied source up to comparison.

<span class="paper-leadin">**Families and descent.**</span> For smoothly marked finite-dimensional families on common representatives, the choices are locally smooth. On compact subsets of a sufficiently small parameter neighborhood, one radius, extension branch and set of buffered domains suffice at every finite order (Proposition 8.4). Each estimate uses finitely many input norms. Atlases descend over Hausdorff representatives if the spin bundles descend. Each exterior stays with its chart.

\newpage

<div id="sec:claims"></div>

## 8. Where to check the claims

The links open the proofs and definitions in the [tagged manuscript](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md).

\begingroup
\renewcommand{\arraystretch}{1.2}

| Claim | Main proof locations |
|:---|:---|
| The correspondence | [Theorem 1.1](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L48-L68), [Theorem 9.8](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6812-L6820). |
| Two roots and coupled reality | [Thm. 3.3](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L1412-L1505), [Def. 3.5 and Thm. 3.6](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L1668-L1753), [Prop. 4.4](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L2648-L2690). |
| Ordinary cohomology | [Thms. 3.9–3.10](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L2012-L2164), [Def. 3.11 and Cor. 3.12](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L2195-L2225). |
| Whole data in spatial gauge | [Theorem 3.13](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L2270-L2308), [Prop. A.4](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L7100-L7152), [Thm. A.6](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L7231-L7285), [Thm. A.9](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L7546-L7648). |
| Three contact responses | [Thm. 4.3](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L2487-L2644), [Thm. 4.7](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L2973-L3058), [Props. 4.9–4.10](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L3209-L3266), [Lemma 4.11](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L3311-L3371), [Thm. 4.12](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L3375-L3432). |
| Nonlinear constraint transport | [Props. 4.16–4.17](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L3727-L3974), [Thm. 4.18](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L3984-L4049), [Prop. A.13](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L7833-L7894), [Thm. A.14](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L7918-L8026). |
| Gradients and Cauchy evolution | [Lemma 2.2](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L254-L299), [Thm. 2.3](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L309-L390), [Thm. 2.6](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L491-L540), [Thms. 2.9–2.10](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L728-L874), [Cor. 2.12](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L965-L985). |
| Maximal disk and extension | [Thm. 5.2 and Cor. 5.3](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4286-L4395), [Lemma 5.4](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4406-L4447), [Thm. B.1](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L8200-L8258), [proof in §B.8](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L9664-L9700), [Lemma B.2](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L8307-L8407). |
| Scale and coverage | [Thm. 5.5](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4465-L4551), [Prop. 5.6](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4559-L4606), [Thm. 5.7](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4615-L4627). |
| Boost and wave kernel | [§6, opening](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4672-L4680), [Def. 6.9 and Thm. 6.10](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L5181-L5259), [Def. 6.12](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L5298-L5362). |
| Transport and evaluation | [Thm. 6.14](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L5452-L5529), [Prop. 6.16](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L5559-L5600), [Thm. 6.19](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L5684-L5768), [Thm. 6.24](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L5959-L5975). |
| Recognition and full lifts | [Thm. 7.3](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6049-L6070), [Def. 7.7](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6256-L6318), [Thm. 7.11](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6384-L6433). |
| Local inverse comparisons | [Def. 8.1](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6459-L6463), [Prop. 8.2](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6467-L6485), [Thm. 8.3](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6489-L6514). |
| Families and descent | [Prop. 5.8](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L4635-L4668), [Prop. 8.4](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6522-L6528), [Thm. 8.5](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6532-L6542). |
| The analytic locus | [§9, inputs](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6546-L6552), [Prop. 9.5](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6702-L6723), [Theorem 9.7](https://github.com/lioristhmus/smooth-twistor-germs/blob/v1.1/paper/smooth-twistor-germs-en-v1.1.md?plain=1#L6748-L6804). |

\endgroup

<span class="paper-leadin">**Analytic comparison.**</span> On analytic Lorentzian Ricci-flat germs, §9 uses the calibrated operator correspondence [@IsthmusLocal2026, version 1.1]. Restrict each sector to the real locus and pass to complete formal symbols and modules. The analytic framing then fixes the comparison scalar. The map carries the degree-one evaluation and its connection, preserving the degree-zero calibration, the relative root and its square, coupled reality, spin and scale. The analytic Čech and smooth CR classes remain distinct inputs. The [global analytic theory, v1.0.1](https://github.com/lioristhmus/global-twistor-sources/blob/v1.0.1/paper/manuscript.pdf) uses complex null monodromy. Here ray comparisons are local and real. [Paper 4](https://github.com/lioristhmus/smooth-global-twistor-sources/blob/v1.1/paper/smooth-global-twistor-sources-en-v1.1.pdf) constructs the global wave completion.

\newpage

<div id="sec:disclosure"></div>

## AI and tool use disclosure

Under the author's direction, OpenAI Codex drafted this overview, drew the two TikZ diagrams and checked the exposition against the cited manuscript. Pandoc and pdfLaTeX produced the typeset document. The main paper documents the AI tools and computational checks used in the research.

```{=latex}
% Keep identifiers intact. Preserve the full targets from citeproc.
\AddToHook{env/CSLReferences/begin}{\raggedright}
\let\OverviewURL\url
\ExplSyntaxOn
\RenewDocumentCommand{\url}{m}{
  \str_if_in:nnTF {#1}{https://doi.org/}
    {\href{#1}{\mbox{DOI\,\str_range:nnn{#1}{17}{-1}}}}
    {\mbox{\OverviewURL{#1}}}
}
\ExplSyntaxOff
```

<div id="sec:references"></div>

## References

<div id="refs"></div>
