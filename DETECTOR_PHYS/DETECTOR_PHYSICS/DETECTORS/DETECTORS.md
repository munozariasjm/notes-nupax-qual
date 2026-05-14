
# Detector & Accelerator Physics — Complete Syllabus

### MIT NuPAX Candidacy Re-Examination Preparation

> **Priority tags**:  
> 🔴 = Flagged weakness from your exam (study FIRST)  
> 🟡 = High probability of being asked  
> ⚪ = Should know but lower priority

---

## 1. Particle Interactions with Matter

### 1.1 Charged particle energy loss (Bethe-Bloch) 🟡
[[Bethe-Bloch equation]]

- [x] The Bethe-Bloch formula: every variable defined
- [x] The 1/β² fall-off region, minimum ionizing (βγ ≈ 3–4), relativistic rise, Fermi plateau
- [x] Density effect (Sternheimer δ) — why the rise saturates in dense media
- [x] What is a MIP? Numerical value of dE/dx|min (~2 MeV g⁻¹ cm²) 
- [x] Bragg peak — why dE/dx diverges as particle stops; application to proton therapy
- [x] Delta rays (knock-on electrons) — what they are, when they matter
- [x] Landau distribution vs mean energy loss — why "mean" is misleading in thin absorbers
- [x] Restricted energy loss and truncated mean (TPC usage)
- [x] dE/dx for particle ID — which momentum ranges give separation for π/K/p
- [x] Shell corrections, Barkas correction (brief awareness)

**Read**: PDG Ch. 34 "Passage of Particles Through Matter" §34.2

### 1.2 Photon interactions 🟡
[[Photons]]

- [x] Photoelectric effect: σ ∝ Z⁵/E^{3.5}, dominates below ~100 keV
- [x] Compton scattering: Klein-Nishina, dominates ~0.1–10 MeV
- [x] Pair production: threshold 2mₑc² = 1.022 MeV, σ ∝ Z², dominates above few MeV
- [x] Z-dependence of crossover energies (know the PDG plot)
- [x] Connection to radiation length: σ_pair → 7/(9 X₀)

**Read**: PDG Ch. 34 §34.5; Leo Ch. 2

### 1.3 Bremsstrahlung & radiation length X₀ 🟡
[[Bremsstrahlung]]
[[Critical energy]]
[[Radiation length]]


- [x] dE/dx|_brem = E/X₀ — energy loss is proportional to energy
- [x] X₀ formula and its Z² dependence
- [x] Numerical values: X₀(Pb) = 0.56 cm, X₀(Fe) = 1.76 cm, X₀(W) = 0.35 cm, X₀(PbWO₄) = 0.89 cm, X₀(LAr) = 14 cm, X₀(water) = 36 cm
- [x] Critical energy Ec: where ionization = bremsstrahlung; Ec ≈ 800/(Z+1.2) MeV
- [x] Why electrons radiate and muons don't (until ~TeV): the m⁴ suppression
- [x] LPM effect (brief awareness — suppression of brem/pair at ultra-high energy in dense media)

**Read**: PDG Ch. 34 §34.4; your study guide §3.1.3

### 1.4 Molière radius R_M

- [x] R_M = X₀ · (21.2 MeV)/Ec — lateral scale of EM showers
- [x] 90% of shower energy within 1 R_M, 95% within 2 R_M
- [x] Numerical values: R_M(PbWO₄) = 2.2 cm, R_M(Pb) = 1.6 cm, R_M(W) = 0.93 cm

**Read**: PDG Ch. 34 §34.5; Wikipedia "Molière radius"

### 1.5 Multiple Coulomb Scattering 🔴🔴🔴


- [x] Highland formula: θ₀ = (13.6 MeV)/(βcp) · z · √(x/X₀) · [1 + 0.038 ln(x/X₀)]
- [x] Physical origin: many small-angle Coulomb scatterings off nuclei
- [ ] Gaussian core (~98%) with non-Gaussian Molière tails
- [ ] Spatial displacement after thickness x: σ_y ≈ x · θ₀/√3
- [ ] **Impact on momentum resolution**: σ_p/p = a·p ⊕ b
    - [ ] The a·p term: from finite spatial resolution of detector (dominates at HIGH p)
    - [ ] The b term (constant): from MCS (dominates at LOW p, independent of momentum)
    - [ ] Know the Gluckstern formula for both terms
    - [ ] Crossover momentum: where MCS term = intrinsic term
- [ ] **Impact on vertex resolution**: σ(d₀) ∝ θ₀ · r₁ (r₁ = radius of first hit)
- [ ] How to minimize MCS: thin sensors, low-Z materials, large X₀
- [ ] Why beryllium beam pipes (Z=4, large X₀)
- [ ] MCS as a momentum measurement tool (MicroBooNE: non-magnetized LAr TPC)

