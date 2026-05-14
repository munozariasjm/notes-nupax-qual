**Depleted P-channel Field-Effect Transistor**

A [[MAPS]] variant where the pixel itself is a **transistor whose threshold is modulated by collected charge**. Used as the vertex detector of Belle II.

- **How it Works**: Each pixel is a p-MOSFET built on a fully depleted high-resistivity silicon bulk. Below the FET channel sits an **internal gate** — a deep $n$-implant that collects signal electrons from the bulk. Stored electrons modulate the drain current. To read: row-select, measure $I_D$, then pulse the clear contact to remove the charge. The integration is **continuous and amplified at the source** before any switching, giving very low noise.
- **Main Use**: **Belle II PXD** (the only operating DEPFET detector in HEP). Two layers at $r = 1.4$ and $2.2$ cm, $50\times 55\,\mu$m and $50\times 70\,\mu$m pixels, $75\,\mu$m thin sensors.

### Advantages
- **First-stage amplification inside the pixel** $\Rightarrow$ ENC $\sim 100$ e$^-$, excellent S/N even with thin sensors.
- Full bulk depletion $\Rightarrow$ fast drift charge collection (ns), unlike classic MAPS.
- Very thin material budget (Belle II PXD is $\sim 0.2\% X_0$ per layer).
- Power dissipation only when reading out (rolling shutter), useful in cooling-limited situations.

### Disadvantages
- Custom process (not standard CMOS) — only one foundry (HLL/MPG Halbleiterlabor in Munich).
- Slower than HL-LHC hybrid pixels ($\sim 20\,\mu$s frame time for Belle II). Fine at SuperKEKB rates, not at LHC.
- Single-vendor risk and long production cycle.

See [[MAPS]], [[HVCMOS]], [[Silicon pixel detector]] for the wider monolithic / hybrid landscape.
