# Bandpass Filter Transfer Function

let s = jω

## High Pass Stage

$$H_1(s) = \frac{R_1}{R_1 + \frac{1}{sC_1}} = \frac{sR_1C_1}{1 + sR_1C_1}$$

## Low Pass Stage

$$H_2(s) = \frac{\frac{1}{sC_2}}{R_2 + \frac{1}{sC_2}} = \frac{1}{1 + sR_2C_2}$$

## Total

$$H(s) = H_1 \cdot H_2 = \frac{sR_1C_1}{(1 + sR_1C_1)(1 + sR_2C_2)}$$

substituting R1C1 = 1.5×10⁻⁴, R2C2 = 1.5×10⁻⁵ :

$$H(s) = \frac{1.5 \times 10^{-4}s}{(1 + 1.5 \times 10^{-4}s)(1 + 1.5 \times 10^{-5}s)}$$

## Corner Frequencies

$$f_1 = \frac{1}{2\pi R_1C_1} \approx 1\text{ kHz}$$

$$f_2 = \frac{1}{2\pi R_2C_2} \approx 10\text{ kHz}$$

$$f_0 = \sqrt{f_1 \cdot f_2} \approx 3.16\text{ kHz}$$
