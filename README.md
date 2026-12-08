# Industrial Controller #1 — Power Delivery Board

A custom 4-layer power PCB for an industrial process controller. It turns an 8–30 VDC input into protected 5 V, 3.3 V and 24 V rails and a constant-current LCD backlight supply.

Senior capstone (ECEN 403), Texas A&M University · Fall 2026
**Maahin Chudasama** — team lead and power subsystem owner

![Assembled power board on the bench](images/assembled-board.jpg)

## Overview

Our four-person team is building an industrial controller. It monitors process variables such as temperature, pressure, flow and liquid level, and drives four relays and a 4–20 mA output from a touchscreen interface. The project has four subsystems: analog front-end, OS and connectivity, application and GUI, and power delivery.

I designed, built and tested the power delivery board. My work covered:

- schematic design and component selection
- PCB layout in Altium, including design-rule cleanup to zero violations
- Gerber and drill files for fabrication
- hand assembly, bring-up, debugging and bench validation

## Requirements

| Item | Requirement |
|---|---|
| Input | External 8–30 VDC, 20 W continuous limit |
| 5 V rail | System-on-module and signal board (~1.02 A budget) |
| 3.3 V rail | LCD logic and touch controller (~0.17 A budget) |
| 24 V rail | Four relay coils and sensor excitation (~0.25 A budget) |
| Backlight | Constant-current LCD LED driver (~180 mA target) |
| Protection | Reverse polarity, transient suppression, current limiting |
| Control | Accept 1.8 V power-enable and backlight PWM signals from the processor board |

## Architecture

![Power subsystem architecture](images/power-architecture.png)

| Block | Part | Why |
|---|---|---|
| Input protection | Fuse, SMAJ33CA TVS, MAX17525 + external P-FET | Current limit set to 5.91 A (R25 = 6.34 kΩ) with auto-retry, so an overload restarts instead of latching off |
| 5 V | LT8610A synchronous buck | The input never falls below 5 V, so a buck is the efficient choice. 4.7 µH, 5 × 100 µF output, feedback set to 5.00 V |
| 3.3 V | LT1763 LDO, fed from 5 V | Simple and low-noise at a ~170 mA budget. About 0.39 W dissipation at test load |
| 24 V | LTC3115-1 buck-boost | An 8–30 V input falls on both sides of 24 V. Fed from the protected input, so it doesn't depend on the 5 V stage |
| Backlight | AP3031 boost LED driver | LED current set by a 1.2 Ω sense resistor (167 mA nominal) |
| Logic interface | SN74LVC1T45 level shifters | Translate the processor's 1.8 V enable and PWM signals |

**PCB:** 4 layers (top signal, inner ground, inner power, bottom signal), grouped by conversion stage, with wide copper for power paths and stitching vias for return paths.

| 3D view | Copper layout |
|---|---|
| ![3D render](images/pcb-3d-render.jpg) | ![Copper layout](images/pcb-copper-layout.jpg) |

## Schematics

**[View the full schematic (PDF)](hardware/Industrial_Controller_Schematics.pdf)**

It covers the input protection, the 5 V and 3.3 V regulators, the LCD backlight driver and the 24 V buck-boost.

## Test results

Test equipment: a two-channel electronic load in constant-current mode, bench supplies, a digital multimeter and an oscilloscope. Acceptance windows were ±5% (4.75–5.25 V and 3.135–3.465 V).

- **5 V and 3.3 V rails:** all 38 retained load points stayed inside both windows across 8, 12, 24 and 30 V input.
- **Heaviest load:** about 2.34 A total on the 5 V converter (2.1 A external plus the 3.3 V LDO's draw).
- **Undervoltage:** at 7 V input and below, both outputs shut off as designed.
- **24 V rail:** measured 23.89 V before the converter IC failed. A replacement is on order.

| Input | 5 V load | 3.3 V load | 5 V out | 3.3 V out | Input current |
|---:|---:|---:|---:|---:|---:|
| 8 V | 2.036 A | 0.243 A | 4.971 V | 3.300 V | 1.602 A |
| 12 V | 2.100 A | 0.244 A | 4.900 V | 3.300 V | 1.112 A |
| 24 V | 2.100 A | 0.244 A | 4.900 V | 3.300 V | 0.560 A |
| 30 V | 2.034 A | 0.244 A | 4.971 V | 3.300 V | 0.428 A |

![5 V and 3.3 V regulation across the input range](images/rail-regulation-8-30V.png)

Full data: [`test-data/`](test-data/)

## Debugging

**Short on the 5 V rail.** At first power-up the 5 V rail sat at 0.97 V with 12 V at the regulator input, and unpowered it measured about 5 Ω to ground. Lifting the inductor (L1) showed the regulator side was fine (~1 MΩ), so the short was downstream. With no thermal camera available, I pushed a current-limited 0.5 V into the rail (~60 mA) and measured a few millivolts across the backlight inductor (L2). Removing L2, then the backlight driver (U5), isolated the short to U5 or its solder joints. I also found and resoldered a poor joint on the feedback resistor (R8). The 5 V rail then regulated correctly.

**24 V stage.** The output initially sat near 11.5 V. A scope capture of the switch node showed the converter switching at 983 kHz, close to its 1 MHz design, so the controller was running but not regulating. I traced the problem to a bad solder joint on a bootstrap capacitor (C24). After resoldering, the output reached 23.89 V before the converter IC was damaged.

![Switch node of the 24 V converter](images/scope-24v-switch-node.jpg)

*Switch-node diagnostic capture (983 kHz, 15.1 V peak-to-peak). This shows switching activity, not the regulated 24 V output.*

## Status and next steps

- [x] 5 V and 3.3 V rails validated at 2 A+ across 8–30 V
- [x] Undervoltage shutdown confirmed
- [ ] Replace the 24 V converter IC and test it at full load
- [ ] Measure backlight current with the real LCD

## Repository contents

| Folder | Contents |
|---|---|
| [`docs/`](docs/) | Full power subsystem report (PDF), with schematics in Appendix A |
| [`images/`](images/) | Board photos, PCB views, architecture diagram, scope capture |
| [`test-data/`](test-data/) | Electronic-load and resistor-load measurements (CSV) |
| [`hardware/`](hardware/) | Altium project and Gerber files |

## Contact

Maahin Chudasama · [LinkedIn](https://www.linkedin.com/in/maahin-chudasama/) · maahinc@gmail.com
