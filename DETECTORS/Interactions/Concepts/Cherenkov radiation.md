When a charged particle travels through a medium with refractive index $n > 1$ faster than the phase velocity of light in that medium ($v > c/n$), it emits coherent electromagnetic radiation known as **Cherenkov radiation**.

### Threshold Condition
For radiation to occur:
$$\beta > \beta_{thr} = \frac{1}{n}, \quad \gamma > \gamma_{thr} = \frac{1}{\sqrt{1 - 1/n^2}}$$

### Emission Angle
The radiation is emitted in a cone at angle $\theta_c$:
$$\cos\theta_c = \frac{1}{\beta n}$$
The maximum angle ($\beta \to 1$) is $\theta_{max} = \arccos(1/n)$.

### Photon Yield
The number of photons emitted per unit path length per wavelength is:
$$\frac{d^2 N}{dx\,d\lambda} = \frac{2\pi\alpha}{\lambda^2} \sin^2\theta_c$$
For visible light (400–700 nm):
$$\frac{dN}{dx}\bigg|_{visible} \approx 490 \sin^2\theta_c \text{ photons/cm}$$

### Application in Detectors
Tool used by [[Cherenkov detectors]]
- **Threshold Cherenkov counter**: Binary yes/no based on $\beta_{thr}$.
- **RICH (Ring Imaging Cherenkov)**: Measures ring radius to find $\beta$, allowing for particle identification (PID) when combined with momentum $p$.
- **Water Cherenkov**: Large volumes (Super-K, IceCube) use ring sharpness to distinguish [[Light charged|electrons]] (fuzzy) from [[Heavy charged particles|muons]] (sharp).

**Summary Table**
| Material | $n$ | $\beta_{thr}$ | $\theta_{max}$ |
|---|---|---|---|
| Water | 1.333 | **0.75** | **41°** |
| Aerogel | 1.01–1.05 | 0.95–0.99 | 8–18° |
| C₄F₁₀ gas | 1.00137 | 0.9986 | 3.0° |