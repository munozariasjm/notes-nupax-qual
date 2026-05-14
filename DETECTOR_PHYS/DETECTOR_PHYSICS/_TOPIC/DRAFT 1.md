
---

---

# OPENING — CMS and the role of HGCAL (~2 min)

## What to draw first

**Sketch of the CMS detector in r-z view (left column, fills the whole column):**

- Concentric layers from inside out: tracking (label "tracker, |η|<2.5"), ECAL barrel + endcap, HCAL barrel + endcap, solenoid (label "3.8 T"), muon system.
- Mark the endcap region clearly. Draw a box around the EE+HE region and label: **"HGCAL replaces this."**
- Mark η lines: η=1.5 at the barrel-endcap boundary, η=3.0 at the HF boundary.
- Add one arrow pointing to the IP labeled "pp, 14 TeV, PU=140–200."

---

## The talk — what to say

> _"CMS is a general-purpose detector at the LHC, designed to measure the products of proton-proton collisions at 14 TeV. The physics program is broad — Higgs, top, electroweak precision, BSM searches, and heavy-ion running in PbPb mode. The detector is organized in the canonical onion structure: tracker closest to the interaction point, then electromagnetic and hadronic calorimeters, then the 3.8 T superconducting solenoid, then the muon system."_

> _"Calorimetry plays a central role in almost every measurement CMS makes. Photons and electrons are measured exclusively in the ECAL — there's no tracking for neutrals. Hadronic jets, missing transverse energy, tau leptons — all depend on calorimeter performance. And the endcap region, 1.5 < |η| < 3.0, is particularly important: it's where VBF topologies produce their forward jets, where a large fraction of the Higgs to diphoton signal ends up for boosted Higgs, and where BSM searches are often most sensitive because QCD backgrounds are suppressed."_

> _"Today I'm talking about the Phase-2 upgrade of the CMS endcap calorimeter — replacing the existing electromagnetic and hadronic endcaps with the High Granularity Calorimeter, HGCAL. There are two drivers: radiation and pileup. I'll get into both. The punchline is that the replacement isn't just a like-for-like swap — HGCAL is fundamentally a different class of detector, an imaging calorimeter, and that opens physics capabilities that didn't exist before."_

> _"I'll go through three things: the context and motivation, the detector design, and the performance and where the real challenges are."_

---

## What existed — the baseline you're replacing

> _"The existing endcap EM calorimeter, EE, uses PbWO₄ crystals — the same material as the barrel ECAL. It's a homogeneous calorimeter: the crystal is both absorber and scintillator. No sampling fluctuations, so the intrinsic EM resolution is excellent — roughly 3%/√E. The hadronic endcap, HE, uses brass absorber with plastic scintillator tiles read by photodetectors — a conventional sampling design, resolution of order 100%/√E before software."_

> _"Both were designed for 500 fb⁻¹ of integrated luminosity. The HL-LHC will deliver 3000 fb⁻¹. At that point, the endcap detectors simply cannot function — and the reason is fundamental, not incremental."_

---

## Why radiation kills the existing detectors — the physics

> _"PbWO₄ crystals have a well-known radiation failure mode: ionizing radiation creates color centers — lattice defects that act as absorption centers for the scintillation light. The crystal becomes progressively more opaque to its own light. The critical dose is around 300–500 Mrad for PbWO₄."_

> _"The HL-LHC delivers, after 3000 fb⁻¹, a dose of up to 2 MGy at the inner radii of the endcap. That's 2000 Mrad — roughly four orders of magnitude above the crystal failure point. There is no path forward with crystals in this environment. This isn't a matter of better laser corrections or modified operating conditions. The crystals are simply the wrong material."_

> _"For the barrel ECAL — |η| < 1.48 — the dose drops steeply with radius and is manageable with upgraded electronics and laser monitoring. But in the endcap, the geometry brings the calorimeter much closer to the beamline, and the dose is categorically different."_

**[stop — let them ask about alternatives to PbWO₄, or why the endcap geometry is worse]**

If asked about LYSO or other crystals:

> _"LYSO is being considered for timing detectors — it's more radiation-hard than PbWO₄ by roughly an order of magnitude in critical dose, around 1–10 kGy. But the inner CE-E sees 2 MGy = 2000 kGy. LYSO is still two to three orders of magnitude too low. There is no crystal that survives this environment."_

If asked why the endcap is worse:

> _"The radiation dose and fluence from FLUKA simulations scale roughly as η² at fixed radius — the forward region concentrates secondary particles from the pp interaction. The endcap calorimeter sits at z ~ 340–560 cm from the IP and extends inward to small radii, which is precisely where fluences peak. The barrel sits at large r, away from the beam, and sees much lower dose."_

---

## The pileup problem — the second driver

> _"Even if radiation weren't an issue, the existing detectors would struggle badly with pileup. At PU=200 — 200 simultaneous pp interactions per bunch crossing — a projective tower calorimeter integrates soft energy from 199 pileup interactions in every tower. For the endcap at η~2, the pileup energy density per unit area in η-φ is around 200 GeV. Without fine granularity, you can't distinguish the hard-scatter shower from the pileup flood."_

> _"The existing EE and HE have tower sizes of order ΔηΔφ ~ 0.0175 × 0.0175 in the ECAL and significantly coarser in the HE. That's inadequate for the pileup levels of HL-LHC. You need to go to per-cell granularity at the ~cm² scale to make cell-by-cell pileup rejection work."_

