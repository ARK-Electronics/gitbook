# Power

## Inputs

The carrier runs from 5 V on one of three inputs. `POWER1` and `POWER2` take an [ARK PAB Power Module](../../power/ark-pab-power-module/README.md) or an [ARK 12S PAB Power Module](../../power/ark-12s-pab-power-module/README.md), and USB powers the board from a computer.

| Input | Connector | Rating |
|-------|-----------|--------|
| `POWER1`, `POWER2` | [6-pin Molex CLIK-Mate](pinout.md) | 5 V, 6 A each |
| USB | USB-C and the 4-pin JST-GH USB port, wired in parallel | 5 V from the computer |

Connect a computer to only one of the two USB ports, since their power and data lines are joined on the carrier.

## How the Inputs Combine

The carrier runs from one input at a time, in the order `POWER1`, `POWER2`, USB. An input counts as valid between 3.81 V and 5.85 V, and the carrier switches to the next one only when the selected input leaves that range. The inputs never share current, so the selected input carries the flight controller module and every rail, and a second power module gives you a backup supply, not more current.

The selected input feeds the flight controller module directly, and an ARKV6X needs 4.8–5.5 V. A `POWER1` that sags to 4.5 V stays selected and runs the ARKV6X below its minimum. An input above 5.85 V is ignored, so a 2S battery or a 6 V BEC on a power input won't power the board.

On USB alone, the computer's USB port powers the flight controller module and everything on the carrier's rails.

## Outputs

| Rail | Limit | Connectors |
|------|-------|------------|
| `VDD_5V_HIPOWER` | 1.5 A, shared | GPS2, TELEM1, TELEM3, CAN1 |
| `VDD_5V_PERIPH` | 1.5 A, shared | GPS1, TELEM2, UART4/I2C3, I2C3, CAN2, ADIO, SPI6 |
| `VDD_5V_SBUS_RC` | 250 mA fuse | RC/SBUS pin 1 |
| `VDD_5V_PPM_RC` | 250 mA fuse | PPM pin 1 |
| `VDD_3V3_SPEKTRUM` | 300 mA | RC/SBUS pin 4, DSM pin 1 |
| `3V3_FMU` | Flight controller module's 3.3 V, with a 250 mA fuse on GPS1 | GPS1 pin 8, Debug Port pin 1 |

The flight controller module and every rail above draw from the selected input. `VDD_5V_HIPOWER` and `VDD_5V_PERIPH` stay on unless the flight controller switches them off, and `VDD_3V3_SPEKTRUM` stays off until the flight controller switches it on.

An overload on `VDD_5V_HIPOWER` or `VDD_5V_PERIPH` switches that rail off, and every connector on it loses power. The rail retries every 64 ms, and after 15 failed tries it stays off until you power cycle the carrier or the flight controller switches it off and on again.
