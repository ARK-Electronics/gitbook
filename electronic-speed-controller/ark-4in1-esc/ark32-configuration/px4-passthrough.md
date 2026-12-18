---
description: Set up PX4 so the ARK32 Configurator reaches the ESCs through the flight controller.
---

# PX4 Passthrough

PX4 passes the configurator through to the ESCs with its `esc_4way` driver. It is in PX4 builds from `main`, not in PX4 1.18, and the ARKV6X, ARKV6X-RT, ARKV6S, ARK FPV and ARK Pi6X Flow builds enable it.

* **Motors on the ESC outputs.** `esc_4way` talks to the ESCs on the outputs assigned to motors in **Actuators**.
* **`SYS_USB_AUTO` set to 1.** At PX4's default, 2, the USB port starts MAVLink at once and never hears the configurator.
* **Nothing else on the USB port since power-up.** Close QGroundControl first: PX4 serves the configurator only when it is the first to speak on the port.
* **Disarmed.** PX4 ignores the configurator while armed.

The first **Connect** to a PX4 that is talking MAVLink offers **Set it up**, which sets `SYS_USB_AUTO` to 1 and reboots the flight controller. Click **Connect** again once it is back. The parameter stays at 1. To go back to PX4's default, set it to 2 in QGroundControl.

PX4 stops its motor outputs for the session and reboots when the configurator disconnects.

Then connect as on [ARK32 Configuration](README.md#connecting).