> _"The answer to both problems — radiation tolerance and pileup rejection — is silicon. And once you've committed to silicon sensors at this granularity, you get the imaging capability essentially for free. That's the origin of HGCAL."_

---

---

# SEGMENT 1 — The HGCAL Concept (~1.5 min, folded into opening)

## What to draw

**Update the r-z sketch, now zooming in on the endcap:**

- CE-E block: z = 340–374 cm, 28 layers. Label "26 X₀ | 1.5 λ | W+Cu absorber."
- CE-H block: z = 374–560 cm, 24 layers. Show diagonal boundary between Si (inner) and scintillator (outer). Label "Si | |η|>2.4" and "Scint | lower fluence."
- Three dashed arcs in the Si zone: "300 µm → 200 µm → 120 µm" outer to inner.
- Annotate inner CE-E corner: "10¹⁶ neq/cm² | 2 MGy."
- Annotate Si/scint boundary: "8×10¹³ neq/cm²."
- At the very front of CE-E, draw a thin hatched box: "polyethylene neutron moderator, 12 cm."

---

## The imaging calorimeter concept

> _"HGCAL covers 1.5 < |η| < 3.0. It replaces both EE and HE in one structure with two sections: CE-E, the electromagnetic section — 28 sampling layers of silicon sensors with tungsten-copper absorber, 26 radiation lengths — and CE-H, the hadronic section — 24 layers, split between silicon in the high-radiation inner region and scintillator tiles with SiPMs in the lower-radiation outer region."_

> _"The fundamental concept shift is from a tower calorimeter to an imaging calorimeter. In the existing EE and HE, you sum energy in projective towers — you get a number. In HGCAL, each cell provides five-dimensional information: energy, x, y, z, and time. You reconstruct the full 3D topology of every shower. You can separate overlapping deposits, do particle-flow calorimetry — using tracking for charged hadrons, ECAL for photons and π⁰, and only HCAL for neutral hadrons — and use timing to tag which of the 200 pileup interactions each deposit came from. The concept comes directly from the CALICE collaboration's test-beam programme, which demonstrated this for the first time. HGCAL is the first deployment in a real hadron collider at high pileup."_

---

## Physics drivers — the design requirements

> _"Four things specifically drive the design choices I'll describe. H→γγ in VBF and associated production — the EM energy resolution and angular pointing capability must not degrade the Higgs mass resolution below what we achieved at discovery, at PU=200. VBF topology in general — fine transverse granularity and timing-based pileup rejection are needed to cleanly reconstruct the narrow forward jets. Displaced vertices — the 28-layer longitudinal segmentation gives photon pointing below 4 mrad, enabling an L1 trigger for long-lived particles with cτ > a few cm, which is a genuinely new capability. And pileup rejection using timing — 12 ps per photon shower, with BX spread of 200 ps, gives 15σ separation between individual interactions in the same BX."_

---

## Key numbers — Motivation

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
|Total channels|~6.3 million|

---

---

# SEGMENT 2 — Detector Design (~3.5 min)

## What to draw

**Center column — two drawings:**

**A. Module cross-section stack (upper half):** WCu baseplate (1.4 mm) | Kapton-Au foil (HV plane) | Si sensor (120–300 µm) | hexaboard PCB with HGCROC | 6 mm Cu cooling plate (two-phase CO₂) | [mirror on back face]. Label: "1 cassette = 2 module layers sharing 1 cooling plate."

**B. Readout chain block diagram (lower half):** Si pad → HGCROC [charge amp | ADC | TDC | trigger sum] → concentrator ASIC → LpGBT 10 Gb/s → optical fiber → TPG Stage 1 FPGA [2D cluster] → TPG Stage 2 FPGA [3D cluster] → L1 correlator. Annotate HGCROC: "12.5 µs buffer | 36 BX trigger output."

---

## Silicon sensors — the core physics of the design

> _"Silicon sensors in three active thicknesses: 300, 200, and 120 µm, deployed from low to high fluence — outer to inner radius. The choice is a physics trade-off. A MIP deposits 73 e⁻/µm in silicon — so 300 µm gives about 22 ke⁻ initially, 120 µm gives about 9 ke⁻. After irradiation, charge trapping reduces collection: the mean trapping time decreases with fluence, so thicker sensors — where carriers drift longer — suffer proportionally more from trapping. Thinner sensors also have lower leakage current, which scales with volume. And they need lower depletion voltage: V_dep ∝ d², so a 120 µm sensor needs roughly 6× lower voltage than 300 µm for the same over-depletion. The combination makes thinner sensors better at high fluence even though they start with less signal."_

> _"Cell sizes: ~1.18 cm² for the 300 and 200 µm sensors, ~0.52 cm² for the 120 µm. The size constraint is capacitance — maximum 65 pF per cell. ENC noise scales roughly as 500 e⁻ + 30 e⁻/pF for the front-end. At 65 pF that's ~2500 e⁻ ENC. A MIP in an unirradiated 120 µm cell gives 9 ke⁻, so S/N ~ 3.6 already at the edge before any radiation damage. That's why the 120 µm cells are half the area — halving the area halves the capacitance, recovering S/N. After 3000 fb⁻¹, the most irradiated 120 µm cells end at S/N ~ 2.2. That's very marginal — I'll come back to what that means for calibration."_

