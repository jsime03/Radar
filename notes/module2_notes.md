# Module 2: Mixers and Homodyne Detection

## Why Mixers Are Needed

The K-LC7 transmits/receives at 24 GHz — far too fast to sample or process directly with an ADC or microcontroller (STM32). A **mixer** shifts the information riding on that 24 GHz wave down to a much lower, manageable frequency (kHz–low MHz range) that an STM32's ADC can actually sample.

## Beat Frequencies — the Intuition

Two tones close in frequency played together produce an audible slow pulsing ("wah-wah-wah") — the **beat frequency**, which is the *difference* between the two tones becoming its own perceivable signal. A mixer does the electronic equivalent: feed it two signals, and it produces new signals at their **sum** and **difference** frequencies.

## Stationary vs. Moving Targets

- **Stationary target:** echo returns at (essentially) the exact same frequency as transmitted — only delayed in time and weakened. Mixing Tx against Rx gives a difference frequency of **0 Hz** ("DC"). Amplitude/phase of this still carries information (relevant to range/phase measurement later).
- **Moving target:** the echo's frequency is shifted by the **Doppler effect** — compressed (higher) if approaching, stretched (lower) if receding. Mixing against the original Tx signal gives a **nonzero Doppler difference frequency**, directly proportional to target velocity. This is the basis of Doppler radar (Module 3).

**Key idea:** the mixer always outputs sum/difference frequencies regardless of *why* the inputs differ — stationary gives 0 Hz difference, motion gives a nonzero Doppler difference. Same mixer, same math, different physical situations.

## The Math: Why Multiplication Produces Sum/Difference Frequencies

A mixer works by **multiplying** two input signals (not adding). For two cosine waves:

$$\cos(2\pi f_1 t) \times \cos(2\pi f_2 t) = \frac{1}{2}\left[\cos(2\pi (f_1 - f_2) t) + \cos(2\pi (f_1 + f_2) t)\right]$$

(product-to-sum trig identity) Multiplying two single-frequency tones creates two *new* frequencies not present in either original signal: the difference ($f_1 - f_2$) and the sum ($f_1 + f_2$). This is the literal mathematical mechanism behind the beat-frequency intuition above.

**Applied to homodyne radar:**
- $f_1$ = transmitted signal frequency (generated locally)
- $f_2$ = received echo frequency (delayed, weakened, possibly Doppler-shifted)
- Output: $f_1 - f_2$ (low-frequency difference — the useful signal) and $f_1 + f_2$ (sum, ~48 GHz for a 24 GHz radar — useless, filtered out)

**Practical mixer + filter combo:**
1. Multiply Tx copy × Rx echo → produces both sum and difference frequencies
2. Low-pass filter → discards the high sum frequency, keeps the low difference frequency
3. Result: a low-frequency (kHz-range) signal the STM32's ADC can sample

## Homodyne vs. Heterodyne

- **Homodyne:** the mixer's reference signal comes from the **same local oscillator** that drives the transmitter — one oscillator does double duty. This is what the K-LC7 does.
- **Heterodyne:** a **separate, deliberately different** oscillator is introduced specifically to shift the received signal to a convenient intermediate frequency (IF) — common in traditional radio receivers' "IF stage."

**The distinction is about the *source* of the reference signal, not whether the instantaneous frequencies happen to differ.**

**FMCW is still homodyne, despite involving a frequency difference:** in FMCW, the transmitted signal is a continuously swept **chirp**. Because the echo takes nonzero time to travel out and back, by the time it returns the transmitter has moved further along the sweep — so the echo (carrying an earlier frequency) gets mixed against the *currently* transmitting (now different) frequency. This frequency gap is what produces the FMCW beat frequency used for ranging (Module 5) — but both signals still trace back to the same swept oscillator, so it remains homodyne. The difference arises *incidentally* from time delay + a chirping source, not from intentionally introducing a second reference oscillator.

## Real Mixer Circuits

- **Diode mixers** — simplest approach; diodes are inherently nonlinear, and driving a nonlinear device with two signals naturally produces sum/difference frequency products. Cheap, common in simple RF hardware.
- **Gilbert cell mixers** — transistor-based, more precise multiplication, better port isolation and linearity. Common in integrated RF chips.

On the K-LC7, the mixer is **integrated into the radar module's RF front-end chip** along with the oscillator, amplifiers, and antenna interface — not a separate component to wire up. You get power in, low-frequency (IF/baseband) output pin(s) out.