**Read**: PDG Ch. 34 §34.3; Gluckstern NIM 24 (1963) 381; your study guide §3.2

### 1.6 Cherenkov radiation 🟡

- [x] Threshold condition: β > 1/n; cos θ_C = 1/(βn)
- [x] Frank-Tamm formula: photon yield d²N/(dx dλ) = (2πα/λ²)(1 − 1/β²n²)
- [x] Typical yield: ~250 photons/cm in water (300–700 nm) for β=1
- [x] Threshold momenta for π, K, p in water (n=1.33), aerogel (n=1.05), gas (n≈1.001)
- [x] Askaryan effect: coherent radio Cherenkov from charge asymmetry in dense dielectrics

**Read**: PDG Ch. 34 §34.7; Jackson §13.5; your study guide §3.1.4

### 1.7 Transition radiation

- [ ] Origin: radiation from charged particle crossing boundary between media with different ε
- [ ] Intensity proportional to γ — useful for e/π separation at high energy (γ > 1000)
- [ ] Detector design: many foil boundaries (~100–1000) + Xe-filled straws for X-ray absorption
- [ ] AMS-02 TRD, ATLAS TRT — know their basic design

**Read**: PDG Ch. 34 §34.8; your study guide §3.1.4

### 1.8 Nuclear interaction length λ_I 🟡

- [ ] Definition: mean free path for hadronic inelastic interaction
- [ ] λ_I ≫ X₀ always — this is why HCAL is huge and sits behind ECAL
- [ ] Values: λ_I(Fe) ≈ 17 cm, λ_I(Pb) ≈ 17.6 cm, λ_I(Cu) ≈ 15 cm
- [ ] Scaling: λ_I ≈ 35 A^{1/3} g/cm²

**Read**: PDG Ch. 34 Table 34.5

### 1.9 Muon energy loss at high energy

- [x] Muons are MIPs up to ~100 GeV; radiative losses (brem, pair, photonuclear) dominate above ~1 TeV
- [x] Critical energy for muons in rock/Fe: ~several hundred GeV
- [ ] Catastrophic energy loss events — visible in calorimeters at TeV

**Read**: PDG Ch. 34 §34.6

### 1.10 Neutron detection
[[Neutrons]]

- [x] Detection of neutrons.
- [x] Concept of moderation.
- [x] Slow neutrons, absortion and fission.

---

## 2. Calorimetry 🔴 (entire section is priority)

### 2.1 EM showers 🟡

- [ ] Heitler model: particles double every X₀·ln2; shower stops when E_particle = Ec
- [ ] Shower maximum: t_max ≈ ln(E₀/Ec)/ln 2 (in units of X₀)
- [ ] Number at max: N_max = E₀/Ec
- [ ] Longitudinal containment: 95% in ~20 X₀ at 100 GeV; 99% in ~25 X₀
- [ ] Lateral containment: 90% in 1 R_M, 95% in 2 R_M
- [ ] Why t_max grows only logarithmically with E

**Read**: PDG Ch. 35 "Particle Detectors at Accelerators" §35.9; Wigmans Ch. 2

### 2.2 Hadronic showers 🔴🔴🔴

- [ ] Two components: EM (from π⁰ → γγ) and hadronic (charged hadrons, nuclear breakup)
- [ ] **Invisible energy (~30%)**: nuclear binding energy, neutrinos, slow neutrons, muons
- [ ] **π⁰ fraction = 1/3 per generation** — from isospin symmetry (equal π⁺, π⁻, π⁰ production)
- [ ] f_em(E) ≈ 1 − (E/E₀)^{m−1} — EM fraction grows with energy
- [ ] Event-by-event fluctuations in f_em → dominant source of resolution degradation
- [ ] Hadronic showers are wider (use R_M for EM, λ_I for lateral hadronic) and deeper than EM
- [ ] Why hadronic resolution (50–100%/√E) is much worse than EM (3–10%/√E)

**Read**: Wigmans "Calorimetry" Ch. 5; PDG §35.9.2

### 2.3 The e/h ratio and compensation 🔴🔴🔴

- [ ] e = calorimeter response per GeV of EM energy; h = response per GeV of hadronic energy
- [ ] Why e/h ≠ 1: invisible energy suppresses h
- [ ] Formula: π/e = f_em + (1−f_em)·(h/e) — non-linearity if e/h ≠ 1
- [ ] If e/h > 1: response grows with energy (more EM at high E → more response)
- [ ] If e/h = 1: **compensating** — f_em fluctuations don't matter → best resolution
- [ ] **How to achieve compensation**:
    - [ ] Depleted uranium absorber: fission neutrons boost hadronic signal (ZEUS)
    - [ ] Optimize sampling fraction and H-content of active medium
    - [ ] Software compensation: weight cells by local energy density (ATLAS LCW, CALICE)
