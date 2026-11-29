# RTS Systems PS15: KiCad redraw

A complete redraw, schematic and PCB, of the **RTS Systems PS15** power supply for the TW (two-wire) intercom system.

![3D render of the board, front](renders/front.png)

> [!CAUTION]
> This board carries **mains voltage**. It is an unofficial redraw the equipment, provided without any warranty, and it has no safety certification as redrawn. Check everything against your own unit and local electrical rules before you build, repair or power anything. Only qualified people should work on it.

## About the PS15

The PS15 is a half-rack, 1U supply with two intercom channels: a powered channel 1 carrying DC and audio, and a passive channel 2 carrying just audio. Main figures from the manufacturer's manual:

| Parameter | Value |
| --- | --- |
| Output voltage, no load | 32 V DC (+2 / -1 V) |
| Output voltage, full load | 24 V DC nominal |
| Output current | 0.9 A at 21 V (+4 / -2 V); 0.8 A for the 100 V option |
| Fault current | 1.5 A at 0 V |
| Line impedance | 200 Ω or 400 Ω, switchable |
| Audio level | 2 Vpp nominal, 5 Vpp maximum |
| Mains | 117 V, 234 V or 100 V, 50-60 Hz |

The circuit is an unregulated transformer, bridge and capacitor stage, followed by an LM317 whose adjust pin is driven by an NE5532. One half of the op-amp buffers a filtered voltage reference; the other synthesises the line impedance.

## Repository contents

| Path | Content |
| --- | --- |
| `RTS PS15.kicad_pro` | KiCad project |
| `RTS PS15.kicad_sch` | Schematic (single sheet) |
| `RTS PS15.kicad_pcb` | PCB layout |
| `lib/` | Transformer symbol and footprint, 3D models |
| `renders/` | Board renders and schematic export |
| `ref/` | [Original assembly drawing](ref/ps15-assembly-drawing.png), used as the placement reference |

The full schematic is also available as an image: [`renders/schematic.svg`](renders/schematic.svg).

![3D render of the board, rear connectors](renders/back.png)

## PCB layout

Component placement matches the original board. The traces were matched as closely as possible, although some deviate from the original.

## Footprints

Apart from the transformers, the board only uses stock KiCad footprints, so some are substitutes. Check them against your parts before ordering a board.

| Part | Footprint used | Difference |
| --- | --- | --- |
| F1 (fuse holder) | Schurter FAB 0031-355x | Does not match the original fuse holder (shorter) |
| SW1 (DPDT switch) | TE MATE-N-LOK 2x3 connector | Not a switch footprint, but it should match the switch |
| J3 (link jack) | Neutrik NMJ6HFD2-AU | A completely different part from the original |
| J1, J2 (XLR) | Neutrik NC3MAH-0 | Best guess at a fitting Neutrik part (NC3MD-H), which KiCad does not include; made to fit |

## Mains voltage configuration

The input voltage is selected with jumpers W1 to W6. **As drawn, the project is set up for 234 V** (W3, W4 and W6 fitted).

| Mains | Fit | Leave open | Fuse F1 (slow blow) | T1, T2 |
| --- | --- | --- | --- | --- |
| 117 V | W1, W2, W4, W6 | W3, W5 | 0.5 A | LP-56-425 or equivalent |
| 234 V | W3, W4, W6 | W1, W2, W5 | 0.25 A | LP-56-425 or equivalent |
| 100 V | W1, W2, W5 | W3, W4, W6 | 0.5 A | LP30-800 or equivalent |

The thermal breaker (F2, 95 °C opening temperature) sits between the two transformers.

## Connectors

| Connector | Pin | Signal |
| --- | --- | --- |
| J1, J2 (XLR, 3-pin male) | 1 | Common |
| | 2 | Channel 1 (DC + intercom audio) |
| | 3 | Channel 2 (intercom audio) |
| J3 (6.35 mm TRS) | Tip | Channel 1 audio, AC coupled |
| | Ring | Channel 2 audio, AC coupled |
| | Sleeve | Common |

J3 couples two supplies together (tandem operation), or serves as a monitoring output. In tandem operation, set SW1 on both units to DUAL: each then presents 400 Ω, giving 200 Ω in parallel.

## Sources used

The redraw is based on:

1. The [PS15 manual](https://products.rtsintercoms.com/binary/PS-15%20Manual.pdf) (schematic SD6759 rev B).
2. The [PS8 technical manual](https://products.rtsintercoms.com/binary/PS-8%20Technical%20Manual.pdf) (schematic SD2717), used for the part of the PS15 schematic that is missing from the published scan, mainly the voltage reference and its buffer.
3. A real PS15 unit, used for verification.

## Licence

The original work in this repository is released under the [MIT licence](LICENSE).

The licence does **not** cover third-party material:

- The part models and library files in `lib/` belong to their respective authors or manufacturers.
- The original assembly drawing in `ref/`, also embedded in the PCB file, belongs to its copyright holder.
- The original circuit design and manuals belong to their copyright holders. The manuals are linked, not included.

This is an independent hobby project. It is not affiliated with or endorsed by RTS, Telex or Bosch. Product names and trademarks are used only to identify the equipment.