**[stop here — let them react]**

> _"The sensors are p-type — n-on-p. Two reasons. P-type doesn't undergo type inversion after irradiation, so the depletion geometry — always starting from the junction side where the HGCROC connects — stays stable throughout the lifetime. And surface radiation effects at the Si-SiO₂ interface create positive oxide charge that can invert the inter-pad surface layer in n-type sensors, causing non-Gaussian noise tails seen in some CMS tracker n-type sensors at high fluence. P-type with p-stop isolation is immune to this."_

---

## Why tungsten-copper absorber

> _"CE-E uses tungsten-copper alloy baseplates alternating with lead-stainless plates as absorber. Tungsten has the shortest radiation length of any practical material — X₀ = 0.35 cm, versus 0.56 cm for lead and 0.89 cm for PbWO₄. Using W means you achieve 26 X₀ in only 34 cm of longitudinal space. That's critical: HGCAL must fit the existing CMS mechanical envelope. Tungsten also gives a small Molière radius — about 0.9 cm in the absorber — which means laterally compact EM showers. That's good for two-shower separation, position resolution, and reducing the summing radius, which reduces pileup energy in the measurement cone."_

> _"In CE-H the absorber is stainless steel — 35 mm in the front, 68 mm toward the back. Steel is cheaper, adequate for the hadronic section where you need meters of material regardless. The lateral hadronic shower spread is ~λ anyway — you're not gaining from tight containment the way you are in the EM section."_

---

## Hexagonal geometry

> _"The sensors are hexagonal, cut from 8-inch round wafers. Hexagons tessellate a circular wafer more efficiently than squares — better active area fraction, fewer partial edge cells, meaningful cost saving at 600 m² of sensor area. The three-fold diamond arrangement on each wafer allows symmetric 2×2 and 3×3 cell groupings, which become trigger cells. The L1 trigger requires the HGCROC to compute and transmit digital cell sums every 25 ns — the geometry makes this symmetric and implementable in the ASIC. Square sensors were studied and don't have this natural symmetry. Cost and trigger architecture both favor hexagons."_

---

## Scintillator section — and its risks

> _"In the outer part of CE-H, where dose falls below ~3 kGy and fluence below 8×10¹³ neq/cm², we switch to plastic scintillator tiles with SiPMs. Cost is the reason — silicon sensors are roughly 10× more expensive per unit area. In the low-radiation outer region, scintillator works and saves ~30–40% of total detector cost. The design is SiPM-on-tile from CALICE AHCAL prototypes: a 3×3 mm² SiPM sits in a dimple machined directly into the scintillator tile surface. A 3×3 cm² tile gives about 20 photoelectrons per MIP. Tiles range from 4 to 32 cm² — smaller at inner radii where radiation is higher and S/N matters most."_

> _"The critical problem is dose-rate dependence of scintillator degradation. The dose constant Dc — the dose at which light output falls to 1/e — scales as Dc = 3.6 Mrad × R^0.5, fitted from in-situ CMS HE measurements. The HL-LHC dose rates for inner CE-H scintillator fall partly beyond the measured range. The 1σ lower bound gives Dc = 2.4 × R^0.5 — if the real degradation tracks that, MIP S/N in the scintillator approaches the minimum threshold."_

**[stop — this is a natural place for them to probe the scintillator choice or the extrapolation risk]**

---

## HGCROC — the hardest single technical element

> _"The HGCROC ASIC reads both silicon pads and SiPMs. Dynamic range: 0.2 fC to 10 pC — 16 bits effective — from a single MIP in the most irradiated 120 µm cell to the maximum energy deposit in a shower maximum from a multi-TeV object. Peaking time below 20 ns, pulse below 20% of peak by the next bunch crossing 25 ns later — that's the pile-up rejection requirement at the electronics level. For signals above 12 fC it provides time-of-arrival with below 100 ps single-cell resolution. And every bunch crossing, it computes digital trigger cell sums of 2×2 or 3×3 cells and transmits them off-chip — all within a 20 mW per channel power budget."_

> _"The timing architecture: a threshold discriminator fires at 12 fC, starting a TDC with fine time steps from a delay-locked loop. The reason for the 12 fC threshold: time walk — the variation in threshold-crossing time with signal amplitude — becomes manageable above 12 fC. Below that, time walk dominates and resolution degrades rapidly. For MIP calibration, which uses charge not time, this threshold doesn't matter — MIP charge readout starts at ~0.5 MIP, well below threshold."_

> _"One important flag: the HGCROC was not finalized at TDR time. All the beam tests used the SKIROC2-CMS predecessor, which didn't meet full specs. The combination of 16-bit dynamic range, sub-100 ps timing, on-chip trigger, and 20 mW/channel at 1.5 MGy radiation tolerance has not been demonstrated in a single ASIC. That's the core electronics risk."_

---

## Trigger path

> _"The L1 trigger latency is 12.5 µs. The HGCROC forms trigger cell sums every BX and sends them through the concentrator ASIC to 10 Gb/s LpGBT optical links — off the detector in 36 BX = 900 ns. Off-detector Stage 1 FPGAs form 2D layer clusters per layer. Stage 2 assembles 3D multiclusters by linking layer clusters along projective trajectories. The 3D cluster carries energy, position, shower width, depth, and start layer — these go to the central L1 correlator, which combines HGCAL primitives with tracker stubs, barrel calorimeter, and muon hits to make the actual trigger decision. HGCAL doesn't decide — it describes. Only alternate CE-E layers enter the trigger, due to bandwidth constraints — not a physics choice."_

