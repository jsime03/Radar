# Module 4: I/Q Demodulation and Complex Signal Representation

## Why One Channel Is Not Enough

A single mixer output is a real signal, $\cos(\theta(t))$. Cosine is even:

$$\cos(\theta) = \cos(-\theta)$$

so a phasor rotating counterclockwise and one rotating clockwise produce the **same** real waveform. From one channel you can measure the Doppler *magnitude* $|f_d|$ but not its *sign*, which means you cannot tell approaching from receding (the loose thread left over from Module 3).

Fix: also capture $\sin(\theta(t))$. Sine is odd ($\sin\theta \neq \sin(-\theta)$), so the pair $(\cos\theta, \sin\theta)$ pins down the rotation direction.

## Generating I and Q: Derivation from the Mixers

Let the carrier be $f$ and write $a = 2\pi f t$. The echo, after the round trip, is

$$s_{rx}(t) = \cos\big(a + \theta(t)\big), \qquad \theta(t) = -\frac{4\pi R(t)}{\lambda}$$

(The minus sign: a longer path delays the echo, so it lags the reference. The $4\pi/\lambda$ is $2\pi \cdot 2R/\lambda$ for the round trip.)

**I channel.** Mix with the reference $\cos a$ and use the product-to-sum identity from Module 2:

$$\cos(a+\theta)\cos(a) = \tfrac{1}{2}\left[\cos\theta + \cos(2a+\theta)\right]$$

The low-pass filter removes the $2a$ (sum-frequency) term, leaving

$$I = \tfrac{1}{2}\cos\theta$$

**Q channel.** Mix with a reference shifted by $+90°$, which is $\cos(a + 90°) = -\sin a$:

$$\cos(a+\theta)\cdot(-\sin a) = -\tfrac{1}{2}\left[\sin(2a+\theta) - \sin\theta\right] \;\xrightarrow{\text{LPF}}\; Q = \tfrac{1}{2}\sin\theta$$

Dropping the common factor $\tfrac12$ (absorbed into system gain), $I = \cos\theta$ and $Q = \sin\theta$.

**Hardware summary:** one shared echo, two copies of the reference (0° and 90°), two mixers, two low-pass filters.

**Sign convention caveat:** if the 90° reference is instead $+\sin a$, then $Q = -\sin\theta$ and every direction call flips. The physics is unchanged, but which side of the spectrum "approaching" lands on depends on how the module wires I and Q. Confirm with the K-LC7 datasheet, or empirically: walk toward the radar and see which side the peak appears on.

## Complex Representation

$$z(t) = I(t) + jQ(t) = \cos\theta + j\sin\theta = e^{j\theta(t)}$$

