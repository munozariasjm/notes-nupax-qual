## OPENING — Give the outline (30 sec, always first)

> _"I'll cover three things. First, the context — what we had, what changes at HL-LHC, and what that demands from a calorimeter. Second, the design — why these active materials, why this geometry, and how the readout works. Third, performance and what I see as the genuine open problems."_

Write three column headers on the board before anything else: **[1. MOTIVATION | 2. DESIGN | 3. PERFORMANCE]**

---

---

# BACKGROUND — Detector Physics Fundamentals

_Know this cold. Say it when context requires. Don't lecture — drop it naturally._

---

## How calorimeters work — the fundamentals you need fluent

### Electromagnetic calorimeters

An EM calorimeter measures electrons and photons through the electromagnetic cascade. A photon pair-produces (γ → e⁺e⁻) above 2mₑ, each electron/positron then radiates bremsstrahlung (e → eγ), and the cycle repeats. The shower grows until electrons fall below the critical energy Ec (~10 MeV in Pb, ~40 MeV in Si), where ionization losses dominate over radiation losses.

**Key parameter: radiation length X₀.** The mean distance over which an electron loses all but 1/e of its energy to radiation, also ~7/9 of the mean free path for pair production. The shower maximum occurs at depth t_max ≈ ln(E/Ec) in units of X₀ — so a 100 GeV shower peaks at roughly 16 X₀ in lead. You need ~25 X₀ to contain 99% of the shower. Compact absorbers → dense materials → small X₀ → physically small calorimeter.

**Molière radius R_M:** the radius containing 90% of the transverse energy of an EM shower. R_M ≈ 21 MeV × X₀/Ec. For PbWO₄: R_M ≈ 2.0 cm. For the Si-W HGCAL: R_M in W ≈ 0.9 cm. The calorimeter is dense because W/Cu is the absorber — this gives laterally compact showers. Important for two-shower separation.

**Homogeneous calorimeters** (e.g. PbWO₄ crystals, liquid argon): the active medium IS the absorber. Every ionization or scintillation photon contributes. Resolution is intrinsically better because there are no sampling fluctuations. For crystals: σ/E ≈ a/√E ⊕ b/E ⊕ c, with stochastic term a ~ 2–3%.

**Sampling calorimeters:** alternating layers of dense absorber (Pb, W, Fe, Cu) and thin active medium (Si, scintillator, LAr). Only a small fraction f_samp of the energy is deposited in the active layers. Resolution is fundamentally limited by sampling fluctuations: σ/E ≈ a/√E with a ~ 5–30%/√E. The stochastic term goes as √(E_threshold/f_samp × E), so thinner active layers with less energy sampled means worse stochastic term. HGCAL has 300/200/120 µm Si layers — they're very thin. That's why the 25%/√E stochastic term is expected and acceptable.

> **The fundamental trade-off you need to know by heart:** thinner Si sensors = better radiation tolerance (lower charge loss, lower leakage) + lower capacitance (lower noise) BUT more sampling fluctuations = worse energy resolution stochastic term. Every Si thickness choice in HGCAL is negotiating this trade-off.

---

### Hadronic calorimeters

Hadronic showers are fundamentally messier than EM showers. A pion hitting material produces a hadronic cascade: secondary pions, protons, neutrons, but also π⁰ → γγ (EM component). The fraction of the shower that is electromagnetic, f_em, fluctuates event by event — and this is the dominant source of hadronic energy resolution degradation.

**Nuclear interaction length λ:** the mean free path for hadronic interactions. Always much longer than X₀ — for Fe, λ ≈ 17 cm vs X₀ = 1.76 cm. For Pb: λ ≈ 17 cm vs X₀ = 0.56 cm. A hadronic calorimeter must be ~10λ deep to contain high-energy showers. HGCAL is 10.7λ total.

**The e/h problem:** EM energy deposits produce more signal than hadronic deposits per unit energy (e/h > 1 in most calorimeters), because neutrons and nuclear binding energy losses don't produce measurable signal. If e/h ≠ 1, the fluctuating f_em causes a non-linearity and a resolution contribution that doesn't improve with energy — the constant term. **Software compensation** weights EM-like and HAD-like deposits differently layer by layer to drive effective e/h toward 1. This requires fine longitudinal segmentation. It's one of the core arguments for HGCAL's 24 hadronic layers — and it's why the hadronic resolution results in the TDR are not final.

---

### Silicon sensors — the physics of what happens under irradiation

A reverse-biased silicon pad sensor is a depleted p-n junction. Signal comes from electron-hole pairs created by ionizing particles: 73 e⁻/µm for a MIP in silicon (most probable value for 300 µm). So a 300 µm sensor gives ~22 ke⁻ before irradiation.

**Radiation damage mechanisms:**

1. **Bulk damage (NIEL — Non-Ionizing Energy Loss):** lattice defects from displaced atoms create deep-level traps. These traps capture drifting charge carriers before they reach the electrodes — **charge trapping** reduces the effective charge collected. The trapping time decreases with fluence; above ~10¹⁵ neq/cm², collection from the non-depleted side is severely reduced.
2. **Type inversion (p-on-n sensors):** n-type silicon changes effective doping sign from n to p after sufficient irradiation. Before inversion, depletion starts from the p-side; after, from the n-side. This can be advantageous (collect from the side closest to the readout) or require higher depletion voltage. HGCAL uses p-type (n-on-p) sensors because p-type doesn't invert — the depletion always starts from the p⁺ side (junction side), where the HGCROC readout connects. This is more robust at high fluence.
3. **Increased leakage current:** radiation-induced defects generate electron-hole pairs thermally, linearly with fluence: I_leak = α × Φ × Volume, with α ≈ 3.99×10⁻¹⁷ A/cm after beneficial annealing. This adds shot noise and power dissipation. Cooling to −30°C reduces I_leak by ~8× vs room temperature.
4. **Surface damage (TID):** oxide charges from ionizing radiation affect the surface between Si and SiO₂. This can create inter-pad crosstalk or non-Gaussian noise in n-type sensors (the surface charge enhances the field between n⁺ implants). This is why HGCAL prefers p-type — p-stop isolation naturally handles the positive oxide charge.

