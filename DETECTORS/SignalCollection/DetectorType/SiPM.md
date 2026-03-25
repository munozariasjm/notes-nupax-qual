**Silicon Photomultiplier (Pixelized Photon Detector)**

It is essentially the modern replacement for the bulky vacuum [[PMTs]].

- **How it Works**: Formerly called SiPM, these consist of a large array (typically $\sim 10^3$) of tiny **Avalanche Photodiodes (APDs) operated in limited Geiger mode**. Each "cell" gives a binary output, and the total signal is the sum of all cells that fired.
- **Main Use**: They are compact, and provide high gains ($\sim 10^6$) at low bias voltages (~$50\ V$). 

They are preferred for reading out fiber-guided scintillation light and in medical imaging like [[PET scans]].

![[Pasted image 20260324180523.png]]
Basically, expensive electronics to capture photoelectrons. 

### Advantages

They are very nice for several reasons... 
- They are single photon detectors.
- Good Signal to noise ratio
### Disadvantages

- If they get thermal energy, they would induce fake signal. (Dark counts).
- Also, since they use [[Geiger mode]], they saturate easily depending on the number of pixels.

