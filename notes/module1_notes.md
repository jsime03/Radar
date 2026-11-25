# Module 1: What Radar Fundamentally Is

## The Core Loop

Radar works by sending energy out and listening for the echo — the same basic idea as shouting into a canyon and timing the return, but with radio waves instead of sound.

Why radio waves work well for this:
- Travel at the speed of light (fast, but finite — timing still matters)
- Pass through weather, darkness, smoke, etc. far better than light or sound
- Reflect off metal and other materials in predictable ways

**The four-step loop:**
1. **Transmit** — send RF energy out in a known direction
2. **Reflect** — energy hits an object and scatters; some fraction bounces back toward the radar
3. **Receive** — the antenna picks up the faint returning signal
4. **Interpret** — extract distance, speed, size, angle from the returned signal's timing, strength, and frequency shift

Nearly every radar concept in this curriculum boils down to: *how do we extract more information from the echo, given that the echo is incredibly weak and buried in noise.*

---

## Why the Return Signal Is So Weak: Spreading Loss

Intuition might suggest atmospheric attenuation is the main culprit — but that's a secondary effect for most practical ranges. The dominant effect is **geometry**.

### 1/R⁴ — spreading loss happens twice

- Transmitted energy spreads out over a growing sphere as it travels. Since sphere surface area grows with R², **power density drops as 1/R²** going out.
- The energy that reflects off the target *also* spreads out over a growing sphere on the way back to the radar — **another 1/R²** drop.
- Combined effect: total return signal strength falls off as **1/R⁴**.

**Consequence:** doubling the distance to a target doesn't halve the return signal — it cuts it to **1/16th**. This is why extending radar range is so expensive in transmit power (roughly 16x power needed to double range, all else equal).

### Radar Cross-Section (RCS)

When a wave hits a target, it doesn't reflect like a mirror aimed straight back — it scatters in many directions depending on shape, material, and orientation. Only a fraction of the incident energy heads back toward the radar. RCS ($\sigma$) is the parameter that captures how much.

**Intuition:** RCS is not the object's physical size. It's an *equivalent area* — the size of a hypothetical flat plate that reflects power equally in all directions (isotropically) and would produce the same return signal actually observed. Expressed in m², but that m² is a "what-if" comparison, not real cross-sectional area.

**What makes RCS vary for the same physical object:**
- **Orientation** — a flat panel reflects strongly head-on, weakly at an angle
- **Shape** — corners/edges create "corner reflector" effects that bounce energy straight back regardless of angle (why boat radar reflectors are folded metal corners)
- **Material** — metal reflects strongly; wood/plastic much less; radar-absorbing coatings minimize it
- **Frequency/wavelength** — same object can have very different RCS depending on wavelength relative to object features

**Formal derivation (using the same $S_t$, $S_r$, $\sigma$ notation as the range equation above):**

Recall from the spreading-loss derivation: $S_t$ = incident power density at the target, and the target reflects power $P_{reflected} = S_t \cdot \sigma$, which spreads back to the radar producing power density $S_r$ at the receiver:

$$S_r = \frac{P_{reflected}}{4\pi R^2} = \frac{S_t \cdot \sigma}{4\pi R^2}$$

RCS is *defined* by solving this relationship for $\sigma$ — i.e., asking "how big would $\sigma$ need to be to produce the actually-observed $S_r$, given the incident $S_t$?":

$$\sigma = \frac{4\pi R^2 S_r}{S_t}$$

Formal textbook definition (far-field limit, since near the target the scattered field is messy/near-field):

$$\sigma = \lim_{R \to \infty} 4\pi R^2 \frac{S_r}{S_t}$$

The $R^2$ term exists specifically to cancel the natural 1/R² spreading falloff of the scattered wave, isolating just the target's intrinsic scattering property — independent of how far away it's measured from (in the far field).

