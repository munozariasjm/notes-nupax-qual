## Inorganic crystal scintillators (homogeneous EM calorimeters)

| Material | $X_0$ (cm) | $R_M$ (cm) | Light yield (rel. to NaI) | Decay (ns) |
|---|---|---|---|---|
| NaI(Tl) | 2.59 | 4.13 | 100 | 245 |
| CsI(Tl) | 1.86 | 3.57 | 165 | 1220 |
| CsI (pure) | 1.86 | 3.57 | 4-6 | 16 |
| BGO ($\text{Bi}_4\text{Ge}_3\text{O}_{12}$) | 1.12 | 2.23 | 21 | 300 |
| PbWO$_4$ (PWO) | 0.89 | 2.00 | 1.3 | 10 |
| LSO/LYSO | 1.14 | 2.07 | 75 | 40 |
| BaF$_2$ | 2.03 | 3.10 | 36 (slow), 4 (fast) | 630 / 0.6 |

**CMS uses PbWO$_4$**: compact small $X_0$, fast, radiation hard. Trade-off: low light yield requires APDs (barrel) or VPTs (endcap). $\sigma_E/E \approx 3\%/\sqrt E \oplus 0.5\%$.

**ATLAS uses Pb/LAr ECAL** (sampling) with accordion geometry.

## Hadronic calorimeter materials (sampling)
- Iron + scintillator tiles (CMS HCAL): cheap, sufficient for $\sigma_E/E \sim 50$-$100\%/\sqrt E$.
- Brass + scintillator (CMS HCAL endcap).
- Depleted uranium + scintillator (ZEUS): compensating ($e/h \approx 1$).
- Steel + LAr (ATLAS HCAL endcap).

## Gas detector choices

| Gas | Role | Notes |
|---|---|---|
| Ar | Primary (cheap, high $Z$) | Standard ionization gas |
| Xe | Primary (high $Z$, high yield) | High-rate or X-ray detection |
| He | Primary (low $Z$, low MS) | When MS must be minimized |
| CO$_2$ | Quench, non-flammable | Replacing isobutane |
| CF$_4$ | Quench, fast drift | High rate, fast tracking |
| Isobutane | Quench, polyatomic | Excellent quenching, flammable |
| SF$_6$ | Electronegative | DM TPCs (negative ion drift) |

**Magic gas**: Ar/CH$_4$/freon (90/9/1). Self-quenching, very wide proportional region, gain $\sim 10^6$.

## Solid-state tracker zoo
- **Silicon strip**: $n$- or $p$-type, $\sim 50$-$100\,\mu$m pitch. Resolution $\sim 10$-$20\,\mu$m.
- **Silicon pixel**: 2D array ($50$-$150\,\mu$m). Used near IP.
- **LGAD**: internal gain layer ($\sim 20\times$), excellent timing ($\sim 30$ ps). Used in ATLAS HGTD, CMS MTD.
- **MAPS**: CMOS with on-chip readout. Thin ($\sim 50\,\mu$m), low power. ALICE ITS, Mu3e.
- **Nuclear emulsion**: photographic film; records tracks at $\mu$m. DONUT ($\nu_\tau$ discovery), OPERA.