**Depletion voltage after irradiation:** initially increases, then after type inversion in p-type (rare here since sensors are n-on-p), eventually reaches a plateau related to the effective doping. In practice, HGCAL operates at 600–800 V bias throughout its life, keeping sensors well over-depleted even at end-of-life.

**Why thinner sensors at higher fluence?** Two effects compound:

1. Thinner sensors need lower absolute charge to maintain S/N — fewer carriers to trap.
2. Leakage current scales with volume: I ∝ thickness. Thinner = lower noise.
3. Lower depletion voltage for same over-depletion: V_dep ∝ d², so halving thickness needs 4× lower voltage.

> **Draw this when explaining S/N:** Plot S and N vs fluence on the board. S decreases (trapping). N increases (leakage current). The S/N = 2.2 at end-of-life for 120 µm sensors is where these curves cross the calibration threshold.

---

### SiPM physics

A Silicon Photomultiplier (SiPM) is an array of Geiger-mode APDs (single-photon avalanche diodes, SPADs) operated above breakdown voltage. Each pixel, when triggered by a photon (or dark current), fires into full Geiger avalanche, producing a standard charge pulse independent of the number of incident photons. The total SiPM signal is the sum of fired pixels.

**Gain:** ~10⁵–10⁶. Effectively a photodetector with PMT-like gain, semiconductor footprint.

**Photon detection efficiency (PDE):** product of geometric fill factor × quantum efficiency × Geiger probability. Typical ~30–40% at peak wavelength.

**Key non-idealities:**

- **Saturation:** if too many photons hit simultaneously, all pixels fire and you lose linearity. For a 7500-pixel SiPM like in HGCAL, the response becomes non-linear above ~1000 photons (>10% occupancy). The SiPM-on-tile geometry helps — each tile is read individually so dynamic range per SiPM is manageable.
- **Dark count rate (DCR):** thermal generation fires pixels without photons. DCR ~ 100 kHz/mm² unirradiated, but scales linearly with fluence after irradiation (same leakage-current physics as silicon sensors). At 8×10¹³ neq/cm² and −30°C, the DCR is still manageable — that's why −30°C is critical for SiPMs too. The DCR contributes shot noise: σ_DCR = √(DCR × τ_integration) in units of photoelectrons.
- **Optical crosstalk:** a Geiger avalanche emits secondary photons that can trigger neighboring pixels. Crosstalk probability ~5–20%. Manageable in SiPM-on-tile if kept small.
- **After-pulsing:** trapped carriers released after an avalanche can retrigger the pixel. Time constant ~ns.
- **Temperature dependence of breakdown voltage:** V_BR changes ~60 mV/°C. Stable operation requires stable temperature → another reason for active cooling at constant −30°C.

---

### Why PbWO₄ fails at HL-LHC fluences

PbWO₄ crystals are outstanding EM calorimeter material: X₀ = 0.89 cm (compact), τ_scint = 6.5 ns (fast), no hygroscopic, good radiation tolerance _up to a point._

**Radiation damage in crystals:** Ionizing radiation creates color centers (F-centers, polarons) that absorb the scintillation light. The induced absorption coefficient µ increases with dose. The light transmission decreases as exp(−µ × L) where L is the crystal length. Above ~300–500 Mrad, the crystals become essentially opaque to their own scintillation light.

**The endcap dose:** At the inner radii of the CE-E, the ionizing dose reaches 2 MGy = 200,000 Mrad. That's ~400–700 times the crystal failure dose. There is no recovery mechanism (crystals can partially anneal at high temperature, but not at this scale). Crystals are simply the wrong material for this environment.

**What about the barrel ECAL?** The barrel crystals see ~1–3 MGy total over HL-LHC at the inner barrel radius. They're being addressed with laser monitoring and operational adjustments — harder but not hopeless. The endcap is categorically different. This is not a question of degree; it's a different regime.

---

### Particle flow calorimetry — the conceptual argument for HGCAL

Traditional calorimeters measure jets by summing all calorimeter energy in a cone. The limitation is that hadron calorimeter resolution (50%/√E in ATLAS HCAL, 100%/√E in older designs) is much worse than tracker momentum resolution (σ_p/p ~ 0.1–1% for charged tracks).

**The particle flow idea (pioneered by ALEPH, developed by CALICE):** measure charged hadrons with the tracker (much better resolution), measure photons and π⁰ with the ECAL, and only use the HCAL for neutral hadrons (K⁰L, neutrons). If you can do this cleanly, the effective jet energy resolution improves dramatically. The key challenge is **pattern recognition**: separating ECAL clusters from charged hadron deposits, and not double-counting energy. This requires fine granularity — you need to resolve individual shower components.

At LEP energies with sparse events, particle flow worked beautifully. At HL-LHC with PU=200, the environment is catastrophically harder — showers from 200 simultaneous interactions overlap spatially and temporally. **This is why HGCAL adds timing** — it's the fourth coordinate that breaks degeneracy that purely spatial information can't resolve.

