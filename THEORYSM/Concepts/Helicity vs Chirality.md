A critical distinction that is _almost always_ confused.

## Helicity
$$
h = \frac{\vec S \cdot \vec p}{|\vec p|}
$$
Projection of spin onto momentum. Eigenvalues $\pm\tfrac12$ (right / left). It is **frame dependent** for massive particles, since you can boost past them and flip the sign of $\vec p$.

## Chirality
Eigenvalue of $\gamma^5$. The projectors are:
$$
P_{L,R} = \frac{1\mp \gamma^5}{2}
$$
Chirality is **Lorentz invariant**, but it is _not_ a good quantum number for a massive particle: the mass term $m\bar\psi\psi = m(\bar\psi_L\psi_R + \bar\psi_R\psi_L)$ mixes $L$ and $R$.

For $m=0$: chirality $=$ helicity. Otherwise the relation is up to corrections $\mathcal O(m/E)$.

## The crucial sentence
**The weak interaction couples to chirality (left-handed), not helicity.**

This generates the famous [[Helicity suppression in pion decay]]: the decay $\pi^+ \to \ell^+ \nu_\ell$ needs a chirally-left-handed $\ell^+$, which for a massive lepton requires a helicity flip with amplitude $\propto m_\ell$. Hence $\Gamma(\pi\to e\nu)/\Gamma(\pi\to\mu\nu) \approx (m_e/m_\mu)^2 \times (\text{phase space})$.
