Loop diagrams produce integrals that diverge in the UV (short distances / high momenta). Renormalization is the procedure of absorbing these infinities into redefined ("running") parameters so that predictions at physical scales are finite.

## The idea
A bare parameter $\lambda_0$ in the Lagrangian is unphysical->it's the parameter of the theory at some UV cutoff $\Lambda$. The physical, measured coupling $\lambda(\mu)$ at renormalization scale $\mu$ is:
$$
\lambda(\mu) = \lambda_0 + \delta\lambda(\Lambda, \mu)
$$
The $\Lambda$-dependence in $\delta\lambda$ cancels the UV divergence from loops, leaving a finite result that depends on $\mu$ instead.

## Running couplings
Physical observables cannot depend on the arbitrary scale $\mu$. Demanding $d\mathcal{O}/d\mu = 0$ gives the **renormalization group equation**:
$$
\mu\frac{d\alpha}{d\mu} = \beta(\alpha)
$$
The $\beta$-function encodes how the coupling runs with scale. In QED, $\beta > 0$ ($\alpha$ increases with $\mu$). In QCD, $\beta < 0$ for $N_f < 16.5$ ($\alpha_s$ decreases->[[Strong coupling|asymptotic freedom]]). See [[QED coupling running]].

## In QED: charge renormalization
Virtual $e^+e^-$ loops **screen** the bare charge. At short distances you see more of the bare charge $\Rightarrow$ $\alpha$ increases with $Q^2$.

## In QCD: opposite sign
Gluon self-interaction loops **antiscreen** (dominate for $N_f < 16.5$) $\Rightarrow$ $\alpha_s$ decreases at high $Q^2$ (asymptotic freedom) and grows at low $Q^2$ ([[Confinement]]).

## Why gauge invariance ensures renormalizability
Ward-Takahashi identities (QED) and Slavnov-Taylor identities (QCD, Yang-Mills) constrain the divergence structure: all divergences must be proportional to the operators already in $\mathcal L$. This means only a finite number of counterterms are needed. 't Hooft and Veltman (Nobel 1999) proved non-abelian gauge theories (spontaneously broken or not) are renormalizable.

Non-renormalizable theories (e.g. Fermi theory $[G_F]=E^{-2}$) require infinitely many counterterms->they are EFTs valid only below some cutoff. See [[Four-fermion vertex]].

## Schemes
A renormalization scheme is a prescription for how to split the bare coupling into physical + counterterm. Common choices:
- **$\overline{\text{MS}}$** (modified minimal subtraction): subtract poles in $\epsilon$ (dimensional regularization) plus a universal constant. Standard for QCD.
- **On-shell scheme**: define $m$ as the physical pole mass. Convenient for heavy quarks in threshold processes.
Different schemes give different numerical values of the same coupling at the same scale; predictions for physical observables are scheme-independent order by order. See [[Schemes]].