---

## Engineering — the underappreciated hard part

> _"The entire detector operates at −30°C using two-phase CO₂ cooling. CO₂ uses the latent heat of vaporization — much more efficient than single-phase water — and doesn't require flammable antifreeze. Temperature stability is critical: SiPM breakdown voltage changes 60 mV/°C, so drift matters. The assembled endcap weighs over 300 tons, assembled on the surface at −30°C, then lowered 100 m into the UXC cavern. Services routing around the ME1/1 mounting bracket is only ~1800 cm² shared among HGCAL, the Endcap Timing Layer, ME0, and GE1/1 — full 3D mockups of this region weren't completed at TDR time, which is a real late-stage risk."_

---

## Key numbers — Design

|Parameter|Value|
|---|---|
|Si thicknesses|300 / 200 / 120 µm|
|Cell sizes|1.18 cm² (300/200 µm) / 0.52 cm² (120 µm)|
|Max cell capacitance|65 pF|
|ENC noise|~2500 e⁻ at 65 pF|
|MIP charge (unirradiated)|~22 / 15 / 9 ke⁻|
|MIP S/N start-of-life|11 / 6 / 4.5|
|MIP S/N after 3000 fb⁻¹|4.7 / 2.3 / 2.2|
|HGCROC dynamic range|0.2 fC – 10 pC|
|HGCROC peaking time|<20 ns|
|HGCROC ToA threshold|12 fC|
|HGCROC timing resolution|<100 ps above threshold|
|HGCROC power|<20 mW/channel|
|L1 latency|12.5 µs|
|Trigger output budget|36 BX = 900 ns|
|Operating temperature|−30°C (two-phase CO₂)|
|Total Si area|~600 m²|
|Si modules|~27,000|
|SiPM tile MIP yield|~20 pe (3×3 cm²)|
|X₀ of W|0.35 cm|

---

## Hard questions — Design

**Q: Why p-type silicon? What's the advantage over n-type?**

> _"Two things. Type inversion: n-type silicon undergoes bulk type inversion after ~2×10¹² neq/cm² — the effective doping sign flips. Before inversion, depletion starts from the p⁺ side; after, from the n⁺ side. If your readout connects to the junction side, inversion changes your collection geometry mid-lifetime. P-type doesn't invert — the depletion always starts from the junction, where the HGCROC connects, throughout the full 3000 fb⁻¹. Second: surface effects. Positive oxide charge at the Si-SiO₂ interface can create an inter-pad inversion layer in n-type sensors, leading to non-Gaussian noise tails — observed in the CMS tracker n-type sensors at high fluence. P-type with p-stop isolation is immune."_

---

**⚠ Trap Q: Why is the ToA threshold at 12 fC? That seems high — a MIP in 120 µm is only ~1.5 fC.**

> _"Exactly right that MIP signals in irradiated 120 µm cells are below threshold — those cells don't contribute timing at all. The 12 fC threshold is set by time walk: for a simple leading-edge discriminator, the variation in threshold-crossing time with amplitude scales as A/(S/N), where A is set by the amplifier bandwidth. Below 12 fC, walk dominates and resolution degrades rapidly. Above 12 fC in thicker cells, or for multi-MIP deposits from showers, timing is clean. The MIP calibration uses charge — the ADC path — not the TDC, so the timing threshold is irrelevant for calibration."_

---

**Q: Why −30°C specifically? Why not −50°C?**

> _"Silicon leakage current — which increases linearly with fluence — roughly halves every 10°C. Going from room temperature to −30°C reduces leakage by about a factor of 8, which is the majority of the available gain. Below −30°C, the noise reduction per additional degree of cooling diminishes while the engineering cost of the two-phase CO₂ system — compressor power, pressure requirements, condensation risk — increases sharply. SiPM dark count rate follows a similar but weaker power law. −30°C is the engineering optimum: most of the noise benefit, manageable cooling complexity. The CMS Phase-2 tracker uses the same technology and the same temperature target."_

---

**Q: What is beneficial annealing and why does it matter for HGCAL?**

> _"After irradiation, two competing annealing processes happen with time. Beneficial annealing: the leakage current damage constant α decreases from ~7×10⁻¹⁷ A/cm immediately after irradiation to ~4×10⁻¹⁷ after adequate annealing — lower noise, better S/N. The effective doping also anneals first beneficially (lower Vdep), then undergoes reverse annealing — the depletion voltage increases over months if kept warm. At −30°C, both annealing kinetics are frozen: you lock in the leakage current at a partially annealed value, and you suppress reverse annealing. Operating at −30°C also means the sensors must be kept cold during any shutdown — warming up triggers reverse annealing and you lose that suppression. This is why HGCAL requires active cooling even during maintenance periods."_

---

**Q: The HGCROC wasn't finalized at TDR. What exactly had to be demonstrated?**

> _"The beam test results used SKIROC2-CMS, which demonstrated the charge measurement architecture and showed MIP detection worked. What SKIROC2 didn't demonstrate: the full dynamic range from 0.2 fC to 10 pC in one ASIC, the sub-100 ps TDC at 12 fC threshold, the on-chip trigger cell sum formation at 40 MHz rate, and all of this at the radiation tolerance level of 1.5 MGy. Each of those individually is aggressive. The combination in a single chip at 20 mW/channel is the hardest electronics challenge in the project — arguably harder than the sensors."_

