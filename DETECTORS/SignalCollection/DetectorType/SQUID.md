**Superconducting Quantum Interference Device**

The most sensitive **magnetometer** ever built, and the universal readout amplifier for cryogenic detectors ([[TES]], [[Bolometers]], axion haloscopes).

- **How it Works**: A superconducting loop interrupted by one (RF-SQUID) or two (DC-SQUID) **Josephson junctions**. The supercurrent around the loop is a periodic function of the enclosed magnetic flux with period $\Phi_0 = h/(2e) \approx 2.07\times 10^{-15}$ Wb (the flux quantum). A small flux change shifts the I-V curve $\Rightarrow$ the voltage across the SQUID encodes $\Phi$. Operated in a **flux-locked loop** (FLL): a feedback coil cancels the input flux, and the feedback current is the linear output.
- **Main Use**: Sensing magnetic flux at the $10^{-6}\Phi_0/\sqrt{\text{Hz}}$ level $\equiv$ fT/$\sqrt{\text{Hz}}$ fields. Used as **front-end amplifiers** for any detector whose signal can be transduced into a current change (TES bolometers, magnetic microcalorimeters, axion experiments like ADMX), in biomagnetism (MEG, MCG), and as quantum-limited microwave amplifiers in their dispersive variants.

The device is the closest thing to a perfect transducer between the **magnetic-flux world** and the **voltage-readout world**. Two Josephson junctions in parallel act like a SQUID-shaped double-slit: changing $\Phi$ shifts the interference fringe of the supercurrent, and that fringe is what is read out.

### Why it matters for particle physics
- **TES bolometer readout**: a TES has milli-ohm impedance; a transformer coil converts $\Delta R \to \Delta I \to \Delta\Phi$ into a SQUID. This is the standard cryogenic amplifier chain (CMB experiments, dark matter, CUORE/CUPID).
- **Time-Division Multiplexing (TDM)** and **Microwave SQUID Multiplexing ($\mu$mux)** let thousands of cryogenic pixels share a few wires out of the cryostat — without this, large [[Bolometers]] arrays are impossible.
- Axion haloscopes (ADMX): Josephson Parametric Amplifiers (JPAs) reach the **standard quantum limit** for microwave photon detection.

### Advantages
- Dissipation per channel $\ll$ pW; compatible with mK fridges.
- Bandwidth from DC to GHz (depending on variant).
- Flux noise approaching $\mu\Phi_0/\sqrt{\text{Hz}}$, energy sensitivity within a factor of $\sim 10$ of $\hbar$.

### Disadvantages
- Needs liquid helium ($\sim 4$ K) for low-$T_c$ Nb SQUIDs, or LN$_2$ for high-$T_c$ YBCO (worse noise).
- Vulnerable to ambient magnetic field jumps — requires multi-layer $\mu$-metal + superconducting shielding.
- Strict slew-rate limit in FLL: a fast transient can cause $\Phi_0$ jumps ("flux slips") that lose count.

### Gotchas
- The output is **periodic in $\Phi$** — without the flux-locked loop you cannot tell which fringe you're on.
- "DC-SQUID" really means biased above the critical current; the readout is always AC modulated.
