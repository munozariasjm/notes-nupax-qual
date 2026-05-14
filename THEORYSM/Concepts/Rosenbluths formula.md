Elastic $ep$ scattering cross section accounting for the proton's internal structure:
$$
\frac{d\sigma}{d\Omega} = \left(\frac{d\sigma}{d\Omega}\right)_\text{Mott} \frac{1}{1+\tau}\left[G_E^2(Q^2) + \frac{\tau}{\epsilon}G_M^2(Q^2)\right]
$$
where $\tau = Q^2/(4M_p^2)$ and $\epsilon = \left[1 + 2(1+\tau)\tan^2(\theta/2)\right]^{-1}$ is the virtual photon polarization.

$G_E$ (electric) and $G_M$ (magnetic) are the Sachs form factors, related to the Dirac/Pauli form factors via $G_E = F_1 - \tau F_2$, $G_M = F_1 + F_2$.

## Form factors as Fourier transforms
$$
G_E(Q^2) = \int\rho(\vec r)\,e^{i\vec q\cdot\vec r}\,d^3r
$$
$G_E(0) = 1$ (charge normalization), $G_M(0) = \mu_p \approx 2.793$ (magnetic moment in nuclear magnetons). Deviation from 1 at $Q^2>0$ reveals finite size. At high $Q^2$: dipole form $G\sim 1/(1+Q^2/0.71\,\text{GeV}^2)^2$.

## Rosenbluth separation
At fixed $Q^2$, measure $d\sigma/d\Omega$ at multiple angles $\theta$. The reduced cross section:
$$
\sigma_R = \epsilon(1+\tau)\frac{d\sigma/d\Omega}{(d\sigma/d\Omega)_\text{Mott}} = \epsilon G_E^2 + \tau G_M^2
$$
is linear in $\epsilon$. Slope $= G_E^2$, intercept $= \tau G_M^2$.

## Rosenbluth vs polarization transfer discrepancy
**Rosenbluth** gives $\mu_p G_E/G_M \approx 1$ (roughly flat in $Q^2$).
**Polarization transfer** (JLab, Punjabi et al., Jones et al.): transfer polarization from longitudinal $e^-$ to recoil proton. Ratio $\mu_p G_E/G_M$ decreases **linearly** with $Q^2$, reaching $\sim 0.3$ at $Q^2\sim 5$ GeV$^2$.

The discrepancy is attributed to **two-photon exchange (TPE)**: a small ($\sim 3$%) correction to Rosenbluth that is amplified because $G_E$ is extracted from a slope, not a cross section. Polarization transfer is insensitive to TPE at leading order. The OLYMPUS experiment measured $e^+p/e^-p$ ratio to test TPE directly and found little evidence for hard TPE at modest $Q^2$, but the tension is not fully resolved.
