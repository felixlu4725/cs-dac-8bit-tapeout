# Floor Plan

![Core floor plan](img/floorplan.svg)

## Hierarchy, top to bottom

| Level | Size (µm) | Contents |
| --- | --- | --- |
| Chip | 1000 × 1000 | Seal ring, pad ring with 36 bond pads (9 per side), core in the center |
| Core | 319.1 × 283.5 | Digital strip, current array with bias generator, power rails |
| Digital strip | 234.7 × 30.6 | Input and clock buffers, binary section, thermometer decoder section |
| Current array | 288.6 × 269.5 | 8 rows, bias gap, control trunk |
| Row | 231 × 20.57 (cells) | 35 cells on a 6.6 µm grid |
| Unit cell | 6.6 × 20.57 | Current source, cascode, switch pair, drivers |

## Strategy

1. **Fixed interfaces first.** The unit cell outline and pins were frozen early, so rows, the array and the core all assemble by abutment.
2. **Analog and digital apart.** Digital strip on the top edge, control trunk on the right side, away from the current sources.
3. **Symmetry.** Bias generator in the center gap of the array; dummy cells at the row ends and middle.
4. **Power.** Wide vertical top metal rails on both sides of the core, connected to each block's M4 rails.

## Metal plan

| Layer | Use |
| --- | --- |
| M1 | Device and local cell wiring |
| M2 | Bias straps, bias grid horizontals, reference current input |
| M3 | Bias verticals, control drops into each cell |
| M4 | Cell supply rails, row control comb |
| M5 | Cell outputs, control trunk, digital input pins |
| M6 | Control bus, row output buses |
| M7 | Core differential outputs |
| Top metal | Power rails |

Rule of thumb: lower metals stay inside cells, middle metals carry bias and control across rows, top metals carry outputs and power.

## Area versus budget

| Item | Budget | Final | Change |
| --- | --- | --- | --- |
| Unit cell | 7 × 31.5 µm = 220.5 µm² | 6.6 × 20.57 µm = 135.8 µm² | 38% smaller |
| Total cell area, 280 cells | 62,750 µm² (8 budget rows) | 38,020 µm² | 39% smaller |
| Rows + bias block | 249 × 310 µm = 77,190 µm² | 231 × 252.4 µm = 58,300 µm² | 24% smaller |
| Rows + bias + control trunk | 77,190 µm² | 262.6 × 269.5 µm = 70,770 µm² | 8% smaller |
