# Hardware Reference

{% hint style="info" %}
The ARKV6X-RT is a flight-controller module. It needs a Pixhawk Autopilot Bus carrier, such as the [ARK Pixhawk Autopilot Bus Carrier](../ark-pixhawk-autopilot-bus-carrier/README.md). Wiring connectors (GPS, TELEM, CAN, PWM, Ethernet, power) are on the carrier. See the [ARK Pixhawk Autopilot Bus Carrier Pinout](../ark-pixhawk-autopilot-bus-carrier/pinout.md).

That pinout labels signals with ARKV6X names, such as `UART5` on TELEM2 and `I2C3` on the I2C3 connector. The ARKV6X-RT names are different. Use the [Serial Port Mapping](#serial-port-mapping) and [I2C Bus Mapping](#i2c-bus-mapping) tables on this page.
{% endhint %}

<figure><img src="../../.gitbook/assets/ark_v6xrt_top.jpg" alt="ARKV6X-RT Rev 1.0, PAB connector side"><figcaption><p>ARKV6X-RT Rev 1.0, PAB connector side</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/ark_v6xrt_bottom.jpg" alt="ARKV6X-RT Rev 1.0, MicroSD side"><figcaption><p>ARKV6X-RT Rev 1.0, MicroSD side</p></figcaption></figure>

## Specifications

{% hint style="info" %}
ARK ships Rev 2.0, which has three ST LSM6DSV32X IMUs. Rev 1.0 boards have an ICM-45686, an IIM-20670, and an LSM6DSV80X, with the barometer on a different bus. See [Revisions](#revisions).
{% endhint %}

Values are for Rev 2.0.

| Specification | Value |
|---------------|-------|
| MCU | [NXP i.MX RT1176](https://www.nxp.com/products/i.MX-RT1170), MIMXRT1176DVMAB. 1 GHz Arm Cortex-M7: PX4 clocks this core at 996 MHz. 400 MHz Arm Cortex-M4: PX4 clocks this core at 392.73 MHz and leaves it idle. 2 MB RAM |
| Code store | 64 MB Macronix MX25UM51345G octal NOR on FlexSPI1. The RT1176 fetches instructions from that flash (execute-in-place). PX4 uses the first 4 MB |
| Secure element | [NXP EdgeLock SE051](https://www.nxp.com/products/SE051), I2C address 0x48 |
| IMU, SPI1 | [ST LSM6DSV32X](https://www.st.com/en/mems-and-sensors/lsm6dsv32x.html), ±32 g / ±4000 dps. Primary IMU, and the heater sense point |
| IMU, SPI2 | [ST LSM6DSV32X](https://www.st.com/en/mems-and-sensors/lsm6dsv32x.html), ±32 g / ±4000 dps |
| IMU, SPI3 | [ST LSM6DSV32X](https://www.st.com/en/mems-and-sensors/lsm6dsv32x.html), ±32 g / ±4000 dps |
| Barometer | [Bosch BMP390](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/pressure-sensors-bmp390.html) on I2C3, address 0x76 |
| Magnetometer | [ST IIS2MDC](https://www.st.com/en/mems-and-sensors/iis2mdc.html) on I2C3, address 0x1E |
| FRAM | Infineon FM25V02A, 256 Kbit (32 KB), on FlexSPI2. PX4 stores parameters here |
| Form factor | [Pixhawk Autopilot Bus (PAB)](https://github.com/pixhawk/Pixhawk-Standards/blob/master/DS-010%20Pixhawk%20Autopilot%20Bus%20Standard.pdf): 100-pin Hirose DF40C-100DP-0.4V(51) and 50-pin Hirose DF40C-50DP-0.4V(51). Fits any [PAB-compatible carrier](https://docs.px4.io/main/en/flight_controller/pixhawk_autopilot_bus.html) |
| Heater | 1 W on 5 V, about 200 mA, for warming the sensors in extreme cold |
| Indicators | Red, green, and blue LEDs |
| Storage | MicroSD slot. A MicroSD card is included |
| Boot button | Onboard. The boot mode is read only at power-on or reset. Hold the button while powering on to select the ROM serial downloader. Otherwise the board boots from the programmed fuses |
| Power | 5 V from the carrier, 500 mA: 300 mA for the main system, 200 mA for the heater |
| Dimensions | 3.6 × 2.9 × 0.5 cm |
| Weight | 5.0 g |

## Pinout

The board-to-board pinout is the [DS-010 Pixhawk Autopilot Bus Standard](https://github.com/pixhawk/Pixhawk-Standards/blob/master/DS-010%20Pixhawk%20Autopilot%20Bus%20Standard.pdf).

GPS, TELEM, CAN, PWM, Ethernet, and power connectors are on the carrier.

{% content-ref url="../ark-pixhawk-autopilot-bus-carrier/pinout.md" %}
[pinout.md](../ark-pixhawk-autopilot-bus-carrier/pinout.md)
{% endcontent-ref %}

## Interfaces

These signals are on the PAB connectors. A carrier decides which of them reach a jack.

* 12 FMU PWM outputs. A carrier with PX4IO adds 8 more.
* Eight serial ports: GPS1, GPS2, TELEM1, TELEM2, TELEM3, TELEM4, PX4IO/RC, and the debug console
* Four I2C buses: I2C1, I2C2, I2C3, and I2C6. I2C3 is internal and holds the onboard IIS2MDC and BMP390. On Rev 1.0 the BMP390 is on I2C2, which also runs to the carrier GPS2 and POWER2 connectors. See [I2C Bus Mapping](#i2c-bus-mapping).
* SPI1, SPI2, and SPI3 serve the onboard IMUs. SPI6 is the external bus, with two chip selects, two data-ready lines, and a reset.
* CAN1, CAN2, and CAN3. The default PX4 build enables two CAN interfaces.
* 100BASE-T Ethernet on ENET2. The module drives RMII, PHY power, and the PHY interrupt. The PHY, magnetics, and jack are on the carrier.
* USB
* MicroSD
* SWD and the system console, on the carrier FMU Debug connector

## Serial Port Mapping

PX4 on the ARKV6X-RT. Flow control is CTS/RTS on the TELEM ports that have it. The last column is the connector and signal name on the [ARK PAB Carrier pinout](../ark-pixhawk-autopilot-bus-carrier/pinout.md), which uses ARKV6X UART names.

| UART     | Device     | Port            | Flow control | ARK PAB Carrier connector (pinout label) |
| -------- | ---------- | --------------- | :----------: | ---------------------------------------- |
| LPUART1  | /dev/ttyS0 | Debug Console   |      No      | Debug Port (Console TX/RX)               |
| LPUART3  | /dev/ttyS1 | GPS1            |      No      | GPS1 (`USART1`)                          |
| LPUART4  | /dev/ttyS2 | TELEM1          |     Yes      | TELEM1 (`UART7`)                         |
| LPUART5  | /dev/ttyS3 | GPS2            |      No      | GPS2 (`UART8`)                           |
| LPUART6  | /dev/ttyS4 | PX4IO / RC      |      No      | RC/SBUS (`USART6`)                       |
| LPUART8  | /dev/ttyS5 | TELEM2          |     Yes      | TELEM2 (`UART5`)                         |
| LPUART10 | /dev/ttyS6 | TELEM3          |     Yes      | TELEM3 (`USART2`)                        |
| LPUART11 | /dev/ttyS7 | TELEM4          |      No      | UART4/I2C3 (`UART4`)                     |

{% hint style="info" %}
The bootloader brings up LPUART8 only, at 1,500,000 baud. UART flashing uses the carrier TELEM2 connector. See [Firmware](firmware.md).
{% endhint %}

## I2C Bus Mapping

PX4 bus numbers, as used by driver `-b` options and parameters such as `PCA9685_EN_BUS`.

| PX4 bus | ARK PAB Carrier connectors | Onboard devices                              |
| ------- | -------------------------- | -------------------------------------------- |
| 1       | GPS1, POWER1               | None                                         |
| 2       | GPS2, POWER2               | None. Rev 1.0: BMP390 at 0x76                |
| 3       | None (internal)            | IIS2MDC at 0x1E, BMP390 at 0x76. Rev 1.0: IIS2MDC only |
| 6       | I2C3, UART4/I2C3           | None                                         |

The carrier's `I2C3` connectors are bus 6 on the ARKV6X-RT, not bus 3. Bus 3 is internal. A PCA9685 on the carrier I2C3 connector needs `PCA9685_EN_BUS` set to 6.

On Rev 1.0, don't put another device at address 0x76 on GPS2 or POWER2, such as a barometer in a GPS module. It would collide with the onboard BMP390.

## Revisions

ARK ships Rev 2.0. Rev 1.0 was the first production revision. The two share the processor, memory, magnetometer, heater, and PAB connectors. The IMUs and the barometer bus differ.

|                          | Rev 2.0 (shipping)                                   | Rev 1.0                                                 |
| ------------------------ | ---------------------------------------------------- | ------------------------------------------------------- |
| IMU, SPI1                | [LSM6DSV32X](https://www.st.com/en/mems-and-sensors/lsm6dsv32x.html) | [ICM-45686](https://www.invensense.tdk.com/en-us/products/6-axis/icm-45686) |
| IMU, SPI2                | LSM6DSV32X                                           | [IIM-20670](https://www.invensense.tdk.com/en-us/products/motion-tracking/6-axis/iim-20670) |
| IMU, SPI3                | LSM6DSV32X                                           | [LSM6DSV80X](https://www.st.com/en/mems-and-sensors/lsm6dsv80x.html) |
| Barometer                | BMP390 on I2C3, address 0x76                         | [BMP390](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/pressure-sensors-bmp390.html) on I2C2, address 0x76 |
| Magnetometer             | IIS2MDC on I2C3, address 0x1E                        | [IIS2MDC](https://www.st.com/en/mems-and-sensors/iis2mdc.html) on I2C3, address 0x1E |
| FMUM hardware revision   | 1 (`ARKV6XRT001`)                                    | 0 (`ARKV6XRT000`)                                       |

Each IMU has its own SPI bus, power rail, and data-ready line. On Rev 2.0 the BMP390 shares I2C3 with the IIS2MDC. The two parts use different addresses.

### Rev 1.0 IMUs

| IMU | Part |
|-----|------|
| SPI1 | [Invensense ICM-45686](https://www.invensense.tdk.com/en-us/products/6-axis/icm-45686), ±32 g / ±4000 dps. Primary IMU, and the heater sense point |
| SPI2 | [Invensense IIM-20670](https://www.invensense.tdk.com/en-us/products/motion-tracking/6-axis/iim-20670), ±65.5 g / ±1966 dps |
| SPI3 | [ST LSM6DSV80X](https://www.st.com/en/mems-and-sensors/lsm6dsv80x.html). PX4 publishes the ±16 g / ±4000 dps channel. The part's ±80 g element is left off. High-g coverage on this revision is the IIM-20670 |

### PX4 support

PX4 `main` supports both revisions since [PX4-Autopilot#30246](https://github.com/PX4/PX4-Autopilot/pull/30246) merged on 2026-12-11. See [Firmware](firmware.md) for which builds to use, and [Hardware Type](px4-instructions.md#hardware-type) to tell the revisions apart.
