**Hybrid Photon Detector**

The hybrid of a [[PMTs]] (vacuum photocathode) and a silicon pixel sensor — a single high-voltage acceleration step replaces the dynode chain.

- **How it Works**: A photoelectron emitted from a bialkali cathode is accelerated through $\sim 20$ kV in vacuum and slammed into a [[Silicon pixel detector]] anode at the back of the tube. Each photoelectron creates $\sim 20{,}000$/3.6 $\approx 5000$ e-h pairs (using 3.6 eV per e-h in Si). The pixelization of the silicon anode gives **position** as well as photon counting.
- **Main Use**: Ring-imaging Cherenkov detectors where you need single-photon sensitivity with imaging. The classic example is **LHCb RICH1 and RICH2** (Pixel HPDs with 1024 channels each, since replaced by MaPMTs in the upgrade).

![[Pasted image 20260324180523.png]]

### Advantages
- **No dynode statistics** $\Rightarrow$ single-photon peak is well separated from the pedestal (great pulse-height resolution per photoelectron).
- High photodetection efficiency, near-PMT QE, with built-in spatial information.
- Faster timing than dynode-stage PMTs.

### Disadvantages
- Requires $\sim 20$ kV in vacuum — engineering headache, especially in magnetic fields.
- Sensitive to magnetic fields (the photoelectron path is bent).
- Expensive and bespoke compared to commercial PMTs/SiPMs.

See [[PMTs]], [[SiPM]], [[Photodetector zoo]] for the broader landscape.
