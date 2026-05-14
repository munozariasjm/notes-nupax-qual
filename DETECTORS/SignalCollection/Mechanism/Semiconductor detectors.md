They are a particular good combination of good energy and spatial resolutions.
In essence they are solid state ionization detectors, mainly used in high density scenarios (space limited).

In tracking detectors, the energy loss in the detector should be minimal, whereas for energy spectroscopy the stopping power should be maximized, so for gamma rays high materials are desirable. Additionally, a good understanding of material's work function (energy to create an electron-ion pair).

We can classify the detector types in several designs, but most of them in general use Silicon (sometimes Ge). For several reasons like an optimal work function (~4eV) which maximizes the generated signal at room temperature, also its decently tolerant to [[Radiation damage]] and is decently commercial.

### Silicon tracking systems

Silicon trackers are primarily used for **high-precision position sensing**

- [[Silicon strip detector]]
- [[Silicon pixel detector]] — hybrid pixels (sensor bump-bonded to readout chip).
- [[CCD]] — charge-coupled devices, low noise, slow (SLD, SENSEI).
- [[MAPS]] — monolithic active pixels (ALICE ITS2, STAR HFT).
- [[HVCMOS]] — high-voltage monolithic CMOS (Mu3e, ATLAS ITk).
- [[DEPFET]] — in-pixel FET with internal gate (Belle II PXD).
- [[3D silicon sensors]] — columnar electrodes for HL-LHC innermost layers.

### Silicon Photon detectors

These devices convert light (photons) into electrical signals, often for reading out scintillation or Cherenkov radiation.

- [[SiPM]] (Silicon Photomultiplier)
- [[Avalanche Photodiode]]
- [[PIN photodiode]]

### Timing silicon — 4D tracking

- [[LGAD]] — Low Gain Avalanche Detectors, $\sim 30$ ps timing (ATLAS HGTD, CMS MTD).
- AC-LGAD / TI-LGAD variants for pixelated 4D tracking.

### Non-silicon solid-state

- [[Germanium detector]] — best $\gamma$ energy resolution; cryogenic; $0\nu\beta\beta$ in $^{76}$Ge.
- [[Diamond detector]] — wide bandgap, room-$T$, ultra-radiation-hard (LHC BCMs).
- [[CdZnTe]] — high-$Z$, room-$T$ $\gamma$ imaging (NuSTAR, Swift-BAT, SPECT).

### Cryogenic solid-state / superconducting

Read out almost universally by a [[SQUID]] front-end.

- [[Bolometers]] — energy-via-temperature absorbers (CUORE, CRESST).
- [[TES]] — Transition Edge Sensors, best calorimetric resolution (CMB, X-IFU, SuperCDMS).
- [[MKID]] — Microwave KIDs, frequency-multiplexed photon detectors.
- [[SNSPD]] — Superconducting Nanowire Single Photon Detectors, $> 95\%$ PDE at telecom.

The configuration is normally a **pn junction** with reverse bias so that there is a big depletion region. This is the case so that when a particle passes it creates the effect of having a very thin effect if a cathode and an anode.
![[Pasted image 20260324172000.png]]


The benefit is that the charges move incredibly fast towards the signal samplers. 

### Gotchas

- Charge collection time decreases with V, which is normally the technique used when the detectors have been suffering from radiation damage.
- These detector's spacial resolution depends on the effects of the [[Hall effect]], because the magnetic field makes the tracks of the electrons to deviate quite a big (and that's also why it is so important to consider the ToF of the anodes as well).


### Radiation damage

There are two main drivers causing radiation damage in these detectors:

 - Damage in the crystal structure because of one particle being hit by a damaging recoil.
 - Charge accumulation in the junctions.