**Note:** this is $\sigma$ for *monostatic* radar (transmitter and receiver co-located — true for the K-LC7 and most simple radars). *Bistatic* radar (Tx/Rx in different locations) has an angle-dependent $\sigma$; not relevant to this project but worth knowing the term.

**Practical use — since $\sigma$ varies with orientation, frequency, polarization, etc.:**

1. **Empirical/tabulated values for known target classes** — RCS is measured (e.g. anechoic chamber) and published as reference values engineers use as design assumptions:

   | Target | Typical RCS |
   |---|---|
   | Human body | ~0.5–1 m² |
   | Small drone | ~0.01–0.1 m² |
   | Car | ~10–100 m² (very orientation-dependent) |
   | Bird | ~0.001–0.01 m² |
   | Large truck | ~100+ m² |

2. **Answers two practical design questions:**
   - **Forward design:** given $P_t$, $G$, $\lambda$, what's the max range $R_{max}$ to detect a target of RCS $\sigma$? (rearrange the range equation for $R$)
   - **Feasibility check:** given a receiver noise floor, is the return $P_r$ from a target of RCS $\sigma$ at range $R$ even detectable? (plug into $P_r$ directly, compare to receiver sensitivity)

3. **Real systems treat $\sigma$ statistically, not as one fixed number** — a moving target's RCS fluctuates rapidly (limbs swinging, slight rotation, vibration), so it's modeled as a random variable with a distribution (**Swerling models** being the classic reference). This is advanced/out of scope for Module 1, but it's the reason later radar detection theory works in probabilities (probability of detection, false alarm rate) rather than hard yes/no thresholds.

**Calibration workflow — using a known reference target (ratio method):**

Real receiver hardware has many unknown/hard-to-characterize losses and gains (cable loss, connector loss, amplifier gain, ADC conversion factor, etc.). Rather than characterizing each individually, RCS calibration lumps them all into one unknown system constant $K$ and solves for it using a **reference target with a precisely known $\sigma$** — a metal sphere is the classic choice, since its RCS can be derived exactly from theory (unlike irregular real targets).

*Step 1 — measure the known sphere:* place it at range $R_{cal}$, measure the raw receiver output (power or a proportional voltage/ADC reading) $V_{sphere}$. Since $\sigma_{sphere}$ is known exactly and the received signal scales as $\sigma/R^4$ times system constants:

$$V_{sphere} = K \cdot \frac{\sigma_{sphere}}{R_{cal}^4} \quad\Rightarrow\quad K = \frac{V_{sphere} \cdot R_{cal}^4}{\sigma_{sphere}}$$

$K$ now absorbs every unknown gain/loss in the hardware chain — no need to measure them individually.

*Step 2 — measure the actual unknown target:* same setup, target swapped in (range $R_{target}$), measure $V_{target}$:

$$V_{target} = K \cdot \frac{\sigma_{target}}{R_{target}^4} \quad\Rightarrow\quad \sigma_{target} = \frac{V_{target} \cdot R_{target}^4}{K}$$

*If both measurements are taken at the same range,* the $R^4$ terms cancel and it reduces to a pure ratio:

$$\sigma_{target} = \sigma_{sphere} \cdot \frac{V_{target}}{V_{sphere}}$$

I.e. the target's RCS is the sphere's known RCS scaled by how much stronger/weaker the target's return was compared to the sphere's — all unknown system losses/gains cancel out since they affected both measurements identically. This "known reference + ratio" pattern shows up often in RF/radar measurement generally, not just RCS calibration.

**Note:** RCS is not something derived from first-principles physics for an arbitrary object — it's fundamentally a **calibrated, empirical quantity**, obtained by using known values ($S_t$, $R$, or a reference target's known $\sigma$) to solve for the unknown $\sigma$.

**Takeaway for now:** treat $\sigma$ as a lookup/estimate for the target of interest and plug it into the range equation as a fixed number for back-of-envelope design.

### The Math Behind 1/R⁴ (Spreading Loss Equations)

**One-way spreading, transmit → target**

