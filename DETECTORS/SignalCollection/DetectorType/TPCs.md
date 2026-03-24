**Time projection chambers**

-> TRACKING + PID

Also invented on the 70's. 

![[Pasted image 20260324155404.png]]

Based on the idea of applying both uniform electric and magnetic field,  a TPC uses the arrival time of electrons and ions as a measurement of the x coordinate + the difference in time to infer the direction of the particle. So basically allows to 3D reconstruct the event.

Detectors use smart combinations of these + [[MPGDs]] to improve resolution and allow for triggering based on double coincidences.

Basically there is an anode at the center that allows you to identify with away when did the particle pass, and then use the ToF to register the number of ionizations. 
Since the field is almost constant, we can then use the principal ionization event to estimate the particle energy (given the number of ionizations, which we get from [[Proportional mode]]).

Having this is one of the main ways to perform [[dE-dx Particle Identification]].

### Advantages:

- Very good performance with overlapping 
