Today the title of my talk is going be on the experiment TOKO I and II
The outlook of the talk is going to be the following:

1. Physics and Motivation
2. Challenges and Detector
3. Upgrade and Outlook
Three key messages for each one of them
## 1. Physics and Motivation

There are several ways of looking for new physics BSM, one can look for resonances using high energy colliders, or alternatively one can also use precision measurements on rare decays to look for differences between the SM and the experimental value.

In the SM, the rare kaon decays are very suppressed and open a very particular opportunity for precision measurements for several reasons.

One of this golden modes for kaon decays is k->$\pi \nu \bar \nu$ which occurs via a FCNC in penguin and loop levels:

![[Pasted image 20260426225623.png]]

These diagrams are very suppressed as they are both CP violating and GIM suppressed. 
However, we don't have any strong argument to believe a contribution from NP has to follow the same suppression, and hence these diagrams are very sensitive to possible interactions with elements from models like axion-like fields, dark photons, or lepto-quarks.

So to recap there are three main reasons why measuring this diagram is well motivated:
1. The process is very clean in the SM... This is because there aren't any long range correlations adding to the diagram, so the cross section is 3 × 10⁻¹¹ with only 2% Non-parametric error from the SM total error ~10%, which comes from the CKM.
2. It can access physics in many BSM models that directly affect it, and this is the only direct probe of CP violation in the $s \to d$ sector. ***
3. Finally, this diagram is connected with the $K^+\to \pi^+\nu \bar \nu$ process which was studied (and observed within agreement with the SM at NA62), the relation is the Grossman-Nir bound, which is model independent and gives: $$\Gamma(K^+\to \pi^+\nu \bar \nu)/\Gamma(K_L\to\pi \nu \bar \nu) \leq 4.3$$
So as this combination of factors make $K_L\to\pi \nu \bar \nu$ a very inetersting testbed for new physics up to O100TeV.
### Detector (Koto1) and Challenges

So the KOTO I deals with an extremely hard task... to correctly identify evenrs, we have three main challenges: 
- They are dealing with a neutral beam, which they don't have fully characterized yet.
-   Two missing neutrinos plus no parent tag means our only kinematic constraint is the $\pi^0$ mass hypothesis. 
- The $K_L$ has many other dominant decays that share very similar characteristics to this one, for example:
	- $K\to \gamma \gamma$
	- $K\to 3\pi^0 \to 6\gamma$
	- KL → 2π⁰
	- KL → π±e∓ν

To suppress them, it is necessary to have an hermetic detector fully of VETO trackers.
Additionally, to impose the right kinematic cuts on the detection position, as we will explore in a second after I show you the detector Layout:

![[Pasted image 20260427000326.png|589]]

[TODO: Explain very breafly each one]

- The proton source (neutral pencil beam).
- How many neutral kaons per second they have?
- Photon absorber.
- Colimator.
- Hermetic Veto system (calorimeter + reason for this).
- Explain the upstream charge veto.
- Explain the calorimeter -> What is the resolution, timing, energy of the photons detected, etc.
- Explain how the trigger system works.

With these, the idea is to hypothesize the position of the pion happens inside the vertex.
so that they can build their kinematic constraint using:
$$
m_\pi^2 = 2 E_{\gamma1}  E_{\gamma2} \ (1-\cos(\theta))
$$
And since $\theta$ depends on the vertex position, what they do is build an acceptance region that looks like this:

![[Pasted image 20260427001048.png|391]]

The raw events are first [TODO: EXPLAIN TRIGGER VERY SIMPLY].
To calibrate the flux and estimate the accidentals, and detector ... they [TODO]

They blinded and then unblinded the acceptance region, in 2019 they announced they had seen 3 events (when the SM bkg is was one). 
That sparked 50 theory papers in the same year trying to explain what the excess, but after revisions, they realized several missing backgrounds:

[TODO: write the missing backgrounds and explanation... ]
 - Halo particles
 - Factor of uncertainty in the beam flux.
 - Bug on triggers and VETO masking.
 - Neutrons interacting with the calorimeter and realizing photons.

So considering all of that, the experiment can currently achieve Br(𝐾𝐿 → 𝜋 0 𝜈𝜈) < 2.1 × 10−9.
The new physics region occurs at 10^-10 (68% CL).

But of course, that is about two orders of magnitude bigger than the Br from SM, so the upgrade became natural.

## 3. Upgrade and Outlooks

In order to have the single event sensitivity needed to within a year reach the SM value [TODO: CORRECT THIS PHRASING] Koto 2 is proposing several upgrades:

- Increased size (according to the )
- An improved calorimeter with $25X_0$ depth and [TODO: Explain more details on the new proposed calorimeter and reasoning].
- Other magnet and better upstream Veto.
- Integrated FPGA with ML for reconstructing the decaying position from the pions from the main axis of the EM shower.
- Better downstream [Todo: explain the new Cherenkov and how it would be different].

[TODO: Make some comments on other proposals (i.e. look for what KLEVER proposed)].

[TODO: Close]

