**Time projection chambers**

-> TRACKING + PID

Also invented on the 70's. 

![[Pasted image 20260324155404.png]]

Based on the idea of applying both uniform electric and magnetic field,  a TPC uses the arrival time of electrons and ions as a measurement of the x coordinate + the difference in time to infer the direction of the particle. So basically allows to 3D reconstruct the event.


Detectors use smart combinations of these + [[MPGDs]] to improve resolution and allow for triggering based on double coincidences.

Good gases are noble gases like Ar, Xenon, Ne or He.
Good quenchers are molecules like CO2 and CH4 (and isobutane).

Aging is an issue with gases that degrade.

Basically there is an anode at the center that allows you to identify with away when did the particle pass, and then use the ToF to register the number of ionizations. 
Since the field is almost constant, we can then use the principal ionization event to estimate the particle energy (given the number of ionizations, which we get from [[Proportional mode]]).

Having this is one of the main ways to perform [[dE-dx Particle Identification]].
The reason why the others didn't work very well is because they don't have many sampling steps... which makes the [[Landau Distribution]] not good enough to build an energy response profile of the track.

---

### Advantages:

- Very good performance with overlapping events (from track density) -> ~50,000 collisions per second at [[ALICE]].
- Good energy resolution... ~5% of E.
- Very big sheer volume (at a decent price).

# Gotchas

- There are a couple differences between these TCPs and things like [[LarTCPs]] (in general Liquid TCPs):
	-  The main thing being that this is low material budget, which makes the application very different, in gasTPCs we don't want to disturb the particles too much.
	- Because we are working with noble gases, UV gamma rays might become a problem (because the work function of these materials is smaller than for liquids), we might have photoelectric effect generating noise for example. On the other hand, for liquids they wouldn't care of this UV (non-ionizing for them), and actually they use photomultipliers to use that for signal collection.