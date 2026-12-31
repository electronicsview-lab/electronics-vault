# Cheat Sheet — LDO vs. Buck vs. Hybrid

Quick-reference formulas, real numbers, and selection checklist for stepping DC voltage down.

**Status:** `CONCEPT + SIMULATED` *(not physically bench-tested)*

---

## 1. Core Formulas (Memorize These 3)

| Regulator | Equation | Meaning |
| :--- | :--- | :--- |
| **LDO (Linear)** | `P_LOSS = (V_IN − V_OUT) × I_OUT` | Ignoring tiny quiescent current `I_Q`, every extra volt × load current becomes **heat**. |
| **LDO Efficiency** | `η_LDO ≈ V_OUT / V_IN` | Dropping `12 V → 5 V` can **never** exceed `41.7%` efficiency! |
| **Buck (Switching)** | `P_LOSS = P_OUT × (1/η − 1)` | At `η = 90%`, only ~`11%` of `P_OUT` turns into heat. |
| **Junction Temp** | `T_J = T_A + (P_LOSS × θ_JA)` | If `T_J > T_J(MAX)` (usually `125 °C` or `150 °C`), the IC enters **thermal shutdown** or fails. |

---

## 2. Worked Example (`12 V → 5 V @ 2.0 A`, `P_OUT = 10.0 W`)

| Metric | LDO (Linear) | Buck (`90% η` sync) | Buck (`82% η` async) | Hybrid (`12→6 V` Buck + `6→5 V` LDO) |
| :--- | :---: | :---: | :---: | :---: |
| **Input Power (`P_IN`)** | `24.0 W` | `11.11 W` | `12.20 W` | `13.33 W` |
| **Heat Wasted (`P_LOSS`)** | **`14.0 W`** | **`1.11 W`** | `2.20 W` | **`3.33 W`** (`1.33 W + 2.00 W`) |
| **Efficiency (`η`)** | `41.7%` | **`90.0%`** | `82.0%` | `75.0%` |
| **Typical Output Ripple** | `~10–50 µVRMS` | `~10–50 mVpp` | `~20–80 mVpp` | **`~10–100 µVpp`** *(after LDO PSRR)* |
| **Bare TO-220 (`θ_JA = 40 °C/W`, `T_A = 25 °C`)** | `T_J = 585 °C` *(impossible!)* | Cool | Cool | LDO stage: `2.0 W` *(small heatsink / copper pad)* |

---

## 3. Common Mistakes to Avoid
1. **Putting an LM7805 on `12 V → 5 V @ 1–2 A` without calculating `P_LOSS`:** Even `1 A` burns `7 W` — far hotter than a bare TO-220 can survive.
2. **Ignoring LDO dropout headroom in a Hybrid stage:** Always leave `V_IN − V_OUT > V_DROPOUT(max)` across worst-case **buck tolerance + max load + high ambient temperature** (e.g., `45–55 °C` inside an enclosure).
3. **Powering high-gain audio / 16–24 bit ADC / RF directly from an unfiltered Buck:** Switching ripple & harmonics couple straight into your signal floor.
4. **Assuming every LDO kills 500 kHz Buck ripple equally:** Check the **PSRR vs. frequency graph** in the datasheet — cheap older LDOs drop to `<20 dB` PSRR above `100 kHz`! Use a small LC-Pi or ferrite bead filter + high-frequency PSRR LDO when needed.

---

## 4. Fast Decision Checklist
- [ ] **Big voltage drop or high current** (MCU, LEDs, relays, motors, battery-powered IoT)? → **Buck**
- [ ] **Low drop, low current, or ultra-clean rail** (audio, op-amps, precision ADC, sensors, RF)? → **LDO**
- [ ] **Both high drop/current AND ultra-low noise?** → **Hybrid (Buck → LDO)** with verified dropout headroom & datasheet PSRR!
