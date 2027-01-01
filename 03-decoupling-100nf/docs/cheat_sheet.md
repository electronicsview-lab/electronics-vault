# Cheat Sheet — Decoupling Capacitors (`100 µF` vs. `100 nF` & PCB Placement)

Quick-reference formulas, parasitic models, placement rules, and anti-resonance notes.

**Status:** `CONCEPT + SIMULATED` *(LTspice 26.1.1 `.ac` sweep — not physically bench-tested)*

---

## 1. Real Capacitor Model & Core Formulas
Every real capacitor is actually a **series RLC circuit**: `C` (desired capacitance) + **`ESR`** (series resistance) + **`ESL`** (series inductance from leads, package, vias, and traces).

| Parameter | Equation | What It Tells You |
| :--- | :--- | :--- |
| **Impedance Magnitude** | `|Z(f)| = √(ESR² + (2πf·ESL − 1/(2πf·C))²)` | The famous **V-curve**! |
| **Self-Resonant Frequency (`SRF`)** | `f_SRF = 1 / (2π√(ESL · C))` | Below `f_SRF` = capacitor; **above `f_SRF` = INDUCTOR!** |
| **Trace Inductance Rule of Thumb** | `≈ 0.5 – 1.0 nH / mm` *(depends on GND plane height!)* | A `20 mm` trace adds **~10–20 nH** — destroying MHz decoupling! |

---

## 2. Verified LTspice 26.1.1 Comparison (`100 Hz → 100 MHz`)

| Capacitor Model | `C` / `ESR` / `ESL` | `f_SRF` | `|Z|` @ `1 kHz` | `|Z|` @ `15.9 MHz` | `|Z|` @ `50 MHz` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`100 µF` Electrolytic** *(radial leaded)* | `100 µF` / `0.25 Ω` / `8 nH` | `178 kHz` | **`1.61 Ω`** | `0.838 Ω` *(inductive!)* | `2.53 Ω` |
| **`100 nF` X7R `0603`** *(short vias)* | `100 nF` / `0.03 Ω` / `1.0 nH` | **`15.92 MHz`** | `1,592 Ω` | **`0.031 Ω` (`31 mΩ`)** | **`0.284 Ω`** |
| **`100 µF ‖ 100 nF`** *(parallel)* | Combined | Full band | **`1.61 Ω`** | **`0.031 Ω`** | **`0.284 Ω`** |
| **`100 nF` `+20 mm` away** *(+20 nH trace)* | `100 nF` / `0.03 Ω` / `21 nH` | `3.47 MHz` | `1,592 Ω` | **`1.998 Ω` (`64× worse!`)** | `6.57 Ω` |

*(Illustrative typical parasitics; exact ESR/ESL depend on manufacturer datasheet, package size, voltage derating, and plane stackup.)*

---

## 3. Four Real-World PCB Layout Rules
1. **Place `100 nF` RIGHT next to the IC `VDD`–`GND` pin pair** (target `< 2–3 mm` trace + direct via to solid GND plane).
2. **Smaller package = lower ESL** (`0402` ≈ `0.4–0.6 nH`, `0603` ≈ `0.8–1.0 nH`, leaded ≈ `5–10 nH`).
3. **Watch DC-bias derating on Class-II ceramics (X5R/X7R):** A `100 nF / 10 V` cap biased at `5 V` can lose `30–60%` of its real capacitance — pick `≥2×` voltage rating!
4. **Watch anti-resonance (`4.46 MHz` peak = `0.37 Ω` here):** Whenever you parallel a low-ESR ceramic with an inductive bulk cap, a parallel LC peak forms between their SRFs. Moderate bulk ESR (electrolytic/tantalum/polymer) actually helps *damp* that peak!
