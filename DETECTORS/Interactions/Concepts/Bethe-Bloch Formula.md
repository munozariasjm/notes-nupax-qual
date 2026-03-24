![[Pasted image 20260321212419.png]]

The BB, eq. is a function of the material and the $\beta \gamma$ of the material that tells us the radiated power emitted via ionization of the material.
Note that in the plot, the range (for a $\mu$ is between 10 MeV and 100 GeV) is where the effect is valid. 
The formula goes like:

$$
\langle -dE/dx\rangle = K (z^2)\bigg(\frac{Z}{A}\bigg)\bigg(\frac{1}{\beta^2}\bigg)\Bigg[(1/2)\ln\bigg(\frac{\beta^2\gamma^2 T_{max}2m_e}{I_{mat}^2}\bigg)-\beta^2\Bigg]
$$

Here,
- $W_{max}$ is the maximum energy transfer kinematically allowed
- $I_{mat}$ is the mean excitation potential (material-dependent)


**Facts**
Lets note a couple of interesting things from this equation:

- The position of the [[MIP]] is independent of the particles.

- For a single particle (at fixed momentum $\beta \gamma$) the particle's information just depends on $z^2$.

- To obtain the actual stopping power, it is necessary to multiply by the material volume density.

- This gives you the mean energy lost, not the most probable density. To obtain the most probable, we can use a Landau distribution.


At low momentum... the log is almost not relevant so that the $\beta^2$ can be used to determine the particle's momentum (because the plots are moved to the right.)
![[Pasted image 20260322130735.png|373]]

Additionally, we can see that for the particles.... if we integrate, the power lost by particles in the medium follows the [[Bragg curve]].