- [ ] Know e/h values: ZEUS ≈ 1.00, ATLAS Tile ≈ 1.36, CMS HCAL ≈ 1.4

**Read**: Wigmans "Calorimetry" Ch. 5–6; Wigmans NIM A 587 (2008) 25

### 2.4 Pion energy reconstruction — the full picture 🔴🔴🔴

- [ ] **Method 1: Hardware compensation** (ZEUS depleted-U + scintillator)
- [ ] **Method 2: Software compensation** (ATLAS LCW, CALICE cell weighting)
- [ ] **Method 3: Particle flow** (CMS PF — replace charged hadron HCAL energy with tracker momentum)
- [ ] **Method 4: Dual readout** (DREAM/RD52 — Cherenkov vs scintillation fibers measure f_em event-by-event)
- [ ] Why CMS HCAL is essentially unusable without PF (e/h ≈ 1.4, combined with PbWO₄ ECAL e/h > 2)
- [ ] Jet energy calibration: γ+jet balance, Z+jet, dijet balance

**Read**: Wigmans Ch. 5–6; CMS PF paper JINST 12 (2017) P10003; ATLAS LCW note

### 2.5 Sampling vs homogeneous calorimeters

- [ ] Homogeneous: all energy in active medium (crystals, lead glass, LXe). Best resolution.
- [ ] Sampling: alternating absorber + active layers. Cheaper, more compact, worse stochastic term.
- [ ] Resolution parametrization: σ/E = a/√E ⊕ b/E ⊕ c (stochastic ⊕ noise ⊕ constant)

### 2.6 Specific calorimeters to know 🟡

- [ ] **CMS ECAL**: PbWO₄ crystals, homogeneous, 25.8 X₀, σ/E = 2.8%/√E ⊕ 0.3%
- [ ] **ATLAS LAr ECAL**: Pb-LAr accordion sampling, ~10%/√E, no φ cracks, 3 longitudinal segments
- [ ] **CMS HCAL**: brass + scintillator tiles + WLS fiber, σ/E ~ 100%/√E, non-compensating
- [ ] **ATLAS Tile HCAL**: steel + scintillator, ~50%/√E
- [ ] **ZEUS**: depleted-U + scintillator, compensating, 35%/√E for hadrons
- [ ] **CMS HGCAL** (Phase-2): Si-W + scint-SiPM, high granularity for PF at HL-LHC
- [ ] **Lead glass**: Cherenkov-only (not scintillation!) — know this distinction
- [ ] Crystal zoo: NaI(Tl), CsI(Tl), BGO, PbWO₄, LYSO, LaBr₃ — light yield, decay time, X₀

**Read**: PDG §35.9; CMS/ATLAS detector papers (JINST)

### 2.7 When is an HCAL needed? 🔴

- [ ] Jets (quarks/gluons hadronize)
- [ ] Neutral hadrons: n, K_L — invisible to tracker, punch through ECAL
- [ ] Missing transverse energy (MET) — hermeticity requires HCAL
- [ ] Hadronic τ decays
- [ ] When is it NOT needed: pure photon/electron spectroscopy, neutrino detectors

---

## 3. Tracking Detectors

### 3.1 Gaseous detector fundamentals 🟡

- [ ] Ionization in gas: W-value (~30 eV/ion pair); ~100 ion pairs/cm for MIP in Ar
- [ ] Drift velocity: ~5 cm/μs in typical gas mixtures; dependence on E-field
- [ ] Townsend coefficient α: gain G = exp(αd); proportional regime vs Geiger
- [ ] Quenching: why polyatomic gases (isobutane, CO₂) are needed to absorb UV photons

### 3.2 Detector types 🟡

- [ ] **Ionization chamber**: no gain, just collection
- [ ] **Proportional counter**: gain ~10⁴, energy information preserved
- [ ] **Geiger-Müller**: saturated discharge, counting only
- [ ] **MWPC** (Charpak 1968): plane of anode wires, σ ~ 1 mm, limited rate
- [ ] **Drift chamber**: drift time → position, σ ~ 100 μm, v_drift ~ 5 cm/μs
- [ ] **TPC**: 3D tracking (xy from endplate, z from drift time) + dE/dx PID
    - [ ] ALICE TPC: 88 m³, GEM readout (Run 3), Ne-CO₂-N₂
    - [ ] Ion backflow problem and how GEMs solve it
- [ ] **GEM**: 50-μm Kapton with holes, gain ~100 per stage, cascade 3 = 10⁵
- [ ] **Micromegas**: 50-μm amplification gap, gain 10⁴–10⁵, high rate capability
- [ ] **CSC**: cathode strip chamber, centroid interpolation, σ ~ 50 μm