The CALICE collaboration has demonstrated particle-flow calorimetry on Si-W and scintillator prototypes in test beams since the mid-2000s. HGCAL is the first deployment at a real collider experiment in a high-pileup environment. That's the conceptual leap.

---
4
1## Physics drivers

> _"Four things drive the design. H→γγ in VBF — the EM resolution and pointing capability are required not to degrade the Higgs mass resolution below what we achieved at discovery. VBF jets — fine granularity plus timing allows jet-by-jet pileup subtraction for the narrow forward jets that VBF and VBS processes produce. BSM displaced vertices — the angular pointing capability from 28 longitudinal layers opens an L1 trigger for displaced photon showers, cτ > few cm. And pileup rejection using timing — 25 ps per cell becomes 12 ps per shower once you average across cells. BX spread is ~200 ps, so you get >15σ separation between interactions."_

---

## Key numbers — Segment 1

|Parameter|Value|
|---|---|
|HL-LHC target|3000 fb⁻¹ (machine capable of 4500 fb⁻¹)|
|Instantaneous luminosity (leveled)|5×10³⁴ cm⁻²s⁻¹|
|Mean pileup|140 nominal / 200 worst case|
|Max fluence (inner CE-E)|~10¹⁶ neq/cm²|
|Max dose (inner CE-E)|~2 MGy|
|Crystal failure dose (PbWO₄)|~300–500 Mrad|
|η coverage|1.5 <|
|CE-E depth|28 layers, 26 X₀, 1.5 λ|
|CE-H depth|24 layers|
|Total depth|10.7 λ|
|CE-H scint/Si boundary|8×10¹³ neq/cm²,|
|Total channels|~6.3 million|
|Molière radius in absorber|~2 cm|

---

## Hard questions — Segment 1

**Q: Why not just upgrade the EE with radiation-harder crystals? LYSO, for example?**

> _"LYSO is being used in CMS's Endcap Timing Layer and in some other experiments precisely because it's more radiation-hard than PbWO₄ — it has a much higher critical dose for color center formation, roughly 10–100 kGy vs ~300 Mrad for PWO. But the inner CE-E sees 2 MGy = 2000 kGy. LYSO's tolerance is estimated at 1–10 kGy depending on manufacturer and conditions. That's still two to three orders of magnitude too low. And beyond radiation tolerance, crystals are expensive — 600 m² of crystals deep enough for 26 X₀ would cost far more than the silicon approach. There is simply no crystal technology viable in this environment."_

---

**Q: What is the barrel doing at HL-LHC? Why doesn't it need replacement?**

> _"The barrel ECAL crystals see up to 1–3 MGy at the innermost radius (η ~ 1.4), but the dose falls steeply with radius. Most of the barrel sees much less. CMS addresses this by running with laser correction monitoring to track transparency loss, accepting some performance degradation at high η in the barrel, and considering the Crystal ECAL Barrel upgrade (EB) which includes new front-end electronics and potentially new crystals at the endcap-barrel boundary. The barrel crystals can function — with degraded performance and careful corrections — but the endcap inner region at 200,000 Mrad is categorically beyond any crystal technology."_

---

**⚠ Trap Q: Why does HGCAL cover up to only |η| = 3? VBF jets go to |η| = 5.**

> _"The boundary at |η| = 3 is where HGCAL hands off to the HF (Hadronic Forward) calorimeter. HF uses steel absorber with quartz fiber readout — Cherenkov light, which is intrinsically radiation-hard because it doesn't rely on scintillation damage-sensitive material. It's designed for the very forward region where fluences are even higher but physics requirements are different — you care about forward jet tagging but not individual particle resolution. The VBF signal uses the two highest-η jets, which typically fall at 2 < |η| < 4.5. HGCAL covers the 2–3 range where both good jet reconstruction AND high radiation levels coexist. HF covers 3–5 where you mainly need a jet veto/tag, not precision calorimetry."_

---

---

# SEGMENT 2 — Design (~3.5 min)

## What to draw

**Center column — two drawings:**

**A. Module cross-section (top half):**

- Horizontal stack: WCu baseplate (1.4 mm, label "absorber + heat sink") | Kapton-Au foil (label "HV bias plane") | Si sensor (label "active, 120–300 µm") | PCB/hexaboard (label "HGCROC readout ASICs") | 6mm Cu cooling plate (label "two-phase CO₂") | [mirror on other side if CE-E].
- Add label "1 cassette = 2 module layers sharing 1 cooling plate."

**B. Readout chain (bottom half):**

- Si pad → HGCROC (label inside: "charge amp | ADC | TDC | trigger sum") → concentrator ASIC → LpGBT 10 Gb/s → fiber → TPG Stage 1 FPGA (2D cluster) → TPG Stage 2 FPGA (3D cluster) → L1 correlator.
- Annotate HGCROC: "12.5 µs buffer | 36 BX trigger latency."
- Annotate fiber: "optical, radiation-hard."

---

## Silicon sensors — physics-grounded explanation

> _"The active elements are hexagonal silicon pad sensors from 8-inch wafers. Three thicknesses: 300, 200, and 120 µm, deployed from low to high fluence — outer to inner radius. The choice of thickness is a physics trade-off. Thicker sensors collect more charge initially — 73 e⁻/µm × 300 µm = ~22 ke⁻ per MIP — but at high fluence, charge trapping reduces collection, and leakage current scales with volume. Thinner sensors sacrifice initial signal but are more robust at high fluence because they have less volume to generate leakage current and the trapping probability is lower for a shorter drift path."_

