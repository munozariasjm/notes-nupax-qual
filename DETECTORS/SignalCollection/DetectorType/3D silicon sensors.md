**3D Silicon Sensors**

Instead of planar electrodes on the top/bottom of the wafer, the electrodes are **columns etched vertically through the bulk** of the silicon. The drift distance is decoupled from the sensor thickness.

- **How it Works**: Deep Reactive Ion Etching (DRIE) drills $n^+$ and $p^+$ columns into a $\sim 200$–$300\,\mu$m thick silicon wafer with column spacings of $\sim 50\,\mu$m. The depletion grows laterally between the columns at very low bias ($\sim 10$ V) and the maximum drift distance is the column pitch, not the wafer thickness.
- **Main Use**:
  - **ATLAS IBL** (innermost LHC layer installed in 2014): the first 3D sensors in a collider tracker.
  - **ATLAS ITk Inner System** and **CMS Inner Tracker Layer 1** for HL-LHC.
  - **Beam-condition monitors** at the LHC (diamond + 3D Si).

### Why 3D is special
At HL-LHC innermost-layer fluences ($\sim 2\times 10^{16}$ n$_\text{eq}$/cm$^2$, see [[Silicon radiation damage]]) planar sensors become almost unusable: charge trapping kills the signal. 3D sensors win because:
1. **Short drift distance** $\Rightarrow$ less charge trapping.
2. **Low depletion voltage** $\Rightarrow$ less power dissipation, easier cooling.
3. Full charge generation length (column length) preserved even after type inversion.

### Advantages
- Best radiation tolerance of any silicon technology.
- Low bias voltage and low power dissipation — critical when cooling tonnes of silicon at HL-LHC.
- Fast (small drift volume).

### Disadvantages
- Hard to fabricate (DRIE is slow and yield is lower than planar).
- Dead area inside the columns themselves (no charge generation in $p^+/n^+$ regions); some pixel inefficiency at perpendicular incidence — solved by slight tilt.
- More expensive per cm$^2$ than planar.

See [[Silicon pixel detector]], [[LGAD]], [[Silicon radiation damage]].
