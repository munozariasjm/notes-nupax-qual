Three flavors of neutrinos (in the weak basis):

[[Electron Neutrinos]]
[[Muon Neutrino]]
[[Tau Neutrino]]

We are always exposed to a shit ton of neutrinos from the sun (~1Million $\nu/cm^2$) but the cross section is incredibly small (~$10^{-38}cm^2$).
![[Pasted image 20260413092142.png|525]]

That one weird peak is called Glashow resonance, and it corresponds to a **Glashow resonance**, which is the exact energy required to produce a $W$ boson. Note this doesn't happen for the Z because the only type of neutrino NC is a t-process, which dont produce resonances.
### Neutrino mass
Neutrinos are massless in the SM because the coupling to the Yukawa term is zero (so the Higgs doesn't give them any mass), we could potentially just assign some mass to them, but that doesn't explain the couplings are orders of magnitude smaller than what we expect. Technically, we could give them mass via the Dirac mass term but that breaks gauge symmetry, so the only option to give them mass relies in BSM physics. 
This is one of the biggest problems in hep, of unexplained [[Neutrino mass]].

What we observe is the eigenstates of the Hamiltonian are not the same eigenstates of the weak basis (or flavor basis), hence, since the moment they interact... there is a Mixing happening. This is modeled by the [[PMNS]].
The mass eigenstates (in where they propagate) are given by combinations of either:

$$
NH: m_1 \leq  m_2 \ll m_3
$$
$$
IH: m_3\ll m_1 \leq  m_2
$$
The difference is very big for double beta decay scenarios.
![[Pasted image 20260419134546.png|441]]
This is the so called tong plot... so we see that the the majorana mass of neutrinos excludes regions in cases we are interested of NO (preferred) at around 3$\sigma$.
The difference in propagation speeds is what give us the [[Neutrino oscillation]].

Basically, we have constraints from the CMB and other cosmological sources that show us that the total mass of neutrinos is less than $1eV$.
Individually, because of neutrino oscillations... this is very hard to measure, so we only have constraints from both the oscillations, which give us the $\Delta m_{i,j}$.
### Interactions

Neutrinos have 2 types of interactions, neutrinos can interact via the weak sector only because they don't have charge to couple to $\gamma$. So an option is to do CC via W with quarks.
Overall the neutrino cross section varies with the process type but we end up having the cross section basically increasing linearly with energy.
![[Pasted image 20260413090708.png]]

After [[CEvNS]] (literally just kinda nuclear recoil), we start having interactions with actual changes on the environment.
For the CC we have the most important ones / vs nuclei
![[Pasted image 20260411132953.png]]


Basically we have 3 targets:

**Electron**

	Since we dont break anything, neutrinos can interact with electrons via exchanging a W or a Z:

![[Pasted image 20260411121044.png|465]]

This is the process used in many gas chambers used for neutrino detection.

**Individual nucleons** 

This is the source of inverse beta decay.

**Nuclei**



![[Pasted image 20260411132655.png]]


### Neutrino DIS

The neutrino DIS is one of the biggest laboratories for weak mixing angle measurements, as they don't mediate with $\gamma$ and hence the strength of the interaction is very clean and we can compute [[Weinberg's angle]].

This is achievable by taking the ratio $\nu$ and $\bar \nu$:
$$
R = \frac{\Gamma(NC)}{\Gamma(NN)} \sim \sin^2\theta_W
$$

# Neutrino sources

- Radioactivity (beta decay/like) -> ~1 MeV
- Reactor  -> ~1 MeV
- Solar neutrinos -> ~1-8 MeV
- Atmosferic -> >1GeV
- Beams -> ~GeV
# How do we make a neutrino beam

The idea is to use decays of $\pi$ and Kaons. So we can take a proton beam and smash that into a thin target (for example DUNE uses graphite).

Then the trick is to pass the pions/kaons along some magnetic horns to select the charge of the particles and focus the beam.

Then we use a solid rock to stop the charged particles (like muons) that didn't decay.

Then, using things like PMTs, events are easy to label.
For a neutral current interaction, you’re looking for no incoming particle + splash of hadrons + no outgoing leptons • Incoming neutrinos are essentially invisible
For a charged current interaction, you’re looking for no incoming particle + splash of hadrons + 1 outgoing muon.

# Detection mechanisms
See [[Neutrino detectors]].


### Discovery

The endpoint of the spectrum in beta decay would basically indicate that the electron should in principle gather all of the energy remaining. But we observe a spectrum like the following:

![[Pasted image 20260415223134.png]]

People thought it was because the energy wasn't being conserved, but it was... we were just missing the neutrinos.

---

# Open questions

1. Is there a sterile neutrino? 
	1. Microboone says no based on the dissapearance of $\nu_\mu$
2. What is the ordering of the masses
	1. We will see based on [[Superkamiokande]] and [[DUNE]]
3. CP on neutrinos?
	1. DUNE should be able to tell based on $P(\nu_\mu\to\nu_\mu) / P(\bar\nu_\mu\to\bar\nu_\mu)$.
4. What is the absolute mass scale: 
	1. [[KATRIN]], [[Project 8]] (RF cyclotron emission)