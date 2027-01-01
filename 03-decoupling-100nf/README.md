# Project 03 — Why Every IC Needs a `100 nF` Capacitor

> **Status:** `CONCEPT` + `SIMULATED` *(verified in **LTspice 26.1.1 `.ac` sweep** — **not** physically bench-tested)*  
> **Instagram Reel:** [`@electronicsview.lab`](https://www.instagram.com/electronicsview.lab/) · **Keyword:** `CAP`  
> **Access:** 100% open & free — no follow required.

If a board already has a big `100 µF` electrolytic capacitor, why do engineers put a tiny `100 nF` ceramic next to every IC pin? Because **real capacitors turn into inductors above their self-resonant frequency (`SRF`)** — and trace length ruins even a great ceramic cap!

---

## Visual Summary (All 3 Diagrams)

### 1. Ideal vs. Real Capacitor (`C + ESR + ESL`)
![Ideal vs Real Capacitor Model](docs/01_real_capacitor_model.png)

### 2. Real Log-Log Impedance V-Curve (`100 Hz → 100 MHz`)
![Decoupling Impedance V-Curve](docs/02_impedance_v_curve.png)

### 3. PCB Placement Trap (`2 mm` vs. `20 mm` Trace) & Rules
![Placement Trap and Decoupling Rules](docs/03_placement_and_rules.png)

---

## Verified LTspice 26.1.1 Results (`0.074 s`, zero warnings)

Schematic: [`ltspice/decoupling_cap_impedance.asc`](ltspice/decoupling_cap_impedance.asc) · Netlist: [`ltspice/decoupling_cap_impedance.cir`](ltspice/decoupling_cap_impedance.cir) · Log: [`ltspice/decoupling_cap_impedance.log`](ltspice/decoupling_cap_impedance.log)

| Measurement | Value (`Ohms`) | Key Insight |
| :--- | :---: | :--- |
| `z_el_1k` (`100 µF` @ `1 kHz`) | **`1.61 Ω`** | Great bulk reservoir at low freq |
| `z_cer_1k` (`100 nF` @ `1 kHz`) | `1,592 Ω` | Tiny cap does nothing at `1 kHz` |
| `z_el_15m9` (`100 µF` @ `15.9 MHz`) | `0.838 Ω` | **Acts inductive** above `178 kHz`! |
| `z_cer_15m9` (`100 nF` @ `15.9 MHz`) | **`0.031 Ω` (`31 mΩ`)** | **`27×` lower impedance** than `100 µF`! |
| `z_par_max` (`1–15 MHz` peak) | `0.369 Ω` *(~`4.46 MHz`)* | Small parallel **anti-resonance** bump |
| `z_far_15m9` (`100 nF`, `+20 mm` trace) | **`1.998 Ω`** | **`64×` worse!** Worse than `100 µF`! |

---

## How to Run in LTspice
1. Open [`ltspice/decoupling_cap_impedance.asc`](ltspice/decoupling_cap_impedance.asc) *(visual schematic)* or [`ltspice/decoupling_cap_impedance.cir`](ltspice/decoupling_cap_impedance.cir) *(netlist)* in **LTspice**.
2. Click **Run**.
3. Click nodes `n_el`, `n_cer`, `n_par`, and `n_far` to view the exact log-log impedance V-curves (`1 A AC` stimulus → `V = |Z|` directly!), and open **View → SPICE Error Log** for every `.meas` number.

---

## Custom Footprint Check
Standard `0603` / `0805` SMD MLCCs and radial electrolytic capacitors are all built into **stock KiCad libraries** — no custom footprints required in [`../parts-library/`](../parts-library/) for Project 03.

---

## Links
- **Instagram:** [`@electronicsview.lab`](https://www.instagram.com/electronicsview.lab/)
- **Telegram (quick zips & alerts):** [`t.me/electronicsview`](https://t.me/electronicsview)
- **All Links:** [`beacons.ai/electronicsview`](https://beacons.ai/electronicsview)
