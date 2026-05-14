
### WHITEBOARD STRUCTURE

**Left column:** CMS detector + Why
**Center column:** Detector design + Constraints
**Right column:** Performance, calibration, Outlooks

**Give the outline in the first 30 seconds:**

> _"Three things: the physics problem — why radiation and pileup forced a replacement of both the electromagnetic and hadronic endcap, and why that replacement had to be an imaging detector. Then the design — how particle flow requirements plus the radiation environment determine every major engineering choice. Then performance — what works, what's marginal, and what's not done yet."_

---

### 1. Why going granular?

Draw CMS r-z cross-section while talking.

 _"CMS is a general-purpose detector. 
 The physics programme at HL-LHC is driven by precision Higgs measurements, VBF and VBHS topologies, tau final states, and BSM searches in the endcap. 
Almost every important measurement depends on jet energy resolution and MET. 

However, the HL-LHC poses serious problems for the detector, which are entangled:
The context is the current integrated lumi at LHC is going from the present 500fb^-1 to an expected 3000fb^-1.

> Radiation damage... 

The detectors are already showing signs of aging, this situation has shown already a decreased photon response. Which is being managed currently through corrections.

> Pile up rate

The occupancy of the channels (specially in the forward region) increases with the number of pU, which is going from the current ~40 to ~140-200 pU events.  
This is even more important as the main driver of jet-energy uncertainty resolution is confusion (even more than resolution).

To properly handle those challenges, CMS wants to do an approach driven by the particle-flow approach. So they want to have an imaging calorimeter that gives them (E,X,YZ,T) with a dynamic response that spans from MIP to hundreds of MIPS in the region from 1.5 < n < 3.
Which becomes into a big design and engineering challenge.

![[Screenshot 2026-05-05 at 7.58.35 AM.png]]




---

### SEGMENT 2 — The detector design: every choice has a reason (~3.5 min)

Draw the HGCAL r-z view with CE-E and CE-H, mark the silicon-scintillator boundary.

HGCAL replaces EE and HE entirely. 

Two sections: 

CE-E, the electromagnetic section. 28 layers of silicon with tungsten-copper absorber, 26 radiation lengths.
CE-H, the hadronic section — 24 layers, silicon in the inner high-radiation region and scintillator tiles with SiPMs in the low-radiation outer region.


> _"Two reasons. EM energy resolution for a sampling calorimeter scales as ~1/√N, where N is the number of active layers — more samplings, smaller fluctuations. Below ~24 layers, the stochastic term degrades the H→γγ mass resolution below the Run-1 discovery benchmark. Above 28, cost increases faster than resolution improves — each layer pair costs ~1 MCHF. So 28 is the cost-optimization point."_

This selection is motivated for several thing, one of the most important one is the need for very radiation hard materials

**Draw the fluence map annotation:** inner CE-E at 10¹⁶ neq/cm², Si/scint boundary at 8×10¹³.

Another big constraint is the limit imposed by having to fit everything in the same region where both the previous ECal and HCal fitted.

**Why silicon? — Radiation tolerance directly transferred from tracker R&D**

> _"Silicon sensors survive 10¹⁶ neq/cm² — However introduces another big experimental challenge which is having the interior -30C for lowering the Si noise while having the temperature of the barril ecal be ~18C.

The detectors are mapped in small hexagonal modules of 0.6cm^2 and 1.2cm^2 depending on the distance from the center. 

Additionally, another parameter is the thickness of each one of these modules which are organized in three equal radiuses having the thinnest (120µm), then (200µm) and (300µm). The reason is leackage currents, dopant trapping, etc. 
Each layer paired is ~1M dollars (just by itself).

> _"Now — why does the cell area change? Capacitance. The noise from the HGCROC scales as ENC ~ 500 e⁻ + 30 e⁻/pF. Maximum cell capacitance is 65 pF, giving ENC ~ 2500 e⁻. Cell capacitance goes as C = ε₀ε_r A/d. If you just shrink d from 300 to 120 µm, you increase C/A. So to keep C ≤ 65 pF with 120 µm thickness, you must also shrink the cell area — from ~1.18 cm² down to ~0.52 cm². The smaller area for thinner sensors is not an arbitrary choice — it's the noise constraint determining the cell geometry."_