### 3.3 Gas choices and "magic gas"

- [ ] Ar + isobutane + Freon (classic magic gas — obsolete due to Freon)
- [ ] Modern: Ar/CO₂, Ar/CO₂/CF₄
- [ ] Gas aging: polymer deposits on wires from hydrocarbon decomposition

### 3.4 Silicon detectors 🟡

- [ ] How a silicon detector works: reverse-biased p-n junction, e-h pairs from ionization
- [ ] MIP in 300 μm Si: ~24,000 e-h pairs (80 pairs/μm)
- [ ] **Strips**: 50–80 μm pitch, σ ~ 7–14 μm
- [ ] **Pixels**: 25×100 μm² (ATLAS IBL), 100×150 μm² (CMS Phase-1)
- [ ] **MAPS**: monolithic (ALPIDE in ALICE ITS2), combine sensor + readout
- [ ] **3D silicon**: columnar electrodes, short collection distance, radiation hard
- [ ] **n-in-p**: junction stays functional after type inversion; HL-LHC baseline
- [ ] Advantage over drift chamber: better resolution, faster, compact
- [ ] Disadvantage: cost, radiation damage, material budget

### 3.5 Silicon radiation damage 🟡

- [ ] NIEL (non-ionizing energy loss): bulk displacement damage
- [ ] Effects: increased leakage current, type inversion, charge trapping
- [ ] HL-LHC inner pixel: ~2×10¹⁶ n_eq/cm² — requires full replacement
- [ ] Mitigations: cooling to −20°C, n-in-p, 3D, thin sensors, increased bias

**Read**: PDG §35.7 (gas detectors), §35.3 (silicon); your study guide §3.3

---

## 4. Magnetic Spectrometers & Momentum Measurement 🔴

### 4.1 Basic relations 🔴

- [ ] p_T [GeV/c] = 0.3 · B [T] · ρ [m] (radius of curvature)
- [ ] Sagitta: s = 0.3 · B · L² / (8 p_T) — be able to compute this quickly
- [ ] Compute sagitta for 100-GeV muon in CMS (3.8 T, L~1.1 m tracking radius)

### 4.2 Momentum resolution 🔴

- [ ] σ_pT/pT = a·pT ⊕ b
- [ ] **a·pT term** (high-p limit): from spatial resolution σ_x of detector hits
- [ ] **b term** (low-p limit): from multiple scattering — INDEPENDENT of momentum
- [ ] Gluckstern formula for both terms
- [ ] Know typical numbers: CMS tracker ~0.5%·pT ⊕ 1%; ATLAS ID ~0.05%·pT ⊕ 1%

### 4.3 Solenoid vs toroid 🟡

- [ ] **Solenoid (CMS)**: B parallel to beam, bends tracks in rφ, 3.8 T, compact
- [ ] **Toroid (ATLAS muon)**: B azimuthal, bends in η, air-core, standalone muon measurement
- [ ] Why ATLAS uses toroid for muons: independent of inner detector, no calorimeter material degradation
- [ ] **Dipole (LHCb)**: bends in horizontal plane, 4 T·m, forward geometry

### 4.4 When magnetic fields ARE relevant 🔴

- [ ] Momentum measurement of charged particles
- [ ] Charge-sign determination (matter vs antimatter)
- [ ] Sweeping low-p background

### 4.5 When magnetic fields are NOT relevant 🔴

- [ ] Calorimetry (measuring energy, not momentum)
- [ ] Neutral particles (photons, neutrons, neutrinos, K_L)
- [ ] Large neutrino detectors (Super-K, DUNE) — impractical or would distort drift
- [ ] PMT-based detectors (B-field kills PMT gain — need μ-metal shielding)
- [ ] Bolometer/DM experiments

**Read**: PDG §35.5; Grupen Ch. 8; your study guide §3.2, §3.4

---

## 5. Particle Identification (PID)

### 5.1 dE/dx

- [ ] Bethe-Bloch gives particle-dependent dE/dx at given p → PID
- [ ] TPC truncated mean, ~5% resolution → π/K to ~1 GeV/c; relativistic rise extends to ~50 GeV/c

### 5.2 Time-of-flight (TOF) 🟡

- [ ] β from flight time over known path length
- [ ] σ_t ~ 50–100 ps (MRPC); velocity resolution σ_β/β = σ_t·c/L
- [ ] ALICE TOF: σ_t = 56 ps, π/K separation up to ~2.5 GeV/c

### 5.3 Cherenkov detectors for PID 🟡