A transmitter radiating power $P_t$ spreads it over a sphere of surface area $4\pi R^2$, so power density at the target is:

$$S_t = \frac{P_t}{4\pi R^2}$$

With a directional antenna of gain $G$ (real radars always use directional antennas, not isotropic ones):

$$S_t = \frac{P_t G}{4\pi R^2}$$

**Reflection off the target**

The target reflects a portion of that power density back, characterized by radar cross-section $\sigma$ (units: m² — effectively "how many square meters of isotropic reflector this target looks like"):

$$P_{reflected} = S_t \cdot \sigma = \frac{P_t G \sigma}{4\pi R^2}$$

**One-way spreading again, target → receiver**

The reflected power spreads out over another sphere of radius $R$ on the way back to the radar:

$$S_r = \frac{P_{reflected}}{4\pi R^2} = \frac{P_t G \sigma}{(4\pi R^2)^2} = \frac{P_t G \sigma}{16\pi^2 R^4}$$

This is where the explicit $1/R^4$ comes from — two factors of $4\pi R^2$, one for each leg of the trip.

**Received power**

The receive antenna has an effective aperture area $A_e$ that captures some of that returning power density:

$$P_r = S_r \cdot A_e = \frac{P_t G \sigma A_e}{16\pi^2 R^4}$$

This is essentially the radar range equation already, just without formally relating $A_e$ to gain $G$ and wavelength $\lambda$ yet (upcoming).

### Antenna Gain

**General concept (broader than radar):** gain is a common concept across electronics — an output-to-input ratio describing how much something amplifies or redirects a signal. Amplifier/op-amp gain: $G = P_{out}/P_{in}$ or $V_{out}/V_{in}$ (a circuit boosting a signal, drawing real power from a supply). Antenna gain uses the same ratio *logic*, but compares power **density in a favored direction** against a reference distribution (isotropic), not two points in a circuit. Unlike an amplifier, an antenna is passive — gain doesn't create energy, it *redistributes* existing power spatially.

**Intuition:** compare a bare light bulb (isotropic — spreads total light equally in all directions) to a flashlight (same total energy, concentrated into a narrow beam — much brighter in that direction, at the cost of darkness elsewhere). Gain quantifies exactly that redirection.

**Definition — not circular, requires an independent measurement:**

Isotropic reference power density at distance $R$, for transmitted power $P_t$:
$$S_{isotropic} = \frac{P_t}{4\pi R^2}$$

$G$ is *not* solved algebraically from a formula — it's found by actually measuring the real antenna's power density in its favored direction ($S_{directional,\ measured}$, e.g. via a field probe in an anechoic chamber) and comparing to the calculated isotropic reference:

$$G = \frac{S_{directional,\ measured}}{S_{isotropic}}$$

*Worked example:* $P_t = 1$ W, $R = 10$ m → $S_{isotropic} = \frac{1}{4\pi(10)^2} \approx 0.796$ mW/m². If the real antenna measures $S_{directional,\ measured} = 7.96$ mW/m² in its favored direction, $G = 7.96/0.796 = 10$ (10 dB). Once known, $G$ is then used *forward* in $S_t = \dfrac{P_t G}{4\pi R^2}$ to predict power density at any range.

**Design-stage calculation (before building anything) — relating $G$ to physical aperture size:**

$$G = \frac{4\pi A_e}{\lambda^2}$$

- $A_e$ [m²] — antenna's **effective aperture area**, a real physical size (roughly the antenna's physical opening/footprint, times an efficiency factor — real antennas capture/organize slightly less than their full physical area)
- $\lambda$ [m] — operating wavelength

This is the same relationship as $A_e = G\lambda^2/4\pi$ used in the range equation, solved the other direction. **Bigger aperture → higher gain** because a larger aperture organizes the outgoing wave into a tighter, more coherent beam via constructive/destructive interference across the aperture (rigorous treatment comes in Module 6). Gain depends on aperture size *relative to wavelength*, not absolute size — same physical antenna gives different gain at different frequencies, which is why the K-LC7 (24 GHz, $\lambda \approx 12.5$ mm) gets meaningful gain from a physically small PCB antenna.