> _"The cell sizes are ~1.18 cm² for the 300 and 200 µm sensors, and ~0.52 cm² for the 120 µm. The cell size is set by capacitance: max 65 pF. Electronics noise ENC scales with capacitance — roughly ~500 e⁻ + 30 e⁻/pF for typical front-end amplifiers. At 65 pF, that's ~2500 e⁻ ENC. For a MIP in 120 µm silicon that starts with about 9 ke⁻, the initial S/N is 9000/2500 ~ 3.6 — already marginal. That's why the 120 µm cells are half the area: halving the area roughly halves the capacitance, recovering the S/N."_

**[Partial stop — let them probe the S/N end-of-life numbers]**

> _"The sensors are p-type — n-on-p — for two reasons. P-type doesn't undergo type inversion after irradiation, so the depletion always starts from the junction side, where the readout connects. And surface radiation effects (positive oxide charge between Si and SiO₂) can induce n-type inversion of the inter-pad surface in n-type sensors, creating non-Gaussian noise tails — a known issue from the tracker experience. P-type sensors with p-stop isolation are immune to this."_

---

## The hexagonal geometry

> _"The sensors are hexagonal because hexagons tile a circular wafer more efficiently than squares. More important: the 'three-fold diamond' arrangement on each hexagonal wafer naturally defines symmetric 2×2 and 3×3 groups of cells that become trigger cells. The L1 trigger must form digital sums of neighboring cells every 25 ns — the geometry makes this both symmetric and implementable in the ASIC. Square sensors were studied and rejected because they give worse wafer utilization and less natural trigger cell groupings. The cost saving from hexagonal geometry is significant — 600 m² of sensors, each percent of wafer utilization matters."_

---

## Absorber choice — tungsten-copper

> _"The CE-E absorber alternates between WCu baseplates (which are also the module structural layer) and Pb-SS plates. Tungsten has X₀ = 0.35 cm — the shortest of any practical material. Using W means you can achieve 26 X₀ of EM depth in only 34 cm longitudinal space. That's essential: the HGCAL must fit in the existing CMS mechanical envelope. Tungsten also has a short Molière radius — ~0.9 cm — which means laterally compact EM showers, good two-shower separation, and good position resolution. The WCu alloy (75% W, 25% Cu) is a compromise: pure W would be ideal for compactness but it's brittle and hard to machine. Cu adds machinability and thermal conductivity."_

> _"In CE-H, the absorber is stainless steel — 35 mm plates in the front section, 68 mm in the back. Steel is ~10 cm/λ, lower cost than W, and adequate for a hadronic section where you need meters of material anyway. The absorber in CE-H doesn't need to be as compact because the shower lateral spread in hadronic cascades is already large — ~λ in transverse spread versus ~R_M for EM."_

---

## Scintillator section — and the dose-rate problem

> _"In the outer part of CE-H — where dose falls below ~3 kGy and fluence below 8×10¹³ neq/cm² — we switch to plastic scintillator tiles with SiPMs. Why? Cost. Silicon sensors are ~10× more expensive per unit area than scintillator. In the low-radiation outer region, scintillator can work and saves ~30–40% of total detector cost."_

> _"The SiPM-on-tile design comes directly from CALICE AHCAL prototypes: a 3×3 mm² SiPM sits in a small dimple in the scintillator tile surface, reading light directly. A 3×3 cm² tile gives ~20 pe/MIP initially. Tiles range from 4 to 32 cm² — smaller at inner radii where both radiation damage is higher and S/N is most critical. The geometric effect is key: MIP signal ∝ 1/√Area. Smaller tiles → more photoelectrons per MIP, precisely where you need it most."_

> _"The critical challenge is dose-rate dependence of scintillator damage. The dose constant Dc — the dose at which light output falls to 1/e — scales as Dc = 3.6 Mrad × R^0.5, fitted from in-situ CMS HE data. This is an extrapolation into the HL-LHC dose-rate regime. The 1σ lower bound gives Dc = 2.4 × R^0.5. If actual degradation follows the lower bound, MIP S/N in the scintillator section could approach the minimum required."_

---

## HGCROC — the electronics challenge

> _"The HGCROC ASIC is the single hardest technical element in HGCAL. It must: measure charge from 0.2 fC (one MIP in 120 µm silicon) to 10 pC (6000 MIP in a shower maximum) — that's 16 bits of dynamic range; provide time-of-arrival with better than 100 ps for signals above 12 fC; form trigger cell sums every 25 ns; buffer data for 12.5 µs; withstand 1.5 MGy and 10¹⁶ neq/cm²; and do all of this within 20 mW per channel."_

> _"The charge measurement architecture for the silicon: preamplifier charges a feedback capacitor, the voltage is sampled at a nominal 40 MHz, digitized with a 12-bit ADC. For large signals an auto-range circuit switches to a lower-gain mode. The ToA is measured by a threshold discriminator at 12 fC threshold triggering a time-to-digital converter. Achieving 100 ps with a 25 ns clock requires time interpolation — the TDC operates at much finer time steps using a delay-locked loop or ring oscillator."_

> _"The same chip reads out SiPMs in the scintillator section, despite the fact that a SiPM MIP signal is ~1.7 pC vs ~0.2 fC for 120 µm Si — a factor 8500 difference in typical signals. The architecture handles this by configuring different gain settings. Having one ASIC for both simplifies production and QC significantly."_

**[stop here — let them probe the timing architecture or radiation hardness]**

---

## Trigger architecture

