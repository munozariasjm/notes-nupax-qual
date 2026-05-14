**Monolithic Active Pixel Sensor**

Sensor **and** readout electronics fabricated on the **same silicon wafer** — no bump bonding, no separate chip. Cheap, thin, and the standard for low-rate vertex detectors.

- **How it Works**: A commercial CMOS process is repurposed so that each pixel contains a small collection $n$-well, plus a few transistors that amplify and digitize the signal locally. Charge from a MIP drifts/diffuses to the $n$-well in the epitaxial layer. The active circuitry is built **inside** the pixel, allowing per-pixel hit discrimination, addressing, and zero-suppression.
- **Main Use**:
  - **ALICE ITS2 (LHC Run 3)**: ALPIDE chips — first MAPS at the LHC, $27\times 29\,\mu$m pixels, 50 $\mu$m thin, $\sim 10^{10}$ pixels total.
  - **STAR HFT** at RHIC (the first MAPS vertex detector in collider physics).
  - **Mu3e**: HV-MAPS (see [[HVCMOS]]) for $\mu \to eee$.
  - **Belle II PXD**: [[DEPFET]] MAPS variant.
  - **EUDET telescopes** (test beam reference trackers).

### Advantages
- **No bump bonding** $\Rightarrow$ cheap and large-area capable.
- Very thin (can be thinned to $\sim 50\,\mu$m) $\Rightarrow$ minimal multiple scattering, key for soft-track vertexing.
- Industry CMOS process $\Rightarrow$ piggyback on commercial silicon foundries.

### Disadvantages
- Originally slow ($\sim\mu$s) — most charge collected by diffusion through the epi layer. Modern depleted MAPS fix this with full reverse bias.
- Limited radiation tolerance for the classic version ($\sim 10^{13}$ n$_\text{eq}$/cm$^2$) — not suitable for innermost HL-LHC layers without modification.
- Less flexibility for in-pixel digital logic than hybrid pixels (constrained by CMOS rules + sensor needs).

### Variants
- **DMAPS (Depleted MAPS)**: full depletion via high resistivity substrate + reverse bias $\Rightarrow$ ns timing, radiation tolerant.
- **[[HVCMOS]]**: high-voltage CMOS variant with deep $n$-wells.
- **[[DEPFET]]**: in-pixel FET with internal gate.
- **Stitched MAPS**: wafer-scale single sensors (ALICE ITS3 with bent silicon — first curved tracker).

See [[CCD]] for the passive serial-readout alternative, [[Silicon pixel detector]] for hybrid pixels.
