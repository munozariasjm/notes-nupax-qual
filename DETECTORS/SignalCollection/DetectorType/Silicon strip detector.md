
- **How it Works**: These consist of narrow, parallel $n^+$ or $p^+$ strips on a silicon substrate. A charged particle passing through the sensor creates charge that is collected by the nearest strips.
- **Main Use**: They provide **one-dimensional position information** per layer. By arranging layers at different angles, two-dimensional tracking is achieved. They typically operate with noise levels around $10^3$ electrons.

Normally the double sided version is used to be able to have the 2d.

![[Pasted image 20260324174422.png]]


### Advantages
- They are much cheaper and simpler to read out than pixels.
- Cover a lot of area with small number of readout channels.

### Disadvantage
- In high-intensity environments (like the LHC), if two particles hit the same strip, you can't tell them apart.
-  They also suffer from [[Ghost hits]] when combining two 1D layers to get a 2D coordinate.