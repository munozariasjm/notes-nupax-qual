Fermi's golden rule says the transition rate from an initial to a final state is:
$$
\Gamma_{i\to f} = \frac{2\pi}{\hbar} |\mathcal{M}_{fi}|^2 \rho(E_f)
$$
- $|\mathcal M_{fi}|^2$: squared matrix element. Encodes the dynamics (Feynman diagrams). Each vertex contributes a coupling factor ($e$, $g_s$, $g_w$); each internal propagator contributes $\sim 1/(q^2-m^2)$.
- $\rho(E_f)$: density of final states (phase space). For $n$-body:
$$
d\Pi_n = \prod_i \frac{d^3 p_i}{(2\pi)^3 2E_i} (2\pi)^4 \delta^4\!\left(p_f - p_i\right)
$$

## Cross sections
For $2 \to n$:
$$
d\sigma = \frac{|\mathcal M|^2}{F}\, d\Pi_n, \qquad F = 4\sqrt{(p_1\cdot p_2)^2 - m_1^2 m_2^2}
$$
where $F$ is the Møller flux factor.

## Matrix element coupling
For a QED process with $n$ vertices, $|\mathcal M|^2 \propto \alpha^n$ where $\alpha = e^2/(4\pi) \approx 1/137$. This is why higher-order corrections are small in QED.

## Phase space limited
A heavy final state with $\sqrt s \gtrsim \sum m_\text{final}$ has tiny phase space, suppressing the rate even when the matrix element is large. This shows up everywhere: Higgs $\to b\bar b$ vs $\tau\tau$ vs $WW^*$ branching, neutron $\beta$ decay vs muon lifetime ($Q^5$ phase-space suppression makes $\tau_n \sim 880$ s despite same coupling).
