Today the title of my talk is going be on the experiment KOTO I and II The outlook of the talk is going to be the following:

1. Physics and Motivation
2. Challenges and Detector
3. Upgrade and Outlook
Three key messages for each one of them
## 1. Physics and Motivation

There are several ways of looking for new physics BSM, one can look for resonances using high energy colliders, or alternatively one can also use precision measurements on rare decays to look for differences between the SM and the experimental value.

In the SM, the rare kaon decays are very suppressed and open a very particular opportunity for precision measurements for several reasons.

One of this golden modes for kaon decays is k->$\pi \nu \bar \nu$ which occurs via a FCNC in penguin and loop levels:

![[Pasted image 20260426225623.png]]

These diagrams are very suppressed as they are both CP violating and GIM suppressed. However, we don't have any strong argument to believe a contribution from NP has to follow the same suppression, and hence these diagrams are very sensitive to possible interactions with elements from models like axion-like fields, dark photons, or lepto-quarks.

So to recap there are three main reasons why measuring this diagram is well motivated:

1. The process is very clean in the SM... This is because there aren't any long range correlations adding to the diagram, so the branching ratio is $3 \times 10^{-11}$ with only ~10% total uncertainty from the SM (dominated by $V_{cb}$ in the CKM matrix, while the intrinsic non-parametric theory error is only ~1.5%, extracted from $K_{\ell3}$ data via a single hadronic form factor).
2. It can access physics in many BSM models that directly affect it, and this is the only direct probe of CP violation in the $s \to d$ sector — it measures $|\text{Im}(V^*_{ts}V_{td})|^2$ directly, i.e. the Jarlskog invariant. ***
3. Finally, this diagram is connected with the $K^+\to \pi^+\nu \bar \nu$ process which was studied (and observed within agreement with the SM at NA62), the relation is the Grossman-Nir bound, which is model independent and gives: $$\text{BR}(K_L\to\pi^0 \nu \bar \nu) \leq 4.3 \times \text{BR}(K^+\to \pi^+\nu \bar \nu)$$ So as this combination of factors make $K_L\to\pi^0 \nu \bar \nu$ a very interesting testbed for new physics up to O(100 TeV).

### Detector (Koto1) and Challenges

So the KOTO I deals with an extremely hard task... to correctly identify events, we have three main challenges:

- They are dealing with a neutral beam, which they don't have fully characterized yet.
- Two missing neutrinos plus no parent tag means our only kinematic constraint is the $\pi^0$ mass hypothesis.
- The $K_L$ has many other dominant decays that share very similar characteristics to this one, for example:
    - $K\to \gamma \gamma$
    - $K\to 3\pi^0 \to 6\gamma$
    - KL → 2π⁰
    - KL → π±e∓ν

To suppress them, it is necessary to have an hermetic detector fully of VETO trackers. Additionally, to impose the right kinematic cuts on the detection position, as we will explore in a second after I show you the detector Layout:

![[Pasted image 20260427000326.png|589]]

- **The proton source (neutral pencil beam).** 30 GeV protons (slow release) to a 6 cm gold target at 80 kW. The beam is extracted at 16° from the primary beam direction: neutron production is very forward-peaked so by going off-axis we get a much cleaner beam (n/K_L ~ 45 at 0°, ~ 6 at 16°) at the cost of ~3–5× lower K_L flux and a softer K_L spectrum (peak ~1.4 GeV/c). So this creates $4 \times 10^7$ K_L, where a spill is 2 seconds every 5.2-second cycle.
    
- **Photon absorber.** A 7-cm thick lead block placed ~4 m downstream of the target. Its job is to stop the huge flux of photons from $\pi^0$ produced at the target, which would otherwise overwhelm the detector. The cost is ~40% loss of K_L (inelastic interactions in the Pb).
    
- **Collimator.** A two-stage tungsten/iron collimator (~4 m + ~5 m long) that defines the solid angle of the neutral beam and shapes it to an 8×8 cm² square at the calorimeter face. The second stage is designed so that its inner surface is not visible from the target, to prevent secondary particles from interactions at the absorber from leaking out.
    
