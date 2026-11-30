# Plinky4x

Plinky4x is FREEPOET's large-format version of the [Plinky](https://github.com/plinkysynth/plinky_public) touch synthesizer: the same 8 touch strips plus a function row (72 pads), with strips about 205 mm long instead of 91 mm.

This repository holds the hardware production files. The firmware lives in its own repository, [FreepoetOfficial/Plinky4x-Firmware](https://github.com/FreepoetOfficial/Plinky4x-Firmware).

## Where to buy

Available from the FREEPOET store:

- [Plinky 4X](https://freepoet.co.uk/products/plinky-4x)

## Repository layout

```
hardware/
  top-board/     touch strips and pad LEDs (front of the instrument)
  main-board/    MCU, audio, CV/gate, MIDI, power and battery
  cover-board/   cover panel PCB, no components
```

Each board folder contains:

| Path | Contents |
| --- | --- |
| `schematic/` | Schematic as PDF |
| `*_Gerber_2026-11-29.zip` | Gerber and drill files, ready to upload to a PCB manufacturer |
| `gerber/` | The same files unzipped for viewing, plus `FlyingProbeTesting.json` (netlist for flying-probe testing) |
| `assembly/` | Bill of materials and pick-and-place files for SMT assembly, as XLSX and CSV |

The cover board has no schematic or assembly files because it carries no components.

## Boards

All files are revision 2026-11-29, designed in EasyEDA Pro.

| Board | Size | Layers | Notes |
| --- | --- | --- | --- |
| [Top board](hardware/top-board/) | 248.0 x 249.6 mm | 2 | 9 touch electrodes (8 strips + function row), 80 SMD LEDs (68 white, 12 blue), 40-pin board-to-board connector to the main board |
| [Main board](hardware/main-board/) | 247.9 x 189.2 mm | 4 | See below |
| [Cover board](hardware/cover-board/) | 247.4 x 50.0 mm | 2 | Cover panel with 5 mounting holes |

### Main board

| Part | Function |
| --- | --- |
| STM32L476VGT6 | Microcontroller |
| 2 x W25Q128JVSIQ | 16 MB flash each (samples and presets) |
| WM8758 | Audio codec (line in/out, headphones) |
| DAC7554 + TL072 | 4-channel CV outputs (A/B/X/Y) |
| MCP6002, TL072 | CV/gate input and output conditioning |
| HCPL-0631 | Optocoupler for the MIDI input |
| LIS2DE12 | Accelerometer |
| TPS7A4700 / TPS7A3301 | Low-noise positive and negative analog supplies |
| TPS61040, FP6296, ETA9740 | Boost converters and battery charging |
| 18650 holder (BH-18650-B1BA007) | Battery |

Labelled jacks on the main board: EURO L/R, headphones, pitch hi/lo, pressure, gate out, clock out and trigger out, plus further 3.5 mm jacks (PJ-355) and two PJ-611E sockets.

## Ordering boards

1. Upload the board's `*_Gerber_2026-11-29.zip` to your PCB manufacturer. The files are set up for JLCPCB, but any manufacturer that accepts RS-274X Gerbers works.
2. For assembled boards, also upload the XLSX files from `assembly/`. The `Supplier Part` column holds LCSC part numbers.
3. Flash the firmware from [Plinky4x-Firmware](https://github.com/FreepoetOfficial/Plinky4x-Firmware/tree/main/builds). After the first flash the unit starts touch calibration; see the firmware README.

## Firmware

Plinky4x runs [Plinky_LPE](https://github.com/ember-labs-io/Plinky_LPE) v0.4.0 with changes for the longer touch strips:

- touch filtering, a tracked baseline and hysteresis for long electrodes
- pad hysteresis for held touches
- a global LED brightness setting
- a boot animation
- a fix for a stack overflow at boot
- a fix so the displayed note and pitch CV follow the strings that are actually touched
- touch calibration that relearns the baseline and shows diagnostics on screen

Source, binaries and the update guide are in [Plinky4x-Firmware](https://github.com/FreepoetOfficial/Plinky4x-Firmware). The current release is `Plinky4x-LPE-0.4.0-touch7`.

## Credits

Plinky was designed by [mmalex](https://github.com/plinkysynth/plinky_public). Plinky4x is derived from the Plinky hardware and firmware and is a separate product from the original Plinky; please do not contact the Plinky team for support with it. The Plinky logo and graphic design are licensed under CC BY-SA 4.0, and the original Plinky hardware under CERN-OHL-P v2.

## License

The Plinky4x hardware files in this repository are released under CERN-OHL-P v2, the same licence as the original Plinky hardware. See [`LICENSE`](LICENSE). The Plinky logo and graphic design remain under CC BY-SA 4.0.

Copyright © 2026 FREEPOET.