*Worked design example:* 24 GHz ($\lambda \approx 12.5$ mm), board space for $A_e = 4$ cm² = 0.0004 m²:
$$G = \frac{4\pi(0.0004)}{(0.0125)^2} \approx 32\ (\approx 15\ \text{dB})$$
This gives a design-stage gain estimate before any hardware is built, usable directly in the range equation.

**Connecting to the physical K-LC7 hardware — the patch array:**

The grid of small squares visible on the board are individual **patch antenna elements** — each a small conductive square over a ground plane, itself a tiny antenna. Wired together, they form a **patch array** acting as one combined antenna.

- A single patch has small $A_e$ (roughly its own area) and radiates fairly broadly (low gain, close to isotropic-ish).
- Combining many patches makes the *effective* aperture roughly the area of the **whole array footprint**, not just one square — this is why arrays are used instead of one giant patch (impractical/poor performance at large single-patch size).
- More elements → larger effective $A_e$ → higher gain, directly via $G = 4\pi A_e/\lambda^2$.
- The 2D grid (not just a line) narrows the beam in *both* azimuth and elevation.
- Patches constructively interfere in the favored direction and destructively interfere elsewhere — element spacing (often close to $\lambda/2$) is deliberately chosen relative to $\lambda$ to shape this interference pattern and avoid unwanted side lobes (full rigor in Module 6).

**Takeaway:** that grid of squares on the board *is* the physical embodiment of $A_e$ — its total footprint is roughly what plugs into the gain equation.

### The Classic Radar Range Equation (fully derived)

Substituting $A_e = \dfrac{G\lambda^2}{4\pi}$ into $P_r = \dfrac{P_t G \sigma A_e}{16\pi^2 R^4}$:

$$P_r = \frac{P_t G \sigma}{16\pi^2 R^4} \cdot \frac{G\lambda^2}{4\pi} = \frac{P_t G^2 \lambda^2 \sigma}{64\pi^3 R^4}$$

Since $64\pi^3 = (4\pi)^3$:

$$\boxed{P_r = \frac{P_t\, G^2\, \lambda^2\, \sigma}{(4\pi)^3\, R^4}}$$

This is the classic textbook radar range equation (monostatic, same antenna for Tx/Rx).

| Symbol | Meaning |
|---|---|
| $P_t$ | Transmit power |
| $G$ | Antenna gain (squared — same antenna does double duty) |
| $\lambda$ | Wavelength |
| $\sigma$ | Target RCS |
| $R$ | Range to target |
| $P_r$ | Received power |

**Why $G$ is squared:** the same physical antenna's gain helps twice — once concentrating the outgoing transmit beam (more power density hits the target), and once capturing the returning echo (bigger effective aperture captures more of the weak return). Same $G$, doing double duty.

**Note on $\lambda$'s role (subtle, but internally consistent):** $\lambda$ appears explicitly squared in the numerator here, which can look like it contradicts $G = 4\pi A_e/\lambda^2$ (where *smaller* $\lambda$ with fixed $A_e$ gives *higher* $G$). The resolution: each of the two $G$'s substituted in secretly carries a $1/\lambda^2$ (from $A_e = G\lambda^2/4\pi$), contributing $1/\lambda^4$ worth of wavelength-dependence between them — the explicit $\lambda^2$ in the numerator only partially cancels that, leaving a net $\lambda^2$ in the final numerator. $\lambda$'s influence flows through $G$ twice (hidden) plus once explicitly; they don't fully cancel, and that's expected, not an error.

### Atmospheric attenuation

Real, and matters more at higher frequencies or longer ranges — but for a lot of practical radar work, the 1/R⁴ spreading loss dominates over atmospheric losses.

---

## dB and dBm

**dB — a ratio, not an absolute value.** Always compares two quantities; has no meaning on its own.

