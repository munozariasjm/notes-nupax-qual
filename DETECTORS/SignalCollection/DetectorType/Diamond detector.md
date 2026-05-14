**Diamond Detector**

A wide-bandgap semiconductor detector (5.5 eV gap, vs 1.1 eV for Si) used where **radiation hardness** trumps signal size.

- **How it Works**: A slab of CVD diamond with metal electrodes on both faces, biased $\sim 1$ V/$\mu$m. A MIP creates $\sim 36$ e-h pairs/$\mu$m (vs $80$ in Si), but the wide bandgap means **almost zero leakage current** even at room temperature, and the **strong covalent lattice resists displacement damage**. No depletion region: the entire bulk is intrinsically insulating.
- **Main Use**:
  - **LHC beam-condition monitors** (BCMs): ATLAS/CMS BCMs, LHCb VELO BCM. They sit closest to the beam where silicon would die in months.
  - **Luminosity monitors**: PLT (CMS), BLM.
  - **High-fluence tracking R\&D**: 3D diamond pixels for FCC-hh.
  - **Spectroscopy of charged particles** in nuclear physics where silicon is too noisy.

### Why diamond is special
| | Si | Diamond |
|---|---|---|
| Bandgap | 1.1 eV | 5.5 eV |
| e-h per MIP / $\mu$m | $\sim 80$ | $\sim 36$ |
| Mobility (e) | 1400 cm$^2$/V·s | 4500 cm$^2$/V·s |
| Breakdown field | $0.3$ MV/cm | $10$ MV/cm |
| Operating $T$ | $-20$°C (LHC) | Room $T$ |
| Radiation tolerance | $\sim 10^{15}$ n$_\text{eq}$/cm$^2$ | $\sim 10^{16}$ n$_\text{eq}$/cm$^2$ |

### Advantages
- Operates at **room temperature** with negligible leakage — no cooling infrastructure.
- Radiation-hard by an order of magnitude over silicon.
- Fast: $\sim$ ns charge collection time, hard breakdown field allows high bias.

### Disadvantages
- **Smaller signal** (factor $\sim 2$ less than Si), and CVD diamond has charge-trapping defects $\Rightarrow$ Charge Collection Distance limits practical thickness.
- Expensive (single-crystal CVD diamond growth is slow).
- Polycrystalline (pCVD) has lower performance than single-crystal (sCVD) but is larger area.

See [[Semiconductor detectors]], [[Silicon radiation damage]].
