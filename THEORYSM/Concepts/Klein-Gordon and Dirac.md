The Schrödinger equation is **not** Lorentz invariant: first order in time but second order in space. To do relativistic QM we need equations that treat space and time symmetrically.

## Klein-Gordon (spin-0)

For a free scalar field $\phi$, energy momentum relation $E^2 = p^2 + m^2$ gives:
$$
(\partial_\mu \partial^\mu + m^2)\phi = 0
$$
Describes spin-0 bosons (e.g. $\pi^\pm$, $K$, [[Higgs]]). Two issues with the historical first-quantized reading:
- Negative energy solutions exist.
- The probability density $\rho = i(\phi^*\partial_t\phi - \phi\partial_t\phi^*)$ is _not positive definite_, so it cannot be a probability. Reinterpreted as charge density in QFT.

## Dirac (spin-1/2)

To linearize $E = \sqrt{p^2+m^2}$ Dirac proposed:
$$
(i\gamma^\mu \partial_\mu - m)\psi = 0
$$
First order in space _and_ time => naturally Lorentz covariant. Predicted the **positron** (the negative-energy solutions get reinterpreted via [[Feynman-Stueckelberg]]).

The 4-component spinor encodes (particle / antiparticle) $\times$ (spin up / spin down).

## Why $\gamma^\mu$ must be at least $4\times 4$

To get $(i\gamma^\mu \partial_\mu - m)(i\gamma^\nu \partial_\nu + m) \psi = (\partial^2 + m^2)\psi$ back (recover KG), the $\gamma$ matrices must satisfy the Clifford algebra:
$$
\{\gamma^\mu, \gamma^\nu\} = 2 g^{\mu\nu}\mathbb{1}
$$
In $d$ spacetime dimensions, the smallest faithful representation has dimension $2^{\lfloor d/2\rfloor}$. For $d=4$ that gives 4: you need four anticommuting matrices, and no smaller set of $2\times 2$ (only 3 independent Pauli matrices) or $3\times 3$ works.

In the Weyl basis, the 4-spinor decomposes into two 2-spinors with definite [[Helicity vs Chirality]].
