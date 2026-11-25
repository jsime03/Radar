# Module 0: RF Foundations

> Status: reference sheet drafted for review. Not yet worked through question-by-question in a session, so treat the "Open Threads" and "Check Yourself" sections as the confirmation gate before calling this module final.

Notation matches Modules 1–3: $c$, $f$, $\lambda$, $G$, $A_e$, $R$, $D$.

---

## 1. Frequency, Wavelength, and the Speed of Light

A radio wave is an oscillating electromagnetic field travelling at $c$ in free space. Frequency $f$ (cycles per second) and wavelength $\lambda$ (distance travelled per cycle) are tied together:

$$c = f\lambda \qquad\Longrightarrow\qquad \lambda = \frac{c}{f}, \qquad c \approx 3\times10^{8}\ \text{m/s}$$

Period of one cycle: $T = 1/f$.

| $f$ | $\lambda$ | Where you meet it |
|---|---|---|
| 1 MHz | 300 m | AM radio |
| 100 MHz | 3 m | FM radio |
| 1 GHz | 30 cm | Cellular / GPS band |
| 2.4 GHz | 12.5 cm | Wi-Fi / Bluetooth |
| **24 GHz** | **12.5 mm** | **K-LC7** |
| 77 GHz | 3.9 mm | Automotive radar |

**K-LC7:** $\lambda = \dfrac{3\times10^{8}}{24\times10^{9}} = 12.5\ \text{mm}$.

### Wave number and phase

$$k = \frac{2\pi}{\lambda}\ \text{[rad/m]}, \qquad \phi = kR = \frac{2\pi R}{\lambda}$$

Travelling a distance $R$ delays the wave's phase by $\phi$. One full wavelength of travel is $2\pi$ of phase.

### Wavelength inside a PCB (guided wavelength)

In a dielectric, the wave slows down and $\lambda$ shrinks:

$$\lambda_g = \frac{\lambda_0}{\sqrt{\epsilon_{eff}}}$$

