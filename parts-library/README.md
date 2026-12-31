# Custom Parts Library (`parts-library/`)

Datasheet-verified KiCad symbols, footprints, and 3D STEP models for components that are **missing, obsolete, or mismatched** in stock KiCad / Altium / SnapMagic / Ultra Librarian libraries—plus popular India-market modules.

> **Important Disclaimer:** All models added here are **`DATASHEET-VERIFIED`**, **not** production-fab certified. Always verify **pin-1 orientation, pad pitch, drill diameter, and courtyard clearance** against the official manufacturer datasheet **before** sending any PCB for fabrication.

## Folder Structure
```text
parts-library/
├── README.md        ← You are here
├── INDEX.md         ← Master table of every custom part & datasheet page reference
├── symbols/         ← KiCad schematic symbol libraries (.kicad_sym)
├── footprints/      ← KiCad footprint libraries (.pretty/ containing .kicad_mod)
└── 3dmodels/        ← 3D CAD models (.step / .wrl)
```

## Quick Links
- [Master Parts Index (`INDEX.md`)](INDEX.md)
- [Symbol Import Guide (`symbols/`)](symbols/)
- [Footprint Import Guide (`footprints/`)](footprints/)
- [3D Model Setup Guide (`3dmodels/`)](3dmodels/)

## Before Building a Custom Part
Always check these **free** official libraries first (covers ~85–90% of parts):
1. **KiCad built-in libraries**
2. **SnapMagic Search** *(formerly SnapEDA — integrated into DigiKey)*
3. **Ultra Librarian** *(officially endorsed by KiCad)*
4. **SamacSys / Component Search Engine**

Only hand-build parts that are genuinely missing, mismatched, or local/specialty modules—then document the exact datasheet page & figure in [`INDEX.md`](INDEX.md).
