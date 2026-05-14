**Microwave Kinetic Inductance Detector**

A superconducting photon detector that **encodes hits as shifts in the resonant frequency** of a tiny microwave LC resonator. Massively multiplexable because each pixel sits at its own GHz frequency on a single feedline.

- **How it Works**: A superconducting strip has an inductance dominated by the **kinetic inductance** of the Cooper pairs, $L_k \propto m^*/(n_s e^2)$. Photons break Cooper pairs ($\Delta_\text{gap}\sim$ meV), increasing $L_k$, which shifts the resonant frequency $f_0 = 1/(2\pi\sqrt{LC})$ and changes the quality factor $Q$. A homodyne readout on a single coax line probes many resonators at once ($\sim 10^3$ pixels per feedline).
- **Main Use**:
  - **Sub-mm astronomy**: NIKA-2 at IRAM, BLAST-TNG, TolTEC, CMB-S4 candidate.
  - **Optical/NIR with energy resolution**: ARCONS, MEC at SCExAO, future exoplanet spectroscopy.
  - **Phonon sensing in dark-matter searches**: SuperCDMS HV mode uses athermal-phonon-mediated MKIDs.
  - **CCAT-prime / Fred Young Submm Telescope**.

### Advantages
- **Frequency-domain multiplexing is intrinsic** — no extra cold electronics per pixel, just one cryogenic HEMT amplifier per feedline. Scales to $\sim 10^4$–$10^5$ pixels per cryostat.
- Faster than [[TES]] ($\mu$s) at the cost of energy resolution.
- No DC bias and no [[SQUID]] needed (the HEMT does the amplification at $\sim 4$ K).

### Disadvantages
- Energy resolution worse than TES ($R = E/\Delta E \sim 10$–$30$ in optical, vs $> 1000$ for TES).
- Two-Level System (TLS) noise from dielectric defects limits low-frequency phase noise.
- Needs uniform film thickness and resonator definition (lithography-sensitive).

### Variants
- **Lumped-element KID (LEKID)**: meander inductor + interdigitated capacitor, easier to fabricate.
- **Distributed CPW KID**: quarter-wave coplanar waveguide; longer, narrower, used in early NIKA.
- **Phonon-mediated MKID (PMKID)**: large absorber chip with MKID readout collects athermal phonons (SuperCDMS, CALDER).

See [[TES]], [[SNSPD]] for the other branches of cryogenic photon detection.
