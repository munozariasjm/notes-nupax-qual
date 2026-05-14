This is a formula that measures the energy lost by a charged particle through a detector. It has to include relativistic effects (and hence differs from the original derivation). 
It works very well for [[Heavy charged]] particles (and doesn't work well for electrons because of he low critical energy).

The equation reads:
$$
\frac{-dE}{dx} = f \frac{z^2}{\beta^2} \frac{Z}{A} \Bigg[-\frac{1}{2}\ln\bigg(\frac{2m_e^2T_{m}\beta^2\gamma^2}{I^2}\bigg)-\beta^2+\Delta\Bigg]
$$

The TLDR of the terms appearing in the formula are:
- $z$ charge of the incoming particle
- $\beta$-factor of the incoming particle. Notice as well that$$p/m = \beta\gamma $$
- $T_{m}$ is a measurement of how much energy can be transferred to the next particle.
- $I$ is the mean excitation potential of the ground state of whatever the target is.

![[Pasted image 20260503090830.png]]

Note that the units normally used are mass stopping power, so that all materials are on the same ground (i.e. MeV g^-1 cm^2), so to find the actual total power lost it is needed to multiply by the material's density. Also, for mixed materials, one just needs to compute the weighted average by mass, which is very helpful for things like sampling cals.

A very important case is to remember the minimum ionizing particle [[MIP]], in where there is a global minimum and particles start loosing energy uniformly (which is what generates the Bragg-curve).

Bellow the MIP (which normally is of order 100MeV for muons), the particles loose more energy.
So remember:

> **Slower particles loose more energy in materials per unit length than faster particles**.

Note that for 'low' momentum, this can be used as well for doing particle [[PID]], as lower mass particles get more to the left. However, the whole effect fades out as we go more above 10GeVs.

![[Pasted image 20260503085452.png|337]]

The Bethe-Bloch is broken (and doesn't hold at all) for very low momentum (in where other effects like electron capture become important).

Integrating the with respect to the distance allows us to have an estimation of the particle's range:
![[Pasted image 20260503091342.png]]

The width of the peak (which is relates with the width of the Bragg) has to do with the width of the statistical nature of the total cross section.

Interestingly, the total effect. of multiple scattering is basically none for heavy particles, and the local effect of a zig-zag like pattern is very important. Thus, calculating the total range is very phenomenological.

---
## Other aspects

#### Fermi plateau

![[Pasted image 20260503101507.png|431]]

Note that there is a relativistic effect a little bit to the right of the MIP, this relativistic effect is due to very fast particles ignoring part of the electric field of the electrons in the target because of  their relativistic correction. Note also this happens before the critical energy, so that's not Bremsstrahlung.

#### Sterheimer effect

On top of Fermi's plateau, there is a screening of the charge (also relativistic). The density effect arises from **dielectric screening of the transverse electric field** of the fast particle by collective polarization of the medium, so the term becomes ln(ℏωp​/I). It is large in dense media, small in gases. This is why gas detectors retain dE/dx discrimination power at high βγ that dense detectors lose.

#### [[Delta-rays]]

#### Mean vs Expected

The distribution of energy lost in the material is distributed with a lot of gaussians, mainly because of small peaks in the excitations and ionization, and because of the Delta-rays. All of these things contribute to the distribution being non-gaussian, but very. Landau like distribution:
![[Pasted image 20260503104238.png|421]]

This effect is very important for thin materials (more than for thick absorbers):
![[Pasted image 20260503105105.png|520]]


#### For PID

Different particles can be distinguished from others at different momentum ranges. For example, below 0.5GeV all the particles are distinguishable... but after that the pion and the kaon cannot be separated, basically after 1GeV everything merges.
There is a way of using the spread of the energy loss vs the mean as a function of distance, as they do in some [[TPCs]] doing something called truncated mean. 
But that's more random and tricky.


---

### More random facts

- Be aware as well that at energies above the TeV scale (see HL-LHC) the radiation losses for muons become considerably important.
- of course, shell effect matter as they can cause non-linearity of the electrons, and change the ionization relations, that's why there is a $\delta$ at the end of the equation.
- This DOES NOT start an EM SHOWER!!!
  This is because the mean ionization energy goes up to KeV, so whatever electron gets knocked off, will be below the critical energy and hence the way it will loose energy is via more ionization, not via Bremsstrahlung... the shower does not get produced.