What they did is assembly all of these modules sticked to a 6mm CuW wafer (which handles cooling). These wafers are then sliced into the machined absorbant material (5mm Pb) for the case of the EC-E. All of these gives 26Xo and 5 lambda.

Now, for the case of the EC-H, the situation is a little different. For the Si only case, the detectors also sandwich ~6mm of stainless steel. And in the middle they either do a plastic scintillation + SiPM, or Si detector depending on the zone.
Note the Scintillation zone (according to simulations) is around 3 orders of magnitude smaller than the one outside.

They only have ~3mm for the cables on these sandwiches, and the total amount of channels is a huge value of 6M compared with the previous 126k channels contained in the current endcap.

### 3. Status

The prototypes for the detector have been tested in different facilities (Fermilab and CERN) with protons and muons at 100-125 GeVs to calibrate the MIPs, which gives an S/N of ~7 (in agreement with FLUKA+Geant4) in agrement with the previous tests (using CALICE) where they got The result: S/N at start-of-life is 11/6/4.5.

After 3000 fb⁻¹: 4.7/2.3/2.2. The 120 µm cells end at S/N = 2.2, which I'll flag as the sharpest design tension but is in agreement to the design target.

After this, they also tested the shower energy response using electron beam, where they obtain ~1% sigma sum/sum for the shower energy, and < 1 mm per layer of spatial unc, with ~30ps timing resolution.

The challenges dont stop, many improvements to make this whole set of detectors work well with the rest of updates from other detector pieces like the trigger (75kHz) and the new tracker.


---

**The HGCROC — why it's the hardest single piece**

> _"Every design choice converges on the front-end ASIC. It must do: 0.2 fC to 10 pC dynamic range — from a single MIP in an irradiated 120 µm cell to shower maximum in a multi-TeV deposit. Peaking time < 20 ns, tail < 20% of peak by the next BX at 25 ns — that's the pileup rejection requirement at the electronics level. Time-of-arrival below 100 ps above 12 fC threshold. On-chip digital trigger cell sums every 25 ns. All of this at < 20 mW/channel, after 1.5 MGy total dose."_

> _"The 12 fC timing threshold deserves comment — it will come up. A MIP in an irradiated 120 µm cell gives ~1-2 fC, which is below the ToA threshold. So those cells contribute no timing information. The threshold is set by time walk — for a leading-edge discriminator, the variation in threshold-crossing time scales as ~1/S and dominates below 12 fC. The timing path and the charge path are independent; MIP calibration uses the ADC, not the TDC. But it means the most irradiated cells are timing-blind."_

> _"Critical flag: the HGCROC was not finalized at TDR time. All beam tests used SKIROC2-CMS, which demonstrated the charge measurement architecture but not the combined dynamic range + timing + trigger + radiation spec. That combination in a single ASIC has not been demonstrated. It's the largest single technical risk in the project."_

---


> _"Is 25%/√E acceptable? At 100 GeV, stochastic gives 2.5%, constant term gives 0.5%, total σ/E ~ 2.6%. For H→γγ, endcap photons at 40-80 GeV: σ_m/m ~ 1.6%. Compare: the barrel PbWO₄ at HL-LHC, degraded by irradiation and at PU=200, gives ~1.9 GeV mass resolution. HGCAL endcap is actually better than the degraded barrel in absolute mass resolution because the stochastic term is not the bottleneck at Higgs energies — the constant term is. ATLAS EMEC gives ~10%/√E with liquid argon — better stochastic, but LAr is intrinsically radiation-hard. They didn't need to replace it. CMS had no such option."_

> _"The comparison with ATLAS is a trap question. ATLAS EMEC uses 2 mm LAr gaps — much thicker active layer, much higher sampling fraction, and noble liquid so no color center mechanism. They upgraded the electronics for HL-LHC but kept the active medium. CMS's PbWO₄ cathastrophically fails at 2 MGy. Different starting point, different constraint."_

---

**Hadronic performance — tell the truth proactively**

