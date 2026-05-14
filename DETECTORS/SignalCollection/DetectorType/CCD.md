**Charge-Coupled Device**

The classic silicon imager: pixels store charge under MOS capacitors and are **shifted row-by-row to a single output amplifier** through clocked gate voltages. Slow but quiet — the lowest-noise readout per channel of any pixelated silicon technology.

- **How it Works**: A 2D array of MOS gates. A photon (or charged particle) creates e-h pairs in the depleted silicon; electrons collect under the most positive gate. By cycling the gate voltages (3- or 4-phase clocks), charge packets are **shifted column-by-column** to a serial register, then row-by-row to a single low-noise output amplifier. Each transfer is $> 99.999\%$ efficient (CTE).
- **Main Use**:
  - **Astronomy**: Hubble WFC3, SDSS, Pan-STARRS — large mosaics with very low readout noise.
  - **Particle physics vertexing** historically: **SLD vertex detector** at SLAC (the first CCD vertex detector), and proposed for ILC.
  - **Skipper-CCD dark matter**: SENSEI, DAMIC-M — sub-electron resolution by reading the same pixel many times.

### Why Skipper-CCDs matter
A regular CCD has $\sim 2$ e$^-$ readout noise — too noisy to see single electrons. A **Skipper-CCD** uses a floating gate output that can be sampled $N$ times non-destructively; noise scales as $1/\sqrt{N}$. With $N \sim 4000$ samples, single-electron counting is achievable. This is the basis for **sub-GeV DM electron-recoil searches** ([[Dark matter detectors]]).

### Advantages
- Extremely low readout noise ($< 2$ e$^-$, or $< 0.2$ e$^-$ with Skipper).
- High fill factor (no readout circuitry between pixels in a classic CCD).
- Mature, very uniform large-area arrays.

### Disadvantages
- **Slow**: serial readout means full-frame readout times of seconds — useless at LHC rates.
- Radiation-soft (CTE degrades with displacement damage; image lag).
- Operated cold ($-100$°C) to suppress dark current.

### Comparison with active pixels
| | CCD | [[MAPS]] / [[HVCMOS]] |
|---|---|---|
| Readout | Serial (charge shifting) | Parallel (in-pixel transistor) |
| Speed | Hz–kHz frame rate | MHz–GHz |
| Noise | Lowest | Higher |
| Radiation tolerance | Poor | Good (HVCMOS) |
| HEP use | Vertex (SLD), dark matter | LHC trackers (ALPIDE), Belle II |

See [[Silicon pixel detector]] for the modern hybrid alternative.