- [ ] **Threshold**: yes/no above β threshold
- [ ] **RICH**: image Cherenkov ring, measure θ_C → β → mass with tracker p
    - [ ] LHCb RICH1 (C₄F₁₀, 2–60 GeV/c) and RICH2 (CF₄, 15–100 GeV/c)
- [ ] **DIRC**: total internal reflection in quartz bars (BaBar, Belle II TOP)
- [ ] **Aerogel**: tunable n = 1.01–1.10

### 5.4 Transition radiation detectors

- [ ] e/π separation at high γ (>1000); see §1.7

### 5.5 E/p for electrons

- [ ] Electron: deposits all energy in ECAL → E/p ≈ 1
- [ ] Hadron: deposits MIP energy in ECAL → E/p ≪ 1

### 5.6 Muon identification

- [ ] Only muons (and neutrinos) penetrate ~10 λ_I of calorimeter + iron
- [ ] Match track in muon chambers to inner track

### 5.7 B-tagging 🟡

- [ ] B hadron cτ ~ 450 μm → displaced secondary vertex 1–3 mm from PV
- [ ] Impact parameter significance, vertex mass, soft lepton tag
- [ ] Efficiency ~70–80%, light-jet mistag ~1%

### 5.8 τ identification

- [ ] 1-prong or 3-prong, narrow jet cone, displaced vertex (cτ = 87 μm)

**Read**: PDG §35.6 (PID); your study guide §3.3

---

## 6. Photodetectors 🟡

- [ ] **PMT**: photocathode + dynode chain (8–14 stages), gain ~10⁶, QE 20–30% (bialkali), B-field sensitive
- [ ] **SiPM / MPPC**: array of Geiger-mode APDs, gain ~10⁶, B-field insensitive, dark counts, crosstalk
- [ ] **APD**: linear gain ~50–100, used in CMS ECAL barrel
- [ ] **VPT**: vacuum phototriode, single dynode, B-tolerant, CMS ECAL endcap
- [ ] **MCP-PMT**: fast timing (~25 ps), used in Cherenkov/TOF
- [ ] **LAPPD**: large-area MCP, σ_t ~ 50 ps
- [ ] Photocathode types: bialkali (blue), multi-alkali (extended red), GaAs(P) (high QE)
- [ ] Wavelength matching: scintillator emission spectrum → photodetector sensitivity

**Read**: PDG §35.4; your study guide §3.3.7

---

## 7. Scintillators

### 7.1 Organic (plastic / liquid)

- [ ] Molecular π* → π transitions; fast (ns); ~10⁴ photons/MeV
- [ ] Plastic: PVT or polystyrene + primary fluor (p-terphenyl) + WLS (POPOP)
- [ ] Liquid: LAB or pseudocumene + PPO + bis-MSB
    - [ ] Used in: JUNO, KamLAND, Borexino, Daya Bay
    - [ ] Gd-loading for IBD neutron capture (Daya Bay)
- [ ] Wavelength shifter chain: solvent UV (~280 nm) → PPO (360 nm) → POPOP/bis-MSB (420 nm) → PMT

### 7.2 Inorganic (crystals)

- [ ] NaI(Tl): 38k γ/MeV, 250 ns, γ spectroscopy standard
- [ ] CsI(Tl): 54k γ/MeV, 1000 ns, Belle/BaBar
- [ ] BGO: 8k γ/MeV, 300 ns, L3
- [ ] PbWO₄: 100 γ/MeV, 10 ns, CMS ECAL — very low light yield but very fast and dense
- [ ] LYSO: 30k γ/MeV, 40 ns, CMS MTD, MEG-II
- [ ] LaBr₃(Ce): 63k γ/MeV, 16 ns, best resolution γ-spectroscopy

### 7.3 Cherenkov vs scintillation: when to use what 🟡

- [ ] Cherenkov: directional, threshold-based, few photons → neutrino direction, PID
- [ ] Scintillation: isotropic, no threshold, many photons → energy resolution, low-energy
- [ ] Hybrid (WbLS): combines both → THEIA concept

**Read**: PDG §35.4; Leo Ch. 7; your study guide §3.3.3, §3.3.14

---

## 8. Neutron Detection

- [ ] ³He proportional counter: n + ³He → p + ³H, Q = 0.764 MeV, σ_th = 5330 b
- [ ] ¹⁰B reactions: n + ¹⁰B → α + ⁷Li, Q = 2.78 MeV, σ_th = 3840 b (BF₃ tubes, boron-lined)
- [ ] ⁶Li glass: n + ⁶Li → α + ³H, Q = 4.78 MeV
- [ ] Liquid scintillator with PSD: recoil proton (slow) vs Compton electron (fast)
- [ ] ³He shortage: byproduct of tritium decay from weapons program; supply dwindling since ~2008

**Read**: Knoll Ch. 14; your study guide §3.3.5

