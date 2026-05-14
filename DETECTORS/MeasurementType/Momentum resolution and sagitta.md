A charged particle of momentum $p$ in a uniform field $B$ follows a circle of radius
$$
R = \frac{p}{0.3\, B} \quad \text{(GeV/c, T, m)}
$$
(useful conversion: $e = 0.3\,\text{GeV}/c\,/(\text{T}\cdot\text{m})$ from $R = p/(qB)$ in SI).

Over a track length $L$ the deviation from a straight line is the **sagitta**:
$$
s = \frac{L^2}{8R} = \frac{0.3 B L^2}{8 p}
$$

## Resolution
With $N$ position measurements of uncertainty $\sigma_x$:
$$
\frac{\sigma_p}{p} = \underbrace{a \cdot p}_\text{measurement} \oplus \underbrace{b}_\text{multiple scattering}
$$
where $a \approx \frac{8\sigma_x}{0.3 B L^2 \sqrt{N}}$ and $b \approx \frac{0.0136}{0.3 BL}\sqrt{L/X_0}$.

## Scaling
- $\sigma_p/p \propto p$ at high $p$: resolution _degrades linearly_ with momentum because the sagitta shrinks.
- At low $p$, [[Multiple Coulomb Scattering]] dominates and $\sigma_p/p$ approaches a constant set by material budget.

## Why electrons have worse $\sigma_p/p$ than muons
Electrons radiate copious [[Bremsstrahlung]]. The track becomes non-helical (kinks), spoiling the circular fit. Muons radiate $\sim (m_p/m_e)^4 \approx 10^{13}$ times less.

## Tracker design implications
- Maximize lever arm $L$: $\sigma_p/p \propto 1/L^2$.
- Put precision layers at the **beginning and end** of the tracking volume (lever arm leverage). Pattern-recognition layers go between.
- Reduce $X_0$ per layer to limit the MS floor.
- A few high-precision layers beat many noisy ones at low track multiplicity.