> _"For hadronic energy reconstruction, the current algorithm is a megacluster — a cone around the shower seed with pileup subtraction from a φ+π sideband. Resolution: 20-50% for pT = 25-100 GeV. That's approximately what a conventional iron-scintillator calorimeter achieves. There is no improvement yet."_

> _"This is not the design performance — it's the floor. HGCAL's imaging capability — 3D shower topology, EM vs hadronic layer-by-layer energy fractions, track matching — enables software compensation, where you reweight EM-like deposits differently from HAD-like deposits to drive e/h toward 1. CALICE Si-W prototypes achieved ~25-30%/√E with software compensation in test beams. But that was at zero pileup, small scale, no magnetic field, no radiation. At PU=200, overlapping hadronic showers are the hard case, and the pattern recognition for that was not implemented at TDR time — for complex cases, MC truth assists the reconstruction. The hadronic numbers in the TDR are a floor, not a specification. The reconstruction software is years behind the detector design."_

> _"This is important context: CALICE spent 15 years developing particle flow software for test-beam conditions. HGCAL deploys the same concept in a fundamentally harder environment. The detector is ready before the software is ready. That's the honest state."_

---

**Timing — what it actually does**

> _"Photon shower timing: below 12 ps for pT > 5 GeV. The BX spread of pp collisions is ~200 ps RMS. With 12 ps per photon shower, you separate individual interactions by 15σ in time. A pileup deposit from a different collision arrives ~50-200 ps offset — easily assigned to the correct vertex. This is exactly what the Endcap Timing Layer does for charged tracks with LGAD sensors at 30-50 ps per track. HGCAL provides the equivalent for neutral clusters. Together: timing for everything in the endcap — tracks from ETL, neutrals from HGCAL."_

> _"Model: σ_t = A/(S/N) ⊕ σ_floor, where A ~ 5 ns (amplifier bandwidth) and σ_floor ~ 20 ps (TDC + clock jitter). At S/N = 100, a single cell gives ~20 ps. Averaging ~50 cells above threshold: ~3 ps. The stated 12 ps is after all systematics."_

---

**MIP calibration — the calibration chain is the constant term**

> _"The 0.5% constant term comes from 3% cell-to-cell intercalibration. The 3% comes from MIP tracking: require a hit in layer i-1 and layer i+1, isolate, fit Landau×Gaussian in layer i, extract MPV. Works down to S/N ~ 4-5. For the most irradiated 120 µm cells at end-of-life, S/N ~ 2.2 — below the 3-layer algorithm threshold. The 5-layer algorithm (two layers before, two after) extends to S/N ~ 2.5 but is 28× less efficient. Statistical precision of 3% requires ~165M events per cell — about 1 minute at HL-LHC luminosity — but you need the purity of the 5-layer selection."_

> _"Insurance: each wafer has dedicated small-area calibration subcells — 1/7 the area, so 7× lower capacitance, maintaining S/N > 5 everywhere at end-of-life. These exist specifically because the main-cell S/N = 2.2 number is marginal. It's not comfortable — it's a design tension that requires the backup system to be operational."_

---

## PART 3: THE CRITICAL VIEW — Say these yourself

### 1. S/N = 2.2 is the sharpest constraint in the design

> _"After 3000 fb⁻¹, the most irradiated 120 µm cells land at MIP S/N = 2.2. That's not comfortable — it's marginal. The 5-layer algorithm and dedicated subcells are real backup strategies, but they're not overhead: they're required. If FLUKA fluence predictions are off by 15-20% — within the systematic uncertainty — the main-cell calibration fails at start-of-operation. This is the number I would watch most carefully in the commissioning phase."_

### 2. Scintillator degradation is an extrapolation

> _"The dose constant Dc = 3.6 Mrad × R^0.5 is fitted from in-situ CMS HE measurements. The inner CE-H dose rates fall partly beyond the measured range. The 1σ lower bound of 2.4 × R^0.5 would bring MIP S/N near the minimum. And the scintillator material — PS vs. PVT — was not resolved at TDR time. Two open questions compounded."_

### 3. The hadronic reconstruction is a placeholder

