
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


