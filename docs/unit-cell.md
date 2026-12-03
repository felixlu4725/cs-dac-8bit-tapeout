# Unit Current Cell and Dummy Cell

![Unit cell](img/unit-cell.svg)

## Device stack

The cell is stacked top to bottom in the same order as the signal path, so every net only has to reach its neighbor:

| Section | Devices | Gate / control |
| --- | --- | --- |
| Current source | PMOS, 4 fingers × 5 µm / 1 µm (20 µm total width) | DACbias |
| Cascode | PMOS, 4 fingers × 5 µm / 1 µm | Cascode_bias |
| Switch pair | high Vt PMOS, 2 fingers × 1 µm / 60 nm per side | DinP / DinN (complementary) |
| Switch drivers | two 4× inverters per side | latched control bits |

The current source and cascode use long channel devices (L = 1 µm) for matching and high output impedance. The switches use minimum length so they switch quickly and add little capacitance at the output.

## Pin plan

The cell was designed so a row is built just by placing cells side by side. Nothing is routed between cells.

* **Power:** VDDA, VDDD and VSS rails on M4 run edge to edge (VDDA at the top and above the drivers, VDDD and VSS at the bottom).
* **Bias:** DACbias and Cascode_bias each have an M3 vertical at the cell edges and an M2 strap that runs edge to edge, so the bias passes through every cell in a row.
* **Outputs:** VoutP and VoutN on M5 at the outer left and right edges, mirrored so both outputs see the same parasitics.
* **Inputs:** DinP and DinN on M3 at the bottom edge, where the control drops from the row comb land.

## Fitting the budget

The area budget was 7 µm × 31.5 µm. The final cell is 6.6 µm × 20.57 µm, **38% less area**. What made that possible:

1. **Narrower pitch first.** I fixed the width at 6.6 µm early and kept the full device widths by using fingers, so every later block could plan around a fixed grid.
2. **Tight stacking.** Devices placed as close as DRC allows, with the bias straps running in the space between the current source and cascode.
3. **Rails by abutment.** Power rails and bias straps run edge to edge, so a row's supply and bias lines form when cells are placed, with no extra metal.
4. **Symmetric branches.** Both steering branches use the same layers, widths and via counts, mirrored about the cell center.
5. **No routing over active gates.** Bias stays on M2 / M3 in the analog half, outputs stay on M5 at the edges.

## Dummy cell

Cells at the edge of an array see different neighbors, so they print, etch and polish slightly differently and their current shifts. Dummy cells at the row ends and middle give every active cell the same surroundings.

| Net | Unit cell | Dummy cell |
| --- | --- | --- |
| Current source and cascode gates | DACbias, Cascode_bias | VDDA (devices off) |
| DinP, DinN | Control lines | VDDD |
| VoutP, VoutN | Output buses | VDDD |
| Bias straps (M2) | DACbias, Cascode_bias | Pass through unchanged |
| Footprint, devices, pins | 6.6 × 20.57 µm | Identical |

The bias straps pass through instead of being tied off. Tying them to VDDA would short the whole row's bias wherever a dummy touches an active cell. Only the dummy's own gates go to VDDA.

Both cells are DRC and LVS clean.
