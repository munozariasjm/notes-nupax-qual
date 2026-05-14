**High-Voltage CMOS Monolithic Pixel**

A [[MAPS]] variant that uses a **deep $n$-well biased at high voltage** ($\sim 60$–$120$ V) to create a real depletion region around the collection electrode. The reasonable compromise between cheap monolithic fabrication and the speed/radiation-tolerance needed for high-rate experiments.

- **How it Works**: Standard CMOS process modified to allow a $\sim 100$ V reverse bias on a deep $n$-well that hosts both the collection electrode and the in-pixel electronics. The depletion zone is $\sim 10$–$50\,\mu$m thick depending on substrate resistivity and bias. Charge is collected by **drift** (fast, $\sim$ ns), not diffusion as in classical MAPS. The full CMOS in-pixel circuitry (amplifier, discriminator, latches) sits inside the same well.
- **Main Use**:
  - **Mu3e** ($\mu^+ \to e^+ e^- e^+$ at PSI): MuPix chips — 50 $\mu$m thin, $80\times 80\,\mu$m pixels, $\sim 20$ ns time resolution.
  - **ATLAS ITk outer layers** (HL-LHC upgrade): CMOS option being qualified for the strip-replacement layers.
  - **CLIC** prototypes (CLICpix-CMOS).
  - **LHCb Mighty Tracker** (under R\&D).

### Advantages
- **Drift-collected charge** $\Rightarrow$ fast ($\sim$ ns) and more radiation tolerant ($\sim 10^{15}$ n$_\text{eq}$/cm$^2$) than diffusion-MAPS.
- Industry CMOS foundry $\Rightarrow$ orders of magnitude cheaper per cm$^2$ than hybrid pixels.
- Monolithic = thin, no bump bonds.

### Disadvantages
- Larger pixel pitch than hybrid (limited by in-pixel electronics area).
- High voltage in a CMOS process needs careful well-engineering; not every foundry supports it.
- Lower fill factor than DMAPS with full depletion.

### Variants
- **Small-collection-electrode DMAPS** (e.g. MALTA, TJ-Monopix): tiny $n$-well for low capacitance, modified process to extend depletion.
- **Large-collection-electrode HV-MAPS** (MuPix, ATLASpix): high speed and uniformity at the cost of higher capacitance.

See [[MAPS]], [[DEPFET]], [[CCD]] for the broader monolithic family.
