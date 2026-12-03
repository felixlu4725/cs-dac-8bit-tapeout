# 8 bit Current Steering DAC: Layout to Tapeout (65 nm CMOS)

Physical design of an 8 bit segmented current steering DAC, taken from a transistor level schematic to a taped out 1 mm × 1 mm chip in a 65 nm CMOS process. I designed and verified the analog unit current cell, the dummy cell, the binary weighted row, the binary digital section and the routing of the full 280 cell current array.

![Architecture](docs/img/architecture.svg)

## Highlights

| | |
| --- | --- |
| Architecture | 8 bit segmented: 3 MSB thermometer + 5 LSB binary, differential current output |
| Supply / clock | 1.2 V, 20 MHz update clock |
| Unit cell | 6.6 µm × 20.57 µm, **38% smaller** than the 7 µm × 31.5 µm area budget |
| Current array | 255 active + 25 dummy cells in 8 rows; rows and bias block **24% under** the area budget |
| Control bus | 24 complementary control lines routed to 8 rows through one staircase trunk |
| Verification | Calibre DRC and LVS clean on every block I owned; binary row LVS debugged from 71 to 0 discrepancies |
| Tools | Cadence Virtuoso (schematic, Layout XL), Calibre DRC / LVS / PEX |

## What I built

| Block | Size | Notes |
| --- | --- | --- |
| Unit current cell | 6.6 × 20.57 µm | PMOS cascode current source, differential switch pair, switch drivers. Pins on the edges so cells connect by abutment. [Details](docs/unit-cell.md) |
| Dummy cell | 6.6 × 20.57 µm | Same footprint and devices, current turned off, bias passes through. [Details](docs/unit-cell.md#dummy-cell) |
| Binary row (B0 to B4) | 35 cells | 1, 2, 4, 8 and 16 cell groups on a 35 cell grid shared with the thermometer rows. [Details](docs/array-and-routing.md) |
| Binary digital section | 92.7 × 18.9 µm | 5 input pre buffers and 5 flip flop tiles that latch and drive B0 to B4 and their complements. [Details](docs/binary-digital.md) |
| Array routing | 288.6 × 269.5 µm | Integrated the binary row and 7 thermometer rows, control comb and drops, output buses, control trunk. [Details](docs/array-and-routing.md) |

## Floor plan

![Core floor plan](docs/img/floorplan.svg)

The digital strip sits on the top edge, away from the current sources. The binary row is closest to it, the bias generator sits in the center gap of the array so every row gets similar bias, and the 24 control lines come down a single trunk on the right. More in [docs/floorplan.md](docs/floorplan.md).

## Design notes

* [Unit cell and dummy cell](docs/unit-cell.md): device stack, pin plan, how the cell shrank from a 31.5 µm to a 20.57 µm height
* [Array and routing](docs/array-and-routing.md): row grid, dummy placement, control comb, output buses
* [Binary digital section](docs/binary-digital.md): pre buffers, flip flop tiles, the 24 line control bus
* [Floor plan](docs/floorplan.md): hierarchy from chip to unit cell, area versus budget
* [Verification and debug](docs/verification.md): DRC / LVS flow and the binary row LVS debug

## What is not in this repo

This chip was designed in a foundry process under a non disclosure agreement, so the repo contains **no layout databases (GDS), layout screenshots, netlists, device models, rule decks, verification reports or standard cell data**. All diagrams were redrawn by me from my own design numbers and are simplified.

## Context

Built in CMU 18-620 (Design, Integration, and Tapeout of IoT Systems, Fall 2026). The full chip was a three person tapeout: the thermometer decoder and its flip flop tile, the bias generator, the IO buffers and the pad ring were done by my teammates. This repo documents my part of the chip.
