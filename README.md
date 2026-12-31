<p align="center">
  <img src="images/logo.svg" width="480" alt="NerdOCTAXE-Gaia">
</p>

<p align="center">
  <b>Open-source Bitcoin miner with 8× BM1373 on a single board</b><br>
  Two independent core voltage regulators · T-Display-S3 · 12 V input · KiCad 10
</p>

> [!WARNING]
> **Rev 0.1 is an untested prototype design.** No board has been built or powered up yet.
> Please do not order or build it until the first prototype has been verified (see [Status](#status)).

<p align="center">
  <img src="images/board-top.png" width="49%" alt="Board, top side (render)">
  <img src="images/board-bottom.png" width="49%" alt="Board, bottom side (render)">
</p>
<p align="center"><sub>KiCad 3D renders of Rev 0.1, shown without the CPU coolers</sub></p>

## Overview

The NerdOCTAXE-Gaia is the successor to the [NerdOCTAXE-Gamma](https://github.com/Patsch91/NerdOCTAXE-Gamma).
The eight ASICs form one chain but are split into two halves of four. Each half has its own voltage
regulator, its own fuse and its own CPU cooler, which spreads current and heat across the board.

| | |
|---|---|
| **ASICs** | 8× Bitmain BM1373, one chain (ASIC 0–7) |
| **Core voltage** | 2× TPS53667 with CSD95472Q5MC power stages, 5 phases each, optional 6th phase |
| **Controller** | LilyGO T-Display-S3 (ESP32-S3 with display, Wi-Fi) |
| **Input** | 12 V DC via XT90, on the top (J10) or the bottom (J12) |
| **Cooling** | 2× Thermalright AXP120-X67, LGA115x hole pattern (75 × 75 mm) |
| **Fans** | 2× 4-pin PWM with speed readout (EMC2302) |
| **Temperature sensing** | every ASIC individually, plus 4 board sensors |
| **Expansion** | optional CAN bus to link several miners |
| **PCB** | 270 × 200 mm, 6 layers, 1.6 mm |

**Design targets, calculated and not yet measured:**

| Setting | Per ASIC | Whole board |
|---|---|---|
| Hashrate at 350 MHz / 0.94 V | ~2.5 TH/s | ~20 TH/s |
| Expected ASIC power (~10–11 J/TH) | ~25–28 W | ~200–220 W |
| Design limit for ASIC power | 35 W | 280 W |

Regulator losses, fans and the display come on top.

## Status

- [x] Schematic complete, ERC without errors
- [x] Layout complete
- [ ] Final DRC and production files
- [ ] First prototype assembled
- [ ] Voltages, phase detection and temperatures verified
- [ ] Hashrate, power and thermals measured
- [ ] Gaia support released in the firmware

## Block diagram

```mermaid
flowchart LR
    IN["12 V input<br/>XT90"] --> F1["F1 · 20 A"]
    IN --> F2["F2 · 20 A"]
    IN --> F3["F3 · 3 A"]
    F1 --> VA["Vcore A<br/>TPS53667 · 0x71"]
    F2 --> VB["Vcore B<br/>TPS53667 · 0x72"]
    F3 --> FAN["Fans"]
    F3 --> V5["5 V buck"]
    V5 --> ESP["T-Display-S3"]
    VA --> A["ASIC 0–3<br/>cooler 1"]
    VB --> B["ASIC 4–7<br/>cooler 2"]
    ESP -- "UART" --> A
    A -- "chain" --> B
    ESP -. "PMBus" .-> VA
    ESP -. "PMBus" .-> VB
```

## Building one

> [!CAUTION]
> This is an advanced build. The core voltage rails carry up to about 300 A in total and the board gets hot.
> Fine-pitch ASIC and power stage soldering needs experience and the right equipment.
> You build and operate it at your own risk.

### PCB

| Parameter | Value |
|---|---|
| Size | 270 × 200 mm |
| Layers / thickness | 6 / 1.6 mm |
| Copper | 2 oz outer, 1 oz inner |
| Solder mask / silkscreen | black / white |
| Surface finish | ENIG recommended (fine-pitch parts, gold logo) |

Production files are not included yet. You can generate them from KiCad, for example with the
Fabrication Toolkit plugin.

### Parts

Digi-Key and LCSC part numbers are stored as fields in the schematic, so a BOM can be exported directly
from KiCad. These items are ordered separately:

- 8× BM1373
- 1× LilyGO T-Display-S3
- 1× XT90PW-M connector
- 2× Thermalright AXP120-X67 with fans
- Mini blade fuses, 32 V: 2× 20 A (F1, F2) and 1× 3 A (F3)

### Assembly options

| Option | Default | Alternative |
|---|---|---|
| **Power connector** | J10, top side | J12, bottom side. Fit only one of the two |
| **Phases, half A** | R69 fitted: 5 phases | Remove R69 **and** fit all phase 6 parts: 6 phases |
| **Phases, half B** | R569 fitted: 5 phases | Remove R569 **and** fit all phase 6 parts: 6 phases |
| **Voltage sensing, half A** | R29 / R30: at the ASICs | R46 / R48: at the regulator output |
| **Voltage sensing, half B** | R529 / R530: at the ASICs | R546 / R548: at the regulator output |
| **CAN bus** | not fitted | Fit U39, U40, SW1, J11, J13 and the parts around them |

**Never fit both sensing pairs of one half at the same time.**

CAN switch SW1: switch 1 ON = slave, switch 2 ON = 120 Ω termination (first and last device only).

### Mounting

The board has twelve isolated M3 holes. **H9 and H10** in the centre end up underneath the coolers, so
fit their standoffs **before** mounting the coolers. Washers on these two must not exceed 7 mm.

### First power-up

1. Check for shorts between 12 V, 5 V, 3.3 V, both core voltages and GND.
2. Check the polarity of the 12 V supply.
3. Mount both coolers and connect the fans. Never run the ASICs without cooling.
4. Insert F3 only and check 5 V, 3.3 V and the display.
5. Disconnect power, insert F1 and F2, then power up and watch the log.

### Test points

All rails and important signals are available along the bottom edge of the top side:

| | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| **Upper row** | VDD_A | TXD | CI | RST_N | VR_ALERT | VR_RDY | 1V2 | SDA | 5V |
| **Lower row** | GND | RXD | RO | 3V3 | PWR_EN | 0V8 | GND | SCL | VDD_B |

`12V_IN`, `12V_A` and `12V_B` (before and after the fuses) are next to the power input. The switch node
points TP22 and TP25 sit next to one power stage of each half.

## Firmware

The board is designed for [nerd-os-rs](https://github.com/shufps/nerd-os-rs). Support for the Gaia is
prepared but **not yet released or tested on hardware**. It is planned to:

- drive both regulators and add up their current and power
- detect 5 or 6 phases for each half automatically
- read every ASIC temperature individually
- keep the core voltage off if one of the regulators does not respond

<details>
<summary><b>I²C / PMBus addresses</b></summary>

| Address | Part | Function |
|---|---|---|
| `0x2E` | EMC2302-1 | Fan control |
| `0x43` | FXL6408 | CAN option (only if fitted) |
| `0x48` | TMP1075 | Board temperature, ASICs 0–3 |
| `0x49` | TMP1075 | Regulator A temperature |
| `0x4A` | TMP1075 | Board temperature, ASICs 4–7 |
| `0x4B` | TMP1075 | Regulator B temperature |
| `0x4C` | TMP451A | Diode temperatures, ASICs 0–3 |
| `0x4E` | TMP451J | Diode temperatures, ASICs 4–7 |
| `0x71` | TPS53667 | Vcore A, ASICs 0–3 |
| `0x72` | TPS53667 | Vcore B, ASICs 4–7 |

</details>

<details>
<summary><b>T-Display-S3 pin assignment</b></summary>

| GPIO | Function |
|---|---|
| 1 | ASIC reset |
| 2, 12 | Temperature multiplexer select (A0, A1) |
| 10 | Core voltage enable, both regulators |
| 11 | Regulators ready |
| 13 | LDO enable (0.8 V / 1.2 V) |
| 16, 21 | CAN RX, CAN TX |
| 17, 18 | ASIC UART TX, RX |
| 43, 44 | I²C SCL, SDA |

</details>

## Repository

| File / folder | Content |
|---|---|
| `NerdOCTAXE-Gaia.kicad_pro` | KiCad 10 project, open this one |
| `NerdOCTAXE-Gaia.kicad_pcb` | Layout |
| `NerdOCTAXE-Gaia.kicad_sch` | Top-level schematic sheet |
| `power.kicad_sch` | 12 V input, fuses, 5 V, 0.8 V and 1.2 V supplies |
| `vcore_a.kicad_sch`, `vcore_b.kicad_sch` | Core voltage regulators |
| `asic_a.kicad_sch`, `asic_b.kicad_sch` | ASICs 0–3 and 4–7 |
| `control.kicad_sch` | T-Display-S3, fans, temperature sensors, CAN |
| `NerdOCTAXE-Gaia.kicad_sym`, `NerdOCTAXE-Gaia.pretty/` | Project symbols and footprints |
| `3d/` | 3D models |

Some manufacturer 3D models may not be redistributed and are therefore missing from this repository.
The layout is unaffected, but those parts will not show up in KiCad's 3D viewer.

## Credits

This project would not exist without the work of others:

- [NerdAxe](https://github.com/BitMaker-hub/NerdAxeUltra) by BitMaker
- [NerdQAxe+](https://github.com/shufps/qaxe) and [nerd-os-rs](https://github.com/shufps/nerd-os-rs) by shufps
- [Open Source Miners United](https://osmu.wiki/)

## Support

If you like this project and want to support future work:

```
bc1q0ctaxeha3lpsaaz7kpjulflw2d9p66fhkp48dk
```

## License

[CERN Open Hardware Licence Version 2 – Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0)