> _"The L1 trigger latency is 12.5 µs. Within this, HGCAL must form and transmit trigger primitives. The FE chip computes 2×2 or 3×3 cell sums and transmits via the concentrator ASIC through 10 Gb/s LpGBT optical links — leaving the detector within 36 BX = 900 ns. Off-detector, Stage 1 FPGAs form 2D layer clusters per layer using a threshold algorithm — essentially a seeded connected-component analysis. Stage 2 FPGAs stitch layer clusters into 3D multiclusters by linking them along projective directions. The 3D cluster carries: energy, position, shower width in η and φ, fraction of energy in CE-E vs CE-H, shower start layer, shower length. These primitives go to the central L1 correlator."_

> _"Important: HGCAL does not issue a trigger decision. It provides rich shower descriptions to the correlator, which combines them with tracker stubs, barrel calorimeter primitives, and muon hits. The isolation criteria, track matching, and final trigger threshold are all set at the correlator level. Also: only alternate layers of CE-E enter the trigger — that's a bandwidth constraint, not a physics optimization. If bandwidth allowed, you'd use all 28 layers."_

---

## Engineering — what rarely gets talked about

> _"The engineering is the underappreciated hard part. The whole detector operates at −30°C using two-phase CO₂ — the same cooling technology as the Phase-2 tracker. Why CO₂? Because it's a two-phase system: the refrigerant absorbs latent heat of vaporization, giving very efficient cooling with thin pipes. The temperature stability is excellent — crucial because the SiPM breakdown voltage changes 60 mV/°C, so you can't let the temperature drift. The entire assembled endcap — 300 tons — is cooled on the surface, tested at −30°C sector by sector, then lowered 100 m into the UXC cavern. The services routing is critically constrained: around the ME1/1 mounting brackets there are only ~1800 cm² of space shared among HGCAL, the Endcap Timing Layer, and the ME0 and GE1/1 muon chambers. Full 3D mockups of this region hadn't been built at TDR time — that's a real late-stage engineering risk."_

---

## Key numbers — Segment 2

|Parameter|Value|
|---|---|
|Si thicknesses|300 / 200 / 120 µm|
|Cell sizes|1.18 cm² (300/200 µm) / 0.52 cm² (120 µm)|
|Max cell capacitance|65 pF|
|ENC (noise)|~2500 e⁻ at 65 pF|
|MIP charge (unirradiated)|~22 / 15 / 9 ke⁻ for 300/200/120 µm|
|MIP S/N start-of-life|11 / 6 / 4.5|
|MIP S/N after 3000 fb⁻¹|4.7 / 2.3 / 2.2|
|HGCROC dynamic range|0.2 fC – 10 pC (16-bit effective)|
|HGCROC peaking time|<20 ns|
|HGCROC timing threshold|12 fC|
|HGCROC timing resolution|<100 ps (above threshold)|
|HGCROC power budget|<20 mW/channel|
|L1 total latency|12.5 µs|
|Trigger output budget|36 BX = 900 ns|
|Operating temperature|−30°C (two-phase CO₂)|
|WCu baseplate composition|75% W, 25% Cu|
|X₀ of W|0.35 cm|
|X₀ of Pb|0.56 cm|
|Total Si sensor area|~600 m²|
|Si modules|~27,000|
|SiPM MIP yield|~20 pe (3×3 cm² tile)|

---

## Hard questions — Segment 2

**Q: Why p-type silicon? What's the advantage over n-type?**

> _"Two things. First: type inversion. N-type silicon undergoes bulk type inversion after ~2×10¹² neq/cm² — the effective doping flips from n to p-type. Before inversion the depletion starts from the p⁺ junction; after, from the n⁺ side. If your readout is on the junction side (which it is in HGCAL — the HGCROC connects to the front face), type inversion means that after a certain fluence your signal collection geometry changes. P-type sensors don't invert — the effective p-type doping just increases with fluence, maintaining the same depletion geometry throughout the lifetime. Second: surface effects. Positive oxide charge at the Si-SiO₂ interface can create an n-type inversion channel between adjacent n⁺ implants in n-type sensors — this leads to inter-pad non-Gaussian noise that was observed in some CMS tracker n-type sensors at high fluence. P-type sensors with p-stop isolation are immune to this because the p-stop actively disrupts the inversion channel."_

---

**⚠ Trap Q: Why is the HGCROC timing threshold at 12 fC? That seems high for MIP calibration.**

> _"12 fC is the threshold for ToA measurement — not for charge readout. The charge readout threshold is 0.5 MIP, which is much lower — around 0.1 fC for the smallest Si cells at end-of-life. The ToA discriminator is set at 12 fC to achieve <100 ps timing resolution: time walk — the variation in threshold-crossing time with amplitude — becomes manageable above 12 fC. Below that, time walk dominates and the timing resolution degrades rapidly (it scales as A/(S/N) for a simple leading-edge discriminator). So: MIP at 120 µm starts at ~1.5 fC initially — below the ToA threshold — meaning thin cells in the innermost region don't provide timing at start-of-life either. Timing comes from the thicker cells and from high-energy deposits. This is correctly described in the TDR and doesn't affect calibration — MIP calibration uses charge, not time."_

---

**Q: How does two-phase CO₂ work and why not water?**

