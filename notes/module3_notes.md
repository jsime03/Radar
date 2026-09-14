# Module 3: Doppler Physics and CW Radar

## The Physical Picture

If a target is moving, each successive reflected wavefront travels a slightly different distance than the one before it:
- **Approaching target:** each wavefront has less distance to cover than the last → wave is **compressed** → frequency **increases**
- **Receding target:** each wavefront travels farther than the last → wave is **stretched** → frequency **decreases**

This is the **Doppler effect** — same phenomenon as an ambulance siren sounding higher-pitched approaching and lower-pitched receding.

## Building the Doppler Formula from Dimensional Reasoning

Two things should intuitively affect the size of the frequency shift: how fast the target moves ($v$), and the wavelength being used ($\lambda$).

**Dimensional analysis:**
$$\frac{v}{\lambda} = \frac{\text{m/s}}{\text{m}} = \frac{1}{\text{s}} = \text{Hz}$$

$v/\lambda$ has units of frequency — it represents **how many wavelengths' worth of distance the target covers per second**. Each full wavelength of distance covered corresponds to roughly one cycle of phase shift in the reflected wave.

**Connecting to distance-over-time reasoning:** wavelengths covered $= \dfrac{v \cdot t}{\lambda}$; dividing by $t$ (to get "per unit time," i.e. a frequency) gives $\dfrac{v \cdot t/\lambda}{t} = \dfrac{v}{\lambda}$ — the $t$ cancels, which is why velocity alone (already "per second") is enough, without needing to track time explicitly.

So: $f_d \propto \dfrac{v}{\lambda}$ is the core physical relationship — but two more pieces are needed for the complete radar-specific formula.

## Piece 1 — Factor of 2 (Round Trip)

Radar is a monostatic, two-way trip: the outgoing wave experiences a Doppler-related compression approaching the moving target, and the *reflection itself* experiences a second compression on the way back (the target acts like a moving source re-radiating the wave). Two compounding shifts, not one — same "it happens twice" logic as the two-way spreading loss in the range equation (Module 1).

$$f_d = \frac{2v}{\lambda}$$

This is why radar's round-trip geometry differs from a one-way Doppler case like a siren (single shift straight to the ear).

## Piece 2 — The Angle Term (cos θ)

Only the **radial velocity** (component of motion directly toward/away from the radar) produces a Doppler shift. A target moving perpendicular to the line of sight isn't getting closer or farther at that instant → zero Doppler shift.

**Standard convention:** $\theta$ = angle between the target's velocity vector and the line of sight (radar-to-target line).
- $\theta = 0°$ (moving directly along line of sight) → **maximum** shift → need $\cos(0°) = 1$ ✓
- $\theta = 90°$ (moving perpendicular) → **zero** shift → need $\cos(90°) = 0$ ✓

$\cos\theta$ satisfies both boundary conditions correctly with this angle convention. (Using $\sin\theta$ would give the *opposite*, wrong behavior with this same angle definition — sin would only be correct if $\theta$ were instead measured from the perpendicular rather than from the line of sight; $\sin\theta = \cos(90°-\theta)$, so both descriptions can work depending on the reference axis chosen. Radar convention measures from the line of sight, hence cosine.)

## The Complete Doppler Radar Equation

$$\boxed{f_d = \frac{2v\cos\theta}{\lambda}}$$

Where $v$ = target's total speed, $\theta$ = angle between velocity vector and radar's line of sight, $\lambda$ = radar wavelength.

**Practical use:** $\lambda$ is a known design constant (set by the radar's operating frequency); $f_d$ is measured directly as the mixer's beat-frequency output (Module 2). Rearranging for $v$ turns the radar into a velocity sensor — this is the entire point of Doppler radar.

## CW (Continuous Wave) Radar — What It Can and Can't Do

**Doppler measurement works fine with plain CW:** Doppler is a continuous comparison of transmitted vs. received frequency — it needs no distinguishing marker or timing feature in the wave, so an unmodulated, unchanging sine wave works perfectly well for velocity measurement. (Real-world example: some police speed guns are CW radar.)

**But CW radar structurally cannot measure range.** Range measurement fundamentally requires timing — "how long did it take for something to go out and come back," then distance = (speed of light × delay)/2. A CW radar transmits a single, unchanging, featureless sine wave forever — there's no identifiable marker in the waveform to say "this part of the echo left this long ago." Every part of the wave looks identical to every other part (analogous to shouting one continuous unbroken tone into a canyon instead of a sharp "hey!" — the echo blends seamlessly into the ongoing sound).

**A second, subtler limitation — velocity/angle ambiguity:** since $v$ and $\theta$ are combined into a single measured $f_d = \dfrac{2v\cos\theta}{\lambda}$, a slow target moving directly at the radar ($\theta \approx 0°$, small $v$) can produce the *same* $f_d$ as a faster target moving at more of an angle (larger $\theta$, bigger $v$, but the same $v\cos\theta$ product). A single CW Doppler measurement cannot distinguish these two physically different situations.

**Root cause of both limitations:** an unmodulated, unchanging wave carries no "marker" usable for extracting timing or disambiguating geometry.

**Motivates Module 5 (FMCW):** deliberately modulating the transmitted signal in a known, predictable way over time (a swept chirp) provides the distinguishing marker needed to recover range, and helps resolve some velocity ambiguity as well.

---

## Terms Introduced So Far
- **Doppler effect** — frequency shift of a wave due to relative motion between source/reflector and observer
- **Radial velocity** — the component of a target's velocity directly toward/away from the radar; the only component that produces Doppler shift
- **Doppler radar equation** — $f_d = \dfrac{2v\cos\theta}{\lambda}$
- **CW (continuous wave) radar** — transmits a single unmodulated frequency; measures velocity precisely but cannot measure range, and has velocity/angle ambiguity
- **FMCW (frequency-modulated continuous wave)** — introduces a deliberate, known frequency sweep (chirp) to solve CW's range-measurement limitation (full treatment in Module 5)

---

## Open Threads for Rest of Module 3
- [ ] Deeper treatment of the velocity/angle ambiguity problem and how real systems handle it
- [ ] Any additional CW radar architecture details relevant to the K-LC7 (if applicable)
- [ ] Transition into Module 4 (I/Q demodulation) — likely needed to fully resolve direction-of-motion (approaching vs. receding) ambiguity, which hasn't been addressed yet
