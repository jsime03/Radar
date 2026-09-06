Module 0 — RF foundations refresher
What "24 GHz" actually means physically, wavelength vs frequency, why radar uses microwaves specifically, what a patch antenna does, and the difference between near-field and far-field (so the beamwidth numbers in the datasheet make sense).

Module 1 — What radar fundamentally is
The transmit → reflect → receive loop. What a "target" does to a wave (reflection, radar cross-section, why bigger/metallic objects reflect better). Why radar can sense things cameras/lidar can't (through fog, no ambient light needed). The radar range equation, in simple form.

Module 2 — Mixers and the "why" of homodyne detection
This is the linchpin for everything else. What a mixer physically does to two signals (the trig identity), why multiplying a received echo by a copy of the transmitted signal collapses 24 GHz down to something you can sample, and why this specific design (no separate LO) is called homodyne/direct-conversion.

Module 3 — Doppler and CW radar
Why a moving target shifts frequency, deriving the Doppler formula from first principles (this will feel very familiar given your optics background), and what "beat frequency" means in practice — this is your first fully worked example (K-LC7 in CW mode).

Module 4 — I/Q demodulation and complex signals
Why one mixer output isn't enough to tell direction, what the 90° phase shift network does, and how to think of I and Q as the real/imaginary parts of a single complex signal (this reframes a lot of the DSP later).

Module 5 — FMCW radar and ranging
What a "chirp" is, why sweeping frequency linearly lets you extract distance from a beat frequency, and the tradeoffs (sweep bandwidth vs range resolution, sweep time vs max unambiguous range).

Module 6 — Antenna arrays and angle of arrival
Two-element interferometry, why spacing and wavelength together set your angular resolution and ambiguity, and how this connects back to the K-LC7's dual Rx antennas.

Module 7 — The digital signal processing chain
Sampling/Nyquist as applied here, why you window before an FFT, how you actually pull a beat frequency and a phase value out of real sampled data, and how the datasheet's noise/sensitivity specs translate into "how far can I actually detect something."

Module 8 — Putting it all together on the K-LC7 + STM32
Revisiting the spec sheet and the signal chain diagram from before, this time with every number meaning something to you, plus the practical firmware architecture (ADC sampling strategy, generating the chirp, running the FFT on an STM32).