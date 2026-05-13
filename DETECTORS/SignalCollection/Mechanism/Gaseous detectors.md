There are several ways we can use gases... the principle is that is super low density and very cheap. Normally noble gases are important to have (i.e. Argon) because they don't remove the electrons from flowing and the interactions are very well behaved.
Additionally it is a non-destructive measurement, so normally the particles in the gases don't stop.
That's why they are a very food option for tracking systems.

The main advantage:
- Cheap (general)
- Cover big volumes

The disadvantage:
-  Needs tweak on voltage.
- Slow drift velocities -> specially for ions (i.e. ion tail) really limits velocities.
- Don't work in an arbitrary magnetic field.

**Primary electrons** are the ones that actually interact from the incoming particle... but their  but they always re-interact and that re-interaction is what determines the response regime:
# Gaseous regime

- Ionization mode -> [[Proportional mode]] -> [[Limited proportional mode]] -> [[Geiger mode]] -> Continuous discharge

![[Pasted image 20260324080010.png]]


Ion-electron pairs drifted by E-field, Townsend avalanche near the anode.
The reason why the X-Axis is limited to only 1KV is because for higher voltages the gas falls apart.

However, nicer mixtures (like the magic gas: Ar + Isobutane + freon) can resist voltages all the way up to ~40kV.
### Modern gaseous detectors

After the electronic detection revolution we started seeing nice applications.
Modern detectors work in the proportional region mainly. And some good examples are:

For tracking:
	[[Bubble Chamber]]
	[[Multiwire Gas Detector]]
	[[Drift chamber]] 
	[[MPGDs]]
For actual PID:
	[[Gas TPCs]]
	[[RPCs]]


Detectors by resolution!


| Detector       | Resolution   |
| -------------- | ------------ |
| Bubble chamber | -            |
| MWGP           | ~ 1 mm       |
| Drift chambers | ~ 100 $\mu$m |
| MicroMEGAS     | ~ 30 $\mu$m  |
| TCP            |              |


### Historical

These detector's revolution happened with 'image' based detectors like bubble and spark chambers.
The main problem is that they aren't digital so they cant be triggered and the spatial resolution is kinda low. 
One example of a classical detector is a [[Geiger-Muller counter]].

# Gotchas

- It is important to add [[Quenching gases]] to improve the resolution and solve common problems.
