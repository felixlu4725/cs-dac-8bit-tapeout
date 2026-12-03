# Binary Digital Section and Control Bus

The binary digital section latches the 5 LSBs on the clock edge and drives the complementary control lines for the binary row. It is 92.7 µm × 18.9 µm and sits on the left half of the digital strip, under the input buffers.

## Structure

```
D<4:0> from input buffers
   │
   ▼
5 × pre buffer (1× inverter → 4× inverter)
   │
   ▼
5 × flip flop tile, abutted in one row
   ├─ local clock buffer
   ├─ resettable D flip flop
   └─ two tapered buffer chains (1× → 4× → 16×)
         │
         ▼
   B<4:0> and B′<4:0> to the control bus
```

* **Pre buffers** square up the input bits before the flip flops.
* **Flip flop tile:** each bit has its own clock buffer, a D flip flop with an active low reset, and two tapered buffer chains for the true and complement outputs. The chains are sized to drive a long control line plus up to 16 switch driver inputs (bit B4). The tile is shared with the thermometer section, which uses 7 of them, so all 12 latched bits have the same flip flop and driver. The tile itself was designed by a teammate; I built the binary section around it.
* **Shared lines:** the buffered clock and reset run along the top of the tiles.

## Control bus

| Net | Layer | Routing |
| --- | --- | --- |
| 10 binary + 14 thermometer control lines | M6 | 24 lines, 0.5 µm wide at 0.7 µm pitch, leaving the digital strip to the right |
| Trunk | M5 | 24 verticals, 1.0 µm wide, beside the array; each stops at its row |
| Row comb and drops | M4, M3 | Under each row and down into the cells |

The trunk is a staircase: the 10 binary lines end first at the binary row, then 2 lines end at each thermometer row. All 24 lines use the same layer and width so their delay and coupling stay similar.

![Control bus](img/control-bus.svg)
