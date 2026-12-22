---
description: Configure and flash the ESCs through the flight controller from the ARK-UI ARK32 page.
---

# ARK32

The **ARK32** page in ARK-UI is the [ARK32 Configurator](https://ark32.arkelectron.com/) served by the companion computer, and it reaches the ESCs through the flight controller's USB connection to the companion. Open `http://<hostname>.local`, such as `http://pi6x.local`, from any computer on the same network and click **ARK32**. It reads, writes and flashes AM32 and ARK32 ESCs the same way the hosted configurator does, so the settings on [ARK32 Configuration](../electronic-speed-controller/ark-4in1-esc/ark32-configuration/README.md) apply.

The page needs ARK-OS 1.6.0 or later. See [Installing and Updating ARK-OS](README.md#installing-and-updating-ark-os).

<figure><img src="../.gitbook/assets/ark-ui-ark32.png" alt=""><figcaption><p>The ARK32 page on a Pi6X Flow, with its four ESCs read</p></figcaption></figure>

| Autopilot | Requirement |
| --------- | ----------- |
| PX4       | A build from `main` with ESC passthrough (`esc_4way`), which ARK's PX4 boards enable. PX4 1.18 doesn't include it. See [PX4 Passthrough](../electronic-speed-controller/ark-4in1-esc/ark32-configuration/px4-passthrough.md). |
| ArduPilot | The motor outputs and passthrough parameters on [ArduPilot Passthrough](../electronic-speed-controller/ark-4in1-esc/ark32-configuration/ardupilot-passthrough.md), then a reboot. |

## Connecting on PX4

ARK-OS sets `SYS_USB_AUTO` back to 2 when you disconnect, so the port talks MAVLink again. Each session on PX4 therefore starts with **Set it up**, as on [PX4 Passthrough](../electronic-speed-controller/ark-4in1-esc/ark32-configuration/px4-passthrough.md), and a second **Connect** once the flight controller is back.

## While a Session Is Open

ARK-OS pauses MAVLink routing while a browser is connected, so ground stations and services that reach the flight controller through the companion lose it until you click **Disconnect**. If you close the page without disconnecting, ARK-OS gets the flight controller back after 60 s. The page refuses to connect while the vehicle is armed or while ARK-OS is flashing the flight controller, and only one browser can be connected at a time.

The **esc-configurator** service serves the page and is enabled by default.
