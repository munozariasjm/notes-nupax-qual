The Bethe-Bloch formula gives the *mean* energy loss, but individual traversals follow a highly non-Gaussian distribution due to rare hard collisions.

### The Landau Distribution
Characterized by:
- **Most Probable Value (MPV)**: Significantly below the mean.
- **High-energy tail**: Caused by rare close collisions producing energetic secondary electrons ([[Delta Rays]]).
- **Sharp rising edge**: Events with only small energy transfers.

### Practical Implications
- In thin absorbers (e.g., 300 $\mu$m silicon), the MPV is $\sim 80$ keV while the mean is $\sim 117$ keV.
- For tracking detectors, the **truncated mean** (throwing out the top 30-40% of samples) is used to track the MPV for better PID resolution.
- As absorber thickness grows (many $X_0$), the distribution approaches a Gaussian via the Central Limit Theorem.

**Key Difference**:
- Mean: Influenced by a few rare, very large energy deposits.
- MPV: Represents the most typical energy deposit in the detector.
