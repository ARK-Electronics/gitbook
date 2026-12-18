---
description: Flash the ARK32 application with the ARK32 Configurator or over SWD.
---

# Flash Application

To flash ARK32 through the flight controller with the ARK32 Configurator, see [Flashing Firmware](../ark32-configuration/README.md#flashing-firmware).

## Flashing over SWD

SWD flashes one ESC at a time through the 10-pin debug connector with an ST-LINK. The connector pinout and ST-LINK wiring are on [Flash Bootloader](flash-bootloader.md), and probe setup and `st-flash` on the [ST-LINK Flashing Guide](../../../knowledge-base/st-link-flashing-guide.md).

Download **`ARK32_ARK_4IN1_F051_<version>.hex`** from [ARK32 releases](https://github.com/ARK-Electronics/ARK32/releases). The HEX carries its own load address, so there is no offset to pass:

```bash
st-flash --format ihex write ARK32_ARK_4IN1_F051_<version>.hex
```

This writes the application only, so the ESC keeps its bootloader and its settings. An ESC without the bootloader needs the factory image instead; see [Flash Bootloader](flash-bootloader.md).

{% hint style="danger" %}
**Flashing alone is not enough.** You must now set **Motor KV** and **Motor Poles** for each motor channel — see [ARK32 Configuration](../ark32-configuration/README.md).
{% endhint %}