> _"Two-phase CO₂ uses the latent heat of vaporization to absorb heat: liquid CO₂ flows to the detector, absorbs heat, evaporates, and returns as vapor. The heat capacity available is much higher than single-phase water because you're using the phase transition. CO₂ operating pressure at −30°C is about 14 bar — workable but not trivial. Water can't reach −30°C without antifreeze (ethylene glycol), which is flammable and environmentally problematic near detector electronics. C₆F₁₄ fluorocarbon was used in older CMS tracker systems but has high global warming potential and was being phased out. CO₂ has negligible GWP, is non-flammable, and gives excellent heat transfer. The CMS Phase-2 Tracker uses the same technology, so the engineering expertise exists."_

---

**Q: What is beneficial annealing and why does it matter?**

> _"After irradiation, some radiation damage partially heals with time at room temperature — 'beneficial annealing.' The leakage current damage constant α decreases from ~7×10⁻¹⁷ A/cm immediately after irradiation to ~4×10⁻¹⁷ A/cm after 80 minutes at 60°C or weeks at room temperature. This is beneficial. But the effective doping also anneals: first in a beneficial direction (lower depletion voltage) then 'reverse annealing' increases the depletion voltage over months if kept at low temperature. HGCAL designs account for this by specifying bias voltages up to 800 V at end-of-life to handle the worst-case reverse annealing scenario. This is why the sensors are stored cold and kept at −30°C during operation — it freezes the reverse annealing kinetics."_

---

---

# SEGMENT 3 — Performance, Calibration & Critical View (~3.5 min)

## What to draw

**Right column:**

**A. Resolution sketch:**

- y-axis: σ/E. x-axis: E (GeV). Log scale x.
- Curve: σ/E = √[(25%)²/E + (0.5%)²]. Mark at E=25 GeV: 5%, 100 GeV: 2.5% stochastic only.
- Dotted curve: PbWO₄ barrel, σ/E = √[(3%)²/E + (0.3%)²]. Show they converge at high E.
- Label: "H→γγ endcap: σ_m/m ~ 1.6% at PU=200."

**B. MIP calibration cartoon:**

- Show layer i-1, layer i, layer i+1 with hits. Draw the 3-layer coincidence arrow. Label "Landau peak → 3% intercalibration."
- Write: "S/N = 2.5 → 5-layer algorithm → 165M events → ~1 min at HL-LHC."

---

## EM energy resolution — the trade-off argument

> _"The EM energy resolution stochastic term is about 25%/√E. That's large — PbWO₄ crystals give 3%/√E because they're homogeneous. HGCAL is a sampling calorimeter with thin active layers: the sampling fraction is low, and you have large sampling fluctuations. For 100 µm Si sensors the stochastic term is 28%/√E. This is a direct consequence of choosing radiation tolerance over resolution — you can't have both at 10¹⁶ neq/cm²."_

> _"Is 25%/√E acceptable? For H→γγ, the relevant photon pT in the endcap is 40–80 GeV. At E = 100 GeV: stochastic term = 2.5%, constant term = 0.5%, total σ/E ≈ 2.6%. For the barrel PbWO₄ at HL-LHC startup, with PU=200 and crystal degradation, the H→γγ mass resolution is expected to be about 1.9 GeV. For unconverted endcap photons with HGCAL at PU=200: 1.6%. HGCAL is actually better than the degraded barrel in absolute mass resolution terms. The stochastic term matters less when E is large."_

> _"The constant term of 0.5% is the intercalibration-limited term. This comes directly from the 3% cell-to-cell intercalibration requirement: the contribution to the constant term is roughly intercalibration/6 ~ 0.5%. Maintaining 3% intercalibration throughout the lifetime is the central challenge."_

---

## Why 28 layers — the quantitative argument

> _"EM energy resolution for a sampling calorimeter scales as √(N_baseline/N). The TDR studied cost vs resolution as a function of CE-E layers. Removing one layer pair costs 1 MCHF but resolution degrades as √(28/27) − 1 ≈ 1.9%. The trade-off is plotted explicitly: at 28 layers, you're at the point where cost reduction slows while resolution loss accelerates. Below ~24 layers the resolution degrades unacceptably for H→γγ. 28 was chosen as the minimum that doesn't degrade below the Run-1 H→γγ performance."_

> _"But resolution isn't the only argument. 28 longitudinal points give photon pointing resolution below 4 mrad for pT > 40 GeV photons even at PU=140. That angular resolution is what enables an L1 trigger for displaced photon showers — signatures of long-lived particles with cτ > a few cm. That's a genuinely new physics capability that a coarser longitudinal segmentation would lose."_

---

## Timing — the new dimension

> _"The timing performance is remarkable. For photons pT > 5 GeV: shower time resolution below 12 ps with 100% efficiency. For K⁰L hadronic showers: below 30 ps with >90% efficiency. These numbers come from combining time measurements from multiple cells above the 12 fC ToA threshold — averaging reduces the single-cell jitter as 1/√N."_

> _"Why does this matter experimentally? The bunch crossing spread at HL-LHC is ~200 ps RMS. With 12 ps per shower, you separate interactions within a BX by >15σ. A pileup energy deposit arriving from a different interaction — which occurs, on average, at a different time from the primary vertex — can be assigned its correct interaction and subtracted. This is conceptually similar to what the Endcap Timing Layer (a dedicated MIP timing detector at 3 ps resolution) does for charged tracks, but HGCAL does it for neutral clusters. The combination is powerful: you have timing for everything — charged tracks from ETL, neutral clusters from HGCAL."_