## Full Signal Chain (Homodyne Radar, End to End)

1. **Oscillator** generates the 24 GHz signal
2. Signal splits: one path → **transmit antenna**; other path tapped off as the **mixer's reference input**
3. **Receive antenna** picks up the weak echo → typically through an **LNA** (low-noise amplifier) first
4. **Mixer** multiplies amplified echo against the reference tap → sum + difference frequencies
5. **Low-pass filter** removes the high sum frequency, keeps the low difference frequency
6. Resulting **IF/baseband signal** feeds the STM32's ADC

**Why the LNA comes before the mixer:** mixers are inherently somewhat noisy/lossy. Amplifying the weak echo *before* it passes through a lossy stage gives much better overall signal quality than amplifying after — a general noise-figure-minimization principle in RF receiver chain design, not radar-specific.

## Low-Pass Filter Cutoff — the Design Tradeoff

- **Cutoff too low:** real signal content above the cutoff (e.g. a fast-moving target's high Doppler/beat frequency) gets attenuated/removed along with the sum frequency — the radar effectively goes blind to that target. Directly limits **maximum detectable velocity**.
- **Cutoff too high:** fails to adequately reject the sum frequency (~48 GHz) and other high-frequency content, letting it leak through to the ADC. This unfiltered high-frequency content can **alias** — fold back down and appear as false low-frequency signals, corrupting the real Doppler/beat measurement.

**The tradeoff:** cutoff must sit comfortably above the highest real Doppler/beat frequency expected (don't lose real signal) but comfortably below the sum frequency / high-frequency garbage (don't let aliasing content through). Tuned per application based on expected target velocities.

## Aliasing

Sampling a continuous signal at discrete points throws away everything between samples. If the signal changes too fast relative to the sample rate, the discrete samples can't distinguish the real high-frequency signal from a much lower-frequency signal that happens to pass through the same sample points — both look identical to the ADC.

**Formula for the apparent (aliased) frequency:**

$$f_{alias} = |f_{true} - n \cdot f_{sample}|$$

for whichever integer $n$ brings the result closest to 0.

**Worked example:** true signal at 800 Hz, sampled at 1000 Hz → $f_{alias} = |800 - 1000| = 200$ Hz. The fast 800 Hz signal and a genuine 200 Hz signal produce identical values at the 1 kHz sample points — indistinguishable after sampling.

**Nyquist criterion:** sample rate must be at least 2x the highest frequency present ($f_{sample} \geq 2f_{true}$) — this guarantees no integer $n$ can fold the true frequency down into the band of interest, preventing aliasing.

**Anti-aliasing filter:** the practical consequence — the low-pass filter before the ADC must aggressively reject anything above the ADC's Nyquist limit (half the sample rate). Unfiltered high-frequency content (leftover sum frequency, noise) can fold down and masquerade as a fake Doppler/beat signal, corrupting the measurement with no way to distinguish real from fake after the fact. Standard, required stage before any ADC in precision measurement systems generally.

---

## Terms Introduced So Far
- **Mixer** — circuit that multiplies two input signals, producing sum and frequency difference outputs
- **Beat frequency** — the audible/observable difference frequency between two close tones
- **Homodyne** — mixing against a reference from the same local oscillator that drives the transmitter (what the K-LC7 does; FMCW included)
- **Heterodyne** — mixing against a deliberately separate, independent reference oscillator (traditional radio IF stage)
- **IF (intermediate frequency) / baseband signal** — the low-frequency mixer output after filtering, fed to the ADC
- **LNA (low-noise amplifier)** — boosts the weak received echo before the mixer, to minimize added noise
- **Anti-aliasing filter** — low-pass filter before the ADC that rejects content above the Nyquist limit
- **Aliasing** — high-frequency content folding down and appearing as false low-frequency signal after sampling
- **Nyquist criterion** — sample rate must be ≥ 2x the highest frequency present to avoid aliasing

---

## Open Threads for Rest of Module 2
- [ ] Deeper look at diode vs. Gilbert cell mixer tradeoffs (if relevant to K-LC7's actual internals)
- [ ] Connect filter cutoff / Nyquist choices to actual K-LC7 + STM32 ADC specs once available
- [ ] Full treatment of Doppler frequency math (deferred to Module 3)
