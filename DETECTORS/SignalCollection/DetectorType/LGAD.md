**Low Gain Avalanche Detector**

The modern solution to **4D tracking** (3 spatial + 1 timing coordinate) at the HL-LHC. Essentially a thin silicon pad with a built-in moderate gain layer to boost the signal-to-noise without going full [[Avalanche Photodiode]].

- **How it Works**: A standard $n^+$-$p$-$p^+$ silicon pad with an extra highly-doped $p^+$ "gain layer" implanted just below the $n^+$ electrode. This creates a strong local field ($\sim 300$ kV/cm) that produces a moderate avalanche multiplication (**gain $\sim 10$–$30$**, much less than an APD's $\sim 100$–$500$). The signal is short and steep, giving timing resolutions of $\sim 30$ ps per hit.
- **Main Use**: **Time-of-flight** layers for HL-LHC upgrades: the ATLAS HGTD and the CMS MTD endcap. They tag the production vertex among the $\sim 200$ pile-up vertices per bunch crossing by timing.

![[Pasted image 20260324175145.png]]

The gain is deliberately kept low so that **shot noise from the multiplication does not spoil the timing** (Landau fluctuations dominate the time jitter, $\sigma_t \approx t_\text{rise}/(S/N)$).

### Advantages
- Sub-50 ps timing per layer, intrinsic to a silicon pad sensor (no extra readout electronics tricks).
- Compatible with standard silicon foundries; cheap relative to MCP-PMTs.
- Radiation tolerant up to $\sim 1.5\times 10^{15}$ n$_\text{eq}$/cm$^2$ (HL-LHC outer ring requirement).

### Disadvantages
- The gain layer is the radiation-weak link: acceptor removal at high fluence kills the multiplication. Mitigations: carbon co-implantation, [[Silicon radiation damage]].
- No fine segmentation: pads are typically $\sim 1$ mm, because the gain layer needs a uniform field and inter-pad regions have no gain ("fill factor" problem). AC-LGAD and trench-isolated variants try to solve this for **4D pixel** tracking.
- Not single-photon sensitive; designed for MIPs.

### Variants
- **AC-LGAD / RSD** (resistive AC-coupled): a continuous gain layer with resistive $n^+$, AC-coupled pixel pads above. Charge sharing $\Rightarrow$ position resolution $\sim 10\,\mu$m with $\sim 30$ ps timing.
- **TI-LGAD** (trench-isolated): trenches replace JTE/p-stops to push fill factor toward 100%.
- **Deep-junction LGAD**: gain layer buried deeper for radiation hardness.

See [[Silicon pixel detector]] for the pure spatial counterpart and [[Avalanche Photodiode]] for the high-gain cousin.
