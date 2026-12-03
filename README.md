[README.md](https://github.com/user-attachments/files/35832384/README.md)
# Tri-Axial Casing Collapse Calculator

S. Siddhu | SOGE | Central

**Files**
- `casing_collapse_schematic.html`: single-file calculator. Open in any browser; no install or network needed.
- `Casing_Collapse_Training.pptx`: 27-slide training deck (concepts, calculator tour, worked examples).

**What it does**
- API 5C3 / ISO 10400 collapse with axial-stress adjustment (von Mises), plus internal yield, body yield, joint strength (STC, LTC, BTC) and a von Mises envelope.
- Load cases (custom, evacuation, partial, cementing), axial force entered or built from string weight and buoyancy.
- Multi-section strings with a depth profile and minimum safety factors.
- Rotatable 3D well cutaway and pipe-wall view, plus flat schematic and cross-section.

**Use**
1. Enter pipe, loads and fluids on the left. Set your own design factor (default 1.0).
2. Read the key results across the top; drag the 3D views to rotate.
3. Print gives a clean copy.

**Limits**
- API extreme-line (Formula 44) joint strength is not implemented.
- Nominal wall thickness is used.
- 3D radial scale is exaggerated (stated on the picture); strata are illustrative.
- Verified against hand calculations and a published cementing example (Wu and Liu, AADE-19-NTCE-041, Example 3). Independent engineering check is still required.