> _"The single-cell timing model is σ_t = A/(S/N) ⊕ σ_floor, with A ≈ 5 ns (set by the sensor + preamplifier bandwidth) and σ_floor ≈ 20 ps (clock jitter + TDC resolution). At S/N = 20 (a healthy unirradiated cell), σ_t ≈ 250 ps/(20) ⊕ 20 ps ≈ 32 ps. At S/N = 100 (high-energy deposit): σ_t ≈ 20 ps. Averaging 50 such cells: ~3 ps per shower. The stated 12 ps per photon shower is the effective performance after all systematic effects."_

---

## MIP calibration — the systematic underpinning everything

> _"The 3% intercalibration target is what everything else rests on. Let me explain where it comes from. A 3% cell-to-cell uncertainty contributes a constant term to the energy resolution of approximately 3%/6 ≈ 0.5%. The factor of 6 comes from the effective number of independent cells contributing to a shower energy measurement — averaging reduces the systematic. So 3% intercalibration gives a constant term contribution of 0.5%, well within the budget for a total constant term below 1%."_

> _"The method: MIP tracking. In high-luminosity events, track a MIP candidate through three consecutive layers (3-layer algorithm). Require a hit in the cell before and the cell after the target cell. Require local isolation (no neighbors above 0.5 MIP). Fit the Landau×Gaussian distribution — the MPV gives the MIP response for that cell."_

> _"This works down to S/N ≈ 4–5. For the most irradiated cells at S/N ~ 2.5, you use a 5-layer algorithm — hits in 2 layers before and 2 after. This is much more restrictive — it selects only ~17,000 events per cell where the 3-layer selects 480,000 — but the peak is purer. Statistical precision of 3% requires about 165 million events per cell; at HL-LHC luminosity, that accumulates in about one minute. As a backup: each wafer includes dedicated small-area calibration cells — 1/7th the area, 7× lower capacitance, S/N > 5 guaranteed everywhere at end of life."_

