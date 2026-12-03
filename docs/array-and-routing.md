# Current Array and Routing

## Row grid

![Rows](img/rows.svg)

Both row types use the same 35 cell grid at a 6.6 µm pitch, so columns, power rails and bias straps line up across all 8 rows.

| Row | Active | Dummy | Groups |
| --- | --- | --- | --- |
| Binary (B0 to B4) | 31 | 4 | 1, 2, 4, 8, 16 cells |
| Thermometer (× 7) | 32 | 3 | two halves of 16 cells, all driven by one bit |

Dummy positions:

| Position | Column | Reason |
| --- | --- | --- |
| Row ends | 1 and 35 | The outermost active cells still see real neighbors |
| Row middle | 18 | Splits each row into two 16 cell halves |
| Binary spare | 2 | The binary row needs 31 cells, so the extra slot becomes a dummy and the grid stays shared |

Total: 255 active + 25 dummy = 280 cells.

## Row routing

Inside a row everything that can connect by abutment does: supplies on M4 and bias straps on M2 run straight through all 35 cells. Only the control inputs and the outputs need routing.

| Net | Layer | Routing |
| --- | --- | --- |
| B<4:0>, B′<4:0> | M4 | 10 horizontal comb lines under the binary row, each from its group to the right edge pin |
| Drops | M3 | 2 per active cell, via stacks onto the DinP / DinN pins |
| Out+, Out− | M6 | 2 buses below the comb collecting every cell output in the row |
| Supplies, bias | M4, M2 | By abutment |

Thermometer rows use the same scheme with a 2 line comb (Ti and Ti′), since all 32 cells in the row switch together.

## Array

The 8 rows stack with the binary row on top (next to the digital strip) and the bias generator in the gap between the third and fourth thermometer rows. The 24 control lines come down one trunk on the right side and turn into each row's comb, so no control line crosses the current sources.

![Control bus](img/control-bus.svg)

| | |
| --- | --- |
| Array cell size | 288.6 × 269.5 µm (includes the control trunk and the right side power rails) |
| Rows + bias only | 231 × 252.4 µm, 24% under the 249 × 310 µm budget |
| Row pitch | 25.6 µm (cell plus comb), versus 31.5 µm in the budget |
| Verification | DRC clean apart from metal density (handled at the chip level with fill), LVS clean |
