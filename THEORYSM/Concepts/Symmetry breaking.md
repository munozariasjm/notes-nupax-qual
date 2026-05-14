Three flavors of symmetry breaking matter for the SM.

## Explicit breaking
A term in $\mathcal L$ violates the symmetry from the start. Example: quark masses break $\text{SU}(3)_\text{flavor}$ because $m_u \neq m_d \neq m_s$. There is nothing dynamical happening; the symmetry was just an approximation.

## Spontaneous symmetry breaking (SSB)
$\mathcal L$ respects the symmetry, but the **ground state** does not. The Mexican-hat potential is the canonical case:
$$
V(\phi) = -\mu^2 |\phi|^2 + \lambda |\phi|^4, \qquad \mu^2 > 0
$$
Minima at $|\phi_0| = v/\sqrt 2$ with $v = \mu/\sqrt\lambda$. Picking any one minimum breaks the symmetry. Excitations along the flat (Goldstone) direction are massless **Goldstone bosons**, one per broken generator.

In the [[Higgs|Higgs mechanism]] those Goldstones are "eaten" by $W^\pm$ and $Z$, becoming their longitudinal polarizations. See [[EWSB]] for details.

## Why SSB and not explicit gauge boson masses?
A hard term $m^2 W_\mu W^\mu$ violates gauge invariance => the theory is **non-renormalizable** (divergences cannot be absorbed at all orders). The Higgs mechanism preserves gauge invariance, and 't Hooft–Veltman (Nobel 1999) proved the resulting theory is renormalizable.

## Chiral symmetry
For $m_q \to 0$, QCD has $\text{SU}(2)_L \times \text{SU}(2)_R$ chiral symmetry. The quark condensate $\langle \bar q q\rangle \neq 0$ breaks it spontaneously down to $\text{SU}(2)_V$ (isospin). The light **pions are pseudo-Goldstone bosons** of this breaking: light, not massless, because $m_q \neq 0$ also explicitly breaks the symmetry.

**Chiral perturbation theory** ($\chi$PT) is the low-energy EFT of QCD, expanding in $p/\Lambda_\chi$ and $m_q/\Lambda_\chi$ with $\Lambda_\chi \sim 1$ GeV.

**Chiral restoration**: above $T_c \approx 155$ MeV in the QGP, $\langle\bar q q\rangle \to 0$ and chiral symmetry is recovered. See [[QCD phase diagram]].

## Gauge invariance
Required because (1) a massless spin-1 particle has 2 physical polarizations but a 4-component field has 4, so gauge invariance removes the unphysical dof; (2) it ensures renormalizability via the Ward–Takahashi identities; (3) it fixes the form of interactions (universal coupling).
