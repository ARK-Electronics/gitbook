# Firmware

The ARK 12S CAN ESC runs ARK32 with a DroneCAN interface. The build target is `ARK_G431_CAN`.

Two images live in flash: a bootloader at the start of flash and the application above it. The bootloader is what makes updates over CAN possible, so leave it in place unless you are deliberately recovering a board.

The application carries the matching bootloader and installs it after its first software reset when the one on the chip is older, such as the reset at the end of a CAN update. An update from ARK32 32.2 or earlier therefore ends with one extra reset while the ESC installs bootloader V20.

{% hint style="warning" %}
Remove the propeller before powering the ESC on the bench. Several of the procedures below power the motor stage.
{% endhint %}

***

## Flashing over SWD

Use this for first bring up, for loading a factory image, or to recover a board that no longer appears on the CAN bus.

Connect an ST-LINK to J3:

| ST-LINK         | J3 Pin |
| --------------- | ------ |
| SWDIO           | 4      |
| SWCLK           | 5      |
| GND             | 6      |
| 3.3V (optional) | 1      |

{% hint style="danger" %}
Do not connect the ST-LINK 3.3V line while the ESC is powered from a battery or bench supply. Connect SWDIO, SWCLK, and GND only.
{% endhint %}

Flash the combined **factory image** to `0x08000000`. It contains the bootloader, padding up to the application offset, the application itself, and the EEPROM defaults, so one write leaves the ESC in the state it ships in.

| Region      | Address              |
| ----------- | -------------------- |
| Bootloader  | `0x08000000`         |
| Application | Above the bootloader |
| EEPROM      | `0x0801F800`         |

{% hint style="danger" %}
Do not write a bare application binary to `0x08000000`. It overwrites the bootloader. The flashing tool reports success, but the ESC will not appear on the CAN bus and cannot be updated over CAN afterwards. Recover by flashing the factory image over SWD.
{% endhint %}

For ST-LINK setup, udev rules, and command line invocations, see the [ST-LINK Flashing Guide](../../../knowledge-base/st-link-flashing-guide.md).

***

## Updating from a PX4 Flight Controller

PX4 flashes DroneCAN nodes automatically at boot. This is the least equipment intensive method — it needs nothing beyond the flight controller and its SD card.

{% hint style="info" %}
Keep the vehicle disarmed during the update. The ESC refuses firmware while its motor is spinning or a throttle above zero is commanded. A disarmed flight controller sends zero throttle, so the ESC outputs can stay assigned.
{% endhint %}

1. Copy the firmware binary to the root of the flight controller's SD card.
2. Power cycle the vehicle and wait for the update to finish.

On boot PX4 reads the board ID from the metadata block embedded in the binary, moves the file to `/fs/microsd/ufw/`, and deletes it from the SD card root. The file name does not matter — only the embedded metadata is used to match the file to the node.

{% hint style="warning" %}
The flight controller must have an SD card installed. PX4 uses it for both dynamic node allocation and CAN firmware update — without one the ESC is never assigned a node ID and will not appear on the bus.
{% endhint %}

{% hint style="info" %}
The firmware stays in `/fs/microsd/ufw/` and PX4 re-flashes any matching ESC on the bus whose firmware differs from it. This keeps a replacement ESC in sync automatically, but it also means you must clear that file before flashing a different version by any other method.
{% endhint %}

{% hint style="info" %}
For remote or scripted updates, upload to `/fs/microsd/ufw_staging/` instead. PX4 moves the file into `/fs/microsd/ufw/` on the next boot, which avoids write conflicts if the file lands while the vehicle is running.
{% endhint %}

### If the Update Never Starts

Work through these in order:

* The vehicle is armed, so the ESC is receiving throttle commands.
* No SD card in the flight controller, or the binary was left in `/fs/microsd/ufw/` from a previous update at the same version.
* `UAVCAN_ENABLE` is `0` or `1`, so the node is never allocated an ID.

***

## Updating with the DroneCAN GUI Tool

Use this when the ESC is not connected to a PX4 flight controller, or when you want to flash a single ESC directly. You need:

* A USB-to-CAN adapter that supports SLCAN, such as the Zubax Babel, on the same CAN bus. PX4 cannot expose its own CAN bus to the tool — see the _ArduPilot - Flight Controller as CAN Interface_ section of the [DroneCAN GUI Tool Guide](../../../knowledge-base/dronecan-gui-tool-guide.md) for the ArduPilot alternative.
* A dynamic node ID allocation server on the bus. Either a flight controller with `UAVCAN_ENABLE` set to `2` or `3`, or the DroneCAN GUI Tool's own allocation server, started with the rocket icon in the tool's main window.

Upload the firmware binary to the node — see the [DroneCAN GUI Tool Guide](../../../knowledge-base/dronecan-gui-tool-guide.md) for connection and upload steps.

{% hint style="warning" %}
If a flight controller is on the same bus acting as the allocation server, keep it disarmed. The ESC refuses firmware while a throttle above zero is commanded, whichever tool is doing the flashing.
{% endhint %}

{% hint style="warning" %}
If the flight controller still has firmware in `/fs/microsd/ufw/`, it will re-flash the ESC on the next boot and undo the update. Clear that file from the SD card first.
{% endhint %}

***

## ARK32 Configurator

[https://ark32.arkelectron.com](https://ark32.arkelectron.com)

The ARK32 Configurator is the web tool for reading and writing ESC settings and for updating firmware. Use it to check what version an ESC is running, adjust the protection and ramp settings, assign ESC indices, and restore defaults.

{% hint style="warning" %}
A restore to defaults returns the ESC to the protection envelope it shipped with, not to the configurator's own disabled defaults. Confirm the current and temperature limits after any restore.
{% endhint %}

***

## Node Parameters

DroneCAN parameter names, as the [DroneCAN GUI Tool](../../../knowledge-base/dronecan-gui-tool-guide.md) shows them, with the values the ESC ships with.

| Parameter | Shipped | Description |
|-----------|---------|-------------|
| `ESC_INDEX` | 0 | Motor the flight controller commands this ESC as, 0–31. See [ESC Index / Motor Index](#esc-index-motor-index) |
| `CAN_NODE` | 0 | Fixed node ID. `0` uses dynamic node allocation |
| `CAN_TERM_ENABLE` | 0 | Set to `1` on an ESC at either end of the bus to enable its 120Ω termination resistor |
| `CAN_FD_MBPS` | 0 | CAN FD data bitrate. `0` follows the flight controller; `1`, `2`, `4` or `5` fixes it in Mbps. See [CAN FD](#can-fd) |
| `TELEM_RATE` | 25 | ESC telemetry rate in Hz. `0` disables it |
| `REQUIRE_ARMING` | 1 | Ignore throttle commands until the flight controller reports armed |
| `REQUIRE_ZERO_THROTTLE` | 1 | Arm only after a zero throttle command |
| `CURRENT_LIMIT` | 200 | Current limit in A |
| `TEMPERATURE_LIMIT` | 105 | Temperature foldback onset in °C, read from the MCU die sensor |
| `TEMP_DERATE_BAND` | 15 | Temperature derate band in °C, from the onset to full derate |
| `MOTOR_KV` | 1020 | Motor nameplate kV |
| `MOTOR_POLES` | 14 | Magnets on the rotor |
| `MAX_RAMP` | 5 | Throttle ramp ceiling in 0.1 %/ms. `5` is 0.5 %/ms, zero to full throttle in 200 ms |

The current and temperature limits are firmware limits and they sit well below the hardware overcurrent trip. Foldback reduces power progressively across the derate band rather than cutting output abruptly.

### ESC Index / Motor Index <a href="#esc-index-motor-index" id="esc-index-motor-index"></a>

When the ESC is commanded over CAN, PX4 and ArduPilot identify each motor by its **ESC Index** (also labeled **Motor Index** in the configurator). This is not the DroneCAN node ID — node IDs can be allocated automatically, but the index is how the flight controller maps a throttle command to a specific motor.

Every ESC on the same CAN bus must have a unique index. The index is zero-based and should match the motor order in the flight controller:

| Airframe    | Indices      |
| ----------- | ------------ |
| Quadcopter  | `0`, `1`, `2`, `3` |
| Hexacopter  | `0` through `5`    |
| Octocopter  | `0` through `7`    |

Set the index in the [ARK32 Configurator](https://ark32.arkelectron.com) or with the [DroneCAN GUI Tool](../../../knowledge-base/dronecan-gui-tool-guide.md), one ESC at a time. If two ESCs share an index, they both respond to the same motor command.

This setting only applies when the ESC is driven over CAN. PWM and DShot use the physical signal wire, so the index is unused.

{% hint style="warning" %}
When running over CAN, each ESC on the same bus must have a unique **ESC Index / Motor Index**. Assign unique indices before commanding more than one ESC on the bus. Boards that have not been configured will share the same index.
{% endhint %}

***

## CAN FD

The ESC runs CAN FD with ARK32 32.1 or later. With `CAN_FD_MBPS` at `0` it follows the flight controller: once the flight controller sends ESC commands as CAN FD, the ESC replies in CAN FD at the same data rate, and each telemetry message takes one frame instead of three. On a port the flight controller runs as classic CAN, the ESC stays on classic CAN.

| Autopilot | Version | Setup |
| --------- | ------- | ----- |
| PX4 | v2.0 or later, PX4 `main` until v2.0 is released | Set `UAVCAN_FD_RATE1` for CAN1 or `UAVCAN_FD_RATE2` for CAN2 to the data rate, then reboot. See [CAN FD](https://docs.px4.io/main/en/dronecan/#can-fd) in the PX4 docs |
| ArduPilot | Tested on 4.7.3 | Set `CAN_P1_FDBITRATE` to the data rate in Mbps and add `4` (CAN FD) to `CAN_D1_UC_OPTION`, then reboot. ArduPilot then sends all DroneCAN traffic on that port as CAN FD |

Every node on a CAN FD bus must support CAN FD, so we recommend keeping the ESCs on their own CAN port. We recommend 4 Mbps. On PX4 it is the highest rate the [ARK FPV](../../../flight-controller/ark-fpv/README.md) and [ARKV6X](../../../flight-controller/arkv6x/README.md) can run and the most we recommend on the [ARKV6X-RT](../../../flight-controller/arkv6x-rt/README.md).

We also recommend leaving `CAN_FD_MBPS` at `0`. An ESC fixed to a rate only talks to a flight controller running that rate.

***

## Debug Console

The console comes out on **J3 pin 2 at 115200 baud, 8N1**. It is transmit only — the ESC prints, it does not accept commands. Connect J3 pin 2 to your adapter's RX and J3 pin 6 to GND.

On startup the ESC prints a banner identifying the firmware and the console configuration. After that it prints two kinds of line:

* **State transitions** — `esc: <from> -> <to>`
* **Faults and events** — `fault: <name>`

### Event Names

| Name          | Meaning                                                          |
| ------------- | ---------------------------------------------------------------- |
| `boot`        | Firmware started                                                 |
| `nFAULT`      | Gate driver fault, unclassified                                  |
| `nFAULT UVLO` | Gate driver fault with a low bus voltage — undervoltage class    |
| `nFAULT OCP`  | Gate driver fault with high current or drive — overcurrent class |
| `nFAULT OTW`  | Gate driver fault with high temperature — overtemperature class  |
| `stuck`       | Rotor is not turning when it should be                           |
| `LVC`         | Low voltage cutoff reached                                       |
| `signal_lost` | Input signal lost                                                |
| `desync`      | Commutation lost sync with the rotor                             |
| `acq_desync`  | Sync lost during acquisition, before closed loop                 |
| `stall`       | Motor stalled                                                    |
| `gd_wake`     | Gate driver woken from sleep                                     |
| `gd_sleep`    | Gate driver put to sleep on idle                                 |

A queue overflow line means events were produced faster than the console could drain them, and some were dropped. It does not indicate a motor fault.

{% hint style="info" %}
The three `nFAULT` classes are the firmware's interpretation of a single gate driver fault line, cross referenced against bus voltage, current, and temperature at the moment the fault arrived. Treat the class as a strong hint rather than a definitive diagnosis, and check the plain `nFAULT` case against the bench conditions.
{% endhint %}
