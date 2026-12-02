---
description: >-
  How to mount an ARK flight controller, reduce vibration and set up notch
  filters.
---

# Mounting and Vibration

We recommend hard mounting the flight controller on every airframe. If you're still seeing too much vibration, start by reducing it at the source and setting up dynamic notch filters. For larger airframes with high vibration, we recommend hard mounting an extended range flight controller. Isolation systems should only be designed when absolutely necessary.

## Hard Mounting

We recommend mounting the flight controller or its carrier directly to the airframe. If you're stacking it with a 4-in-1 ESC we suggest hard mounting the ESC too.

Dampers and isolation systems introduce resonant modes of their own, and dynamic maneuvers that excite those modes make the problem worse. They also make it tricky to carry a tune or a mount design over from one airframe to the next.

Keep in mind that carbon fiber is conductive, so on a carbon fiber frame we suggest insulating the board as described in [Power and Grounding](power-and-grounding.md#ground-loops).

## Vibration at the Source

Vibration is best fixed at the source with balanced props, tight motor mounts, stiff arms and secured cables. It's also worth looking at the plate the flight controller is mounted to, since a thin or poorly supported plate can resonate like a drum and amplify the vibration right where the IMU is.

## Dynamic Notch Filters

We recommend running DShot with serial telemetry or bidirectional DShot so your notch filters can track motor RPM. DroneCAN ESCs report RPM as well. If your ESCs don't, you can use the FFT notch instead.

Not every output supports DShot, so it's worth checking the output list on your flight controller's product pages before you wire the motors.

| Autopilot | Filter setup | Vibration in logs |
|---|---|---|
| PX4 | [Filter Tuning](https://docs.px4.io/main/en/config_mc/filter_tuning#dynamic-notch-filters), [DShot](https://docs.px4.io/main/en/peripherals/dshot) | [Flight Review](https://docs.px4.io/main/en/log/flight_review#vibration) |
| ArduPilot | [Notch Filtering](https://ardupilot.org/copter/docs/common-imu-notch-filtering.html) | [Measuring Vibration](https://ardupilot.org/copter/docs/common-measuring-vibration.html) |

## Extended Range Flight Controllers

High vibration can clip a ±16 g accelerometer, and a higher range IMU gives you more headroom. In a PX4 log, clipping shows up as a rising `accel_clipping` count in `vehicle_imu_status`. In an ArduPilot log, look for rising `Clip` values in the `VIBE` message.

| Flight controller | IMU | Accelerometer range |
|---|---|---|
| [ARKV6X Extended Range](../flight-controller/arkv6x/README.md#variants) | 3× IIM-42653 | ±32 g |
| [ARKV6S](../flight-controller/arkv6s/README.md) | IIM-42653 | ±32 g |
| [ARK FPV](../flight-controller/ark-fpv/README.md#variants) | IIM-42653 | ±32 g |
| [ARK FPV 32X](../flight-controller/ark-fpv/README.md#variants) | LSM6DSV32X | ±32 g |
| [ARKV6X-RT](../flight-controller/arkv6x-rt/hardware.md#specifications) Rev 1.0 | ICM-45686 and IIM-20670 | ±32 g and ±65.5 g |
| [ARKV6X](../flight-controller/arkv6x/README.md#variants) | 2× ICM-42688-P and IIM-42652 | ±16 g |
| [ARK Pi6X](../flight-controller/ark-pi6x-flow/README.md) | 2× ICM-42688-P | ±16 g |

## Isolation Systems

If you do end up needing isolation, it's usually easier to isolate the whole avionics plate than the flight controller alone, since the added mass helps. The right damper depends on your airframe's vibration and the weight on the plate, so we suggest ordering a few durometers and finding out in flight which works best.
