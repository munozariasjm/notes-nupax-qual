	Talk (draft date April 23th)

Hi everyone. 
(Divide the board in 3 sections)
Let me start with an outline of my talk:

	1. How does nuclear structure arise from the fundamental forces
	2. From nuclear forces -> Experiments
	3. From Experiments -> nuclear forces

#### 1. **MOTIVATION**

So I would like to start with a fundamental perspective on how we study nuclear interactions...

	 DRAW: 
	 Fundamental interaction is mediated via gluons, WZ, or gamma (~GeV scale)
	 Nucleons via mesons (~150 MeV scale)
	 Atomic scale + electronic distribution (~MeV)

To access information about the nuclei... what we do in my lab is to access nuclear property by building atomic systems... There is a non-zero overlap in between the wave-function of the electron and the nuclei, so the atomic energy states get modified.
We measure that modification by studying the interaction of the electric field and the charge distribution, we also have a hyperfine splitting from the interaction between the magnetic field of the electron and the nuclear magnetic dipole moment. And we get the electric quadrupole moment by studying how the gradient of the electric field couples to the deviation of the nuclear charge distribution from spherical symmetry.

The idea is conceptually simple: A fast beam of neutralized atoms — think of it as your "detector medium" moving at a few percent of the speed of light — is overlapped collinearly with a pulsed laser. That collinear geometry is what buys you the resolution: the kinematic boost compresses the thermal Doppler spread from GHz down to tens of MHz, the same way a collimated beam has much better angular resolution than an isotropic source. Then you do a two-step process: a first narrowband laser resonantly excites the atom through a specific atomic transition, and a second laser ionizes it into the continuum. You detect the re-ionized atoms one by one — essentially single-particle counting, synchronized to the bunch arrival with a microsecond gate that kills the dominant background.


### 2. **From nuclear forces to experiments**

This takes me to introduce what we can think of the main driver of the nuclear force as a main suspect, which is an effect of QCD.

However, predicting nuclear values from first QCD principles is fundamentally an impossible task given QCD at low energies is highly non-perturbative, implying the impossibility to do a converging perturbative expansion to describe the phenomena we are looking for.

Hence, the need for an effective theory at this order arises. 
We can think of this like using pure pion exchange and contact terms to model nucleon-nucleon forces... so considering some possible interactions,

	DRAW: Some diagrams... contact terms + pion exchanges + some 2 pion exhanges.

Weinberg came up with a brilliant idea of using spontaneous symmetry breaking to make the forces be mediated by pions. So he figured out a way of building an effective expansion in several orders.

	LO -> NLO -> N2LO -> N3LO

![[Pasted image 20260407201841.png|467]]

Note the strength of these interactions (coupling constants) should be calculable from first principles, and indeed that is what Lattice QCD does, and this is work in progress.

But for now, to the strength of this constants is fitted to experimental data, and this is what we call LEC.
This is done with tritium, oxygen, and scattering data to obtain a 'calibration'.

**The challenge of ab initio**
Now... lets suppose we are able to have a perfect estimation of the LECs, this should allow us to compute the Schrodinger equation. 
There is a further complication, to solve this equation, just basd on the number of possible single particle states, we need of the order of
$$
T = 2^N (A!)/(N!Z!)
$$
terms, so for the example of 48Ca, this becomes nothing else than 10^27 coefficients. And writing down the Hamiltonian matrix is of order TxT. Which is unfeasible at any supercomputer (the number of atoms in the universe is 10^80).

	DRAW: [Hamiltonian]_(TxT) -> Unfeasible

Hence, what we do is to implement some truncations to the system using many body methods, and our matrix can be solved in a feasible manner via the construction of effective Hamiltonians and operators. They are systematically improvable:

	DRAW: [Effective Hamiltonian (LECs)]_(e4xe4) -> fidelity -> ~ <vi|O|vj> 

Yet getting a converged calculation can take order weeks on a supercomputer, specially after doing this the number of correlators is ~(910)^6 for state of the art methods.

And this is called the ab-initio revolution of nuclear physics... For most of the doubly magic nuclei, it became possible to compute binding energy yielding errors of around 5% wrt experiment.

Now, when it became computationally feasible to start to do calculations for other open shell nuclei, 

And so, what people started doing in the field was to perform different fits or so called "calibration" of the effective interactions using a variety of light systems, yielding very similar approaches for light systems:

	Draw the Binding energy for different Hamiltonians predicted for 4He
	
But when we scale up to a large system, like Calcium 

	 Draw scattered interactions at predicting Charge radii of 52Ca.
	
So people started computing a value for a particular set of LECs, spending months of supercomputer time (and a lot of money) to obtain a value that diverged by orders of ~50%.