---

---

# SEGMENT 3 — Performance, Calibration & Critical View (~3.5 min)

## What to draw

**Right column — two drawings:**

**A. Resolution sketch:**

- y-axis: σ/E. x-axis: E (log scale, 10–1000 GeV).
- HGCAL EM curve: σ/E = √[(25%)²/E + (0.5%)²]. Mark at 100 GeV: 2.5% ⊕ 0.5% = 2.6% total.
- PbWO₄ barrel curve: σ/E = √[(3%)²/E + (0.3%)²]. Show they meet around 30–50 GeV.
- Write on plot: "H→γγ endcap: σ_m/m ~ 1.6%."

**B. MIP calibration diagram:**

- Three consecutive layers, i-1 / i / i+1. Hit in i-1, hit in i+1, question mark in layer i.
- Arrow: "require both → fit Landau in i → MPV gives MIP response."
- Write: "S/N ≥ 4.5: 3-layer algorithm. S/N ~ 2.5: 5-layer algorithm."
- Write: "3% intercalibration → 0.5% constant term."

---

## EM energy resolution — the trade-off made explicit

> _"The EM stochastic term is about 25%/√E. For context: PbWO₄ crystals give 3%/√E because they're homogeneous — every ionization goes into the signal, no sampling fluctuations. HGCAL is a sampling calorimeter with very thin active layers. The sampling fraction is low, and sampling fluctuations dominate the stochastic term. For 120 µm Si layers the stochastic term is closer to 28%/√E. This is a direct consequence of trading resolution for radiation tolerance. You cannot have both."_

> _"Is 25%/√E acceptable? Look at the actual physics. For H→γγ in the endcap, photons are typically 40–80 GeV. At 100 GeV: stochastic contribution is 2.5%, constant term 0.5%, total σ/E ~ 2.6%. For comparison, the barrel PbWO₄ at HL-LHC startup — with crystal degradation at high η and PU=200 — gives H→γγ mass resolution of about 1.9 GeV. Unconverted endcap photons in HGCAL at PU=200: 1.6%. HGCAL endcap is actually better than the degraded barrel in absolute mass resolution. The stochastic term is large, but at high energy it's subdominant to the constant term — and the constant term is controlled by calibration."_

---

## Why 28 layers — the quantitative argument

> _"EM resolution for a sampling calorimeter scales as √(1/N) with the number of sampling layers N — more samplings, smaller fluctuations. The TDR studied cost vs resolution as a function of CE-E layers. Each layer pair costs about 1 MCHF. Removing one layer from 28 degrades resolution by roughly √(28/27)−1 ~ 1.9%. The optimization sits at 28: below ~24 layers you lose the H→γγ mass resolution below the Run-1 discovery benchmark. Above 28, cost increases faster than resolution improves."_

> _"But resolution is only one argument for 28 layers. With 28 longitudinal measurement points, the photon angular pointing resolution is below 4 mrad for pT > 40 GeV even at PU=140. That pointing resolution opens an L1 trigger for displaced photon showers from long-lived particles. That's a qualitatively new physics capability — not an incremental improvement."_

---

## Timing — the new coordinate

> _"Photon shower timing: below 12 ps for pT > 5 GeV, 100% efficiency. K⁰L hadronic showers: below 30 ps at above 90% efficiency. These numbers come from combining time measurements across multiple cells above the 12 fC ToA threshold — the per-shower resolution improves as ~1/√N cells contributing. The single-cell timing model is σ_t = A/(S/N) ⊕ σ_floor, where A ~ 5 ns is set by amplifier bandwidth and σ_floor ~ 20 ps from TDC resolution and clock jitter. At S/N = 100, a single cell gives ~20 ps. Averaging 50 cells: ~3 ps. The stated 12 ps is the effective performance after all systematics."_

> _"Why does 12 ps matter? The BX spread of pp collisions is ~200 ps RMS. With 12 ps per photon shower you separate individual interactions by 15σ in time. A pileup deposit from a different collision arrives, on average, offset by 50–200 ps — easily assigned to the correct vertex. This is what the Endcap Timing Layer does for charged tracks with LGAD sensors at ~30–50 ps. HGCAL does the same for neutral clusters. Together, you have timing for everything in the endcap."_

---

## MIP calibration — what everything rests on

> _"Intercalibration to 3% cell-to-cell is the central requirement. The reason: a 3% cell-to-cell uncertainty contributes roughly 3%/6 ~ 0.5% to the energy resolution constant term — from averaging over the ~36 independent cells contributing to a shower. Maintaining 3% throughout the lifetime is what determines whether the 0.5% constant term survives."_

> _"Method: MIP tracking. In minimum bias events, require a hit in the layer before and the layer after the target cell — 3-layer coincidence — and require local isolation. Fit the Landau×Gaussian distribution; the MPV gives the cell's MIP response. This works down to S/N ~ 4–5. For the most irradiated cells where S/N ~ 2.5 after 3000 fb⁻¹, you use a 5-layer algorithm — hits in 2 layers before and 2 after. It's 28× less efficient in terms of selected events, but the selected sample is much purer. Statistical precision of 3% needs about 165 million events per cell — about 1 minute at HL-LHC luminosity."_