- **Hermetic Veto system (calorimeter + reason for this).** The entire decay volume is surrounded by photon-veto counters — the Main Barrel (MB, Pb/scintillator sandwich, ~14 X₀, ~5.5 m long), Inner Barrel (IB, added 2016), Front Barrel (FB), and six Collar Counters (CC01–CC06) at different z positions. The reason for this hermeticity is that the two main $K_L$ backgrounds — $K_L \to 3\pi^0$ and $K_L \to 2\pi^0$ — produce extra photons beyond the two we detect, so we need to veto any additional photon to <10⁻⁵ inefficiency. A single photon-veto failure turns a background into a signal candidate.
- **Explain the upstream charge veto.** The Charged Veto Counter (CV) consists of two layers of 3-mm plastic scintillator strips placed 5 cm and 30 cm upstream of the calorimeter face. It detects any charged particle (e±, π±, μ±) entering the calo, with a per-layer MIP detection inefficiency of ~10⁻⁴. This kills the dominant K_L semileptonic decays ($K_L \to \pi^\pm e^\mp \nu$, BR 40.6%) and $K_L \to \pi^+\pi^-\pi^0$. Since 2020, there is also the BPCV (Beam-Pipe CV), an in-beam scintillator that tags scattered K± inside the neutral beam — the fix to the 2019 K± background problem.
- **Explain the calorimeter.** The calorimeter (CSI) is made of 2716 undoped CsI crystals inherited from the FNAL KTeV experiment, each 50 cm long = 27 X₀. The inner region (1.2×1.2 m²) uses 2.5×2.5 cm² crystals (smaller than the Molière radius $R_M = 3.57$ cm, to preserve cluster-shape discrimination at small photon-photon separations). The outer region out to 1.9 m diameter uses 5×5 cm² crystals. Energy resolution: $\sigma_E/E \approx 0.66, about 2% at 1 GeV. Position resolution: ~5 mm at 1 GeV. Time resolution: <1 ns. The photon energies of interest range from ~100 MeV to a few GeV, with the soft-photon end being the hardest to measure. They use undoped (pure) CsI specifically because it has only a fast scintillation component (τ ≈ 30 ns), avoiding the ~1 μs slow tail of Tl-doped crystals which would cause pile-up at MHz rates, and because the fast pulse enables pulse-shape discrimination between EM showers (photons) and hadronic showers (neutrons).
    
- **Explain how the trigger system works.** The trigger is fully pipelined (dead-time-less front-end) and has three levels. L1 is hardware FPGA-based: it requires total CsI energy > ~650 MeV, center-of-energy (COE, the energy-weighted centroid) displaced > ~165 mm from the beam axis (kills halo-neutron hits on-axis), at least 2 cluster candidates, and no hits above threshold in the barrel vetoes or CV within ±10–20 ns. L2 refines cluster positions and distances, targeting 10 kHz. The high-level trigger on the PC farm applies full kinematic and cluster-shape cuts, bringing the final rate to a few kHz to disk.
- The raw events are first processed by the L1 FPGA trigger which fires on any two-cluster event with large transverse energy and no veto hits, then passed through the L2 and HLT to apply full kinematic cuts and cluster-shape requirements before writing to disk.
    

With these, the idea is to hypothesize the position of the pion happens inside the vertex. so that they can build their kinematic constraint using: $$ m_\pi^2 = 2 E_{\gamma1} E_{\gamma2} \ (1-\cos(\theta)) $$ And since $\theta$ depends on the vertex position, what they do is build an acceptance region that looks like this:

![[Pasted image 20260427001048.png|391]]


To calibrate the flux and estimate the accidentals they use three normalization decay modes — $K_L \to 3\pi^0$, $K_L \to 2\pi^0$, and $K_L \to 2\gamma$ — all with well-measured branching ratios. Reconstructing these in the data and dividing by acceptance × BR × trigger efficiency gives the absolute K_L flux with ~2.7% systematic uncertainty. Accidental veto losses (random detector hits in the trigger window that kill signal events) are calibrated per-run with min-bias data by applying the same veto conditions to random triggers and measuring the rejection rate — typically ~30% accidental loss, which is bookkept separately from the live time.

They blinded and then unblinded the acceptance region, in 2019 they announced they had seen 3 events (when the SM background was about one). That sparked ~50 theory papers in the same year trying to explain what the excess, but after revisions, they realized several missing backgrounds:

- **Halo K_L and halo neutron particles.** $K_L$s scattered off beamline material into the beam halo were not fully accounted for. When a halo $K_L$ decays to $2\gamma$, the vertex is incorrectly reconstructed on the beam axis, pushing the reconstructed $p_T$ to artificially high values — placing it inside the signal box. 
    
- **Factor of uncertainty in the beam flux from K± contamination.** Charged kaons (K±) were being produced inside the neutral beam by interactions of K_L and neutrons in the collimator material. These K± were not swept out by the magnet at high enough momentum, and $K^+ \to \pi^+\pi^0$ decays in the fiducial volume give two photons plus a low-momentum $\pi^+$ that stops upstream of the CV — making it look exactly like signal. This contamination was not in the original background model and caused a significant underestimate of the background.
    
- **Bug on triggers and VETO masking.** A veto-timing parameter had been applied incorrectly to the blinded data, causing over-vetoing of background events in a way that made the signal box look cleaner than it actually was. Essentially, the background estimate was wrong because the veto logic in the simulation didn't match what was actually applied online.
    
- **Neutrons interacting with the calorimeter and producing fake photon clusters.** Halo neutrons hitting the CsI crystals can produce hadronic showers that mimic two-photon clusters — the so-called "hadron cluster" background. The rate and spectrum of these events from the halo neutron flux had a large systematic uncertainty (~20–30%) because it depends on the halo-n/K_L ratio, which is not well-measured and relies on Geant4 simulation.
    

