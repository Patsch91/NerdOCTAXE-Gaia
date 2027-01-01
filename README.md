<p align="center">
  <img src="images/logo.svg" width="480" alt="NerdOCTAXE-Gaia">
</p>

<p align="center">
  <b>Open-source Bitcoin miner with 8× BM1373 on a single board</b><br>
  Two independent core voltage regulators · T-Display-S3 · 12 V input · KiCad 10
</p>

> [!CAUTION]
> ## ⚠️ Untested prototype: not built, not tested
>
> **Rev 0.1 exists only as a design.** The board has not been manufactured yet, and no real-world tests
> have been done. So far it has only been checked on the computer (ERC, DRC and design review).
>
> - **Do not expect everything to work.** There may be design errors that only show up on real hardware,
>   and later revisions may change the schematic, layout and parts.
> - **Values in this README are design targets**, not measurements.
> - **No prototype is scheduled yet.** When a first board can be built depends mainly on the availability
>   of the BM1373. If you have the parts and the experience to try it yourself, feedback is very welcome.
>   Until a board has been verified (see [Status](#status)), building one is entirely at your own risk.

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
| **3.3 V supply** | on-board AP3211 buck with automatic switchover (TPS2116) to the T-Display-S3 when only USB is connected |
| **Cooling** | 2× Thermalright AXP120-X67, LGA115x hole pattern (75 × 75 mm) |
| **Fans** | 2× 4-pin PWM with speed readout (EMC2302) |
| **Temperature sensing** | every ASIC individually, plus 4 board sensors |
| **Expansion** | optional CAN bus to link several miners |
| **PCB** | 270 × 200 mm, 6 layers, 1.6 mm |


## Status

**Current stage: design only. No board has been produced or tested yet.**

- [x] Schematic complete, ERC without errors
- [x] Layout complete
- [ ] Final DRC and production files
- [ ] First prototype boards manufactured
- [ ] First prototype assembled
- [ ] Voltages, phase detection and temperatures verified
- [ ] Hashrate, power and thermals measured
- [ ] Gaia support in the firmware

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
    F3 --> V33["3.3 V buck<br/>AP3211"]
    V5 --> ESP["T-Display-S3"]
    V33 -- "with 12 V" --> MUX["3.3 V switchover<br/>TPS2116"]
    ESP -- "USB only" --> MUX
    MUX --> SENS["3.3 V rail<br/>sensors, logic"]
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
| Surface finish | ENIG recommended (fine-pitch parts, gold logo) |

Production files are not included. You can generate them from KiCad, for example with the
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
| **Voltage sensing, half A** | R29 / R30: at the ASICs | R46 / R48: at the regulator output, for testing |
| **Voltage sensing, half B** | R529 / R530: at the ASICs | R546 / R548: at the regulator output, for testing |
| **CAN bus** | not fitted | Fit U39, U40, SW1, J11, J13 and the parts around them |

**Never fit both sensing pairs of one half at the same time.** 

CAN switch SW1: switch 1 ON = slave, switch 2 ON = 120 Ω termination (first and last device only).

### Mounting

The board has twelve isolated M3 holes. **H9 and H10** in the centre end up underneath the coolers, so
fit their standoffs **before** mounting the coolers. Washers on these two must not exceed 7 mm.

### 3.3 V supply and USB-only checks

- **With 12 V:** the on-board 3.3 V buck (AP3211, behind F3) supplies the 3.3 V rail and has priority.
- **USB only:** the TPS2116 switches the rail over to the 3.3 V output of the T-Display-S3.

This is meant for hand assembly: solder one ASIC at a time and check it through its temperature sensor,
with only USB connected and without 12 V or coolers. In this mode, keep the load on the 3.3 V rail below
about 100 mA. Mining always needs 12 V and both coolers.

### First power-up

1. Check for shorts between 12 V, 5 V, 3.3 V, both core voltages and GND.
2. Check the polarity of the 12 V supply.
3. Mount both coolers and connect the fans. Never run the ASICs without cooling.
4. Insert F3 only and check 5 V, 3.3 V and the display.
5. Disconnect power, insert F1 and F2, then power up and watch the log.



## Firmware

The board is designed for [nerd-os-rs](https://github.com/shufps/nerd-os-rs). Support for the NerdOCTAXE-Gaia is not
prepared or released. It is planned to:

- drive both regulators and add up their current and power
- detect 5 or 6 phases for each half automatically
- read every ASIC temperature individually




## Credits

This project would not exist without the work of others:

- [NerdAxe](https://github.com/BitMaker-hub/NerdAxeUltra) by BitMaker
- [NerdQAxe+](https://github.com/shufps/qaxe) and [nerd-os-rs](https://github.com/shufps/nerd-os-rs) by shufps
- [Open Source Miners United](https://osmu.wiki/)

## Support

If you like this project and want to support future work:

```
bc1q42hscy668hz59qv8d44d5xvnw47jyc3xkd2pf0
```

## License

[CERN Open Hardware Licence Version 2 – Strongly Reciprocal](LICENSE) (CERN-OHL-S-2.0)