> _"Backup: each wafer has dedicated small-area calibration subcells — 1/7th the area, 7× lower capacitance. These maintain S/N > 5 everywhere, even at end-of-life, as an insurance policy against the marginal S/N cells. The charge injection system provides independent monitoring of the electronics chain linearity — injection capacitances measured to better than 1% before installation."_

**[stop — natural follow-up on S/N = 2.2]**

---

## Hadronic performance — honest assessment

> _"For hadronic energy, the current reconstruction uses a megacluster algorithm: a cone around the shower seed, pileup subtracted by measuring the same cone at φ+π. Resolution is roughly 20–50% for pT = 25–100 GeV. That's approximately what iron-scintillator conventional calorimeters do — no better."_

> _"This is not the design performance. The megacluster doesn't exploit the imaging capability. Software compensation — reweighting EM-like versus HAD-like deposits layer-by-layer, which drives effective e/h toward 1 — should improve this substantially. CALICE Si-W prototypes with software compensation achieved ~25–30%/√E in test beams. But that was at zero pileup, small scale. The full pattern recognition for overlapping hadronic showers in PU=200 conditions was not implemented at TDR time — for complex cases the reconstruction still uses MC truth. The hadronic results in the TDR are a floor, not a specification."_

---

## Key numbers — Performance

|Parameter|Value|
|---|---|
|EM stochastic term|~24–28%/√E|
|EM constant term|0.5% (53 mm summing radius)|
|H→γγ σ_m/m (endcap, PU=200)|~1.6%|
|PbWO₄ barrel σ_m/m at HL-LHC|~1.9 GeV (mass)|
|ATLAS EMEC stochastic term|~10%/√E|
|Photon shower timing|<12 ps (pT>5 GeV, 100% eff)|
|K⁰L shower timing|<30 ps (>90% eff)|
|BX collision time spread|~200 ps|
|ToA single-cell model|σ_t = 5ns/(S/N) ⊕ 20 ps|
|Intercalibration target|3%|
|Constant term from 3% calib|~0.5%|
|Events for 3% MIP calib (S/N=2.5)|~165M → ~1 min|
|Photon angular resolution|<4 mrad (pT>40 GeV, PU=140)|
|Hadron resolution (current algo)|20–50% for pT=25–100 GeV|

---

## Hard questions — Performance

**⚠ Trap Q: Your stochastic term is 25%/√E. ATLAS has 10%/√E in the EMEC. Why is yours worse?**

> _"Two different things. ATLAS EMEC is lead-LAr accordion — the LAr gap is ~2 mm, much thicker active layer than 100–300 µm Si, so a higher sampling fraction and smaller sampling fluctuations. Liquid argon is also intrinsically radiation-hard — it's a noble liquid, no crystal damage mechanism. ATLAS keeps the EMEC for HL-LHC because it can. CMS's PbWO₄ crystals fail at 2 MGy, forcing the replacement. HGCAL has a worse EM stochastic term than LAr accordion specifically because it uses very thin Si active layers to achieve radiation tolerance and imaging capability — that's the explicit trade-off. At high energies the constant term dominates anyway, and HGCAL's 0.5% constant term is competitive. The H→γγ mass resolution is 1.6% in the endcap — the stochastic term isn't the limiting factor at these energies."_

---

**Q: How does HGCAL compare to CALICE on which it's based?**

> _"CALICE Si-W ECAL demonstrated ~18%/√E EM resolution in test beam. CALICE AHCAL with scintillator-steel demonstrated ~44–55%/√E hadronic before/after software compensation. These were with 10–80 GeV beams, zero pileup, no magnetic field, no radiation, ~1 m² detectors with no trigger latency constraint. HGCAL takes the same detector concepts — Si-W ECAL sections and SiPM-on-tile hadronic sections — and deploys them at 600 m² area, PU=200, 3.8 T magnetic field, after 10¹⁶ neq/cm² irradiation, within a 12.5 µs trigger budget. CALICE proved the concept. HGCAL is the engineering proof of whether it works in the real environment. That jump is the entire R&D programme."_

---

**Q: How does pileup rejection work quantitatively? What are the actual numbers?**

> _"Two handles. Spatial: restrict the summing radius. At PU=200 the pileup energy density per unit area in η-φ is ~200 GeV. Summing within a 53 mm radius rather than a full tower size reduces pileup contamination proportionally — this requires the cell granularity to resolve individual deposits, which is exactly what ~cm² cells give you. Temporal: with 12 ps timing per photon shower and 200 ps BX spread, you assign each shower to a collision vertex by timing and exclude deposits not compatible. The pileup energy falsely assigned to the primary vertex drops by roughly a factor of 3–5 at PU=200 using timing. For VBF jet reconstruction: using ΔR~0.2 cone plus timing-based vertex assignment, the VBF forward jet energy resolution at PU=200 is competitive with the resolution at PU=0 with ΔR=0.4 — the fine granularity compensates for higher pileup."_

---

**Q: The simulation geometry was frozen in 2016. How trustworthy are the performance numbers?**