---

## 9. Neutrino Detectors 🟡

### 9.1 Detection channels

- [ ] CC (charged current): flavor-tagged, ν_l + N → l + X
- [ ] NC (neutral current): flavor-blind
- [ ] ES (elastic scatter): ν + e → ν + e; ~6× enhancement for ν_e
- [ ] IBD (inverse beta decay): ν̄_e + p → e⁺ + n; threshold 1.806 MeV; prompt + delayed signature

### 9.2 Detector types

- [ ] **Water Cherenkov**: Super-K (50 kt), Hyper-K (187 kt fiducial); ring imaging, μ/e separation
- [ ] **Heavy water**: SNO (1 kt D₂O); CC + NC + ES → proved flavor change
- [ ] **Liquid scintillator**: KamLAND, JUNO (20 kt), Borexino, Daya Bay; IBD, low-E solar
- [ ] **LAr TPC**: MicroBooNE, ICARUS, DUNE (4×10 kt); mm-scale imaging, e/γ separation
- [ ] **Ice Cherenkov**: IceCube (1 km³); astrophysical ν up to PeV

### 9.3 Key experiments and what they measure

- [ ] Daya Bay / RENO / Double Chooz: θ₁₃
- [ ] T2K / NOvA: ν_μ → ν_e appearance, CP violation hints
- [ ] DUNE: mass ordering, δ_CP, proton decay, supernova
- [ ] JUNO: mass ordering via reactor ν̄_e oscillation
- [ ] KATRIN / Project 8: direct m_ν measurement from tritium β endpoint

**Read**: PDG Ch. 14 (neutrino mixing); your study guide §3.3; DUNE TDR overview

---

## 10. Dark Matter Detectors 🟡

- [ ] **LXe TPCs** (XENONnT, LZ, PandaX-4T): S1 (scintillation) + S2 (ionization); S2/S1 for ER/NR discrimination
- [ ] **LAr** (DarkSide): pulse-shape discrimination; ³⁹Ar background → underground Ar
- [ ] **Cryogenic bolometers** (CRESST, SuperCDMS, EDELWEISS): phonon + ionization/scintillation; sub-keV
- [ ] **Bubble chambers** (PICO): superheated fluid; NR nucleates, ER does not; excellent ER rejection
- [ ] **NaI(Tl)** (DAMA/COSINE/ANAIS): annual modulation; DAMA controversy
- [ ] **Directional** (DRIFT, CYGNUS): low-pressure gas TPC; diurnal modulation
- [ ] **Sub-GeV / light DM**: SENSEI, DAMIC (skipper-CCDs), SuperCDMS HV
- [ ] **Axion detectors**: ADMX (tunable cavity + magnet), HAYSTAC, ABRACADABRA

**Read**: Your study guide §3.3.13; PDG Ch. 27 (DM review)

---

## 11. Specific Experiment Geometries 🟡

### Know the layer structure (inside-out) for each:

- [ ] **CMS**: pixel → strip tracker → PbWO₄ ECAL → brass HCAL → 3.8T solenoid → iron yoke + muon chambers
- [ ] **ATLAS**: pixel → SCT → TRT → LAr ECAL → Tile HCAL → 2T solenoid (inner) + toroid + muon (MDT/CSC/RPC/TGC)
- [ ] **LHCb**: VELO → RICH1 → UT → dipole → SciFi → RICH2 → ECAL → HCAL → muon; forward 2 < η < 5
- [ ] **ALICE**: ITS2 (MAPS) → TPC → TRD → TOF → EMCAL/PHOS; low B = 0.5 T, optimized for HI multiplicity
- [ ] **BaBar / Belle II**: SVD + CDC + DIRC/TOP + ECAL (CsI) + IFR/KLM; asymmetric e⁺e⁻
- [ ] **AMS-02**: on ISS; Si tracker + TRD + TOF + RICH + ECAL; permanent magnet
- [ ] **Super-K**: 50 kt cylindrical water tank, 11146 inward PMTs, outer veto layer
- [ ] **IceCube**: 86 strings × 60 DOMs in 1 km³ Antarctic ice
- [ ] **DUNE far detector**: 4 × 17 kt LAr modules; single-phase + vertical-drift

### Why each design choice was made

- [ ] Why CMS has a solenoid and ATLAS has a toroid for muons
- [ ] Why LHCb is forward (bb̄ boosted forward at LHC)
- [ ] Why ALICE needs low B-field and huge TPC (high multiplicity HI tracking)
- [ ] Why LHCb runs at lower luminosity (pile-up control for vertexing)

**Read**: ATLAS/CMS detector papers (JINST 3 S08003/S08004); your study guide §3.4

---

## 12. Accelerator Physics — Basics

### 12.1 Linacs

