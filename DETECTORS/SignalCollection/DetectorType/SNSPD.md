**Superconducting Nanowire Single-Photon Detector**

A current-biased superconducting nanowire that **goes normal when a single photon hits it**, producing a fast voltage pulse. The dominant single-photon technology for telecom-IR and quantum optics.

- **How it Works**: A long ($\sim$ mm) thin ($\sim 5$ nm) narrow ($\sim 100$ nm) nanowire of NbN, NbTiN, WSi, or MoSi is biased close to its critical current $I_c$ on a meander filling a $\sim 10\times 10\,\mu$m square. A single absorbed photon creates a **hotspot** of broken Cooper pairs $\Rightarrow$ local resistance appears $\Rightarrow$ current is pushed past $I_c$ in the surrounding sidewalks $\Rightarrow$ the wire briefly goes normal across its width $\Rightarrow$ voltage pulse. The kinetic inductance then re-traps the current and the wire recovers in tens of ns.
- **Main Use**: Single-photon counting in the visible-to-MIR range. Used in:
  - **Quantum networks / QKD** (loophole-free Bell tests with WSi SNSPDs).
  - **Deep-space optical communication** (NASA DSOC, Psyche mission, ground station at Palomar).
  - **LIDAR**, optical-clock comparisons, exoplanet transit photometry.
  - **Particle physics niche**: dark photon and millicharged DM searches looking for $\sim$ eV signals in cryogenic detectors.

### Headline numbers
| | Value |
|---|---|
| PDE (1550 nm) | $> 95\%$ (WSi) |
| Dark count rate | $< 1$ Hz (good shielding) |
| Timing jitter | $< 30$ ps |
| Recovery time | $\sim 10$–$50$ ns |
| Operating $T$ | $0.8$–$2.5$ K (often pulse-tube + sorption fridge) |

### Advantages
- Combine **near-unity efficiency**, **very low DCR**, and **ps-scale timing** in one device — unique to SNSPD.
- Works from UV to mid-IR; tunable cutoff by film thickness and wire width.
- Insensitive to magnetic fields, unlike [[PMTs]] and [[Avalanche Photodiode]].

### Disadvantages
- Cryogenic — typically $\sim 2$ K closed-cycle, or sub-K for very long-wavelength variants.
- Latch-up: if the bias is too close to $I_c$, the wire stays normal and must be reset.
- Photon-number resolving requires segmented designs (PNR-SNSPD).

### Comparison
See [[TES]] (best energy resolution, slow), [[MKID]] (best multiplexing, moderate energy info), [[SNSPD]] (best timing + DCR + telecom efficiency, no energy info). [[Photodetector zoo]] has the side-by-side numbers.
