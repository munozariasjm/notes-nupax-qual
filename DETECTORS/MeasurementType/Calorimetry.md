
Basically calorimetry computes the total energy of particles using total absorption. Additionally, gives you the direction of the shower (jet).
However, for most of the showers, it is VERY hard to have all of the particles absorved, specially for high energy electrons (and of course muons).

The energy resolution of a caloremeter is normally parametrized as:

$$
\sigma_E / E = \frac{a}{\sqrt{E}} \otimes b \otimes \frac{a}{E}
$$

To deal with that, most of the systems allow to perform subsampling so that you have an active fraction of the energy absorbed. Based on this we can make a classification by type:

- Homogenous calorimeters:
	- Normally use scintillation approach to continously be able to compute the energy of the particles.
	- A good example are [[LarTCPs]] and [[Inorganic scintillators]].
	- Commonly used in cases where the space is not a problem. Cheaper.
- Sampling calorimeters:
	- A clear different case in which we use subsampling by adding metallic (high Z and dense) metals.
	- Commonly used in particle accelerators

Other approaches are important... for example:

[[Bolometers]]: Are superconducting materials that register energy deposition by a change in the resistance.


Now, in particle contexts we can be either interested in measuring the energy of particles that interact via QED (EM showers) or via nuclear interaction (Hadronic showers).
So the two options are:

- [[ECals]] 
- [[HCals]]

## EM showers
After $t$ radiation lengths: $N \approx 2^t$ particles, $E_\text{particle} \approx E_0/2^t$. Shower max at $t_\text{max} = \ln(E_0/E_c)/\ln 2 \approx \ln(E_0/E_c)$. Lateral containment: 95% within $1 R_M$ (Moliere radius); 25$X_0$ contains 99% longitudinally at 100 GeV.

## Hadronic showers
Much wider and deeper: interaction length $\lambda_I \gg X_0$ (e.g. Fe: $\lambda_I = 16.8$ cm, $X_0 = 1.76$ cm). **Invisible energy** ($\sim 30$%): nuclear breakup, slow neutrons, neutrinos. The $\pi^0$ fraction $\approx 1/3$ (isospin) fluctuates, making the EM component of hadronic showers stochastic and degrading resolution.

## Compensating calorimeter ($e/h = 1$)
To equalize response to EM and hadronic components, use depleted uranium absorber: fission neutrons boost hadronic signal to match EM. Achieved $e/h \approx 1$ (e.g. ZEUS). Resolution improves to $\sigma_E/E \approx 35\%/\sqrt E$.

## Lead glass
A homogeneous EM calorimeter where the light source is **Cherenkov radiation** (not scintillation). Used in OPAL, ALICE PHOS.

## Typical resolutions
| Type | Typical $\sigma_E/E$ |
|---|---|
| Tracker (momentum) | $a\cdot p \oplus b$, $a\sim 0.5\%$, $b\sim 1\%$ |
| ECAL | $\sim 3$-$10\%/\sqrt E \oplus 0.5\%$ |
| HCAL | $\sim 50$-$100\%/\sqrt E$ |
| Si spatial | $\sim 10\,\mu$m |
| Drift chamber | $\sim 100$-$200\,\mu$m |


