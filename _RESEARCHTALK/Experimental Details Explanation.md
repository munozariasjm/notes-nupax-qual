The idea behind most of the detection (and hence the systematics and physical analysis) lays on the process of Collinear Resonance Ionization.

By itself, the process is very simple. 
You have many nuclei and you want to use light to detect exactly their ionization energy. There is a main problem related to how much Doppler effects (uncontrolled shift your distribution)... For this, what we use its called:

>**Doppler compression**
>The kinematic dispersion is less noticeable as you go to higher energies 

$$\delta E = \delta(mv^2/2) = mv\delta v $$

This was initially (at production level) implemented at CERN's ISOLDE.


---
### The setups:
It is possible to do CLS on non-radioactive nuclei... which is what we do here in the lab, but the technique is even more useful for low lived isotopes...

- **ISOLDE**: 
	- ~1GeV protons (from the SPC) hitting an Uranium rod... The Uranium rod is heated up to about 2000K and fragments via fission and fragmentation. Once they get these targets they ionize the products even more using strippers.
- **FRIB**:
	-  BEAM: Accelerating heavy ions at ~20MeV/A towards a thin production target (thin layer of Argon). The process begins by taking beams of nuclei and ionizing them using cyclotron resonance to create stable ions. Then the ions get accelerated towards an RFQ cooler bouncher that creates the bunches. The intake ions are passed by some ion optics and then cooled dows by a Helium gas cell (at around 300K). 
	- RQFB: (Radio Frequency cooler bouncher). By turning on and off the potential from the last electrode, we can regulate which and how each one of the bunches gets released and then accelerated to the end of the beamline based on the potential difference there is.
	- CEC: (Charge Exchange Cell). It is necessary to neutralize the ions to be able to form energy systems in such a way that they don't loose much kinetic energy, but they are still giving us the atomic populations we need.
	  This is achieved via an alkali (Na), the voltage for the CEC is scanned almost continuously and populate the right atomic state. In this energy state, energy differences manifest as sideband peaks that affect the doppler.![[Pasted image 20260418130137.png]]
	- Interaction: After the atoms have been formed, what we do is to scan the voltages from the HVC/Bouncher or the laser frequency equivalently. Doing this allow us to have an interaction cross section of ~10^-9 mb with an operating CEC. Bunches are recieved at the same pulsing rate of the laser (i.e. 100Hz).
	- The ions ionized are deflected by an electrostatic bender and counted using MagneToF whose temporal resolution is order 500 ps. 

The main background this process has is non-resonant ionization, which increases linearly with the beam intensity.

---
### Energy scales:

| **Process**                      | **Energy Scale (eV)** | **Description**                                                                                                              |
| -------------------------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Ion Beam Acceleration**        | 30kV                  | The total kinetic energy of the ions extracted from the gas-stopping cells and accelerated through the facility.             |
| **Ionization Threshold**         | $\sim 6$ eV           | The total energy required to reach the ionization continuum for the aluminum atoms studied in the commissioning.             |
| **Resonant Excitation (Step 1)** | $4.68$ eV             | The photon energy of the 265 nm laser used to drive the atom from the ground state to the excited state.                     |
| **Beam Energy Drift**            | $0.3$ eV              | The small systematic drift in the absolute beam energy observed over a 90-hour measurement period.                           |
| **Hyperfine Splitting**          | $10^{-6}$ eV          | The energy separation of the hyperfine levels for the $3p \ ^2P_{1/2}$ state in $^{27}\text{Al}$, corresponding to ~503 MHz. |

| **Physical Scale / Process**             | **Approximate Energy (eV)** | **Description**                                                                                                  |
| ---------------------------------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Proton Rest Mass**                     | 0.9 GeV                     | The energy equivalent of a proton's mass ($m_p c^2$).                                                            |
| **Hadronization ($\Lambda_{QCD}$)**      | ~200 MeV                    | The scale at which the strong coupling constant becomes large, confining quarks and gluons into hadrons.         |
| **Low-$q$ Scattering Momentum Transfer** | 10 MeV                      | Typical momentum transfer ranges used in elastic electron-proton scattering to measure the proton charge radius. |
| **Nuclear Binding Energy**               | 8 MeV/A                     | The average energy required to remove a single nucleon from a stable atomic nucleus.                             |
| **Nuclear Decay Q-values**               | ~ 1 MeV                     | The total kinetic energy released during typical nuclear $\beta$ or $\alpha$ decays.                             |
| **Atomic Inner-Shell (X-ray)**           | $10^{3} - 10^{5}$ eV        | The binding energy of inner-shell electrons in mid-to-heavy elements.                                            |
| **Atomic Outer-Shell (Optical)**         | $1 - 10$ eV                 | The energy scale of valence electron transitions, which dictates chemistry and laser spectroscopy.               |
| **Atomic Hyperfine Structure**           | $10^{-7} - 10^{-5}$ eV      | The minute energy shifts caused by the magnetic interaction between the nucleus and the electron cloud.          |

--- 
### Resolutions / systematics

| **Source of Error**         | **Impact on Centroid (ν0​)** | **Notes**                                                                                                                                                                                                          |
| --------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Wave Meter Offset**       | 30 MHz                       | The dominant source of error for absolute centroid frequencies. It largely cancels out for relative frequency differences like hyperfine constants or isotope shifts.                                              |
| **Beam Misalignment**       | up to 25 MHz                 | Misalignment angles have opposing effects for collinear vs. anticollinear setups. The 25 MHz is a maximal, conservative estimate assuming 8 mrad misalignment in one direction and perfect alignment in the other. |
| **Beam Energy Shift**       | 0.1 MHz                      | Calculated assuming a residual energy offset of 3.6 mV occurring during the ~1 hour it takes to switch between collinear and anticollinear propagation directions.                                                 |
| **Scan Voltage Inaccuracy** | 0.03 MHz                     | Derived from the 50 ppm accuracy limit of the voltage divider.                                                                                                                                                     |
| **Random Systemic Bias**    | N/A                          | A discrepancy observed between measurements on different days that exceeded statistical uncertainties. To be conservative, a random bias of $\approx 0.21$ MHz was introduced to account for this.                 |

| **Component / Parameter**       | **Value / Tolerance**                                    | **Description**                                                                                       |
| ------------------------------- | -------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **MagneTOF Detector**           | 500 ps pulse width, 2 ns discrimination                  | The data acquisition system can discriminate events with a 2 ns temporal resolution.                  |
| **Wave Meter**                  | 10 MHz absolute uncertainty                              | The absolute uncertainty of the wavemeter MHz baseline uncertainty.                                   |
| **Main Beam Potential (RFQCB)** | 29 916.8(4) V                                            | The potential is stabilized by a proportional feedback system with an uncertainty of 0.4 V.           |
| **Beam Energy Drift**           | 0.0036(3) eV/hour                                        | The systematic drift in absolute beam energy observed over a 90-hour continuous measurement period.   |
| **Scan Voltage Divider**        | 50 parts per million (ppm)                               | The quoted accuracy of the precision voltage divider used to measure the scanning voltage at the CEC. |
| **Beam Misalignment (Spatial)** | Ion beam: $\le 6$ mm<br><br>  <br><br>Laser: $\le 10$ mm | The maximal positional deviations allowed through the 5 mm apertures spaced 2.1 m apart.              |

---
### Improvements for new physics