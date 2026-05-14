## Centrality
Impact parameter $b$: head-on ($b=0$) is most central. Measured experimentally via charged-particle multiplicity (central $\Rightarrow$ more particles) or forward energy (spectators). **Participants** ($N_\text{part}$): nucleons that interact. **Spectators**: nucleons that don't (detected by zero-degree calorimeters, ZDCs). Glauber model computes $N_\text{part}$ and $N_\text{coll}$ given $b$ and the nuclear geometry.

## Rapidity and pseudorapidity
$$
y = \frac{1}{2}\ln\frac{E+p_z}{E-p_z}, \qquad \eta = -\ln\tan\frac{\theta}{2}
$$
$\eta \approx y$ for massless particles. Use $\eta$ because: (1) approximately Lorentz-invariant under boosts, (2) particle production is flat in $\eta$ $\Rightarrow$ uniform detector coverage, (3) $\eta$ is purely geometric.

## QGP observables

### $R_{AA}$ (nuclear modification factor)
$$
R_{AA} = \frac{dN_{AA}/dp_T}{N_\text{coll}\times dN_{pp}/dp_T}
$$
$R_{AA}=1$: no modification. $R_{AA} < 1$ at high $p_T$: **jet quenching** (energy loss in the QGP). $R_{AA} > 1$ at intermediate $p_T$: Cronin enhancement.

### Elliptic flow $v_2$
Non-central collisions create an almond-shaped overlap region. Pressure gradient is larger along the short axis $\Rightarrow$ more particles emitted in-plane. $v_2 = \langle\cos 2\phi\rangle$. Large $v_2 \Rightarrow$ strong collective behavior $\Rightarrow$ early thermalization. The QGP has the lowest $\eta/s \approx 1/(4\pi)$ (near KSS bound) ever measured->closer to a perfect fluid than superfluid helium.

### Ridges
Near-side ($\Delta\phi \approx 0$): extends over wide $\Delta\eta$ (collective flow). Away-side ($\Delta\phi\approx\pi$): broadened, possibly Mach cone.

## Pile-up and luminosity
Mean number of interactions per bunch crossing: $\langle\mu\rangle = L\sigma\Delta t$. Example at LHC: $L = 2.5\times 10^{31}$, $\sigma = 20$ mb, $\Delta t = 4\,\mu$s $\Rightarrow \langle\mu\rangle = 2.0$. $P(0) = e^{-\mu} \approx 14$%.

## LHC beam parameters
- Protons: $\sim 2808$ bunches, $\sim 1.1\times 10^{11}$ p/bunch, 25 ns spacing, $E = 6.5$-$7$ TeV/beam.
- Pb ions: $\sim 600$-$1200$ bunches, $\sim 2\times 10^8$ Pb/bunch, $E = 2.56$ TeV/nucleon.
- Why lower Pb luminosity: fewer ions/bunch (harder to produce/accelerate), space charge, electron stripping. Beam-beam effects scale as $Z^2$.

## Why 14 TeV LHC only probes $\sim 1$ TeV BSM
LHC collides protons, not partons. Partonic c.m. energy: $\hat s = x_1 x_2 \times (14\,\text{TeV})^2$. At accessible $x \sim 0.01$-$0.3$: a 1 TeV resonance needs $x_1 x_2 \approx (1/14)^2 \approx 0.005$ (feasible). A 5 TeV resonance needs $x_1 x_2 \geq 0.13$ (PDFs falling steeply $\Rightarrow$ tiny cross section). Practical reach: $M \lesssim \sqrt{\hat s}/10$ for strongly produced particles.
