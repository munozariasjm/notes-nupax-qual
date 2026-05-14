**High-Purity Germanium (HPGe) Detector**

The gold standard for **gamma-ray spectroscopy** below a few MeV. A solid-state ionization chamber with the best energy resolution of any practical $\gamma$ detector.

- **How it Works**: Single-crystal Ge with impurity concentration $\sim 10^{10}$/cm$^3$ (about $10^3\times$ purer than detector-grade Si). The small bandgap ($0.67$ eV) means **only $\sim 2.96$ eV per e-h pair** ($\sim 3\times$ less than Si, $\sim 10\times$ less than gas) $\Rightarrow$ much more carriers per keV $\Rightarrow$ best Fano-limited resolution. Operated at LN$_2$ temperature ($77$ K) to suppress thermal noise from the small gap. Geometry is usually coaxial (true coax, BEGe, point contact) to depleted volumes of $\sim 100$ cm$^3$.
- **Main Use**:
  - **Nuclear $\gamma$-spectroscopy**: AGATA, GAMMASPHERE, GRETA tracking arrays.
  - **$0\nu\beta\beta$ searches in $^{76}$Ge**: GERDA, Majorana Demonstrator, LEGEND — energy resolution $\sim 0.1\%$ at the $Q$-value (2039 keV) is essential to suppress $2\nu\beta\beta$ background.
  - **Reactor / safeguards $\gamma$-spectroscopy** (CTBTO).
  - **Direct dark matter (point-contact Ge)**: SuperCDMS, CDEX, EDELWEISS.

### Headline numbers
| | Value |
|---|---|
| Energy per e-h | 2.96 eV |
| Resolution at 1.33 MeV | $\sim 1.8$ keV FWHM (best in class) |
| Bandgap | 0.67 eV (must cool to $\sim 77$ K) |
| Z | 32 (much better gamma absorption than Si at $Z=14$) |
| Density | 5.32 g/cm$^3$ |

### Advantages
- **Best energy resolution** for $\gamma$ in keV–MeV range.
- Large depletion depths ($\sim$ cm) thanks to high purity $\Rightarrow$ good photopeak efficiency.
- Pulse-shape discrimination for **single-site vs multi-site events** (key for $0\nu\beta\beta$ background rejection).

### Disadvantages
- Needs LN$_2$ cooling continuously (LN$_2$ dewar or electric cooler). Warming and refilling is a maintenance reality.
- Radiation-soft compared to Si (used for spectroscopy, not in colliders).
- Expensive (HPGe crystal growth is slow, low yield).

### Pulse-shape and segmentation
A modern HPGe is segmented (e.g., 36 segments in AGATA) and the time-resolved current pulse is fit to **3D-localize the $\gamma$ interaction within the crystal**, enabling tracking of Compton sequences and orientation determination.

See [[Semiconductor detectors]], [[Inorganic scintillators]] for the photodetector competitor.