> _"The megacluster algorithm doesn't exploit imaging. Software compensation doesn't exist for the full system. The hadronic performance numbers in the TDR are a floor — the detector was designed for capabilities the software doesn't yet use."_

### 4. HGCROC is the single largest technical risk

> _"Not finalized at TDR time. No demonstrated ASIC combines 16-bit dynamic range, sub-100 ps timing, on-chip trigger, and 20 mW/channel at 1.5 MGy radiation hardness. All beam tests used SKIROC2-CMS, which didn't meet the full spec."_

### 5. 8-inch epi production was not qualified

> _"The 120 µm epitaxial sensors — the ones in the hardest radiation zone — showed unexplained higher leakage current than dd-FZ at high fluence. No 8-inch vendor was fully qualified at TDR time. This is a production risk in the most critical part of the detector."_

---

## PART 4: WHAT I WOULD DO DIFFERENTLY

> _"Three things."_

> _"First: more R&D on 120 µm epi sensors before baseline-ing them. They're in the highest fluence region, they show unexplained leakage current behavior, and the 8-inch epi process wasn't characterized for all three vendor candidates at TDR. I'd want full irradiation campaigns from all vendors before calling this baseline."_

> _"Second: hadronic reconstruction software should have started five years earlier, not after the detector design was frozen. CALICE took 15 years to develop particle flow software for simple test-beam conditions. HGCAL's environment — PU=200, 3.8 T, HL-LHC backgrounds — is categorically harder. The detector was designed for capabilities the software can't yet exploit. That's a significant institutional risk."_

> _"Third — not really a criticism — more longitudinal layers in CE-E would improve the stochastic term. 36 layers instead of 28 gives noticeably better resolution. But at ~1 MCHF per layer pair, cost wins. 28 is the economic optimum, not the physics optimum. If money were no object, you'd add layers."_

---

## PART 5: COMPARISON TO OTHER EXPERIMENTS

### ATLAS EMEC

Lead-LAr accordion. LAr is intrinsically radiation-hard — noble liquid, no color center mechanism. 2 mm LAr gaps give higher sampling fraction → ~10%/√E EM stochastic term versus HGCAL's 25%. ATLAS Phase-2: new electronics, keep the active medium. They can because LAr survives. CMS couldn't because PbWO₄ doesn't. The comparison is not "ATLAS made a better calorimeter" — it's "ATLAS started from a radiation-hard active medium and didn't need to upgrade."

**Key line:** _"ATLAS and CMS face the same HL-LHC radiation challenge, but from different starting points. ATLAS had a radiation-hard active medium. CMS had crystals that fail. CMS is forced to replace, and chose to replace with something more capable. The forced replacement became an opportunity."_

### Dual readout calorimetry (IDEA, DREAM)

The alternative approach to jet energy resolution improvement. Dual readout corrects for e/h ≠ 1 by measuring Cherenkov (electromagnetic component) and scintillation (total) simultaneously. Can achieve ~3-4%/√E standalone hadronic resolution. Why didn't CMS choose this? (a) The dual readout materials must also survive 10¹⁶ neq/cm² — quartz fibers survive, but the calorimeter becomes expensive and complex. (b) Dual readout doesn't help with pileup — fine granularity + timing does. (c) CMS already uses tracker-based particle flow — you need fine segmentation for track-cluster matching regardless. Granularity was forced by the particle flow architecture; dual readout would have added cost without solving the pileup problem.

### CALICE SiW-ECAL and AHCAL

The proof of concept. CALICE SiW ECAL: ~18%/√E EM in test beam. CALICE AHCAL (SiPM-on-tile): ~44-55%/√E hadronic before/after software compensation. Zero pileup, no radiation, no trigger constraint, ~1 m² detectors. HGCAL takes the concept to 600 m², PU=200, 3.8 T, 10¹⁶ neq/cm², within a 12.5 µs trigger budget. CALICE proved the concept. HGCAL is the engineering proof that it works in the real environment.

### ILD/SiD at ILC/CLIC

Conceptual origin. ILD uses Si-W ECAL + scintillator-steel HCAL, targeting ~3% jet energy resolution. Essentially zero hadronic radiation dose. Particle flow calorimetry is the same concept — the challenge of doing it at HL-LHC is entirely HGCAL's own problem.