**[stop — this is where they'll dig into the S/N = 2.2 scenario]**

---

## Hadron performance — be honest

> _"For hadronic energy measurement, the current reconstruction uses a megacluster algorithm: a truncated cone around the shower seed, summing layer clusters within the cone, with pileup subtracted by measuring the same cone at φ+π. This gives roughly 20–50% resolution for pT = 25–100 GeV. That's not impressive — it's approximately what a conventional iron-scintillator calorimeter does."_

> _"But this isn't the design performance. The megacluster algorithm doesn't exploit the imaging capability at all. The full potential is software compensation: layer-by-layer reweighting of EM-like vs HAD-like deposits, which can drive the effective e/h ratio toward 1 and dramatically improve resolution. CALICE Si-W prototypes achieved ~25–30%/√E with compensation in test beams. That said, those were at zero pileup, small-scale systems. Demonstrating this at HL-LHC PU=200 conditions is the reconstruction challenge that wasn't solved at TDR time. The pattern recognition for overlapping showers — where MC truth was used in the TDR — is the core unsolved problem."_

---

## Key numbers — Segment 3

|Parameter|Value|
|---|---|
|EM stochastic term|~24–28%/√E (by Si region)|
|EM constant term|0.5% (53mm radius) / 0.8% (26mm)|
|H→γγ σ_m/m, endcap, PU=200|~1.6%|
|Barrel H→γγ σ_m/m at HL-LHC start|~1.9 GeV in mass|
|Photon shower timing|<12 ps (pT>5 GeV, 100% efficiency)|
|K⁰L shower timing|<30 ps (pT>5 GeV, >90% efficiency)|
|BX collision time spread|~200 ps|
|ToA single-cell model|σ_t = 5ns/(S/N) ⊕ 20ps|
|Intercalibration target|3%|
|3% calib → constant term|~0.5%|
|Events for 3% MIP calib, S/N=2.5|~165M → ~1 min at HL-LHC|
|Photon angular resolution|<4 mrad (pT>40 GeV, PU=140)|
|Hadron resolution (current algo)|~20–50% for pT=25–100 GeV|
|e/h (before software compensation)|>1, fluctuating — main HAD systematic|

---

## Hard questions — Segment 3

**⚠ Trap Q: Your stochastic term is 25%/√E. ATLAS has ~50%/√E for HCAL. Why are you better?**

> _"Careful — 25%/√E is the CE-E electromagnetic stochastic term, not hadronic. The hadronic performance with the current megacluster algorithm is 20–50% — worse than ATLAS Tile for pT < 50 GeV. The comparison is apples and oranges. For ATLAS ECAL, it's a lead-LAr accordion — also a sampling calorimeter, stochastic term ~10%/√E for EM. HGCAL CE-E has a worse stochastic term because the active layers are much thinner (100–300 µm vs ~2 mm LAr gap). If they're comparing hadronic: ATLAS Tile HCAL uses iron-scintillator, ~50%/√E, and no software compensation. With software compensation on HGCAL's imaging data, we expect to approach 25–30%/√E for hadrons — not yet demonstrated at HL-LHC conditions."_

---

**Q: How does HGCAL compare to the ATLAS Phase-2 endcap calorimeter upgrade (HGTD/HGCAL)?**

> _"ATLAS's equivalent is the High-Granularity Timing Detector (HGTD) — but that's specifically a timing layer for pileup rejection, not a replacement calorimeter. ATLAS is keeping its existing LAr calorimeter in the endcap for HL-LHC. The ATLAS LAr endcap ECAL is a lead-LAr accordion — 10%/√E stochastic, very good — but it faces the same radiation challenge at very high η. ATLAS's approach is to upgrade the electronics and optimize readout, not replace the active medium. They can do this partly because liquid argon is intrinsically radiation-hard (it's a noble liquid, not a crystal). The fundamental difference: ATLAS has radiation-hard active material already; CMS's crystals and HPD-based scintillator needed complete replacement. So the two experiments are solving different versions of the same problem."_

---

**Q: How does HGCAL compare to the CALICE AHCAL on which it's based?**

> _"CALICE AHCAL test beam results are the proof of concept: a 38-layer Si-W ECAL and a 48-layer scintillator-steel AHCAL demonstrated particle-flow calorimetry with 10–40 GeV beams. Key results: EM resolution ~18%/√E, hadronic resolution ~55%/√E before compensation, ~44%/√E after. MIP calibration worked as designed. But CALICE operated at zero pileup, with no magnetic field, small detector area (~1 m²), no trigger constraint, and no radiation. HGCAL scales to 600 m² of active area, must operate at PU=200, inside 3.8 T, with 12.5 µs L1 latency, after 10¹⁶ neq/cm² irradiation. The jump from CALICE test beam to HL-LHC deployment is enormous. CALICE demonstrated that the concept works; HGCAL is the engineering proof of whether it works in the real environment."_

---

**Q: What's the pileup rejection efficiency quantitatively?**

> _"Using timing: the TDR shows that with 12 ps photon shower timing and the primary vertex identified using tracker+timing, the fraction of pileup energy falsely assigned to the primary vertex drops by roughly a factor of 3–5 in the endcap at PU=200 versus using spatial information alone. The exact numbers depend heavily on pT threshold and η. For jet reconstruction in VBF topologies: using a jet cone size ΔR ~ 0.2 (chosen because pileup jets are broader than quark jets) and ρ-subtraction, the VBF jet energy resolution at PU=200 is competitive with that at PU=0 with ΔR=0.4 — the fine granularity essentially compensates for the higher pileup."_

---

---

# CRITICAL VIEW — Say this yourself, don't wait to be caught

> _These are the things you bring up. It signals mastery._

---

## 1. S/N = 2.2 at end-of-life is the sharpest design tension

The most irradiated 120 µm sensors end at MIP S/N = 2.2. The 3-layer MIP calibration algorithm requires S/N ≥ 4–5. The 5-layer algorithm extends this to S/N ~ 2.5 but is 28× less efficient. The dedicated calibration subcells are the last line of defense. If fluence predictions are 20% low (well within FLUKA systematic uncertainties), the calibration strategy needs revision at the start of HL-LHC running.

**How to volunteer:**

> _"I want to flag that S/N = 2.2 after irradiation for the most exposed cells is genuinely marginal. The 5-layer algorithm and dedicated calibration cells are real backup strategies, but they're needed. If FLUKA fluence predictions are off by even 15%, we're operating with calibration S/N below the demonstrated threshold."_

---

## 2. The scintillator dose-rate fit is an extrapolation into uncharted territory

Dc = 3.6 Mrad × R^0.5 is fitted from existing CMS HE data (from the SCSN81 scintillator in the barrel endcap) and dedicated irradiations. The HL-LHC dose rates for the inner CE-H scintillator cells fall partly beyond the measured range. The 1σ lower bound on the fit (Dc = 2.4 × R^0.5) would bring MIP S/N to the boundary. The two candidate scintillator materials — PVT-based and PS-based — have different radiation responses and the final choice was deferred to 2019.

---

## 3. Hadronic reconstruction is not mature — the TDR admits this

The megacluster algorithm uses a φ+π opposite-side pileup subtraction. For complex overlapping showers, Monte Carlo truth information assists pattern recognition. The software compensation technique that could give 25–30%/√E is not implemented. Calling HGCAL an "imaging calorimeter" is aspirational — the imaging is real, the reconstruction that exploits it isn't finished.

---

## 4. HGCROC ASIC risk

Not finalized at TDR time. All beam tests used SKIROC2-CMS predecessor. The combination of 16-bit dynamic range, <100 ps timing, on-chip trigger formation, and 20 mW/channel at 1.5 MGy radiation hardness has not been demonstrated together in a single ASIC. This is the single largest technical risk item.

---

## 5. Production at industrial scale — 600 m² of sensors, 27,000 modules

Three candidate silicon vendors identified, none fully qualified for 8-inch production. CMS tracker experience with dual-sourcing is the playbook. The 120 µm epitaxial process on 8-inch wafers is the least mature of the three.

---

## 6. Simulation geometry was frozen before key engineering decisions

CMSSW geometry frozen in autumn 2016. Neutron moderator 18 cm simulated vs 12 cm designed. Some hadronic section thicknesses differ. All performance results carry a ~10% systematic uncertainty from this mismatch.

---

## What I would do differently

> _"Three things I'd push on if starting over."_

> _"First: more R&D on 120 µm epitaxial sensors before committing them to the TDR baseline. The epi process on 8-inch is the least characterized, the sensors show slightly higher leakage current than dd-FZ at high fluence with no clear explanation, and they're in the most demanding radiation zone. I'd want a dedicated irradiation campaign on full 8-inch epi wafers from all three vendors before calling it baseline."_

> _"Second: the hadronic reconstruction needed to start earlier. The CALICE collaboration spent 15 years developing particle-flow reconstruction for test beam conditions. HGCAL is deploying in a fundamentally harder environment and the reconstruction software at TDR time is nowhere near what the physics requires. The detector is designed as an imaging calorimeter — the software needs to be designed to match."_

> _"Third: I'd advocate for a longer test-beam campaign with a larger prototype, specifically targeting hadronic performance at realistic pileup levels (overlay simulated pileup in reconstruction). The TDR beam tests with 2017 prototype modules showed excellent EM performance but the hadronic studies are limited."_
