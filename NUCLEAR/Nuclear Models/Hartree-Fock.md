
When we have a model that includes a functional form for NN potential (independent of the approach), we can use the HF to find the optimal single particle basis from the [[Shell model]] that accounts for this generated "mean field".

The idea is simple:
![[Pasted image 20260330081007.png]]

So we start with a proposed wavefunction (trial, we normally use the HO basis), and then recursively (self consistently) account for the mean field energy.

Note that inmediatly we drop all nuclear correlation effects, including pairing. The solution for this is to go: 
- More ab initio: IMSRG, CCSDT, ...
- Add the correlations by hand HBF, ...