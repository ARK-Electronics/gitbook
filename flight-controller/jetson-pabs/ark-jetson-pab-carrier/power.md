# Power

## Inputs

The carrier runs from 5 V on three inputs, `POWER1`–`POWER3`. Each takes an [ARK PAB Power Module](../../../power/ark-pab-power-module/README.md) or an [ARK 12S PAB Power Module](../../../power/ark-12s-pab-power-module/README.md) with the cable that comes with the power module.

| Specification | Value |
|---------------|-------|
| Connectors | [`POWER1`–`POWER3`](pinout.md), 6-pin Molex CLIK-Mate |
| Current | 6 A per input |
| Overvoltage cutoff | 5.84 V per input |

Each input feeds the 5 V bus through its own ideal diode, with no priority between inputs. An input that loses power or rises above 5.84 V drops out, and the others keep the carrier running. Above 5.5 V the USB ports can switch off before the cutoff disconnects the input, so we suggest setting a bench supply to 5.2 V.

## How Many Inputs to Connect

How many inputs you need depends on your load. One input supplies up to 6 A, about 30 W, for the Jetson module, the flight controller and everything powered from the carrier, and an Orin NX module alone drew up to 29.4 W under CPU and GPU load, as [Jetson Power Draw](../../../knowledge-base/carrier-power-inputs.md#jetson-power-draw) shows. We recommend connecting all three inputs when the Jetson runs under load and the carrier also powers other peripherals. The inputs don't split the load evenly, so leave some margin below their combined rating. Your workload and peripherals set the real budget, so we suggest measuring it on your vehicle.

## Outputs

| Rail | Limit | Connectors |
|------|-------|------------|
| `VDD_5V_HIPOWER` | 1.5 A typical, shared | TELEM1, TELEM3, GPS2, CAN1 |
| `VDD_5V_PERIPH` | 1.5 A typical, shared | GPS1, CAN2, UART4/I2C3, I2C3, SPI6, ADIO |
| `VDD_5V_JPERIPH` | 1.5 A typical, shared | Jetson CAN, Jetson I2C0, Jetson SPI0, Jetson SPI1, Jetson I2S0, Jetson Fan |
| Fan 5 V | 500 mA fuse, inside `VDD_5V_JPERIPH` | Jetson Fan |
| `VDD_5V_SBUS_RC` | 250 mA fuse | RC pin 1 |
| `VDD_3V3_SPEKTRUM` | 250 mA | RC pin 4 |
| `3V3_FMU` | Flight controller module's 3.3 V, with a 250 mA fuse on GPS1 | GPS1 pin 8, FC Debug pin 1 |
| Camera 3.3 V | 1 A fuse each | Jetson CSI0–CSI3 |
| `3V3_DP` | 500 mA fuse | Mini DisplayPort |
| `3V3`, Jetson side | 12 A regulator, shared with the cameras, Mini DisplayPort and the USB hub | Jetson Debug, Jetson M.2 Key E, M.2 Key M (SSD) |
| USB VBUS | 1.5 A typical each | Standalone USB 3 port, both USB 3 ports on the combined connector |
| USB VBUS | 1 A typical, 750 mA minimum | USB 2.0 port |

The Jetson module, the flight controller module and every rail above draw from the combined power inputs. `VDD_5V_HIPOWER` and `VDD_5V_PERIPH` stay on unless the flight controller switches them off, and `VDD_3V3_SPEKTRUM` stays off until the flight controller switches it on. `VDD_5V_JPERIPH` and the Jetson-side 3.3 V rail, `3V3`, stay off while the Jetson is in reset. The flight controller's 3.3 V comes from the flight controller module and doesn't depend on the Jetson.

An overload on one of the three 1.5 A rails switches that rail off, and every connector on it loses power. The rail retries every 64 ms, and after 15 failed tries it stays off until you power cycle the carrier. The flight controller can also restore `VDD_5V_HIPOWER` and `VDD_5V_PERIPH` by switching them off and on. Every fuse on the carrier is resettable and recovers once the overload is removed.
