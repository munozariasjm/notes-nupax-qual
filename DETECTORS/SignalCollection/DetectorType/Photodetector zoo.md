A summary of all photon-detection technologies with their key figures.

## PMT (Photomultiplier Tube)
Vacuum tube. Photocathode (bialkali Sb-K-Cs or Sb-Rb-Cs, work function $\sim 2$ eV) emits photoelectrons via photoelectric effect. Series of dynodes (8-14, biased $\sim 100$ V each) multiply via secondary emission ($\delta \sim 3$-$5$ per stage). Total gain $10^6$-$10^7$. PDE $\sim 25$-$35$% at 400 nm. Slow ($\sim$ ns rise time). Sensitive to magnetic fields. Very large sizes possible (up to 20", e.g. Super-K). See [[PMTs]].

## Hybrid Photon Detector (HPD)
Photocathode in vacuum + silicon pixel anode. Single-stage acceleration ($\sim 20$ kV). Each photoelectron creates $\sim 5000$ e-h pairs in silicon. Lower gain but higher PDE and positional resolution than PMT. Used in LHCb RICH. See [[HPD]].

## SiPM (Silicon Photomultiplier)
Array of SPADs in Geiger mode. Gain $10^5$-$10^6$. PDE up to $\sim 50$% at 420 nm. Dark count rate $\sim 50$-$100$ kHz/mm$^2$ at room $T$. Insensitive to magnetic fields. Compact, low voltage ($\sim 30$-$70$ V). Crosstalk $\sim 5$-$20$%. After-pulsing $\sim 100$ ns. Dynamic range limited by total number of microcells. Used in: ALICE, CMS HCAL upgrade, LHCb SciFi, ICAL, PET scanners. See [[SiPM]].

## APD (Avalanche Photodiode)
Linear amplification in silicon (gain $\sim 50$-$500$). Sensitive to magnetic fields and temperature. CMS ECAL barrel uses APDs on PbWO$_4$ crystals ($\sim 120{,}000$ channels).

## PIN Photodiode
No internal amplification. Requires low-noise readout. Used where light is plentiful or noise is controlled.

## MCP-PMT (Microchannel Plate)
Stack of glass microchannels, each acting as a continuous dynode. Very fast timing ($\sim 25$ ps). Used in TOF systems and DIRC at PANDA. See [[MCP-PMT]].

## Cryogenic photodetectors
All typically read out through a [[SQUID]] amplifier chain.

- **[[TES]] (Transition Edge Sensor)**: operated at superconducting transition; energy resolution $< 0.1$ eV for X-rays. Used in CMB (Planck HFI), CRESST DM.
- **[[MKID]] (Microwave Kinetic Inductance Detector)**: photon breaks Cooper pairs, shifts resonant frequency of a superconducting microwave resonator. Massively multiplexable.
- **[[SNSPD]] (Superconducting Nanowire Single-Photon Detector)**: photon on NbN/WSi wire drives it normal. PDE $> 95$%, dark count $< 1$ Hz, timing $< 30$ ps. Used in quantum optics, IR astronomy.

## Comparison
| | PMT | SiPM | APD |
|---|---|---|---|
| Gain | $10^6$-$10^7$ | $10^5$-$10^6$ | $\sim 200$ |
| PDE (420 nm) | $\sim 30$% | $\sim 50$% | $\sim 75$% |
| B-field | Sensitive | Insensitive | Sensitive |
| Size | Large | Small ($\mu$m cells) | Small |
| Timing | ns | ns | ns |

## When to use Cherenkov vs. scintillation
**Cherenkov**: directional, threshold-based, continuous spectrum ($\propto 1/\lambda^2$), few photons ($\sim 10$-$100$/cm). Use for PID at $p >$ few GeV, neutrino direction in water, ring imaging.

**Scintillation**: isotropic, many photons ($\sim 10^4$/MeV in NaI), excellent energy resolution. Use for calorimetry, low-energy spectroscopy, $\bar\nu_e$ detection via IBD.

**Hybrid (WbLS)**: water-based liquid scintillator combines both; future detectors (THEIA).
