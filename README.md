# Electronics Vault — `@electronicsview.lab`

Open-source electronics learning packs, LTspice simulations, KiCad designs, visual diagrams, cheat sheets, and datasheet-verified custom footprints.

**100% open & free — no login, no paywall, no follow required.**

> **Verification Legend**
> | Badge | Meaning |
> | :--- | :--- |
> | `CONCEPT` | Analytical math & engineering intuition |
> | `SIMULATED` | Verified in LTspice / Falstad / Wokwi *(not physically soldered)* |
> | `KICAD 3D` | Schematic, PCB layout & DRC/ERC verified *(not fabbed yet)* |
> | `BENCH-TESTED` | Built and measured on real hardware |

> **Safety Notice:** Always verify datasheets, pad pitches, pin-1 orientation, clearances, creepage, and component ratings before fabricating PCBs or powering hardware. Never work on live mains (`230 V AC`) without proper isolation, fusing, and supervision.

---

## Projects

| # | Project | Status | Included Files |
| :-: | :--- | :---: | :--- |
| **01** | [**LDO vs Buck Converter** (`12 V → 5 V @ 2 A`)](01-ldo-vs-buck/) | `CONCEPT` + `SIMULATED` | 3 visual diagrams, LTspice 26.1.1 `.cir` & `.log`, printable cheat sheet |
| **02** | [**Diode vs. P-MOSFET** (Reverse Polarity + Zener Clamp)](02-diode-vs-pmosfet/) | `CONCEPT` + `SIMULATED` | 3 visual diagrams, LTspice 26.1.1 `.cir` & `.log`, printable cheat sheet |
| **03** | [**Why Every IC Needs a 100 nF Capacitor** (Decoupling, ESL & Placement)](03-decoupling-100nf/) | `CONCEPT` + `SIMULATED` | 3 visual diagrams, LTspice 26.1.1 `.asc`, `.cir` & `.log`, printable cheat sheet |

## Shared Libraries
- [`parts-library/`](parts-library/) — Custom KiCad symbols, footprints, and 3D STEP models for parts missing from stock libraries (`symbols/`, `footprints/`, `3dmodels/`, `INDEX.md`).

## Links
- **Instagram:** [`@electronicsview.lab`](https://www.instagram.com/electronicsview.lab/)
- **Telegram (quick zips & new Reel alerts):** [`t.me/electronicsview`](https://t.me/electronicsview)
- **All Links:** [`beacons.ai/electronicsview`](https://beacons.ai/electronicsview)
- **Contact:** `electronicsview.lab@gmail.com`

---

*Licensed under the [MIT License](LICENSE). Always verify before fabrication.*
