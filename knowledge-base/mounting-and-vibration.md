---
description: >-
  How to mount an ARK flight controller, reduce vibration and set up notch
  filters.
---

# Mounting and Vibration

Hard mount the flight controller on every airframe. If vibration is still too high, reduce it at the source and set up dynamic notch filters. On a large, high-vibration airframe, hard mount an extended range flight controller. Design an isolation system only after you have tried both hard mounting and an extended range flight controller.

## Hard Mounting

Screw the flight controller or its carrier to the airframe without dampers. When you stack a 4-in-1 ESC with the flight controller, hard mount the ESC as well. The ARK FPV and ARK 4IN1 ESC ship with vibration dampers, and we recommend mounting both boards without them.

Dampers have a resonance of their own. If the airframe excites it, the flight controller sees more vibration than it would hard mounted. Soft mounting also adds [control latency](https://docs.px4.io/main/en/config_mc/filter_tuning#control-latency). Filter tuning on hard mounted boards repeats well from one vehicle to the next.

Carbon fiber is conductive, so insulate the board from a carbon fiber frame as described in [Power and Grounding](power-and-grounding.md#ground-loops).

## Vibration at the Source

* Balance the props.
* Tighten the motor mounts.
* Use stiff arms.
* Secure the cables.

## Dynamic Notch Filters

Use DShot with serial telemetry or bidirectional DShot, so the notch filters can track motor RPM. DroneCAN ESCs also report RPM. If your ESCs don't report RPM, use the FFT notch.

Some flight controller outputs don't support DShot. Check the output list on your flight controller's product pages before you wire the motors.

| Autopilot | Filter setup | Vibration in logs |
|---|---|---|
| PX4 | [Filter Tuning](https://docs.px4.io/main/en/config_mc/filter_tuning#dynamic-notch-filters), [DShot](https://docs.px4.io/main/en/peripherals/dshot) | [Flight Review](https://docs.px4.io/main/en/log/flight_review#vibration) |
| ArduPilot | [Notch Filtering](https://ardupilot.org/copter/docs/common-imu-notch-filtering.html) | [Measuring Vibration](https://ardupilot.org/copter/docs/common-measuring-vibration.html) |

## Extended Range Flight Controllers

A higher range IMU keeps measuring where a ±16 g accelerometer clips. Clipping shows in a PX4 log as a rising `accel_clipping` count in `vehicle_imu_status`, and in an ArduPilot log as rising `Clip` values in the `VIBE` message.

| Flight controller | IMU | Accelerometer range |
|---|---|---|
| [ARKV6X Extended Range](../flight-controller/arkv6x/README.md#variants) | 3× IIM-42653 | ±32 g |
| [ARKV6S](../flight-controller/arkv6s/README.md) | IIM-42653 | ±32 g |
| [ARK FPV](../flight-controller/ark-fpv/README.md#variants) | IIM-42653 | ±32 g |
| [ARK FPV 32X](../flight-controller/ark-fpv/README.md#variants) | LSM6DSV32X | ±32 g |
| [ARKV6X-RT](../flight-controller/arkv6x-rt/hardware.md#specifications) Rev 1.0 | ICM-45686 and IIM-20670 | ±32 g and ±65.5 g |

The standard ARKV6X and the ARK Pi6X measure up to ±16 g.

## Isolation Systems

Isolate the whole avionics plate instead of the flight controller alone, because the added mass makes it easier to isolate. Choose the dampers for your airframe's vibration and the weight on the plate. The right stiffness depends on the airframe, so test several durometers in flight.
