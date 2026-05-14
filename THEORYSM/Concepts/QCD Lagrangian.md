$$
\mathcal L_\text{QCD} = \sum_q \bar q\,(i\gamma^\mu D_\mu - m_q)\,q - \tfrac14 G^a_{\mu\nu} G^{a\,\mu\nu}
$$
with the covariant derivative and field strength
$$
D_\mu = \partial_\mu - i g_s \tfrac{\lambda_a}{2} G^a_\mu, \qquad G^a_{\mu\nu} = \partial_\mu G^a_\nu - \partial_\nu G^a_\mu + g_s f^{abc} G^b_\mu G^c_\nu
$$
The 8 [[Gell-Mann]] matrices $\lambda_a$ generate $\text{SU}(3)_\text{color}$; their structure constants $f^{abc}$ enter via $[\lambda_a/2, \lambda_b/2] = i f^{abc} \lambda_c/2$.

## Where the physics lives
- $\bar q\, i\gamma^\mu D_\mu q$: quark–gluon coupling (3-vertex $qqg$).
- The $f^{abc}$ term in $G^a_{\mu\nu}$: **gluon self-interactions** (3- and 4-gluon vertices). Unique to non-abelian theories.
- $-\tfrac14 G_{\mu\nu}^a G^{a\mu\nu}$: gluon kinetic term + the self-couplings.

## QED vs QCD analogy

| | QED | QCD |
|---|---|---|
| Group | U(1) | SU(3) |
| Charge | electric $Q$ | color $(r, g, b)$ |
| Gauge boson | 1 photon (neutral) | 8 gluons (carry color) |
| Coupling | $\alpha \approx 1/137$ | $\alpha_s(M_Z) \approx 0.118$ |
| Self-coupling | No | Yes (ggg, gggg) |
| Running | $\alpha \uparrow$ with $Q^2$ | $\alpha_s \downarrow$ with $Q^2$ |
| Confinement | No | Yes |

## Why 8 gluons, not 9
SU($N$) has $N^2 - 1$ generators. A naive 9th gluon would be the color-singlet $(r\bar r + b\bar b + g\bar g)/\sqrt 3$, which would propagate freely and mediate a _long-range_ color force->not observed. Under U(3) symmetry this singlet would exist, but the SM gauge group is SU(3).

## SU(3)$_\text{color}$ is exact
Unlike SU(3)$_\text{flavor}$ (broken by quark mass differences $m_u \neq m_d \neq m_s$), color symmetry is exact. All colors are physically equivalent.

## Color factors
$C_F = (N_c^2 - 1)/(2 N_c) = 4/3$ governs $q \to qg$ via gluon emission. $C_A = N_c = 3$ governs $g\to gg$. $T_F = 1/2$ governs $g \to q\bar q$.

Useful: $C(rb \to bg) = 0$ as a single-gluon vertex (Q108)->you would need a gluon carrying both $r\bar g$ and changing $b\to b$ simultaneously, impossible with one quantum.

## Color wavefunctions
Meson singlet: $\tfrac{1}{\sqrt 3}(r\bar r + g\bar g + b\bar b)$.
Baryon singlet: $\tfrac{1}{\sqrt 6}\epsilon_{ijk}q^i q^j q^k = \tfrac{1}{\sqrt 6}(rgb - rbg + gbr - grb + brg - bgr)$.
