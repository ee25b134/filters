# RC Low Pass Filter – Transfer Function

**Given:** R = 500 Ω, C = 50 µF

---

Output is taken across the capacitor. Using voltage divider:

$$H(s) = \frac{V_{out}}{V_{in}} = \frac{Z_C}{Z_R + Z_C} = \frac{\frac{1}{sC}}{R + \frac{1}{sC}}$$

Multiply top and bottom by $sC$:

$$\boxed{H(s) = \frac{1}{1 + sRC}}$$

---

**Cutoff frequency:**

$$f_c = \frac{1}{2\pi RC} = \frac{1}{2\pi \times 500 \times 50 \times 10^{-6}} \approx 6.37 \text{ Hz}$$

At $f = f_c$, gain drops to $\frac{1}{\sqrt{2}}$ (i.e. −3 dB).