> _"It's a real limitation. The CMSSW geometry used for most results was frozen in autumn 2016 — the neutron moderator is simulated at 18 cm versus the 12 cm TDR design, some hadronic section thicknesses differ. Total depth of 10.7λ is correctly reproduced. For EM performance, comparisons between the frozen and TDR geometries show small differences. For hadronic performance and pileup studies the differences matter more. Some results use a standalone GEANT4 simulation with the TDR geometry — those are the more reliable benchmarks. No performance result is fully final; they're validated at the ~10% level, not precisely. This is unavoidable for a project of this scale and timeline."_

---

---

# CRITICAL VIEW — Volunteer these before they catch you

> _This is what separates a good talk from a great one. Raise these yourself._

---

## 1. S/N = 2.2 is the sharpest design tension

After 3000 fb⁻¹, the most irradiated 120 µm cells land at MIP S/N = 2.2. The 3-layer calibration algorithm needs S/N ≥ 4–5. The 5-layer algorithm extends it to S/N ~ 2.5 but is 28× less efficient. The dedicated subcells — 1/7th area — are the real safety net. A 15–20% upward fluctuation in FLUKA fluence predictions (within the systematic uncertainty) would require a revised calibration strategy at the start of HL-LHC running.

**How to say it:**

> _"The S/N = 2.2 after irradiation for the most irradiated cells is genuinely marginal, not comfortable. The 5-layer algorithm and dedicated calibration cells are real backup strategies — but they're needed. If FLUKA predictions are off by even 15%, we're below the demonstrated calibration threshold at start-of-operation."_

---

## 2. Scintillator dose-rate dependence is extrapolated

Dc = 3.6 Mrad × R^0.5 is fitted from in-situ CMS HE data. The HL-LHC inner CE-H dose rates fall partly beyond the measured range. The 1σ lower bound — Dc = 2.4 × R^0.5 — would bring MIP S/N near the minimum threshold. The scintillator material choice (PS vs PVT-based) was unresolved at TDR time. This is two open questions compounded: which material and what its degradation will actually be.

---

## 3. Hadronic reconstruction is immature

The megacluster algorithm is explicitly a placeholder. For complex overlapping shower topologies, MC truth assists pattern recognition. Software compensation doesn't exist for the full system. The imaging capability of HGCAL is real; the reconstruction that exploits it isn't finished. The hadronic numbers in the TDR are a floor.

---

## 4. HGCROC is the single largest technical risk

Not finalized at TDR time. All beam tests used SKIROC2-CMS. No demonstrated ASIC combines 16-bit dynamic range, sub-100 ps timing, on-chip trigger, and 20 mW/channel at 1.5 MGy radiation hardness. This is the hardest electronics challenge in the project.

---

## 5. Industrial-scale production is untested

No silicon vendor was fully qualified for 8-inch production at TDR time. 600 m² of sensors, ~27,000 modules, three candidate vendors. The 120 µm epitaxial process on 8-inch is the least mature and has unexplained higher leakage current vs dd-FZ at high fluence. Production yield and schedule are real risks.

---

## What I would do differently

> _"Three things."_

> _"First: more R&D on 120 µm epi sensors before writing them into the baseline. They show slightly higher leakage current than dd-FZ at high fluence without a clear explanation, they're in the most demanding radiation zone, and the 8-inch epi process wasn't well-characterized at TDR time. I'd want full 8-inch epi wafers from all three vendors irradiated and characterized before calling it baseline."_

> _"Second: start the hadronic reconstruction R&D much earlier. The CALICE collaboration spent 15 years developing particle-flow software for test-beam conditions. HGCAL deploys in a fundamentally harder environment — PU=200, 3.8 T, HL-LHC backgrounds — and the reconstruction at TDR time is nowhere near exploiting the imaging capability. The detector is designed for software compensation and 3D pattern recognition; the software needed to match that ambition earlier."_

> _"Third — and this is a real constraint, not a criticism — more longitudinal layers in CE-E would improve the stochastic term. But at ~1 MCHF per layer pair, cost wins. 28 was the economic optimum. If money were unlimited, 36 layers would give noticeably better resolution."_

---

---

# COMPARATIVE LANDSCAPE

## CMS calorimeter system — full picture

|Subdetector|η coverage|Technology|Active medium|EM resolution|HL-LHC status|
|---|---|---|---|---|---|
|EB (barrel ECAL)||η|<1.48|Homogeneous|PbWO₄ crystals|
|EE (endcap ECAL)|1.5<|η|<3.0|Homogeneous|PbWO₄ crystals|
|HB (barrel HCAL)||η|<1.48|Sampling|Brass + scintillator|
|HE (endcap HCAL)|1.3<|η|<3.0|Sampling|Brass + scintillator|
|HF (forward)|3<|η|<5|Sampling (Cherenkov)|Steel + quartz fibers|
|ETL|1.6<|η|<3.0|MIP timing|LGAD Si|
|**HGCAL CE-E+CE-H**|1.5<|η|<3.0|Imaging sampling|Si + W/steel + scint|

---

## Comparisons to other experiments and detectors

### ATLAS EM Endcap Calorimeter (EMEC)

Lead-LAr accordion. LAr is intrinsically radiation-hard — noble liquid, no color center mechanism. 2 mm LAr gaps give higher sampling fraction than 120–300 µm Si → better EM stochastic term: ~10%/√E. ATLAS Phase-2 plan: upgrade the electronics, keep the active medium. They can do this because LAr survives. CMS cannot do the equivalent because PbWO₄ doesn't.

**The key comparative statement:**

