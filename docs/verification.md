# Verification and Debug

## Flow

Every block went through the same loop before it was handed to the next level:

1. Schematic with final device sizes, check and save.
2. Layout, then Calibre DRC until clean.
3. Calibre LVS against the schematic until the netlists match.
4. Place the clean block in the next level up and repeat.

| Block | DRC | LVS |
| --- | --- | --- |
| Unit cell | Clean | Clean |
| Dummy cell | Clean | Clean |
| Binary row | Clean | Clean |
| Binary digital section | Clean apart from density | Clean |
| Current array | Clean apart from density | Clean |

Metal density errors are expected on small blocks and are fixed at the chip level by fill.

## Binary row LVS debug: 71 → 19 → 0

The first LVS run on the binary row reported 71 discrepancies.

1. **Misaligned drops (71 → 19).** The M3 drops from the comb were not landing on the cells' DinP / DinN pins. I realigned every drop onto the pin grid.
2. **Crossed outputs (19 → 0).** One cell in the 16 cell group had its two outputs connected to the opposite buses. Fixing that cell's output connections cleared the rest.

What I took from it: when a cell is designed for abutment, almost every LVS error at the row level is a pin alignment problem, so checking the pin grid first saves the most time.
