Quarks are generated in their weak eigenstate, but they immediately convert to their mass eigenstate which is rotated. 
This rotation is the same mechanism as in the neutrino case. They are never truly free because of the color confinement so they don't oscillate... they mix.

The elements of the matrix are very orthogonal (almost diagonal, especially in the $tb$ case, so that two generation mixing basically never happens.

**“Tree decays give magnitudes, loops and mixing test consistency, CP asymmetries give phases.”**

The matrix form is 

$$\pmatrix{d\\ s\\ b} = \pmatrix{
V_{ud} & V_{us} & V_{ub}\\
V_{cd} & V_{cs} & V_{cb}\\
V_{td} & V_{ts} & V_{tb}\\
}\pmatrix{d'\\ s'\\ b'} 
$$

The matrix has 4 real parameters, which are 3 mixing angles, and a CP phase.

### The main strategy by element

"beta-K-b // dd b // top"

**First row**
- $V_{ud}$ -> [[Superallowed b decay]]
- $V_{us}$ -> Kaon decays (leptonic and semileptonic)
- $V_{ub}$ -> B meson decays (leptonic)

**Second row**
Since it's mostly stuff containing d's (remember D is meson containing $c$).

- $V_{cd}$ D($c\bar d$) meson decay
- $V_{cs}$ Strange D meson decay
- $V_{cb}$ semileptonic $B \to D \ell \nu$

**Third row**

Stuff with $t$ has to be measured directly using the inclusive top quark decay.
But this is hard'ish because this is basically 1 in the tb component.
Normally Kaon oscillations are a good place to do so.


### Unitarity triangle and CP

There are 6 possible unitarity triangles we can build, which comes from making the elements totally unitary.

![[Pasted image 20260407094714.png|367]]

the trick is that this encodes the same information that the Jarlskog invariant does, so we can get the CP violation measurement from here.
That phase is extracted from CP-violating observables, especially in:

- Kdecays
- Bd​ decays
- Bs​ decays

Jarlskog invariant is representing twice the area of the unitary triangles.

## Wolfstein parametrization

It is very difficult sometimes to extract single contributions to the matrix. This is why Wolfstein proposed a change of basis and an expansion so that we have a clearer perspective on the CP contribution. For instance, up to first order:

$$
\pmatrix{
1-\lambda^2/2 & \lambda & A\lambda^3(\rho - i\eta)\\
- \lambda& 1-\lambda^2/2 & A\lambda^2\\
A\lambda^3(1-\rho - i\eta) & -A\lambda^2 & 1\\
}
$$

Here CP violation can be assigned to $\eta$ only, and we can write the Jarlskog invariant as approx $$\mathcal{J} = A^2\lambda^6\eta$$
