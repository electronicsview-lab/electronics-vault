# Cheat Sheet — Reverse Polarity Protection (`Diode vs. P-MOSFET`)

Quick-reference guide, pin orientation rules, real IC examples, and deadly traps to check before ordering a PCB.

**Status:** `CONCEPT + SIMULATED` *(LTspice 26.1.1 — not physically bench-tested)*

---

## 1. Worked Comparison (`12 V` Input, `2.0 A` Load)

| Method | Voltage Drop | Heat Loss | vs. P-MOSFET | Reverse Fault (`−12 V`) |
| :--- | :---: | :---: | :---: | :---: |
| **Silicon 3 A Diode** (`1N5408`-class) | `0.905 V` | `1.81 W` | `29× hotter` | `30 nA` blocked |
| **Schottky 3 A Diode** (`1N5822`-class)* | `0.415 V` | `0.83 W` | `13× hotter` | `25 µA` leakage |
| **P-MOSFET** (`~15.5 mΩ`, e.g., `AO4407A` / `IRF4905`) | **`0.031 V`** | **`0.062 W`** | **WINNER** | **`10 nA` (`−60 nV`) blocked** |

*\*Note: Real `MBRS360` (60 V, 3 A SMC Schottky) has max `V_F ≈ 0.74–0.76 V @ 3 A / 25 °C` (`~0.50–0.65 V @ 2 A` typical); lower-voltage 40 V Schottkys like `1N5822` drop closer to `~0.41–0.45 V @ 2 A`.*

---

## 2. How to Wire a High-Side P-MOSFET Correctly (Do NOT Flip D & S!)
* **Battery `+` (`V_IN`) → `DRAIN` (D)**
* **Load `+` (`V_OUT`) → `SOURCE` (S)**
* **Gate (`G`) → `GND` via `100 kΩ` pull-down resistor**
* **12 V Zener Clamp (`D_Z`):** **Cathode → `SOURCE`**, **Anode → `GATE`**

Why it works:
1. At `+12 V` power-on, the **body diode** (`Drain → Source`) conducts first and pulls `Source` up to `~11.3 V`.
2. Since `Gate` is pulled down toward `GND`, **`V_GS = V_G − V_S ≈ −11.3 V`** turns the P-channel ON hard, shorting out the body diode with `R_DS(on)`!
3. At `−12 V` reversed input, the body diode is **reverse-biased** and `V_GS ≈ 0 V` → **both paths are OFF (`10 nA`!)**.

---

## 3. Two Real-World Traps (Check Both!)
1. **Trap #1 — Gate Oxide Blowout (`V_GS(max)`):**
   - Many P-MOSFETs only survive `|V_GS| ≤ 12 V` or `±20 V` (e.g., `AO4407A` = `±20 V`).
   - Connecting a **`24 V` supply** with Gate straight to GND puts **`V_GS = −24 V`**, destroying the MOSFET!
   - **Fix:** Add a **`10 V–12 V` Zener diode** (`Cathode → S`, `Anode → G`) + **`100 kΩ`** resistor (`G → GND`). At `+24 V`, LTspice shows **`V_GS = −11.90 V`**, Zener current **`121 µA` (`~1.4 mW`)** — rock solid!
   - *(Also remember: for low-voltage rails like `3.3 V`, pick a **logic-level P-MOSFET** rated `R_DS(on)` at `V_GS = −2.5 V`, e.g., `AO3401A` — standard `-10 V` MOSFETs barely turn ON at `3.3 V`!)*
2. **Trap #2 — Reverse Current Back-Feed:**
   - A simple P-MOSFET blocks a **reversed battery**, **NOT** current flowing backward from a charged output battery/supercap into a shorted input (`V_IN = 0 V`) because the ON channel conducts symmetrically both ways!
   - If you need true **ideal-diode** back-feed blocking (OR-ing / hot-swap), use a dedicated **ideal diode controller** (e.g., `LM74700` / `LTC4359` / back-to-back MOSFETs).

---

## 4. Common Real Parts (Datasheet Reference Values)
- **`AO4407A`** (`SOIC-8`): `-30 V`, `V_GS = ±20 V`, `R_DS(on) ≤ 13.5 mΩ @ −10 V` *(stock KiCad `SOIC-8`)*
- **`IRF4905`** (`TO-220`): `-55 V`, `V_GS = ±20 V`, `R_DS(on) ≤ 20 mΩ @ −10 V` *(stock KiCad `TO-220-3`)*
- **`1N5408`** (`DO-201AD`): `1000 V`, `3 A` silicon rectifier *(note: do NOT use `1N4007` at `2 A` — it's only rated `1 A`!)*
- **`MBRS360`** (`SMC / DO-214AB`): `60 V`, `3 A` Schottky rectifier *(stock KiCad `D_SMC`)*
- **`1N4742A` / `BZX84C12`**: `12 V` Zener clamp diode
