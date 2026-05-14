**Transition Edge Sensor**

A superconductor biased **exactly at the edge** of its superconducting-to-normal transition, where the resistance changes from $0$ to $R_n$ over a few mK. A tiny temperature rise from absorbed energy produces a huge resistance change — the most sensitive calorimetric thermometer that exists.

- **How it Works**: A thin film (Mo/Cu or Ti/Au bilayer) is voltage-biased on its $R(T)$ transition curve. An incoming photon or particle deposits energy $E$, the absorber heats by $\Delta T = E/C$, and the resistance jumps. **Electrothermal feedback (ETF)**: the voltage bias means $\Delta R$ reduces Joule heating, so the film self-stabilizes on the transition. Current is read out by a [[SQUID]].
- **Main Use**: 
  - **CMB polarimetry**: Planck HFI, ACT, SPT, BICEP, Simons Observatory, LiteBIRD — kilopixel arrays at 100 mK.
  - **Cryogenic dark matter**: CRESST, SuperCDMS — phonon channel for nuclear-recoil tagging (sub-keV thresholds).
  - **X-ray spectroscopy**: Athena X-IFU, $\Delta E < 3$ eV at 6 keV.
  - **Single-photon optical / IR**: quantum-information detectors.

The resolution is set by **phonon Johnson noise** $\Delta E \sim \sqrt{4 k_B T^2 C/\alpha}$, where $\alpha = (T/R)(dR/dT) \sim 100$ is the dimensionless transition sharpness. At $T = 100$ mK, $C \sim$ fJ/K $\Rightarrow$ $\Delta E$ of order eV is achievable.

### Advantages
- **Energy resolution** unmatched by any other detector ($< 0.1$ eV at IR; few eV at X-ray).
- Single-photon sensitivity with intrinsic energy information (no PMT/SiPM-like binary output).
- Massively array-able with [[SQUID]] multiplexing.

### Disadvantages
- mK operation $\Rightarrow$ dilution refrigerators, slow turnaround, complex.
- Slow response ($\sim$ ms for X-ray, $\sim\mu$s for optical) — saturates at high count rates.
- Saturation if energy deposit drives the film fully normal.

### Comparison with other cryogenic detectors
| | TES | [[MKID]] | [[SNSPD]] |
|---|---|---|---|
| Principle | Resistance on transition | Kinetic inductance shift | Hot-spot drives nanowire normal |
| Multiplexing | TDM/$\mu$mux SQUIDs | Frequency-domain (intrinsic) | One readout per pixel |
| $\Delta E$ resolution | Best | Modest | None (binary) |
| Timing | $\mu$s–ms | $\mu$s | $<30$ ps |

See [[Bolometers]] for the warmer-temperature cousin and [[SQUID]] for the readout chain.