Hence, during a lot of time, the field was hopeless. Not only because of the difficulty to assign error bars to MBT methods themselves, but also because we weren't able to learn anything from the physics yielding good or bad results.
This motivated the question. Is it possible to find functional approximations to allow for estimation of observables?

	 DRAW: LECs -> f -> Obs.
### 3. **From experiments to nuclear forces**

As people learnt how to do with computationally expensive calculations, deep GPs and basis reduction projections came up as a nice way to make the calculations feasible, so they were fitting a per-observable emulator, which allowed to assign the first error bars in models by bayesian sampling the LEC space using likelihoods to reproduce the initial data. Yet, all of these approaches were seriously constrained by training data generation.

But our realization is that besides the specificity of each one of the nuclear systems, the nature of the force is the same. Hence, we should be using our capability of nuclear systems to simultaneously learn across observables, and across isotopes. 
This lead into the design of BANNANE

	DRAW: Bannane's architecture.

The idea behind BANNANE is to build positional encoders for nuclei (Z, N) and a fidelity, and in addition to the energy constants and the model self recursively learns the corrections up to a higher and higher fidelity. 
This work allowed to obtain very nice physics insights and perform proper uncertainty quantifications.

A natural question is... what can we learn about the LEC in this cases, given that now we can properly identify the cases with pitfalls... which of our interactions aren't well behaved or constrained?
To do this from a technical perspective it is necessary to explore the possible physical states for LECs extrapolating outside the training region. However, controlled extrapolation is still an open problem for universal approximations like BNNs... So to control our outputs we need to build more physics into the system. This lead to our main development... FRAME

	DRAW: FRAME's architecture, point out to the extrapolation on emax, multifidelity, and ability to learn an effective Hamiltonian.

This construction demonstrates proper extrapolation as a nice basis reduction method but also additionally gives us the option to estimate local importances to each one of the LECs. So for the first time, we were able to perform the first study in importance of the LECs as they modify the physical observable.

This is a very interesting case from the perspective of nuclear structure. We saw that an open problem of ab initio not capturing the correct scale of the observables was a matter of the samples, as fits were using outliers, and the ground thruth seems to be overall pretty well attained to theory.

	DRAW: in the orginal H scattered vs exp show a ground distribution with big uncertainty.

Moreover, this has allowed us to perform things like sensitivity analysis to input LECs, opening the first insights into how do effective nuclear forces affect things we can measure in the lab. Performing global inverse problem analysis to complete isotopic chains.

	DRAW: in the orginal H scattered show a reduced ground distribution.

And additionally we are now doing experimental guidance because now we can ask... given that we are interested in gaining more intuition/resolution in this particular LEC or aspect of the nuclear force, should we measure a particular isotope, or instead for example improve the resolution on one of the nuclei.
### Outlooks

After successfully demonstrating the concept, now world experts in ab-initio nuclear theory are collaborating to build an unified model using multiple MBT, as some of them show to be better at different regions of the nuclear landscape, or modeling correctly deformations or the continuum. 

The ultimate goal is to end up by connecting the nuclear force with true SM parameters by building shared emulators with LatticeQCD efforts...

All of this to close the experiment theory gap in nuclear physics.

# Easy FORESEEN QUESTIONS

### About the experiment

1. **Can you describe better your experiment?**
	Basically, our experiment uses the electronic states to probe the EM moments of the nuclei. There are many approaches to do so... one of the ones I have been working in the past is 

2. **What are the energy scales you measure**
	The energy scale of a normal isotopic shift is determined by the formula to obtain the charge radii:
	$$
\delta\nu^{AA'} = K_{ms}(1/m_A - 1/m_{A'}) + F(\delta\bra\ r^2\ket)
$$
	This is of the order of ~10^-4 eV (which is around 100MHz).
	
	Then, the other higher order observables might be of 10^-5 and 10^-7 eV.
	The electric quadrupole moment is a splitting induced by the Hyperfine structure. This manifests as $Q\cdot \nabla E$
	
	The magnetic moment $\mu$ is introduced as a shift. So it manifest as $\mu \cdot B$ 


1. **What is the biggest systematic?**
2. **How do you get the radioactive elements/ions**?
3. **Experimentally, how do you look for new physics?**

### About theory

1. **How does ChEFT work**?
2. **How is the expansion normalized**
3. **Give me a better computational idea of the computational cost**![[Pasted image 20260413224756.png|418]]

### About ML

1. **How are the uncertainties being calculated**
2. **How is the model trained**? Write the loss
3. How do you make sure it isn't overfitting
4. How do you make sure the uncertainties are representative
5. 