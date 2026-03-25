**(Photo Multiplying tube)**

A PMT is a vacuum tube that converts a tiny pulse of light into a massive, measurable electrical signal. The process happens in four distinct stages:

1. **The Photocathode:** A photon hits a thin layer of photosensitive material (the photocathode). Through the **Photoelectric Effect**, an electron is ejected into the vacuum.
    
2. **Focusing:** A set of electrodes (focusing grids) uses an electric field to guide this lone "photoelectron" toward the first dynode.
    
3. **Secondary Emission (The Multiplier):** This is the heart of the device. The tube contains a series of **dynodes**, each held at a higher positive potential than the last. When the electron hits the first dynode, it knocks out 3–10 secondary electrons. Those electrons hit the second dynode, each knocking out more.
    
    - **The Math:** If you have $n$ stages and a gain of $\delta$ per stage, the total gain is $G = \delta^n$. With 10–12 stages, you easily reach a gain of **$10^6$ to $10^7$**.
        
4. **The Anode:** The final "avalanche" of millions of electrons is collected at the anode, creating a pulse you can see on an oscilloscope.


![Photomultiplier tube - Wikipedia](https://upload.wikimedia.org/wikipedia/commons/thumb/e/e8/PhotoMultiplierTubeAndScintillator.svg/500px-PhotoMultiplierTubeAndScintillator.svg.png)

This design is very nice because we can control the gain with the number/characteristic of the dynode (Each dynode adds like 4 electrons per initial electron).
![[Pasted image 20260324230719.png]]
