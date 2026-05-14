The original Fermi theory of $\beta$ decay used a contact interaction of four fermion fields at a single point:
$$
\mathcal L_\text{Fermi} = \frac{G_F}{\sqrt 2}(\bar\psi_1 \gamma^\mu \psi_2)(\bar\psi_3 \gamma_\mu \psi_4)
$$
This **is not renormalizable**. The reason: $[G_F] = E^{-2}$, so each loop generates a new divergence of higher dimension; you cannot absorb infinities at all orders into a finite set of counterterms.

A symptom: the cross section grows linearly with $s$:
$$
\sigma(\nu\bar\nu \to e^+ e^-) \propto G_F^2\, s
$$
which violates **unitarity** at $\sqrt s \sim 1/\sqrt{G_F} \sim 300$ GeV (the partial-wave amplitude exceeds the unitarity bound). Something must intervene before then.

## Resolution: the $W$ boson
At high $Q^2$ the contact vertex "opens up" into two 3-point vertices connected by a $W$ propagator:
$$
\frac{g_w^2}{Q^2 - M_W^2}
$$
which behaves like Fermi at $Q^2 \ll M_W^2$ ($G_F/\sqrt 2 = g_w^2/(8 M_W^2)$) but tames the high-energy growth above $M_W$. The full $SU(2)_L \times U(1)_Y$ gauge theory _is_ renormalizable (proved by 't Hooft–Veltman).

## Lesson
Unitarity violation in an EFT is a target: it tells you the scale at which new physics _must_ appear. Today the same logic applied to longitudinal $W_L W_L$ scattering required either the Higgs or strong-coupling at $\sim 1$ TeV; finding the Higgs at 125 GeV was the consistent resolution.
