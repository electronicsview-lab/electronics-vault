# Project 02 — Diode vs. P-MOSFET (Reverse Polarity Protection)

> **Status:** `CONCEPT` + `SIMULATED` *(verified in **LTspice 26.1.1** — **not** physically bench-tested)*  
> **Instagram Reel:** `@electronicsview.lab` *(coming right after VO)* · **Keyword:** `MOSFET`  
> **Access:** 100% open & free — no follow required.

Plug a battery in backwards once and you get magic smoke. A series diode saves the board—but wastes voltage and heat. Here's how a **"backwards" high-side P-MOSFET** protects your board with **`~29×` less heat**, plus the deadly **`V_GS` trap** people forget!

---

## Visual Summary (All 3 Diagrams)

### 1. Schematics — Silicon Diode vs. Schottky vs. P-MOSFET
![Reverse Polarity Schematics](docs/01_reverse_polarity_schematics.png)

### 2. Voltage Drop, Heat Loss & Reverse-Fault Test (`12 V @ 2.0 A`)
![Voltage Drop and Heat Comparison](docs/02_drop_and_heat_compare.png)

### 3. The `24 V` `V_GS` Trap, Zener Clamp Fix & Selection Rule
![Zener Clamp and Selection Rule](docs/03_zener_clamp_rule.png)

---

## Verified LTspice 26.1.1 Results (`0.350 s` runtime)

Full netlist: [`ltspice/reverse_polarity_compare.cir`](ltspice/reverse_polarity_compare.cir) · Log: [`ltspice/reverse_polarity_compare.log`](ltspice/reverse_polarity_compare.log)

| Measurement | Silicon 3 A (`1N5408`-class) | Schottky 3 A (`1N5822`-class) | P-MOSFET (`15.5 mΩ` class) |
| :--- | :---: | :---: | :---: |
| **Voltage Drop (`+12 V`, `2.0 A`)** | `0.905 V` | `0.415 V` | **`0.031 V` (`31 mV`)** |
| **Heat Wasted (`P_LOSS`)** | `1.81 W` | `0.83 W` | **`0.062 W` (`62 mW`)** |
| **Heat vs. P-MOSFET** | `29.1× hotter` | `13.3× hotter` | **Baseline (`1×`)** |
| **Reverse Fault (`−12 V`)** | `30 nA` blocked | `25 µA` leakage | **`10 nA` (`−60 nV`) blocked** |
| **Gate Clamp (`+24 V`, `12 V` Zener)** | — | — | **`V_GS = −11.90 V` (`121 µA` Zener)** |

*(Generic behavioral/VDMOS models are used so the file runs out of the box on any LTspice install without external vendor libraries.)*

---

## How to Run in LTspice
1. Open [`ltspice/reverse_polarity_compare.cir`](ltspice/reverse_polarity_compare.cir) in **LTspice**.
2. Click **Run**.
3. Open **View → SPICE Error Log** to inspect every `.meas` result (`vdrop_*`, `ploss_*`, `irev_*`, `vgs_24v_clamped`).

---

## Custom Footprint Check
Standard parts used in this design (`1N5408` `DO-201AD`, `MBRS360` `D_SMC`, `AO4407A` `SOIC-8`, `IRF4905` `TO-220-3`, `BZX84C12` `SOT-23`, `100 kΩ` `0805`) **exist in stock KiCad libraries** — so no custom footprints are required inside [`../parts-library/`](../parts-library/) for Project 02. *(Always verify Drain/Gate/Source pinout against your exact package datasheet before fab!)*

---

## Links
- **Instagram:** [`@electronicsview.lab`](https://www.instagram.com/electronicsview.lab/)
- **Telegram (quick zips & alerts):** [`t.me/electronicsview`](https://t.me/electronicsview)
- **All Links:** [`beacons.ai/electronicsview`](https://beacons.ai/electronicsview)