(Euler's formula.) This is a genuine rotating phasor. Its angular rate is the Doppler frequency, and **the sign of the rotation rate is the direction of motion.**

**Derivation with a moving target** (approaching at constant speed $v$, so $R(t) = R_0 - vt$):

$$\theta(t) = -\frac{4\pi(R_0 - vt)}{\lambda} = -\frac{4\pi R_0}{\lambda} + \frac{4\pi v}{\lambda}\,t$$

$$\frac{d\theta}{dt} = \frac{4\pi v}{\lambda} = 2\pi\left(\frac{2v}{\lambda}\right) = 2\pi f_d$$

This reproduces the Module 3 Doppler equation (with $\theta_{angle} = 0°$), including the factor of 2.

| Motion | $R(t)$ | $d\theta/dt$ | Phasor | Spectrum peak |
|---|---|---|---|---|
| Approaching | decreasing | $> 0$ | counterclockwise | $+f_d$ |
| Receding | increasing | $< 0$ | clockwise | $-f_d$ |

Physical reason: approaching compresses the echo to a higher frequency than the reference, so its phase accumulates faster and the relative phase climbs.

(Note: the symbol $\theta(t)$ here is the *phase*. The angle between the velocity vector and line of sight from Module 3 is a different quantity, and enters as the $\cos$ factor in $f_d = 2v\cos(\cdot)/\lambda$.)

## Spectrum: Real vs. Complex

**Real signal (I only):**

$$I(t) = \cos(2\pi f_d t) = \tfrac{1}{2}e^{j2\pi f_d t} + \tfrac{1}{2}e^{-j2\pi f_d t}$$

Two equal peaks at $\pm f_d$. Direction is unrecoverable.

**Complex signal (I and Q):**

$$z(t) = e^{j2\pi f_d t}$$

One peak, at $+f_d$ or $-f_d$. The sign of the peak position is the direction.

## Unambiguous Velocity (Nyquist for Complex Data)

Sampling $I$ and $Q$ each at $f_s$ gives an unambiguous band of

$$-\frac{f_s}{2} < f_d < +\frac{f_s}{2}$$

Substituting $f_d = 2v/\lambda$:

$$\frac{2|v|}{\lambda} < \frac{f_s}{2} \quad\Rightarrow\quad \boxed{v_{max} = \frac{f_s\,\lambda}{4}}$$

(The one-way Doppler formula would give $f_s\lambda/2$. The round trip puts the 2 in $f_d$ and halves the limit.) Beyond $v_{max}$ the tone wraps around, and a fast approaching target can masquerade as a receding one.

## I/Q Imbalance

Real hardware is not perfectly matched. Model a gain error $g = 1+\varepsilon$ and phase error $\varphi$ in the Q channel:

$$I = \cos\theta, \qquad Q = g\sin(\theta+\varphi)$$

Expanding $z = I + jQ$ with Euler's formula and grouping by $e^{\pm j\theta}$:

$$z = \underbrace{\tfrac{1}{2}\left(1 + g e^{j\varphi}\right)}_{A}\,e^{j\theta} + \underbrace{\tfrac{1}{2}\left(1 - g e^{-j\varphi}\right)}_{B}\,e^{-j\theta}$$

Ideal hardware has $A = 1$, $B = 0$. With imbalance $B \neq 0$, so a **mirror-image ghost** appears at $-f_d$: an approaching target also shows a weak receding "target" at the same speed.

**Image rejection ratio:**

$$\text{IRR} = \frac{|A|^2}{|B|^2} \approx \frac{4}{\varepsilon^2 + \varphi^2} \qquad (\text{small errors, } \varphi \text{ in radians})$$

**When the ghost matters:** it can mask a weak real target moving the opposite way, or appear as a phantom target. Because received power goes as $1/R^4$ (Module 1), two identical people at 2 m and 12 m differ by $10\log_{10}(6^4) \approx 31$ dB, which is already enough for the near person's 30 dB ghost to match the far person's real return.

### Calibrating the Imbalance (Baseline)

Same "known reference" idea as the RCS sphere. **Method 1, from data statistics:** subtract each channel's mean first (see DC Offset), then, with one dominant steadily-moving target so $\theta$ sweeps through many cycles (averages $\langle\cdot\rangle$ over time):

$$g = \sqrt{\frac{\langle Q^2\rangle}{\langle I^2\rangle}}, \qquad \sin\varphi = \frac{\langle IQ\rangle}{\sqrt{\langle I^2\rangle\langle Q^2\rangle}}$$

(Derivation: $\langle I^2\rangle = \tfrac12$, $\langle Q^2\rangle = \tfrac{g^2}{2}$, $\langle IQ\rangle = \tfrac{g\sin\varphi}{2}$.) A perfect pair has equal power and zero correlation.

**Method 2, injected tone:** drive a known constant-speed target, take the FFT, measure the ghost-to-true peak ratio, read off IRR directly.

**Software correction** (Gram-Schmidt orthogonalization), since $Q = g\cos\varphi\,\sin\theta + g\sin\varphi\,I$:

$$Q_{corr} = \frac{Q - \dfrac{\langle IQ\rangle}{\langle I^2\rangle}\,I}{g\cos\varphi}$$

Caveats: errors drift with temperature and differ per unit, so re-estimate in the field. The statistical method needs one dominant tone; a cluttered scene biases it.

## DC Offset

Every real I/Q chain has a DC offset (op-amp offsets, mixer leakage of the reference, ADC offset). It shows up as a spike at 0 Hz.

A **stationary** target also produces constant $I$ and $Q$ (0 Hz difference, from Module 2). So a CW radar **cannot distinguish a stationary target from a DC offset**; both live in the 0 Hz bin. In practice you subtract the mean of each channel before the FFT, which also (usefully) removes static clutter. The price is that truly stationary targets become invisible to CW Doppler.

## Sampling I and Q on the STM32

$I$ and $Q$ must be sampled at the **same instant**. A time skew $\Delta t$ between them makes the Q sample correspond to $\theta(t + \Delta t)$, which is a phase error

$$\varphi = 2\pi f_d\,\Delta t$$

and produces exactly the same ghost as hardware imbalance. For walking speeds ($f_d \sim$ hundreds of Hz) a few microseconds of skew is negligible, but it grows with $f_d$; use the MCU's simultaneous multi-ADC sampling mode (check the reference manual for your part) rather than multiplexing one ADC across both channels.

## FFT of the Complex Stream

Collect $N$ complex samples $z[n] = I[n] + jQ[n]$ at $f_s$ and take an $N$-point FFT.

- Observation time: $T = N/f_s$
- Bin spacing: $\Delta f = f_s/N = 1/T$
- Bins $0$ to $N/2$ are positive frequencies (approaching); bins above $N/2$ wrap to negative (receding).
- Implementation note: CMSIS-DSP `arm_cfft_f32` takes interleaved (I, Q) = (real, imaginary) pairs.

**Velocity resolution** (from $f_d = 2v/\lambda$):

$$\Delta v = \frac{\lambda\,\Delta f}{2} = \frac{\lambda f_s}{2N}$$

More samples gives finer resolution but a longer wait (slower update rate).

**Zero-padding** adds bins by interpolating the spectrum (finer bin spacing), but it does **not** improve resolution: two close targets are still limited by $T$.

### Leakage and Windowing

Taking $N$ samples multiplies the signal by a rectangular window of duration $T$. Multiplication in time is convolution in frequency, so a tone at $f_d$ appears as the window's spectrum:

$$W(f) = T\,\mathrm{sinc}\big((f - f_d)T\big), \qquad \mathrm{sinc}(x) = \frac{\sin(\pi x)}{\pi x}$$

Nulls fall at multiples of $1/T$ (the bin spacing), but the sidelobes decay slowly: the first is only about **13 dB** below the peak, so a strong target's sidelobes can bury a weak neighbor even with perfect I/Q.

**Hann window** (taper the data before the FFT):

$$w[n] = 0.5\left(1 - \cos\frac{2\pi n}{N-1}\right)$$

First sidelobe drops to about **31 dB** down and falls off faster, at the cost of a main lobe about twice as wide (4 bins null-to-null vs. 2). Sidelobe suppression and resolution trade off directly.

**Scalloping loss:** a tone that falls between bins reads low (up to about 3.9 dB at the worst offset of half a bin with a rectangular window).

### Reading the Spectrum in dB

Same rules as Module 1: amplitude $20\log_{10}|X|$, power $10\log_{10}|X|^2$. They give the same dB numbers for the same spectrum.

---

## Worked Example (End to End)

**Setup:** K-LC7-style numbers. $\lambda = 12.5$ mm, $f_s = 10$ kHz, $N = 1024$ complex samples (I and Q sampled simultaneously). A person walks toward the radar at $v = 1.5$ m/s, directly along the line of sight.

**Step 1: Doppler frequency.**

$$f_d = \frac{2v}{\lambda} = \frac{2(1.5)}{0.0125} = 240\ \text{Hz}$$

**Step 2: Check it is unambiguous.**

$$v_{max} = \frac{f_s\lambda}{4} = \frac{(10{,}000)(0.0125)}{4} = 31.25\ \text{m/s} \;(\approx 112\ \text{km/h})$$

$1.5 \ll 31.25$, so no aliasing.

**Step 3: Frequency and velocity resolution.**

$$\Delta f = \frac{f_s}{N} = \frac{10{,}000}{1024} = 9.766\ \text{Hz}, \qquad T = \frac{N}{f_s} = 0.1024\ \text{s}$$

$$\Delta v = \frac{\lambda\,\Delta f}{2} = \frac{(0.0125)(9.766)}{2} = 0.061\ \text{m/s}$$

**Step 4: Where the peak lands.**

$$\text{bin} = \frac{f_d}{\Delta f} = \frac{240}{9.766} = 24.58$$

The tone sits between bins 24 and 25. Approaching, so it appears at the positive side (bin $\approx$ 25). A receding person at the same speed would appear at $-24.58$, i.e. near bin $N - 25 = 999$.

**Step 5: What you read off, and the error.** The nearest bin is 25, an offset of $0.42$ bins from the true tone:

$$\hat f_d = 25(9.766) = 244.1\ \text{Hz} \;\Rightarrow\; \hat v = \frac{(244.1)(0.0125)}{2} = 1.526\ \text{m/s}$$

Error $= 0.026$ m/s, under half a bin of velocity ($\Delta v/2 = 0.030$ m/s), as expected. With a rectangular window the scalloping loss at this offset is $20\log_{10}\mathrm{sinc}(0.42) \approx -2.8$ dB, so the peak reads about 2.8 dB low (a Hann window would give flatter reading and lower sidelobes, at the cost of a wider main lobe).

**Step 6: Effect of fewer samples ($N = 256$).**

$$\Delta f = \frac{10{,}000}{256} = 39.06\ \text{Hz}, \qquad T = 25.6\ \text{ms}, \qquad \Delta v = \frac{(0.0125)(39.06)}{2} = 0.244\ \text{m/s}$$

You gain a 4x faster update rate (25.6 ms vs. 102 ms per spectrum) and lose 4x in velocity resolution ($0.244$ vs. $0.061$ m/s). Two people walking at $1.5$ and $1.6$ m/s are separable at $N = 1024$ but would fall in the same bin at $N = 256$.

**Step 7: The imbalance ghost.** Suppose a 5% gain mismatch ($\varepsilon = 0.05$) and a 2° phase error ($\varphi = 0.0349$ rad):

$$\varepsilon^2 + \varphi^2 = 0.0025 + 0.00122 = 0.00372 \quad\Rightarrow\quad \text{IRR} \approx \frac{4}{0.00372} \approx 1076 \approx 30\ \text{dB}$$

(Evaluating $|A|^2/|B|^2$ exactly gives about 30.5 dB.) The real peak sits at $+240$ Hz and a ghost about 30 dB lower sits at $-240$ Hz, looking like a weak receding target. After calibrating $g$ and $\varphi$ and applying the Gram-Schmidt correction, the ghost drops to the noise floor.

**Step 8: What aliasing looks like.** A car approaching at 40 m/s gives

$$f_d = \frac{2(40)}{0.0125} = 6400\ \text{Hz} > \frac{f_s}{2} = 5000\ \text{Hz}$$

It wraps: $6400 - 10{,}000 = -3600$ Hz, so the radar reports a target **receding** at $\dfrac{(3600)(0.0125)}{2} = 22.5$ m/s. Wrong speed and wrong direction. Raising $f_s$ (or filtering) is the only fix.

---

## Terms Introduced
- **I (in-phase) / Q (quadrature)** — the two mixer outputs using references 90° apart; $\cos\theta$ and $\sin\theta$
- **Complex baseband signal** — $z = I + jQ = e^{j\theta}$, a rotating phasor whose rotation direction gives the Doppler sign
- **Image / ghost** — spurious mirror peak at $-f_d$ caused by I/Q imbalance
- **IRR (image rejection ratio)** — true peak power over ghost power, $\approx 4/(\varepsilon^2+\varphi^2)$
- **DC offset** — constant bias on I and Q; indistinguishable from a stationary target in a CW radar
- **Spectral leakage / windowing** — sidelobes from the finite observation window; tapering (e.g. Hann) trades sidelobe level against main-lobe width
- **Scalloping loss** — amplitude loss for tones that fall between FFT bins
- **Zero-padding** — interpolates the spectrum (finer bin spacing) without improving resolution

## Open Threads
- [ ] Confirm the K-LC7's I/Q pin order and sign convention against its datasheet (Module 8)
- [ ] Whether I and Q are available at the K-LC7 outputs in the form assumed here, and the STM32 ADC configuration for simultaneous sampling
- [ ] Phase between multiple receive channels for angle of arrival (Module 6 builds directly on complex signals)
- [ ] I/Q in FMCW, where the same ideas apply to range with sign (Module 5)