$$dB = 10\log_{10}\left(\frac{P_{out}}{P_{in}}\right) \quad \text{(power)} \qquad dB = 20\log_{10}\left(\frac{V_{out}}{V_{in}}\right) \quad \text{(voltage/current)}$$

The factor of 20 (vs. 10) comes from power being proportional to voltage squared ($P = V^2/R$): $10\log_{10}(V_2/V_1)^2 = 20\log_{10}(V_2/V_1)$.

**dBm — an absolute power level**, referenced to a fixed 1 mW:

$$P_{dBm} = 10\log_{10}\left(\frac{P_{mW}}{1\text{ mW}}\right)$$

Reference points:

| Power | dBm |
|---|---|
| 1 mW | 0 dBm |
| 2 mW | 3 dBm |
| 10 mW | 10 dBm |
| 100 mW | 20 dBm |
| 1 W | 30 dBm |

Pattern: **+3 dB ≈ double the power, +10 dB = 10x the power.**

**Why RF/radar engineers live in dBm:** dynamic range is enormous (transmit power ~+30 dBm vs. receiver sensitivity down to -100 dBm or weaker). Since dBm is logarithmic, gains/losses through a signal chain just **add or subtract directly** — no unit conversion or multiplying ratios needed at each stage. This running sum is called a **link budget**.

**Worked link-budget example (illustrative K-LC7-style numbers):**

| Stage | Value |
|---|---|
| Transmitter output power | +10 dBm |
| Cable/connector loss (before antenna) | -1 dB |
| Antenna gain (Tx) | +12 dB |
| Path loss to target + back (spreading, from range equation) | -80 dB |
| Antenna gain (Rx, same antenna) | +12 dB |
| Cable/connector loss (after antenna) | -1 dB |
| **Received power** | $10 - 1 + 12 - 80 + 12 - 1 = \mathbf{-48\ dBm}$ |

**Practical use:** compare $P_r$ to the receiver's **noise floor** (weakest signal detectable above internal receiver noise, e.g. ~-90 dBm for K-LC7-style hardware) to check detectability. -48 dBm vs. -90 dBm noise floor → comfortably detectable, with margin. A farther target (e.g. -100 dB path loss instead of -80) would give $P_r = -68$ dBm — still detectable, but less margin. This is the practical form of the min-detectable-range question raised earlier under RCS.

---


- **Radar cross-section (RCS)** — measure of how much transmitted energy a target reflects back toward the radar; empirical/calibrated quantity, not derived from first principles
- **Spreading loss / 1/R⁴ law** — the combined two-way geometric loss of signal power with distance
- **Radar range equation (complete):** $P_r = \dfrac{P_t G^2 \lambda^2 \sigma}{(4\pi)^3 R^4}$
- **Antenna gain ($G$)** — ratio of an antenna's power density in its favored direction vs. an isotropic radiator with the same input power; found by measurement or calculated from aperture size via $G = 4\pi A_e/\lambda^2$; a *geometric* property of the antenna, not something circuit/amplifier design (op-amps, PAs, LNAs) can increase — those operate on the electrical signal ($P_t$, or how well a weak $P_r$ is heard), not on $G$ itself
- **Effective aperture ($A_e$)** — real physical area (m²) describing how much of an antenna's footprint captures/organizes radiated energy; for arrays, roughly the whole array's footprint
- **dB vs dBm** — dB is always a ratio (10log for power, 20log for voltage/current); dBm is an absolute power level referenced to 1 mW; link budgets sum dB/dBm values directly through a signal chain to get a final received power, compared against receiver noise floor for detectability
- **Calibration sphere / ratio method** — using a target with known $\sigma$ to cancel unknown system gains/losses when measuring an unknown target's RCS

---

## Open Threads for Rest of Module 1
- [ ] How real receivers detect a signal this weak against noise (noise floor concept introduced via link-budget example; full treatment pending — likely ties into Module 2/3)