> _"ATLAS and CMS face the same radiation challenge in the forward region, but from different starting points. ATLAS has a radiation-hard active medium already — liquid argon. CMS had crystals that fail. CMS is forced to replace, and chooses to replace with something more capable. The forced replacement becomes an opportunity."_

### ATLAS Tile HCAL

Iron + plastic scintillator, ~50%/√E hadronic. No imaging, no per-cell timing, no software compensation in the baseline. Upgraded with new electronics for HL-LHC, active medium unchanged. What HGCAL replaces (the HE) had similar performance to Tile. HGCAL is the attempt to do dramatically better in the same environment.

### CALICE AHCAL and SiW-ECAL

The proof of concept. CALICE SiW ECAL: 30 layers, 0.5 cm² Si cells, W absorber, ~18%/√E EM. CALICE AHCAL: 48 layers SiPM-on-tile, ~44–55%/√E hadronic before/after software compensation. Zero pileup, no radiation, no trigger constraint, small scale (~1 m²). HGCAL takes the concept to 600 m², PU=200, and 10¹⁶ neq/cm².

### LHC Heavy-Ion context (relevant for your committee)

CMS also runs in PbPb mode — the HF forward calorimeter is critical for centrality determination and event plane measurement. The HE and EE, now being replaced by HGCAL, are used in PbPb for forward photon and jet reconstruction. HGCAL's fine granularity would also improve PbPb measurements in the endcap — better separation of photons from π⁰ in the high-multiplicity environment, better jet energy resolution in the forward region where UPC and photonuclear processes are measured. This wasn't a primary design driver, but it's a real benefit.

### ILC/CLIC calorimeter designs (ILD, SiD)

The conceptual origin of HGCAL. The ILD detector at ILC uses a Si-W ECAL and scintillator-steel HCAL targeting ~3% jet energy resolution using particle flow — driven by W/Z separation in e⁺e⁻. These detectors see essentially zero hadronic radiation dose. The particle-flow calorimetry technology is identical; the challenge of doing it at HL-LHC radiation levels and PU=200 is entirely HGCAL's own problem.

---

---

# QUICK REFERENCE — Numbers to know cold

```
CONTEXT
HL-LHC: 3000 fb⁻¹, PU=140–200, √s=14 TeV, 5×10³⁴ cm⁻²s⁻¹
Max fluence (inner CE-E): ~10¹⁶ neq/cm²
Max dose (inner CE-E): ~2 MGy
Crystal failure dose (PbWO₄): ~300–500 Mrad (factor ~4000 below HL-LHC dose)
Si/scint boundary in CE-H: 8×10¹³ neq/cm², |η| ≈ 2.4

DETECTOR GEOMETRY
η coverage: 1.5 – 3.0
CE-E: 28 layers, 26 X₀, 1.5 λ
CE-H: 24 layers
Total depth: 10.7 λ
Total channels: ~6.3 million
Total Si area: ~600 m²
Si modules: ~27,000
Operating T: −30°C (two-phase CO₂)
X₀ (W): 0.35 cm | X₀ (Pb): 0.56 cm | X₀ (PbWO₄): 0.89 cm

SILICON SENSORS
Thicknesses: 300 / 200 / 120 µm
Cell areas: 1.18 / 1.18 / 0.52 cm²
Max capacitance: 65 pF
ENC noise: ~2500 e⁻ at 65 pF
MIP charge (unirradiated): ~22 / 15 / 9 ke⁻
MIP S/N (start): 11 / 6 / 4.5
MIP S/N (3000 fb⁻¹): 4.7 / 2.3 / 2.2
Bias voltage (end-of-life): 600–800 V

ELECTRONICS
HGCROC range: 0.2 fC – 10 pC
HGCROC peaking time: <20 ns
ToA threshold: 12 fC
ToA resolution: <100 ps above threshold
Power: <20 mW/channel
L1 latency: 12.5 µs
Trigger output budget: 36 BX = 900 ns

PERFORMANCE
EM stochastic term: ~25%/√E
EM constant term: 0.5% (53 mm summing)
H→γγ σ_m/m (endcap, PU=200): ~1.6%
Barrel PbWO₄ at HL-LHC: ~1.9 GeV mass resolution
ATLAS EMEC stochastic: ~10%/√E
Photon timing: <12 ps (pT>5 GeV)
K⁰L timing: <30 ps (>90% eff)
BX spread: ~200 ps
Intercalibration target: 3% → 0.5% constant term
MIP calib events: ~165M per cell → ~1 min
Photon pointing: <4 mrad (pT>40 GeV)
Hadron resolution (current): 20–50% (pT=25–100 GeV)
```

---

## Things to never say

- _"The S/N is fine"_ — 2.2 is marginal. Own it.
- _"The reconstruction is basically done"_ — the megacluster is a placeholder.
- _"This is clearly the best design"_ — it's the best design given the constraints. Name the constraints.
- _"Silicon is always better than scintillator"_ — cost drove the scintillator choice in the low-radiation region. Not ideology.
- Any number you aren't sure of. Experts hear wrong numbers and don't forget them.

## When you go blank — recover well

> _"I don't want to give you the wrong number — the key physics point is [explain the principle]. The specific value I'd want to check. What I know is..."_

A principled explanation without the number is better than a confident wrong number.

---

_The committee wants to see that you understand why, not just what._