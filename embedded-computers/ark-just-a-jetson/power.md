# Power

## Inputs

The board runs from either of two inputs. `BAT IN` takes a battery and feeds an onboard 5.2 V regulator, and `5V IN` takes a 5 V supply such as an [ARK PAB Power Module](../../power/ark-pab-power-module/README.md).

| Input | Connector | Rating |
|-------|-----------|--------|
| `BAT IN` | [XT60](pinout.md) | 5.5–75 V, through a 5.2 V, 8 A regulator |
| `5V IN` | [6-pin Molex CLIK-Mate](pinout.md) | 5 V, 6 A |

The regulator's output and `5V IN` each feed the 5 V bus through their own ideal diode, and each disconnects above 5.84 V. The one at the higher voltage carries the load, and the other takes over if it drops out. We haven't measured how the two divide a load, so we suggest treating a second input as a backup rather than extra capacity. We recommend `BAT IN` for a vehicle, since its regulator has the most headroom. `5V IN` alone supplies about 30 W, close to what an Orin NX under load draws on its own, as [Jetson Power Draw](../../knowledge-base/carrier-power-inputs.md#jetson-power-draw) shows.

{% hint style="danger" %}
Check the battery's polarity before you connect it to `BAT IN`, which has no reverse-polarity protection.
{% endhint %}

The [INA238 power monitor](ina238-power-monitor-guide.md) measures the battery voltage and the current through `BAT IN`, which includes `BAT OUT`.

## Outputs

| Rail | Limit | Connectors |
|------|-------|------------|
| `VBAT_OUT` | Battery voltage from `BAT IN`, no fuse | BAT OUT (XT30) |
| `VDD_5V_JPERIPH` | 1.5 A typical, shared | CAN, UART0/GPIO, SPI/GPIO, Fan |
| Fan 5 V | 500 mA fuse, inside `VDD_5V_JPERIPH` | Fan |
| `VDD_5V_JPERIPH_2` | 1.5 A typical, shared | UART1/GPIO, UART2/I2C0, I2S/GPIO |
| USB VBUS | 1 A typical, 750 mA minimum, each | Both USB JST-GH |
| USB VBUS | 1.5 A typical each | Both USB-A |
| USB VBUS | 1.5 A typical, on only while a device is connected | USB-C |
| `5V_PCIE_FFC` | 1 A, set by the connector's two 0.5 A power pins | PCIE |
| HDMI 5 V | 500 mA fuse | HDMI |
| Camera 3.3 V | 1 A fuse each | CAM0/CSI0, CAM1/CSI2 |
| `3V3` | 12 A regulator, shared with the cameras and the USB hub | M.2 Key E, M.2 Key M (SSD) |

The Jetson module and every 5 V and 3.3 V rail above draw from the same 5 V bus. `VDD_5V_JPERIPH`, `VDD_5V_JPERIPH_2` and `3V3` stay off while the Jetson is in reset, and so do the cameras, the M.2 slots, the USB ports and `5V_PCIE_FFC`.

An overload on `VDD_5V_JPERIPH` or `VDD_5V_JPERIPH_2` switches that rail off, and every connector on it loses power. The rail retries every 64 ms, and after 15 failed tries it stays off until the Jetson resets or you power cycle the board. Every fuse on the board is resettable and recovers once the overload is removed.
