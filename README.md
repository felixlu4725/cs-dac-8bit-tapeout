# 8 bit Current Steering DAC in TSMC 65 nm CMOS

Full custom layout of an 8 bit segmented current steering DAC, carried from schematic through DRC / LVS sign off to a taped out 1 mm × 1 mm chip in the **TSMC 65 nm** process.

> **Why there are no design files here:** the TSMC 65 nm process design kit is licensed under a non disclosure agreement. Layout databases (GDS), layout screenshots, netlists, device models, rule decks, standard cell data and verification reports all contain or reveal confidential foundry information, so none of them are published. Everything in this repo is my own write up, and every diagram was redrawn from my design numbers and simplified.

| Process | Resolution | Segmentation | Supply | Update rate | Unit cell | Current array |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| TSMC 65 nm | 8 bit | 3 thermometer + 5 binary | 1.2 V | 20 MHz | 6.6 × 20.57 µm | 255 active + 25 dummy |

**Results:** unit cell 38% smaller than its area budget · current array 24% under budget · DRC / LVS clean on every block · binary row LVS taken from 71 to 0 discrepancies

## Contents

* [Overview](#overview)
* [Architecture](#architecture)
* [Unit current cell](#unit-current-cell)
* [Array and floor plan](#array-and-floor-plan)
* [Control bus](#control-bus)
* [Results](#results)
* [Design decisions](#design-decisions)
* [Repository layout](#repository-layout)

## Overview

A current steering DAC turns a digital code into an output current by switching identical current sources between two outputs. Its accuracy is set almost entirely by layout: how well hundreds of nominally identical cells match, and how cleanly the control signals reach them.

This repo covers the analog current array and the binary section of the chip, which I designed and verified:

* the **unit current cell** and its **dummy cell**
* the **binary weighted row** (B0 to B4)
* the **binary digital section** that latches and drives the 5 LSBs
* **routing of the full 280 cell array**, including the 24 line control bus

The chip also contains a thermometer decoder, a bias generator and an IO pad ring, which are shown here only as blocks in the floor plan.

## Architecture

![Architecture](docs/img/architecture.svg)

The 3 MSBs are thermometer coded: a 3 to 7 decoder turns them into 7 equal bits, each switching a full row of 32 unit cells. The 5 LSBs stay binary and switch groups of 1, 2, 4, 8 and 16 cells. Thermometer coding on the MSBs keeps large code transitions from swapping many weighted sources at once, which reduces glitches and DNL error, while the binary LSBs keep the decoder small.

Every bit is latched by its own flip flop on the clock edge, so all switches change together.

## Unit current cell

<img src="docs/img/unit-cell.svg" alt="Unit cell" width="620">

* **Stack:** PMOS current source and cascode (long channel, for matching and output impedance), a differential switch pair and its drivers, top to bottom in signal order.
* **Pin plan:** supplies, bias and outputs all run edge to edge, so a row is built by placing cells side by side with no routing between them.
* **Size:** 6.6 × 20.57 µm, 38% less area than the 7 × 31.5 µm budget.

Full write-up: [docs/unit-cell.md](docs/unit-cell.md)

## Array and floor plan

![Row grid](docs/img/rows.svg)

Both row types share one 35 cell grid, so rails and bias line up through all 8 rows. Dummy cells at the row ends and middle give every active cell the same neighbors.

<img src="docs/img/floorplan.svg" alt="Core floor plan" width="760">

The digital strip sits on the top edge, away from the current sources. The bias generator sits in the center gap so every row sees similar bias, and power runs on wide rails on both sides of the core.

Full write-ups: [docs/array-and-routing.md](docs/array-and-routing.md), [docs/floorplan.md](docs/floorplan.md)

## Control bus

<img src="docs/img/control-bus.svg" alt="Control bus" width="620">

The 12 latched bits leave the digital strip as 24 complementary lines on one metal layer, come down a single staircase trunk beside the array, and turn into a comb under each row. No control line crosses the current sources.

Full write-up: [docs/binary-digital.md](docs/binary-digital.md)

## Results

| Item | Budget | Final | Change |
| --- | --- | --- | --- |
| Unit cell | 220.5 µm² | 135.8 µm² | **−38%** |
| Total cell area (280 cells) | 62,750 µm² | 38,020 µm² | **−39%** |
| Rows + bias block | 77,190 µm² | 58,300 µm² | **−24%** |
| Rows + bias + control trunk | 77,190 µm² | 70,770 µm² | **−8%** |

| Block | DRC | LVS |
| --- | --- | --- |
| Unit cell, dummy cell, binary row | Clean | Clean |
| Binary digital section, current array | Clean (density fixed by chip level fill) | Clean |

Verification flow and the LVS debug: [docs/verification.md](docs/verification.md)

## Design decisions

1. **Freeze the cell interface first.** Fixing the 6.6 µm pitch and the pin plan early let every larger block be built by abutment and kept LVS problems local.
2. **One grid for every row.** The binary row's spare slot became a dummy instead of a shorter row, so all columns stay aligned.
3. **Bias passes through dummies.** Dummy cells turn their own devices off but keep the bias straps continuous, so a dummy never breaks the row.
4. **Control on one side.** A single trunk on the right keeps digital switching away from the current sources, at the cost of about 30 µm of width.
5. **Uniform lines.** All 24 control lines share one layer and width, so their delay and coupling stay matched.

## Repository layout

```
README.md
docs/
  unit-cell.md          device stack, pin plan, dummy cell
  array-and-routing.md  row grid, dummy placement, row routing
  binary-digital.md     binary digital section and control bus
  floorplan.md          hierarchy, metal plan, area versus budget
  verification.md       DRC / LVS flow and debug
  img/                  diagrams (SVG)
```

**Tools:** Cadence Virtuoso (schematic, Layout XL), Calibre DRC / LVS.