$\lambda_0$ is the free-space value. $\epsilon_{eff}$ is the effective relative permittivity seen by the fields (between $1$ and the substrate's $\epsilon_r$). This is why PCB antenna features are smaller than the free-space $\lambda$ would suggest.

### Preview (used in Modules 2–3): phase and tiny motion

The radar's round trip covers $2R$, so the echo phase is

$$\phi_{echo} = \frac{2\pi (2R)}{\lambda} = \frac{4\pi R}{\lambda}$$

A full $2\pi$ of echo phase change happens when the target moves $\Delta R = \lambda/2 = 6.25\ \text{mm}$ at 24 GHz. That sensitivity to millimeter-scale motion is why short wavelengths are so good for Doppler sensing.

---

## 2. Why a Short Wavelength Helps: Antenna Size

From Module 1:

$$G = \frac{4\pi A_e}{\lambda^2}$$

Gain depends on aperture size **relative to $\lambda$**. For a fixed target gain, the required $A_e$ scales with $\lambda^2$. Moving from 2.4 GHz to 24 GHz shrinks $\lambda$ by $10\times$ and the required area by $100\times$. That is how a thumb-sized PCB gets useful gain at 24 GHz.

---

## 3. Patch Antennas

**Structure:** a flat conductive rectangle (the patch) on top of a dielectric substrate, over a continuous ground plane on the other side. It is fed by a microstrip line or probe.

**How it radiates:**
- The patch behaves like a resonant cavity. Its length $L$ is about half a guided wavelength.
- Fields build up between the patch and the ground plane. At the two open ends (the radiating edges), the fringing fields leak out.
- The two edges radiate in phase, which gives a beam pointing **broadside**, perpendicular to the board.

**First-pass sizing:**

$$L \approx \frac{\lambda_0}{2\sqrt{\epsilon_{eff}}} - 2\Delta L$$

$\Delta L$ is a fringing-field extension at each edge, so the physical patch is slightly shorter than $\lambda_g/2$.

*Illustrative example (made-up substrate, not K-LC7 data):* with $\epsilon_{eff} \approx 2.9$, $\lambda_g = 12.5\ \text{mm}/\sqrt{2.9} \approx 7.3\ \text{mm}$, so $L \approx 3.7\ \text{mm}$ before the fringing correction.

**Key properties:**
- **Single patch:** broad beam and modest gain. Typical values are a few dBi, roughly 5–8 dBi.
- **dBi:** gain in dB relative to an isotropic radiator, $G_{dBi} = 10\log_{10} G$.
- **Polarization:** a simple rectangular patch is linearly polarized. Transmit and receive patches must share polarization, or the echo is attenuated.
- **Array of patches:** the combined footprint acts as one large $A_e$. More patches give a larger $A_e$, a narrower beam, and higher $G$. Spacing is on the order of $\lambda/2$ (the interference details are Module 6).

**K-LC7:** the grid of small squares on the board is a patch array. Its total footprint is roughly the $A_e$ that goes into $G = 4\pi A_e/\lambda^2$.

---

## 4. Near Field vs. Far Field

An antenna of largest dimension $D$ produces different field behavior at different distances.

| Region | Approx. extent | Behavior |
|---|---|---|
| Reactive near field | $R < 0.62\sqrt{D^3/\lambda}$ | Energy stored and exchanged with the antenna. $E$ and $H$ are not a clean travelling wave. |
| Radiating near field (Fresnel) | up to $2D^2/\lambda$ | Radiating, but the pattern still changes with distance. |
| **Far field (Fraunhofer)** | $R > \dfrac{2D^2}{\lambda}$ | Pattern is independent of $R$. Locally a plane wave. Power density falls as $1/R^2$. |

**Far-field distance:**

$$R_{ff} = \frac{2D^2}{\lambda}$$

Far field also requires $R \gg \lambda$ and $R \gg D$.

**Why it matters for radar:** every equation in Module 1 assumes far field. That includes $S_t = P_tG/4\pi R^2$, the $1/R^4$ law, and a single well-defined $G$ and $\sigma$. Inside $R_{ff}$ those formulas are only approximate.

*Illustrative example (assumed array size, not a K-LC7 datasheet value):* for $D = 3\ \text{cm}$ at 24 GHz,

$$R_{ff} = \frac{2(0.03)^2}{0.0125} \approx 0.14\ \text{m}, \qquad R_{reactive} = 0.62\sqrt{\frac{(0.03)^3}{0.0125}} \approx 2.9\ \text{cm}$$

So at $\lambda = 12.5$ mm the far field begins at roughly 14 cm. Targets beyond that are comfortably in far field. Replace $D$ with the real array dimension from the datasheet or board.

---

## Terms Introduced So Far
- **Wavelength ($\lambda$)** — distance per cycle, $\lambda = c/f$
- **Wave number ($k$)** — $2\pi/\lambda$, phase per meter
- **Guided wavelength ($\lambda_g$)** — wavelength inside a dielectric, $\lambda_0/\sqrt{\epsilon_{eff}}$
- **Patch antenna** — resonant conductive rectangle over a ground plane; radiates broadside from its edges
- **Broadside** — direction perpendicular to the antenna plane
- **dBi** — gain relative to an isotropic radiator
- **Polarization** — orientation of the electric field; TX and RX must match
- **Near field / far field** — regions around an antenna; the Module 1 equations assume far field
- **Far-field distance ($R_{ff}$)** — $2D^2/\lambda$

---

## Check Yourself (confirmation gate)
1. Compute $\lambda$ at 24.125 GHz. How far must a target move to change the echo phase by $2\pi$?
2. Why does the same physical antenna have higher gain at 24 GHz than at 2.4 GHz?
3. Why is the patch length about $\lambda_g/2$ and not $\lambda_0/2$?
4. Which Module 1 equations break down inside the near field, and why?

## Open Threads for Module 0
- [ ] Confirm the actual K-LC7 array dimensions and substrate from the datasheet, then replace the illustrative numbers above
- [ ] Work through the patch resonance and fringing picture interactively (currently only stated)
- [ ] Beam pattern / half-power beamwidth, which is deferred to Module 6