---

## PART 6: TRAP QUESTIONS AND HOW TO HANDLE THEM

**Q: Why is your EM resolution so much worse than ATLAS?**

> _"Different active medium. ATLAS LAr has 2 mm gaps — much higher sampling fraction than 120-300 µm Si, and LAr is intrinsically radiation-hard. They kept the medium because it survives. We replaced PbWO₄ because it doesn't. The stochastic term is the price of the radiation constraint. At Higgs energies — 40-80 GeV photons — the stochastic term contributes 3-4% and the constant term dominates anyway. The H→γγ mass resolution in the endcap with HGCAL is 1.6%, better than the degraded barrel at 1.9 GeV mass resolution. The stochastic term isn't what kills you at these energies."_

**Q: Why is the ToA threshold at 12 fC? Isn't a MIP much less?**

> _"Exactly — a MIP in an irradiated 120 µm cell is ~1-2 fC, well below the 12 fC threshold. Those cells contribute no timing. The threshold is set by time walk: for a leading-edge discriminator, σ_t ~ A/(S/N). Below 12 fC, time walk dominates and resolution degrades rapidly. Above 12 fC — thicker cells, or multi-MIP deposits inside a shower — timing is clean. MIP calibration uses the charge path (ADC), not the TDC. They're independent."_

**Q: Why p-type silicon?**

> _"Two reasons. N-type undergoes type inversion at ~2×10¹² neq/cm² — the effective doping flips, and the depletion starts from the wrong side of the sensor for your readout geometry, which changes your collection efficiency mid-operation. P-type doesn't invert. Second: positive oxide charge at the Si-SiO₂ interface in n-type sensors creates inter-pad inversion layers at high fluence, causing non-Gaussian noise tails — observed in the CMS tracker n-type sensors. P-type with p-stop isolation is immune."_

**Q: Why −30°C and not colder?**

> _"Leakage current halves every ~10°C. Going from room temperature to −30°C reduces leakage by factor ~8, which is most of the available gain. Below −30°C, each additional degree of cooling costs more in compressor power and system complexity than it saves in noise. SiPM dark count rate follows a similar but weaker power law. −30°C is the engineering optimum — most of the noise benefit, manageable cooling complexity. Same temperature target as the CMS Phase-2 tracker."_

**Q: What is beneficial annealing and why does it matter?**

> _"After irradiation, two competing annealing processes happen. Beneficial annealing: leakage current damage constant α decreases from ~7×10⁻¹⁷ A/cm immediately after irradiation toward ~4×10⁻¹⁷ — lower noise, better S/N. The effective doping also anneals beneficially first (lower Vdep), then undergoes reverse annealing — depletion voltage increases over months if kept warm. Operating and storing at −30°C freezes both kinetics: you lock in the partially annealed leakage current, and you suppress reverse annealing. This is why HGCAL requires active cooling even during maintenance shutdowns — warming up even temporarily triggers reverse annealing and you lose the suppression."_

**Q: How does pileup rejection work quantitatively?**

> _"Two handles, both quantifiable. Spatial: summing within a 53 mm radius rather than a full projective tower reduces pileup energy contamination proportionally to (53 mm / tower size)². The fine granularity is what makes a 53 mm radius physically meaningful — you can't do this with 10 cm towers. Temporal: with 12 ps per photon shower and 200 ps BX spread, you assign each shower to a collision vertex by timing alone — pileup energy falsely assigned to the primary vertex drops by factor ~3-5 at PU=200. The combination gives VBF forward jet resolution at PU=200 competitive with PU=0 in an ΔR=0.4 cone — the fine granularity compensates for higher pileup."_

**Q: The simulation geometry was frozen in 2016. How reliable are the numbers?**

> _"Real limitation. The CMSSW geometry frozen in autumn 2016 differs from the TDR design — notably the neutron moderator at 18 cm versus 12 cm TDR. Total depth of 10.7λ is correctly reproduced. For EM performance, the differences between frozen and TDR geometry are small. For hadronic performance and pileup studies, they matter more. Some results use standalone GEANT4 with the TDR geometry — those are the more reliable benchmarks. No result is fully final — validated at the ~10% level. Unavoidable for a project of this scale and timeline."_