- [ ] RF cavity acceleration, drift tubes
- [ ] Gradient: ~20–35 MV/m (SRF), ~1 MV/m (normal Cu CW)

### 12.2 Cyclotrons

- [ ] Constant B, fixed frequency: f = qB/(2πm); limited by relativistic mass increase
- [ ] Synchrocyclotron: varying RF frequency → higher energy, pulsed
- [ ] Isochronous cyclotron: B(r) increases with r to compensate γ

### 12.3 Synchrotrons 🟡

- [ ] Dipoles (bend) + quadrupoles (focus) + sextupoles (chromaticity correction)
- [ ] Strong focusing (FODO lattice, Courant-Livingston-Snyder)
- [ ] Betatron oscillations, tune Q, resonance avoidance
- [ ] Twiss parameters β(s), emittance ε

### 12.4 Synchrotron radiation 🟡

- [ ] Energy loss per turn: ΔE ∝ γ⁴/ρ ∝ E⁴/(m⁴ρ)
- [ ] For electrons: ΔE [MeV] = 0.0885 · E⁴[GeV] / ρ[m]
- [ ] LEP at 100 GeV: ~3 GeV/turn — practical limit for circular e⁺e⁻
- [ ] Proton vs electron: factor (m_p/m_e)⁴ ≈ 10¹³ — why hadron colliders go higher in energy
- [ ] Positive side: synchrotron radiation provides beam cooling in e⁺e⁻ rings

**Read**: PDG §35.11 (accelerators); Wiedemann or Edwards-Syphers textbook (selected chapters)

---

## 13. Colliders — Specific Machines

### 13.1 LHC parameters 🟡

- [ ] pp at √s = 13.6 TeV (Run 3); 27-km ring
- [ ] 8.33 T NbTi dipoles at 1.9 K superfluid He
- [ ] 2808 bunches, 25 ns spacing, ~10¹¹ protons/bunch
- [ ] L_design = 10³⁴ cm⁻² s⁻¹; achieved >2×10³⁴
- [ ] β* = 30 cm at IP1/5; crossing angle ~150 μrad
- [ ] Why 14 TeV → only probes ~1 TeV BSM (parton x distribution argument)

### 13.2 Historical machines

- [ ] Tevatron: pp̄ at 1.96 TeV, top quark discovery
- [ ] HERA: ep at √s ~ 300 GeV, proton structure
- [ ] LEP: e⁺e⁻ up to 209 GeV, precision EW
- [ ] RHIC: pp (polarized) + HI

### 13.3 Future colliders

- [ ] **HL-LHC**: L = 5–7×10³⁴, μ~140–200 pile-up, Nb₃Sn quadrupoles
- [ ] **FCC-ee**: 91-km tunnel, Z/W/H/tt factory
- [ ] **FCC-hh**: 100 TeV pp in same tunnel, 16 T dipoles
- [ ] **ILC**: 250 GeV linear e⁺e⁻, SRF
- [ ] **Muon collider**: 10 TeV goal, ionization cooling (MICE demonstrated it)
- [ ] **EIC**: 18×275 GeV ep at BNL, ePIC detector, ~2032

### 13.4 pp vs pp̄

- [ ] pp̄: direct qq̄ annihilation (cleaner for EW), but antiproton production is hard
- [ ] pp: higher luminosity, but qq̄ requires sea antiquarks

**Read**: Your study guide §3.4; PDG §35.11

---

## 14. Luminosity 🟡

- [ ] **Formula**: L = f · n_b · N₁N₂ / (4π σ_x σ_y)
- [ ] Understand every term; be able to plug in LHC numbers and get 10³⁴
- [ ] **Van der Meer scan**: displace beams, measure rate vs offset → absolute L calibration
- [ ] **Bhabha scattering**: used at e⁺e⁻ colliders (well-known QED cross section)
- [ ] **Pile-up**: μ = L · σ_inel / (f · n_b); LHC μ ~ 30–60; HL-LHC μ ~ 140–200
- [ ] **Luminosity leveling**: dynamic β* adjustment to keep L constant during fill
- [ ] **Integrated luminosity**: ∫L dt in fb⁻¹; LHC Run 2: ~140 fb⁻¹/experiment

**Read**: Your study guide §3.4; PDG §35.11

---

## 15. Beam Cooling & Manipulation

- [ ] **Stochastic cooling**: pickup → kicker correction (Van der Meer, Nobel 1984)
- [ ] **Electron cooling**: cold co-moving e⁻ beam absorbs ion transverse momentum
- [ ] **Ionization cooling** (muons): energy loss in absorber + RF re-acceleration; MICE demonstration
- [ ] **Synchrotron radiation damping**: natural in e⁺e⁻ rings
- [ ] **Siberian snakes**: preserve beam polarization through depolarizing resonances (RHIC, EIC)
- [ ] **ECR ion sources**: microwave heating produces high-charge-state ions (FRIB, GANIL)
- [ ] **Compton / Møller polarimeters**: measure beam polarization

