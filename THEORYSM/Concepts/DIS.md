
![[Pasted image 20260401091819.png|297]]

## The DIS Cross Section

In elastic scattering, the final state is completely specified: it's a proton. Conservation of 4-momentum then fixes all kinematics from a single variable. The response of the proton is encoded in form factors $G_E(Q^2)$ and $G_M(Q^2)$ that depend on this one variable, and they **fall** with $Q^2$ because the proton has finite spatial extent (~0.87 fm). When we break the proton, we start needing two kinematic variables... for instance, the **structure functions** $F_1(x, Q^2)$ and $F_2(x, Q^2)$.


Bjorken x can be identified as the fraction of the proton momentum carried by the struck quark (in a frame where the proton has very high energy). It can be greater than 1 for some instances! Also we can model how much 'energy' is gone via the inelasticity. For energies bigger than $m_p$:

$$
x = \frac{Q^2}{2p_2\cdot q}, \qquad y = \frac{p_2\cdot q}{p_2\cdot p_1}
$$$$
\frac{d^2\sigma}{dQ^2\, dx} = \frac{4\pi\alpha^2}{Q^4}\left[\frac{(1-y)}{x}\, F_2(x,Q^2) + y^2\left(F_1(x,Q^2)\right)\right]$$
The first studies were done at SLAC (5-20 GeV where) they get:


![[Pasted image 20260420154926.png]]
![[Pasted image 20260402082850.png|442]]
![[Pasted image 20260402083037.png|248]]
**Physical meaning of each piece**

- **$\left(\frac{d\sigma}{d\Omega}\right)_{0}$**: the cross section for a spin-1/2 electron scattering off a structureless, spin-0 Coulomb source. 

- **$F_2(x, Q^2)$**: dominates at small scattering angles (small $\theta$, forward). It contains contributions from **both** transverse and longitudinal virtual photon polarizations. In the [[Quark-parton]], $F_2 = x\sum_q e_q^2[q(x) + \bar{q}(x)]$ — it's the charge-weighted momentum distribution of quarks.

- **$F_1(x, Q^2)$**: multiplied by $\tan^2(\theta/2)$, so it dominates at large scattering angles (backward). It measures the **purely transverse** virtual photon absorption.
## Characteristics:

**[[Bjorken scaling]]**:

States that the processes are basically independent (at not so high $x$), and up to LO in the QCD of the $Q$ of the interaction.
Note that at higher values of $Q$, at low x the relation is no longer very linear, because the slope is no longer zero, although less it also happens in the case of high x. This is the so called [[Scaling violations]].

Other VERY interesting features data is showing is that there seems to be a difference between the DIS response to individual nuclei 

**[[Callan-Gross]]**

States that for DIS in the regime $Q^2 >$ a few GeV the structure functions are not independent, they follow $F_2(x) = 2xF_1(x)$.

### [[PDFs]]
## Connections DIS to Flavor

### What electromagnetic DIS measures

The photon couples to charge squared, so:

$$F_2^{eN}(x) = x\sum_q e_q^2[q(x) + \bar{q}(x)]$$
Crucially, $q$ and $\bar{q}$ enter with the **same sign**, the photon doesn't distinguish quark from antiquark. Electromagnetic DIS measures the **total** quark content (valence + sea) weighted by $e_q^2$.

### Comparing targets: $ep$ vs $en$

Since $u$ and $d$ quarks have different charges, comparing proton and neutron targets (using isospin symmetry $u^p = d^n$, $d^p = u^n$) gives:

$$F_2^{ep} - F_2^{en} = \frac{x}{3}(u_v - d_v + 2\bar{u} - 2\bar{d})$$
Integrating yields the Gottfried sum rule: $\int (F_2^{ep} - F_2^{en})/x\, dx = 1/3$ if $\bar{u} = \bar{d}$. The NMC result $\approx 0.235$ proved $\bar{d} > \bar{u}$ — the proton sea is not flavor-symmetric. The physical picture: the proton ($uud$) preferentially emits virtual $\pi^+(u\bar{d})$, enriching $\bar{d}$ over $\bar{u}$ in the sea.

### Why neutrinos see what electrons can't

To isolate **valence quarks** $q(x) - \bar{q}(x)$, you need the structure function $F_3$, which arises only from $V$-$A$ interference in the weak current. 
The weak charged current ($W$ exchange) couples only to left-handed quarks and right-handed antiquarks. The $V$-$A$ interference flips the relative sign between $q$ and $\bar{q}$ contributions:

$$F_3^{\nu N}(x) = 2\sum_q[q(x) - \bar{q}(x)]$$
This enables the Gross-Llewellyn-Smith sum rule: $\int_0^1 F_3\, dx = 3$, counting the net number of valence quarks. This is **only** accessible through [[Neutrino CCDIS]].

To explain all of these, we need to introduce the [[Quark-parton]].
## Gotchas for the Exam

1. **"How do you know you're scattering off point-like objects?"** → [[Bjorken scaling]]. $Q^2$-independent structure functions = no internal structure. If constituents were extended, $F_1$ and $F_2$ would fall with $Q^2$, just as $G_E$ and $G_M$ fall in elastic scattering. This is Q77.

2. **"Is $F_L = 0$?"** → At LO yes ([[Callan-Gross]]), from helicity conservation for massless spin-1/2 fermions. But $\mathcal{O}(\alpha_s)$ corrections generate nonzero $F_L$, sensitive to the gluon PDF. Never flatly say "yes."

3. **"Can you separate flavors with electron DIS?"** → Only partially, by comparing $ep$ and $en$ (different $e_q^2$ weightings). Clean valence extraction ($q - \bar{q}$) requires neutrino DIS ($F_3$ from $V$-$A$ interference). The photon is pure $V$, so no $F_3$.

4. **Don't present Rosenbluth and DIS as separate topics.** The DIS formula IS the Rosenbluth formula with form factors promoted to structure functions. Show you see the continuity: elastic ($x_B = 1$, one variable) → inelastic ($x_B$ free, two variables) → DIS (scaling $\implies$ point-like scatterers).

5. **"Why does the parton model work if quarks are confined?"** → Timescale separation. At high $Q^2$, interaction time $\sim 1/Q \ll$ hadronization time $\sim 1/\Lambda_{\text{QCD}}$. The quark is quasi-free during the hard scatter. This is not just "asymptotic freedom" — it's the specific statement that $\alpha_s(Q^2)$ is small AND the scattering happens too fast for confinement to matter.

6. **Scaling violations tell you about gluons.** The pattern (falling at high $x$, rising at low $x$) is driven by gluon radiation and splitting. The crossover at $x \sim 0.15$ is a natural consequence. If asked "how do we know gluons carry momentum?" — the momentum sum rule plus the pattern of scaling violations.

7. **$R$ ratio normalizes to $\mu^+\mu^-$, not Bhabha.** Bhabha has a $t$-channel that contaminates the $s$-channel annihilation physics. Bhabha is used for **luminosity measurement**, not for $R$. See [[R ratio]].

8. **$x_B > 1$ is possible in nuclei.** If the struck nucleon has Fermi momentum (it's moving inside the nucleus), the effective target mass in $x_B = Q^2/2M\nu$ is no longer a single free nucleon, you can probe [[Short-range correlations]] where two nucleons share the photon's momentum. This is Q306/Q483 and connects to the [[EMC]].