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

### Atmospheric attenuation

Real, and matters more at higher frequencies or longer ranges — but for a lot of practical radar work, the 1/R⁴ spreading loss dominates over atmospheric losses.

---

## Terms Introduced So Far
- **Radar cross-section (RCS)** — measure of how much transmitted energy a target reflects back toward the radar; empirical/calibrated quantity, not derived from first principles
- **Spreading loss / 1/R⁴ law** — the combined two-way geometric loss of signal power with distance
- **Range equation** — partially derived ($P_r = P_tG\sigma A_e/16\pi^2R^4$); full classic form still pending $A_e \leftrightarrow G,\lambda$ substitution
- **Antenna gain ($G$)** — ratio of an antenna's power density in its favored direction vs. an isotropic radiator with the same input power; found by measurement or calculated from aperture size via $G = 4\pi A_e/\lambda^2$
- **Effective aperture ($A_e$)** — real physical area (m²) describing how much of an antenna's footprint captures/organizes radiated energy; for arrays, roughly the whole array's footprint
- **dB vs dBm** — dB is always a ratio (10log for power, 20log for voltage/current); dBm is an absolute power level referenced to 1 mW — still need to fold dBm reference table into notes
- **Calibration sphere / ratio method** — using a target with known $\sigma$ to cancel unknown system gains/losses when measuring an unknown target's RCS

---

## Open Threads for Rest of Module 1
- [ ] Relate effective aperture $A_e$ to antenna gain $G$ and wavelength $\lambda$ to get the full classic radar range equation (still pending — gain refresher came first)
- [ ] Why $\lambda$ shows up in $A_e = G\lambda^2/4\pi$ (partially answered via aperture-vs-wavelength intuition; revisit formally)
- [ ] dBm reference table / link-budget dB math — flagged as important, not yet added to notes
- [ ] How real receivers detect a signal this weak against noise (preview of what's coming later)