**Read**: Wiedemann Ch. 11 (cooling); PDG §35.11

---

## 16. RF & Beam Hardware

- [ ] Normal-conducting vs **superconducting RF** (SRF): Nb at 2 K, Q ~ 10¹⁰, 35 MV/m
- [ ] **LHC magnets**: NbTi at 1.9 K → 8.33 T; HL-LHC: Nb₃Sn → 11–12 T
- [ ] **HTS** (REBCO, Bi-2212): future FCC-hh/muon collider; 16+ T possible
- [ ] Beam position monitors (BPMs), beam loss monitors (BLMs)

**Read**: PDG §35.11; Padamsee "RF Superconductivity" (selected sections)

---

## 17. Trigger & DAQ 🟡

- [ ] **CMS/ATLAS two-level trigger**: L1 (hardware, 100 kHz) → HLT (software, ~1 kHz)
- [ ] What L1 uses: calorimeter towers, muon stubs, sums (HT, MET)
- [ ] **HL-LHC upgrades**: L1 → 750 kHz/1 MHz, track trigger at L1
- [ ] **LHCb Run 3**: fully software trigger, no L0, real-time reconstruction at 30 MHz
- [ ] Pile-up handling: vertex association, PUPPI (CMS), jet-vertex-tagger (ATLAS)
- [ ] Data rates: ~1 PB/s raw → ~1–10 GB/s to storage

**Read**: CMS/ATLAS trigger TDRs (overview sections); your study guide

---

## 18. Experimental Realities 🟡

- [ ] Missing E_T: what fakes it (dead cells, mismeasured jets, cosmics, punch-through)
- [ ] Pile-up: in-time (same bunch crossing) vs out-of-time; ghost hits
- [ ] B-tagging via displaced vertices (see §5.7)
- [ ] Kinematic fitting (mass constraints, energy-momentum conservation)
- [ ] Random coincidence rates: R_accidental = 2τ · R₁ · R₂

---

## 20. Frontier / Special Topics ⚪

- [ ] **Picosecond timing**: LGAD detectors (30–50 ps), CMS MTD, ATLAS HGTD; 4D tracking
- [ ] **High-granularity calorimeters**: CMS HGCAL (Si-W), CALICE AHCAL
- [ ] **Dual-readout calorimetry**: DREAM/RD52, FCC-ee concepts
- [ ] **Particle flow**: principle and why it needs high granularity
- [ ] **Quantum sensing**: NV centers, atom interferometry (MAGIS-100), squeezed states (HAYSTAC)
- [ ] **Machine learning in detectors**: real-time track reconstruction, jet tagging, anomaly detection

---

## Reading List — Primary Sources

### Must-read (PDG reviews — free online):

1. PDG Ch. 34: "Passage of Particles Through Matter" — interactions, MCS, Cherenkov, TR
2. PDG Ch. 35: "Particle Detectors at Accelerators" — all detector types, calorimetry, accelerators

### Textbooks (pick sections relevant to your gaps):

3. **Grupen & Shwartz**, "Particle Detectors" — comprehensive, good conceptual explanations
4. **Leo**, "Techniques for Nuclear and Particle Physics Experiments" — classic, good on gas detectors
5. **Wigmans**, "Calorimetry: Energy Measurement in Particle Physics" — **essential for your HCAL weakness**
6. **Knoll**, "Radiation Detection and Measurement" — neutron detection, scintillators, photodetectors

### Key papers (skim for conceptual understanding):

7. Gluckstern, NIM 24 (1963) 381 — momentum resolution formula
8. CMS Particle Flow: JINST 12 (2017) P10003
9. ATLAS/CMS detector papers: JINST 3 (2008) S08003 / S08004

---

## Suggested 7-Day Schedule

|Day|Focus|Sections|
|---|---|---|
|**1**|Interactions + MCS (your #1 weakness)|§1 entire, especially §1.5|
|**2**|Calorimetry deep dive (your #1 weakness)|§2 entire, especially §2.2–2.4, 2.7|
|**3**|Tracking + Magnets + Momentum (your weakness)|§3, §4 entire|
|**4**|PID + Photodetectors + Scintillators + Neutrons|§5, §6, §7, §8|
|**5**|Neutrino detectors + DM + Experiment geometries|§9, §10, §11|
|**6**|Accelerator physics + Luminosity + Trigger/DAQ|§12–§18|
|**7**|Applications + Frontier + MOCK ORAL (have someone quiz you)|§19, §20, then practice|