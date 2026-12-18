# ARK32 Configuration

After flashing ARK32, you must configure each motor channel using the [ARK32 Configurator](https://ark32.arkelectron.com/). The default settings will not match your motor.

{% hint style="danger" %}
**Motor KV and Motor Poles must match your motor.** Incorrect values cause desync, failure to spin up, or motor stalling under load.
{% endhint %}

{% hint style="warning" %}
**Set the ramp rate for your prop.** Ramp rate is how fast throttle may change, in percent of full throttle per millisecond. The factory value is **2 %/ms** — throttle can move 2% of full throttle every millisecond, so going from zero to full throttle takes 50 ms. That is the right starting point for 5–10" vehicles. Too fast a ramp desyncs on a heavy prop. Raise it only if you need punch on a small high-kV motor. The setting is a **ceiling on all three rpm bands** — the firmware's own limits are 2 %/ms at startup, 6 %/ms at low rpm and 16 %/ms once spun up, and your value lowers each of them. At the factory 2 %/ms all three are flattened to 2.
{% endhint %}

## Connecting

The configurator reaches the ESCs through the flight controller's USB port. Set up the flight controller first:

| Autopilot  | Setup                                               |
| ---------- | --------------------------------------------------- |
| PX4        | [PX4 Passthrough](px4-passthrough.md)               |
| ArduPilot  | [ArduPilot Passthrough](ardupilot-passthrough.md)   |
| Betaflight | [Betaflight Passthrough](betaflight-passthrough.md) |

On a Pi6X Flow or a Jetson carrier, the flight controller's USB goes to the companion computer, so use the **ARK32** page in ARK-UI instead of the hosted configurator. See [ARK32 page](../../../ark-os/ark32.md).

1. Power the ESCs and connect the flight controller to your computer over USB.
2. Open the [ARK32 Configurator](https://ark32.arkelectron.com/), click **Port select** and pick the flight controller's port in your browser's list, then click **Connect**.\
   ![](../../../.gitbook/assets/ark32-configurator-connect.png)
3. Click **Read**. Each motor channel's settings appear.\
   ![](../../../.gitbook/assets/ark32-configurator-read.png)

<figure><img src="../../../.gitbook/assets/ark32-configurator-settings.png" alt=""><figcaption></figcaption></figure>

## Flashing Firmware

1. Click **Flash firmware**.
2. On the **Release** tab, choose a version. The configurator lists every published ARK32 release and picks the matching asset (`ARK32_ARK_4IN1_F051_<version>.hex`) from the board's own identifier.
3. Select the ESCs to flash and click **Start flash**.

The **Local** tab flashes a `.hex` from disk instead, for builds the configurator does not serve. Use the application `.hex`, not the `.factory.hex`, `.factory.img` or `.eeprom.bin` that also appear on an [ARK32 release](https://github.com/ARK-Electronics/ARK32/releases).

To flash over SWD instead, see [Flash Application](../firmware/flash-application.md).

## Required Settings

| Setting        | Value                                      | Description                                                                                |
| -------------- | ------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Motor KV       | From the motor's datasheet                 | RPM per volt rating of the motor. Used by ARK32 to derive timing and protection thresholds. |
| Motor Poles    | From the motor's datasheet. **2–128**.     | Number of **magnets on the rotor**, not stator slots.                                       |
| Max Ramp Speed | **2 %/ms** factory. **0.1–20 %/ms**.       | How fast duty may change, in percent of full throttle per millisecond. Caps all three rpm bands (firmware limits: startup 2, low rpm 6, high rpm 16 %/ms). Values under 1 %/ms use a finer 0.1 %/ms step. |

Starting ramp rates by motor kV: [Low KV Large Prop Systems](../firmware/#low-kv-large-prop-systems).

## Applying the Settings

1. Click **Read**.
2. Set **Motor KV**, **Motor Poles** and **Max Ramp Speed** for each of the four motor channels.
3. Click **Save**.

Every setting is documented in the configurator **Settings guide**. The same text lives in [ARK32 `doc/eeprom-settings.md`](https://github.com/ARK-Electronics/ARK32/blob/ark-release/doc/eeprom-settings.md).

To do the same from a terminal, see [Command Line](command-line.md).

## Edge Cases

Low-KV motors swinging large props (e.g. 6S with 10"+ props) may need a **lower** ramp rate to avoid desync on rapid throttle changes. If the motor stutters when you raise throttle quickly, reduce ramp until it stays locked. See [Low KV Large Prop Systems](../firmware/#low-kv-large-prop-systems).