---

## PART 7: NUMBERS COLD — THE ABSOLUTE MINIMUM

```
CONTEXT
HL-LHC: 3000 fb⁻¹, PU=140-200, √s=14 TeV
Max fluence (inner CE-E): ~10¹⁶ neq/cm²
Max dose (inner CE-E): ~2 MGy = 2000 kGy
PbWO₄ failure dose: ~300-500 Mrad → factor ~4000 below HL-LHC dose
Crystal dose failure (LYSO): ~1-10 kGy → still factor ~200-2000 below
Si/scint boundary: 8×10¹³ neq/cm², |η| ≈ 2.4

GEOMETRY
η coverage: 1.5 – 3.0
CE-E: 28 layers, 26 X₀, 1.5 λ (W-Cu absorber)
CE-H: 24 layers (steel + Si inner / scint outer)
Total: 10.7 λ
Total channels: ~6.3 million
Total Si area: ~600 m²
Si modules: ~27,000
Operating T: −30°C (two-phase CO₂)
X₀ (W): 0.35 cm | X₀ (Pb): 0.56 cm | R_M (W): ~0.9 cm

SILICON SENSORS
Thicknesses: 300 / 200 / 120 µm (outer to inner)
Cell areas: 1.18 / 1.18 / 0.52 cm²
Max cell capacitance: 65 pF
ENC noise: ~2500 e⁻ at 65 pF
MIP signal (unirradiated): ~22 / 15 / 9 ke⁻
MIP S/N (start-of-life): 11 / 6 / 4.5
MIP S/N (end-of-life, 3000 fb⁻¹): 4.7 / 2.3 / 2.2
Bias voltage (end-of-life): 600–800 V

ELECTRONICS
HGCROC range: 0.2 fC – 10 pC (16 bits effective)
HGCROC peaking time: <20 ns
ToA threshold: 12 fC
ToA resolution: <100 ps above threshold
Power: <20 mW/channel
L1 latency: 12.5 µs
Trigger output: 36 BX = 900 ns

PERFORMANCE
EM stochastic term: ~25%/√E (vs. ATLAS LAr ~10%/√E, PbWO₄ ~3%/√E)
EM constant term: 0.5% (53 mm summing radius)
H→γγ σ_m/m (endcap, PU=200): ~1.6%
Barrel PbWO₄ at HL-LHC: ~1.9 GeV mass resolution
Photon timing: <12 ps (pT>5 GeV)
K⁰L timing: <30 ps (>90% eff)
BX spread: ~200 ps → 15σ separation per shower at 12 ps
Intercalibration target: 3% → 0.5% constant term
MIP calib events for 3%: ~165M per cell → ~1 min at HL-LHC lumi
Photon angular pointing: <4 mrad (pT>40 GeV, PU=140)
Hadron resolution (current megacluster): 20-50% (pT=25-100 GeV)
Scintillator MIP yield: ~20 pe (3×3 cm² tile)
Particle flow jet improvement: ~2× over calorimeter-only at 50-100 GeV
```

---

## PART 8: THINGS NEVER TO SAY

- _"The S/N is fine"_ — 2.2 is marginal. Own the tension.
- _"The reconstruction is basically done"_ — the megacluster is a placeholder. The hadronic software is years from exploiting the imaging capability.
- _"This is clearly the best design"_ — it's the best given the constraints. Name the constraints: radiation forces silicon, silicon enables imaging, imaging enables particle flow. Remove any constraint and you'd design something different.
- _"Silicon is always better than scintillator"_ — cost drove the scintillator choice in the low-radiation outer region. Not physics ideology.
- _"HGCAL does better than ATLAS"_ — different constraints, different solutions. ATLAS had liquid argon and kept it. They didn't need a revolution.
- Any number you aren't confident in. Experts hear wrong numbers and remember them.

## RECOVERY LINE

> _"I don't want to give you the wrong number — the key physics point is [explain the principle]. The specific value I'd want to verify. But the argument is: ..."_

A principled explanation without the number is better than a confident wrong number.