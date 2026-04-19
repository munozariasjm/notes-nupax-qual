
Hello, I am going to talk to you about my research, which is linking nuclear forces and experimental physics.

## 0. Outline

What I will be talking about my research are:

1. Motivation.
2. The need for ab-initio nuclear physics.
3. Assigning uncertainties and emulators.
4. BANNANE
	1. Method
	2. Oxygen results
	3. Al results
5. FRAME
	1. Method
	2. Ca results
	3. Outlooks -> Applications to Si (bubble nuclei? EoS?)
6. Conclusions
	1.  Foundational model of ab initio

## 1. Motivation

Briefly explain how do we go from measurements like nuclear linear nuclear spectroscopy to compute observables. {NOTE: NOT TOO COMPLICATED BUT HOLLISTIC}.
We should be able to go from some fundamental constants of the universe like $\alpha_S$ and the mass of quarks to solve the Schrodinger many-body problem and get a prediction for our nuclear observable.
...

## 2. The need for ab-initio nuclear physics.

A complete explanation of the nuclear force is something we have been trying to achieve for a long time, this has lead to remarkable achievements in HEP because it is possible to perform perturbative expansions of the strong force.
However, at low energies there is a further problem with building a representation of our Hamiltonian... the force is not-perturbative at the nuclear scale, so we cannot {? keep going}.

To achieve a proper representation of the nuclear force, one has to build an Effective Field Theory. This was first achieved by Weinberg (actually when he was coming to MIT in his red camaro), we decided to use a Chiral symmetry which is broken at a nuclear-like scale to achieve an expansion in where effectively forces are mediated by pion exchanges and nucleon contacts.
The magnitude of these contributions are called LOW ENERGY CONSTANTS, there are 17 of them and they parametrize the force at different orders, for example, LO yields 4 constants in the form of phase shifts, and N2LO obtain up to 3NFs.

Now, lets suppose we have an oracle, which gives us the perfect expansion for our nuclear Hamiltonian, and now we are interested in computing wavefunction of a nuclear system, like the case of Ge76 (which is very important for DM detection for example), then using a simple parametrization of our nucleons... the exact wavefunction itself has around $10^{122}$ elements, this is even supposing we have a full, well known Hamiltonian.

This is why ab initio nuclear methods are so important...
It gives a way to approximate (but systematically improvable) way to compute nuclear observables at a given Chiral effective order.

So for instance, we can... by computing the nuclear structure observables at higher and higher orders, we can achieve converging solutions to what the infinite space solution would yield.
Generation of low-fidelity calculation takes order minutes on a cluster, but 

## 3. Assigning uncertainties

This allowed to build the first map between effective nuclear forces and observables. The new question how do we assign the values to these effective nuclear force representation (i.e. LECs).

Because these constants are unique, people started building interactions based on fits to scattering data, and light 3 body systems like tritium.
And this became somewhat a circus of different predictions from different groups, since each particular (yet not well constrained fit) yielded different values.
{{Draw diagram showing disagreement among nuclear Hamiltonian}}

![[Pasted image 20260406080031.png|328]]


Hence, we didn't have a way of comparing our model of nuclear structure to backtrace to identify if we were missing physical effects or it was just a matter of not fitting the forces correctly, let alone identify effects coming from BSM physics.

To properly identify the total uncertainties, it is necessary to perform order millions of calculations at full fidelity, which by itself implies years of compute for a single nuclei.

This lead to the idea of building emulators for single nuclei, which implied these calculations were very very data expensive (because we need to build the training data set for each one of the operators for each nuclei).

### 4. BANNANE

The idea that nuclear forces are global lead us to build the first global emulator, in where we designed a Bayesian NN to use the hierarchical nature of ab initio to systematically improve on the predictions from different orders and output some emulation uncertainty for a particular set of LECs.

{DRAW BANNANE's sketch, remark on the delta learning approach}.

Using this emulator one can achieve an understanding across isotopic chain to fully model how is the effective theory really capturing nuclear structure effects for the first time used in Oxygen.

Using this emulator one can start to see interesting phenomena, a clear example of this emulation was the experiment our lab made for Al, where the identification of a clear conflict between ab-initio calculations and Lattice EFT allow for the search of physics improvements missing.
{DRAW Al results}.

### 5. FRAME

Examples like this motivated the search of a better mathematically justified extrapolation in the LEC space, and a direct link between the LEC distributions and the predicted nuclear structure as a whole. 
To tackle these issues, we designed FRAME (Fidelity Resolve Affine Matrix Emulator). It yields several unique design properties:

1. The Hamiltonian is affine to the low energy constants.
2. For a single nuclei, the Hamiltonian is unique.
3. Higher fidelities should be modeled by increasing model spaces.
4. Any importance measure of the LEC has to be weighted by the likelihood profile.

The development yielded a mixture in between a reduced basis model and BANNANE.

{DRAW FRAME w refining matrix structure}

With frame we have observed several things which weren't so clear, like the fact that ab initio can correctly reproduce the overall scale for isotopes up to Ca, trends are captured correctly in Rch (which was an open problem in the field), and now we can explore what is the direct link between observables and nuclear evolution across the shell. We also found the need of different nuclear observables to access better the shell evolution.

{DRAW FRAME's main finding}.

Now we are looking forward to apply this to things like modeling our recent measurements of a possible bubble nuclei. 

But furthermore, this type of emulation allows for nice things like active sample selection, and experimental guidance, as now we can ask things like what would give us more inputs on the nuclear force, reduction of experimental uncertainties on certain nuclei/measuring particular nuclei.

### Outlooks

We look forward to using different methods and chiral order to be able to correctly cross-correlate uncertainties in different axis, but even more exciting, try to build a more foundational link with the fundamental constants to attach the observations and knowledge of the SM better.