So considering all of that, the experiment can currently achieve $\text{BR}(K_L \to \pi^0 \nu\bar\nu) < 2.2 \times 10^{-9}$ (90% CL, PRL 134 081802, 2025), with a single event sensitivity of $9.33 \times 10^{-10}$ and 0 observed events on 0.252 ± 0.07 expected background. The SM value is at $\sim 3 \times 10^{-11}$.

But of course, that is about two orders of magnitude bigger than the BR from SM, so the upgrade became natural.

## 3. Upgrade and Outlooks

In order to reach the single event sensitivity needed to observe the SM signal ($\sim 3 \times 10^{-11}$) with 5σ significance — which requires SES $\lesssim 10^{-12}$ — KOTO II is proposing several upgrades:

- An improved calorimeter with $27X_0$ depth (50-cm undoped CsI, same technology as KOTO-I) and **3 m diameter** (vs 1.9 m in KOTO-I), needed because the harder $K_L$ spectrum at 5° produces more forward photons with a wider angular distribution. The baseline design reuses existing KOTO crystals in the inner region and adds ~1456 new 5×5 cm² CsI modules for the outer region. A cost-reducing alternative under study is a shashlyk sampling calorimeter (Pb/scintillator, ~26 X₀) for the outer region, which achieves comparable energy resolution (~6%/√E vs ~2%/√E) at a fraction of the cost — though its photon detection inefficiency is worse and needs further study. An optional 5-X₀ pre-shower layer upstream is also being considered to measure photon angles at 1–3° resolution, which would further suppress the halo $K_L \to 2\gamma$ background.
    
- A **second sweeping magnet** at the end of the beamline (2 T over 1.5 m) to reduce the K±/K_L ratio in the neutral beam from $4\times10^{-6}$ to $<10^{-6}$, structurally preventing a repeat of the 2019 K± contamination issue. Combined with better upstream barrel instrumentation — a 20-m-long Barrel Counter (vs 5.5 m in KOTO-I) targeting photon inefficiency of $10^{-5}$ at 100 MeV (compared to $10^{-3}$ in KOTO-I, which is the current bottleneck).
    
- Integrated **500 MHz FPGA-based waveform digitizers** (vs 125 MHz in KOTO-I) feeding an L2 trigger with ML-based cluster classification — using shower shape and pulse shape from the full waveform to discriminate photon clusters from neutron-induced hadron clusters in real time, directly at the trigger level rather than only offline. This is motivated by the fact that hadron-cluster background is the dominant background (~50% of total), and CNN-based offline discrimination already shows neutron suppression factors of $\sim 10^5$ at 70% photon efficiency (Tung et al. 2023).
    
- Better downstream beam-hole photon veto: the baseline retains the **lead-aerogel Cherenkov** design from KOTO-I (25 modules, Pb converter + aerogel radiator + PMT). The alternative under active R&D is **ultra-fast lead tungstate (PWO-UF) crystals** with a scintillation decay constant of only 640 ps (vs the ~600 ps timing resolution of the aerogel design, which currently requires a 6-ns veto window). With PWO-UF the veto window could shrink to 2.5 ns, cutting the accidental veto loss from 19% to 8% — directly improving signal acceptance. The PWO-UF design is being developed jointly with the HIKE SAC (CERN) and CRILIN (muon collider) projects, and has been tested with 100 MeV electrons at Frascati BTF showing ~150 ps time resolution.
    

On the theory and landscape side, two other proposals are targeting the same or complementary measurements. **KLEVER** (HIKE Phase 3 at CERN ECN3, approved late 2024) would use the 400 GeV SPS proton beam, giving a much harder $K_L$ spectrum (~30 GeV photons, easier to veto) and targeting ~60 SM events in 5 years with 20% BR precision. KLEVER is limited by $K_S$ leakage rather than halo neutrons — a completely different systematic, which is exactly why having both experiments is valuable for cross-checking any potential discovery. **HIKE charged-mode** (NA62 successor) targets 5% precision on $\text{BR}(K^+ \to \pi^+\nu\bar\nu)$. Combined with KOTO-II's 25% $K_L$ measurement, the joint constraint on the $s \to d$ Wilson coefficient would be the sharpest we can achieve — and connected to the mild $B^+ \to K^+\nu\bar\nu$ excess seen by Belle II (3.6σ in 2023), which in MFV would predict a 30–50% enhancement of BR($K_L$) right at KOTO-II's discovery sensitivity.

So to summarize: KOTO-I has set a limit ~75× above the SM, established the experimental method, and diagnosed the key backgrounds. KOTO-II closes the remaining factor of ~10³ in sensitivity by going to a 5° beam ($\times 2.6$ in K_L flux, harder spectrum), a 12-m fiducial decay region (vs 2 m), a 3-m calorimeter, and improved photon vetoing — targeting a first 5σ observation of $K_L \to \pi^0\nu\bar\nu$ at the SM rate in the early 2030s with 35 signal events on 40 background.