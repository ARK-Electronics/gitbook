---
metaLinks:
  alternates:
    - ../ark-jetson-pab-carrier/power.md
---

# Power

## Inputs

The carrier runs from 5 V on three inputs, Power 1–3. Connect an [ARK PAB Power Module](../../../power/ark-pab-power-module/README.md) or an [ARK 12S PAB Power Module](../../../power/ark-12s-pab-power-module/README.md) to each one with the CLIK-Mate to Micro-Lock PLUS cables that ship with the carrier.

| Specification | Value |
|---------------|-------|
| Connectors | [Power 1–3](pinout.md), 6-pin Molex Micro-Lock PLUS |
| Current | 4 A per input |
| Overvoltage cutoff | 5.84 V per input |

Each input feeds the 5 V bus through its own ideal diode, with no priority between inputs. An input that loses power or rises above 5.84 V drops out, and the others keep the carrier running. Above 5.5 V the USB ports can switch off before the cutoff disconnects the input, so we suggest setting a bench supply to 5.2 V.

## How Many Inputs to Connect

How many inputs you need depends on your load. One input supplies up to 4 A, about 20 W, for the Jetson module, the flight controller and everything powered from the carrier, and an Orin NX module alone drew up to 29.4 W under CPU and GPU load, as [Jetson Power Draw](../../../knowledge-base/carrier-power-inputs.md#jetson-power-draw) shows. We recommend connecting all three inputs when the Jetson runs under load and the carrier also powers other peripherals. The inputs don't split the load evenly, so leave some margin below their combined rating. Your workload and peripherals set the real budget, so we suggest measuring it on your vehicle.

## Outputs

| Rail | Limit | Connectors |
|------|-------|------------|
| `VDD_5V_HIPOWER` | 1.5 A typical, shared | Primary Avionics pins 13 and 15 |
| `VDD_5V_PERIPH` | 1.5 A typical, shared | Primary Avionics pins 22 and 40, Secondary Avionics pins 1, 13, 22 and 40. Also powers the CAN transceivers, and the fan headers on boards before Rev 3.0 |
| `VDD_5V_SBUS_RC` | 250 mA fuse | Primary Avionics pin 1, Secondary Avionics pin 15 |
| `3V3_FMU` | Flight controller module's 3.3 V, with a 250 mA fuse on Primary Avionics pin 8 | Primary Avionics pin 8, Flight Controller Debug pin 1 |
| Fan 5 V | 500 mA fuse, shared by both fan headers | Fan pin 2 |
| Camera 3.3 V | 1 A fuse each | CAM0, CAM1 |
| `3V3`, Jetson side | 12 A regulator, shared with the cameras, the USB hub and the Ethernet switch | M.2 Key E, M.2 Key M (SSD), UART2 (Jetson Debug) pin 1 |
| USB VBUS | 1.5 A typical each | Both JST-GH USB ports |
| USB VBUS | 1.5 A typical, on only while a device is connected | USB-C |
| USB VBUS | 1 A typical, 750 mA minimum | Pixhawk Payload Bus pin 24 |
| HDMI 5 V | 500 mA fuse | Micro HDMI |

The Jetson module, the flight controller module and every rail above draw from the combined power inputs. `VDD_5V_HIPOWER` and `VDD_5V_PERIPH` stay on unless the flight controller switches them off.

The Jetson-side 3.3 V rail, `3V3`, powers the cameras, the M.2 slots, the USB hub and the Ethernet switch, and stays off while the Jetson is in reset or no Jetson module is installed. The flight controller runs without a Jetson module, since its 3.3 V comes from the flight controller module, but it then has no USB or Ethernet connection through the carrier.

An overload on `VDD_5V_HIPOWER` or `VDD_5V_PERIPH` switches that rail off, and every connector on it loses power. The rail retries every 64 ms, and after 15 failed tries it stays off until you power cycle the carrier or the flight controller switches it off and on again.
