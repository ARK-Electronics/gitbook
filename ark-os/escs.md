---
description: Configure and flash the ESCs through the flight controller from the ARK-UI ESCs page.
---

# ESCs

The **ESCs** page in ARK-UI is the [ARK32 Configurator](https://ark32.arkelectron.com/) served by the companion computer, and it reaches the ESCs through the flight controller's USB connection to the companion. Open `http://<hostname>.local`, such as `http://pi6x.local`, from any computer on the same network and click **ESCs**. It reads, writes and flashes AM32 and ARK32 ESCs the same way the hosted configurator does, so the settings on [ARK32 Configuration](../electronic-speed-controller/ark-4in1-esc/ark32-configuration.md) apply.

| Autopilot | Requirement |
| --------- | ----------- |
| PX4       | A build from `main` with ESC passthrough (`esc_4way`), which ARK's PX4 boards enable. PX4 1.18 doesn't include it. |
| ArduPilot | The motor outputs and passthrough parameters on [Ardupilot ESC Passthrough](../electronic-speed-controller/ark-4in1-esc/firmware/ardupilot-esc-passthrough.md), then a reboot. |

## Connecting on PX4

Each session on PX4 starts with **Set it up**. The first **Connect** offers it, and clicking it sets `SYS_USB_AUTO` to 1 and reboots the flight controller, so its USB port listens for the configurator. Click **Connect** again once the flight controller is back. When you disconnect, ARK-OS sets `SYS_USB_AUTO` back to 2, so the port talks MAVLink again.

## While a Session Is Open

ARK-OS pauses MAVLink routing while a browser is connected, so ground stations and services that reach the flight controller through the companion lose it until you click **Disconnect**. If you close the page without disconnecting, ARK-OS gets the flight controller back after 60 s. The page refuses to connect while the vehicle is armed or while ARK-OS is flashing the flight controller, and only one browser can be connected at a time.

The **esc-configurator** service serves the page and is enabled by default.

The page has been tested on the ARK Pi6X Flow and on a Jetson carrier with JetPack 6. JetPack 7 hasn't been tested yet.
