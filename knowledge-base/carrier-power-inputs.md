---
description: How the 5V inputs on ARK carrier boards combine, and how much power a Jetson draws from them.
---

# Carrier Power Inputs

| Board | 5V inputs | Combining |
| --- | --- | --- |
| [ARK Pixhawk Autopilot Bus Carrier](../flight-controller/ark-pixhawk-autopilot-bus-carrier/power.md) | POWER1, POWER2, USB | Priority select |
| [ARK Jetson PAB Carrier](../flight-controller/jetson-pabs/ark-jetson-pab-carrier/power.md) | POWER1–3 | Ideal-diode OR |
| [ARK Jetson PAB Carrier V3](../flight-controller/jetson-pabs/ark-jetson-pab-carrier-v3/power.md) | Power 1–3 | Ideal-diode OR |
| [ARK Just A Jetson](../embedded-computers/ark-just-a-jetson/power.md) | 5V IN, BAT IN through the onboard 5.2 V regulator | Ideal-diode OR |
| [ARK VOXL2 RTK PAB Carrier](../flight-controller/ark-voxl2-rtk-pab-carrier/hardware.md) | VBRICK1, VBRICK2 on POWER | Ideal-diode OR |

## Priority Select

The highest-priority valid input powers the board and the others are disconnected: POWER1 > POWER2 > USB. An input is valid between 3.81 V and 5.85 V. Inputs never share current, so the 5V load must stay within the rating of the selected input.

## Ideal-Diode OR

Each input feeds the 5V bus through its own ideal diode, which blocks backfeed between inputs. There is no input priority.

* Two or more of the same ARK power module share the load unevenly, since the input at the highest voltage carries the most current. With three ARK PAB Power Modules drawing 44 W from their supplies to run an ARK Jetson PAB Carrier, two of the modules, both fed at 25 V, drew 20.5 W and 9.6 W. The total 5V draw can exceed one input's rating, but keep each input within its own.
* Inputs at different voltages don't share: the highest-voltage input carries the load. The [ARK PAB Power Module](../power/ark-pab-power-module/README.md) outputs 5.27 V and the [ARK 12S PAB Power Module](../power/ark-12s-pab-power-module/README.md) 5.2 V, so mixing them adds redundancy but not capacity.
* An input above 5.84 V is disconnected.

## Jetson Power Draw

The Jetson module takes most of a Jetson carrier's 5V power. We measured an Orin NX 16GB at the module's own power input:

| Carrier | Power mode | Load | Module power |
| --- | --- | --- | --- |
| ARK Just A Jetson | 40W, the default | CPU and GPU | 27.6 W |
| ARK Just A Jetson | MAXN\_SUPER | CPU and GPU | 29.4 W |
| ARK Jetson PAB Carrier | MAXN\_SUPER | GPU matrix multiply | 35.7 W |

The flight controller, the carrier's own rails and everything you power from the carrier add to the module's draw. We haven't measured an Orin Nano.
