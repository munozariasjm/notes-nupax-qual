## Hartree-Fock-Bogoliubov (HFB)
Extends Hartree-Fock to include [[Pairing and BCS|pairing correlations]] self-consistently. Solves for both the density matrix (mean field) and the pair tensor (pair condensate) simultaneously:
$$
\begin{pmatrix}h-\lambda & \Delta \\ -\Delta^* & -(h-\lambda)^*\end{pmatrix}\begin{pmatrix}U \\ V\end{pmatrix} = E\begin{pmatrix}U \\ V\end{pmatrix}
$$
Used with effective interactions: Skyrme (density-dependent contact), Gogny (finite-range), or relativistic mean field (RMF). The current workhorse for medium and heavy nuclei.

**Energy density functional (EDF)**: express $E = \int\mathcal E(\rho, \tau, \vec J, \ldots)d^3r$. Like DFT in electronic structure.

## Random Phase Approximation (RPA)
Small-amplitude oscillations around the HFB ground state. Predicts [[Giant resonances]] (especially GDR, GQR, GTR) and low-lying collective states. **QRPA** includes pairing.

RPA is one step beyond single-particle: it builds a correlated ground state where particle-hole pairs are mixed in, which is why RPA can describe the coherent (collective) nature of giant resonances rather than individual p-h transitions.

## Why these matter
HFB+QRPA is the standard framework used to compute nuclear matrix elements for $0\nu\beta\beta$ decay, which requires knowing the pair structure of the initial and final nuclei. The spread in NME predictions among different models is the leading theoretical uncertainty for next-generation $0\nu\beta\beta$ experiments.
