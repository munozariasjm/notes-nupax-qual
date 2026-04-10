	Talk (draft date April 7th)

Hi everyone.
Let me start with an outline of my talk:

	1. Motivation
	2. A Standard Model of the Nuclei?
	3. Learning from observables -> emulation
	4. Outlooks

So I would like to start with a fundamental perspective on how we study nuclear interactions...

	 DRAW: Gluons and quarks -> Nucleons interacting -> An atomic test bed for the nuclei... electrons serve as probles -> Shifting the energy spectrum of transitions -> Measure isotopic shifts -> Obtain information about the charge moments of nuclei (charge radii, magnetic moments, quadrupole moments)...

And we obtain a measurement with an experimental uncertainty attached. The next question is.. how do we correlate this with our understanding of fundamental physics.

We know that fundamentally the nuclear force is a direct effect of the strong force, which arises from QCD. 
However, predicting nuclear values from first QCD principles is fundamentally an impossible task given that at the energy scale of nuclear structure $\alpha_S$ is highly non-perturbative, implying the impossibility to do a converging perturbative expansion at the energies we are interested in.

Hence, the need for an effective theory at this order arises. 
We can think of this like using pure pion exchange and contact terms to model nucleon-nucleon forces. 

	DRAW: Some diagrams... contact terms + pion exchanges + some 2 pion exhanges.

Weinberg came up with a brilliant idea of using spontaneous symmetry breaking to make the forces be mediated by pions. So he figured out a way of building an effective expansion in several orders.

	LO -> NLO -> N2LO -> N3LO

![[Pasted image 20260407201841.png|467]]

Note this interactions should be calculable from first principles, and indeed that is what Lattice QCD does, and this is work in progress.

But for now, to the strength of this constants is fitted to experimental data, and this is what we call LEC. This is done with tritium and scattering data.

**The challenge of ab initio**
Now... lets suppose we are able to have a perfect fit of the LECs, this should allow us to compute the Schrodinger equation. There is a further complication, to solve this equation, just basd on the number of possible single particle states, we need of the order of
$$
T = 2^N (A!)/(N!Z!)
$$
terms, so for the example of 48Ca, this becomes nothing else than 10^27 coefficients, and for Lead... it goes all the way to 10^122 terms. And writing down the Hamiltonian matrix is of order TxT. Which is unfeasible at any supercomputer (the number of atoms in the universe is 10^80).

Hence, what we do is to implement some truncations to the many body wave functions in such a way that the terms are ordered, and our matrix can be solved in a feasible manner via the construction of effective Hamiltonians and operators.

In a similar manner, for each particle, we build a single particle basis that can be truncated up to different sizes (in a variational way)... which is what we call fidelities, in this way, bigger basis implies more resolution in the MB calculation as well as the computational cost of the calculation. A fully converged calculation can take order weeks on a super computer, but a small calculation order minutes.

And so, what people started doing in the field was to perform different fits or so called "calibration" of the effective interactions using a variety of light systems, yielding very similar approaches for light systems:

	Draw the Binding energy for different Hamiltonians predicted for 4He
	
But when we scale up to a large system, like Oxygen

	 Draw scattered interactions at predicting Charge radii of oxygen 16

And a single improvement of the Hamiltonian took time and hundreds of thousands of compute time.
Hence, during a lot of time, the field was hopeless. Not only because of the difficulty to assign error bars to MBT methods themselves, but also because we weren't able to learn anything from the physics yielding good or bad results.
### Emulation

As people learnt how to do with computationally expensive calculations, deep GPs and basis reduction projections came up as a nice way to make the calculations feasible, so they were fitting a per-observable emulator, which allowed to assign the first error bars in models by bayesian sampling the LEC space using likelihoods to reproduce the initial data.

But our realization is that besides the specificity of each one of the nuclear systems, the nature of the force is the same. Hence, we should be using our capability of nuclear systems to simultaneously learn across observables, and across isotopes. 
This lead into the design of BANNANE

	DRAW: Bannane's architecture.

The idea behind BANNANE is to build positional encoders for nuclei (Z, N) and a fidelity, and in addition to the energy constants and the model self recursively learns the corrections up to a higher and higher fidelity.

This allowed for the first time propagate uncertainties across the isotopic chain. One of the remarkable have seen which was 'unlocked' by this method is realizing when our EFT is missing physics... for instance:

	Draw the case of Al isotopes, NLEFT disagrees with Ab-Initio

A natural question is... what can we learn about the LEC in this cases, given that now we can properly identify the cases with pitfalls... which of our interactions aren't well behaved or constrained?

To do this from a technical perspective it is necessary to explore the possible physical states for LECs extrapolating outside the training region. However, controlled extrapolation is still an open problem for universal approximations like BNNs... So to control our outputs we need to build more physics into the system. This lead to our main development... FRAME

	DRAW: FRAME's architecture, point out to the extrapolation on emax, multifidelity, and ability to learn an effective Hamiltonian.

This construction demonstrates proper extrapolation as a nice basis reduction method but also additionally gives us the option to estimate local importances to each one of the LECs. So for the first time, we were able to perform the first study in importance of the LECs as they modify the physical observable.

A nice application of this is Calcium, which is a very interesting case from the perspective of nuclear structure. We saw that an open problem of ab initio not capturing the correct scale of the observables was a matter of the samples, as fits were using outliers.

Additionally, now we can study cases like 

	Draw the importance evolution in the calcium chain for magnetic moments. Compare briefly with charge radii

Things like this show us that... the sample selection done with fits by the community are over-constraining the interaction by hiding MBT errors under the hood, bulk observables rely mostly on NLO, but certain observables have more resolution to particular hamiltonian terms. Of course, via a likelihood profile also allows the improved study of the LEC profiles.

Now, armed with this tool... we can ask very interesting questions... for example, given that we have a limited runtime at a beamline, this can help us decide what isotope to focus on, or if it is better to measure a particular isotope or improve the experimental uncertainty on a particular one to gain the most information on a 'unconstrained' nuclear force component.

### Outlooks

After successfully demonstrating the concept, now world experts in ab-initio nuclear theory are collaborating to build an unified model using multiple MBT, as some of them show to be better at different regions of the nuclear landscape, or modeling correctly deformations or the continuum. 

The ultimate goal is to end up by connecting the nuclear force with true SM parameters by building shared emulators with LatticeQCD efforts...

All of this to have a better understanding of the nuclear force.



## Questions

1. Capi, how do we not get Na into the interaction region?


### Suggestions from the group

1. Split the board in 3
2. Deal with fidelity better
3. Better explanation of what emulation does
4. Mention the publications
5. 