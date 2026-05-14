**Microchannel-Plate PMT**

A photomultiplier where the discrete dynode chain is replaced by a **glass disk drilled with millions of $\sim 10\,\mu$m channels**, each acting as a continuous dynode. The result is the same gain in a fraction of the volume and with $\sim$ ps timing.

- **How it Works**: Photocathode emits a photoelectron $\Rightarrow$ accelerated into a microchannel of an MCP (a $\sim 1$ mm glass plate with $\sim 10\,\mu$m diameter channels, bias $\sim 1$ kV). The electron strikes the channel wall, ejecting secondaries that cascade along the channel ($\sim 10^3$–$10^4$ gain per plate). Stacks of 2 MCPs ("chevron") give $> 10^6$ total. The signal hits a pixelated/striped anode at the back.
- **Main Use**:
  - **TOF systems**: PANDA Barrel TOF, ePIC TOF (ps timing, $\sim 30$ ps single-photon).
  - **DIRC and Cherenkov ring imagers**: PANDA Barrel DIRC, GlueX DIRC.
  - **Large-area cosmology**: future cosmic-ray air-fluorescence (POEMMA), Cherenkov astronomy.
  - **TOF-PET R\&D**.

### Headline numbers
| | Value |
|---|---|
| Gain | $10^5$–$10^7$ |
| Single-PE timing | $\sim 25$–$50$ ps |
| Active area | up to $\sim 10\times 10$ cm$^2$ (LAPPD) |
| Magnetic-field tolerance | Up to $\sim 1$ T (operating in field) |
| Lifetime | Limited by ion feedback unless **ALD-coated** (new LAPPD) |

### Advantages
- **Picosecond timing** — the gold standard for single-photon TOF.
- Compact compared to PMTs of equivalent gain.
- Works in magnetic fields (channels are short).
- Pixelated or stripline readout possible.

### Disadvantages
- **Ion feedback** historically limited lifetime (gas molecules ionized by the cascade fly back to the photocathode and damage it). Solved in modern LAPPDs by **atomic-layer deposition** (ALD) coatings.
- Expensive.
- Rate limited per pore (each channel needs $\sim$ ms to recharge).

### LAPPD
**Large-Area Picosecond Photodetectors** are MCP-PMTs scaled up to $\sim 20\times 20$ cm$^2$ with ALD-coated borosilicate plates — the basis for next-generation neutrino and Cherenkov detectors (ANNIE, future Hyper-K options).

See [[PMTs]], [[HPD]], [[SiPM]], [[Photodetector zoo]] for the full landscape.
