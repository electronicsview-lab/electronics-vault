# Project 01 — LDO vs. Buck Converter (`12 V → 5 V @ 2 A`)

> **Status:** `CONCEPT` + `SIMULATED` *(verified mathematically + LTspice 26.1.1 — **not** physically bench-tested)*  
> **Instagram Reel:** [`@electronicsview.lab`](https://www.instagram.com/electronicsview.lab/) · **Keyword:** `VOLT`  
> **Access:** 100% open & free — no follow required.

Both an **LDO (linear regulator)** and a **Buck (switching converter)** step DC voltage down. Pick the wrong one and your IC instantly overheats—or your audio/sensor circuit picks up switching noise.

---

## Visual Summary (All 3 Diagrams)

### 1. Circuit Architecture — Linear vs. Switching
![LDO vs Buck Converter Architecture](docs/01_ldo_vs_buck_architecture.png)

### 2. Power, Heat Loss & Efficiency (`12 V → 5 V @ 2 A = 10 W Load`)
![Power Heat and Efficiency Comparison](docs/02_power_heat_efficiency.png)

### 3. Output Ripple, Hybrid Solution & Decision Rule
![Noise Ripple and Hybrid Rule](docs/03_noise_and_hybrid_rule.png)

---

## Key Verified Results (`LTspice 26.1.1`)

Run [`ltspice/ldo_vs_buck_compare.cir`](ltspice/ldo_vs_buck_compare.cir) yourself — full output log saved at [`ltspice/ldo_vs_buck_compare.log`](ltspice/ldo_vs_buck_compare.log) (`0.607 s` runtime):

| Measurement | Value | Notes |
| :--- | :---: | :--- |
| `p_in_ldo` | **`24.0 W`** | `12 V × 2.0 A` |
| `p_out_ldo` | **`10.0 W`** | `5.0 V × 2.0 A` |
| `p_loss_ldo` | **`14.0 W`** | `7 V × 2 A` burned straight as heat |
| `eff_ldo` | **`41.67%`** | Maximum ideal linear efficiency at `12→5 V` |
| `buck_vpp` | **`30.0 mVpp`** | *Illustrative* 500 kHz switching ripple (typical: `10–50 mVpp`) |
| `hyb_vpp` | **`94.4 µVpp`** | After illustrative `50 dB` PSRR LDO post-reg (**~318× quieter**) |
| `p_loss_hyb_ldo` | **`2.0 W`** | `6 V → 5 V @ 2 A` (`+ 1.33 W` Buck @ 90% η = **`3.33 W` total**) |

> **Honest Engineering Note:** The LTspice netlist uses **universal behavioral models** (no vendor-only encrypted parts) so it runs immediately on any LTspice installation. Real buck ripple, inductor DCR, switching harmonics, and LDO PSRR roll-off at `500 kHz` depend on the exact IC and PCB layout — always check the datasheet curve!

---

## How to Run the LTspice File Yourself
1. Install **LTspice** (free from Analog Devices).
2. Download [`ltspice/ldo_vs_buck_compare.cir`](ltspice/ldo_vs_buck_compare.cir).
3. Open LTspice → **File → Open** → select `ldo_vs_buck_compare.cir`.
4. Click **Run** (running man icon).
5. Probe `V(out_buck)` and `V(out_hyb)` to see the ripple difference, then open **View → SPICE Error Log** to read all `.meas` values.

---

## What's Inside This Folder
```text
01-ldo-vs-buck/
├── README.md                              ← Full visual guide & results
├── docs/
│   ├── 01_ldo_vs_buck_architecture.png    ← Spacious schematic comparison
│   ├── 02_power_heat_efficiency.png       ← LDO vs Buck vs Hybrid heat breakdown
│   ├── 03_noise_and_hybrid_rule.png       ← Scope ripple comparison + decision rule
│   └── cheat_sheet.md                     ← 1-page printable formulas & checklist
└── ltspice/
    ├── ldo_vs_buck_compare.cir            ← Universal LTspice netlist
    └── ldo_vs_buck_compare.log            ← Verified LTspice 26.1.1 measurement log
```

## Custom Footprint Check
No PCB layout is included in Project 01, so no custom footprints are needed here.  
If you later lay out a **real Hybrid PSU PCB**, check [`../parts-library/INDEX.md`](../parts-library/INDEX.md) — parts like **`TO-220-7` (`LT3081ET7`)** and **extruded heatsinks (`AAVID 531202B02500G`)** are frequently missing or mismatched in older stock KiCad libraries.

---

## Links
- **Watch the Reel:** [`@electronicsview.lab`](https://www.instagram.com/electronicsview.lab/)
- **Telegram (quick zips & alerts):** [`t.me/electronicsview`](https://t.me/electronicsview)
- **All Links:** [`beacons.ai/electronicsview`](https://beacons.ai/electronicsview)
