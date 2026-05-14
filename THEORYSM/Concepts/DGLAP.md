PDFs are not constants->they evolve with the resolution scale $Q^2$ because at higher $Q^2$ the virtual photon can resolve gluon radiation and quark-antiquark splitting. The DGLAP equations describe this evolution:

$$
\frac{\partial q(x, Q^2)}{\partial \ln Q^2} = \frac{\alpha_s}{2\pi}\int_x^1 \frac{dy}{y}\left[P_{qq}\!\left(\frac{x}{y}\right)q(y, Q^2) + P_{qg}\!\left(\frac{x}{y}\right)g(y, Q^2)\right]
$$

and analogously for the gluon PDF. The **splitting functions** $P_{ij}(z)$ describe parton branching:
- $P_{qq}(z)$: quark emits a gluon, retaining fraction $z$.
- $P_{gq}(z)$: quark converts to gluon (quark radiates).
- $P_{gg}(z)$: gluon splits to two gluons.
- $P_{qg}(z)$: gluon splits to $q\bar q$.

These are calculable in perturbative QCD.

## Physical picture
At low $Q^2$: the photon sees only valence quarks. At higher $Q^2$: it resolves the sea->gluons radiate, quarks come from gluon splitting. This shifts the PDF to lower $x$ (more sea, less momentum per parton) and increases the gluon density at small $x$.

## [[Scaling violations]]
$F_2(x, Q^2)$ is not exactly $Q^2$-independent (Bjorken scaling is only approximate). At fixed $x$:
- Low $x$: $F_2$ rises with $Q^2$ (gluon splitting feeds sea quarks).
- High $x$: $F_2$ falls with $Q^2$ (valence quarks lose momentum to gluon radiation).

The crossover around $x\sim 0.15$ is a direct prediction of DGLAP; measuring it confirms gluons carry proton momentum.

## Practical use
PDFs are fitted from global data (HERA, Tevatron, LHC) using DGLAP evolution at NNLO or N$^3$LO. MSHT, CT18, NNPDF are the main groups. The PDF uncertainty is often the dominant theory systematic at hadron colliders for precision measurements (e.g., $M_W$, Drell-Yan).
