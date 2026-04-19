
My lab's spirit is to use the electronic structure of atoms and molecules to study nuclear structure and interactions.

The idea is that the full atomic Hamiltonian can be organized as

$$
H = H_{e} + H_{fs} + H_{hfs} + H_{isotope} + \cdots
$$

The key idea in isotope shift physics is:

---
The core idea is to describe nucleons interacting with the electrons via forming a mutlipole expansion.
## Isotope shift

>The scale of the isotopic shift is on the order of ~100MHz.
>Which is an energy scale of ~10^-6 eV.

If we look at a particular transition from an atomic system... Taking the same atomic transition implies no difference for the $H_e$ (because) that part is Coulomb and $H_{fs}$ only depends on the spin with the orbit interacting (of the electon). 

There are two changes only: 

**Mass shift**
A change coming from the possible mass difference.

 **“field shift”**
A change from the delta in coulomb. As the Coulomb interaction goes like $r^2$ this is related with the size of the nuclei. 

**Intuition:**
- Far from the nucleus, any spherically symmetric charge distribution looks like a point charge (Gauss’ law).
- Therefore, **the potential outside the nucleus is essentially unchanged** between isotopes.
- The difference is **only inside/very near the nucleus**, where the Coulomb potential is slightly “softened” compared to the ideal \(1/r\) singularity.
So the field shift is, at heart:

**A change in nuclear size slightly changes the electric potential in the tiny region occupied by the nucleus; the energy shift is proportional to how much electron density sits in that region.**

We want a *clean* reason why people write
$$
\delta\nu_{\mathrm{FS}}^{A,A'} = F\,\delta\langle r^2\rangle^{A,A'}.
$$

The change in potential caused by changing nuclear size is localized near the center.  
On the scale of the nucleus, the electronic wavefunction is essentially smooth because the nucleus is small compared to atomic orbitals (order amstrong).

Therefore, **inside the nucleus** you can think of the electron density as approximately constant to leading order:
   $$
   |\psi(\mathbf r)|^2 \approx |\psi(0)|^2 \quad \text{for } r\lesssim R_N.
   $$
   (More refined corrections involve curvature, but the leading physics is captured by the value at the origin.)

Since the **monopole charge is fixed**, the leading nontrivial scalar measure of “how the charge is radially spread” is the **mean-square radius**:
$$
   \langle r^2\rangle \equiv \frac{1}{Ze}\int r^2\,\rho(\mathbf r)\,d^3r.
$$
   When two isotopes differ slightly, the dominant change in the potential seen by penetrating electrons is governed by $\delta\langle r^2\rangle$.

Putting these together:
- the nuclear size effect is a tiny, short-range perturbation,
- the electron samples it via its density at the nucleus,
- the leading nuclear parameter controlling the size change is \(\delta\langle r^2\rangle\).

That is why one writes:
$$
\delta\nu_{\mathrm{FS}}^{A,A'} \approx F\,\delta\langle r^2\rangle^{A,A'}.
$$
Hence, for a given transition, between isotopes \(A\) and \(A'\),
$$
\boxed{
\delta\nu^{A,A'} =
K\left(\frac{1}{M_A}-\frac{1}{M_{A'}}\right)
+F\,\delta\langle r^2\rangle^{A,A'}.
}
$$

## EM moments and the hyperfine structure
Hyperfine structure $H_{hfs}$ is a *different* nuclear-structure handle.

### Magnetic moment

The magnetic moment comes from an interaction from the magnetic field the electrons generate, and it interacting with the magnetic moment of the nuclei:
$$
H_m \sim \mu \cdot B_e
$$

Clearly this requires degeneracy so the total spin of the nuclei can't be $0$. (And hence it is not well defined for paired cases).
This we see as the splitting in the energy scale.

Note that this implies we know with high precision the value of the nuclear spin. And that spin is well defined (although for even even nuclei we know it is 0).
### Quadrupole moment

The quadrupole moment enters higher up in the current expansion but the overall shifts the scale:

$$H_Q \sim Q_0 \cdot \nabla E$$
Note that for this, we need to have non-spherical nuclei (otherwise it is zero).


## How experimental records look like.

Note that the frequency differences are of order 100MHz, which implies around 10^-6 eV.

The way this looks experimentally is something like this:
![[Pasted image 20260417095113.png]]

# New physics

This idea can also be used to search for BSM. See [[Isotope shifts for new physics searches]]

