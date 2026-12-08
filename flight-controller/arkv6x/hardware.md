# Hardware Reference

<figure><img src="../../.gitbook/assets/ark_v6x_front.D40XTXGs.jpg" alt=""><figcaption><p>ARK Electronics ARKV6X</p></figcaption></figure>

## Specifications

| Specification | Value |
|---------------|-------|
| MCU | [STM32H743IIK6](https://www.st.com/en/microcontrollers-microprocessors/stm32h743ii.html), 480 MHz, 2 MB flash, 1 MB RAM |
| IMUs | [Dual Invensense ICM-42688-P](https://invensense.tdk.com/products/motion-tracking/6-axis/icm-42688-p/) and [Invensense IIM-42652](https://invensense.tdk.com/products/smartindustrial/iim-42652/) industrial IMU, triple synced |
| IMUs, Extended Range | [Triple Invensense IIM-42653](https://invensense.tdk.com/products/smartindustrial/iim-42653/) industrial IMUs: 4000 dps gyroscope and 32 g accelerometer, against 2000 dps and 16 g on the IIM-42652 and ICM-42688-P |
| Barometer | [Bosch BMP390](https://www.bosch-sensortec.com/en/products/environmental-sensors/pressure-sensors/bmp390) |
| Magnetometer | [Bosch BMM150](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bmm150-ds001.pdf) |
| Memory | FRAM |
| PWM outputs | 8 FMU outputs, DShot on 1–6. A carrier with PX4IO adds 8 PWM outputs. See [PWM Outputs](#pwm-outputs) |
| Form factor | [Pixhawk Autopilot Bus (PAB)](https://github.com/pixhawk/Pixhawk-Standards/blob/master/DS-010%20Pixhawk%20Autopilot%20Bus%20Standard.pdf) |
| Heater | 1 W. Keeps sensors warm in extreme conditions |
| Storage | MicroSD slot |
| Indicators | LEDs |
| Power | 5 V, 500 mA: 300 mA main system, 200 mA heater |
| Mounting | PAB. In the bundles, the module is screwed into the ARK PAB Carrier with four M2×8 mm screws |
| Operating temperature | −10 °C to +60 °C |
| Storage temperature | −10 °C to +60 °C |
| Dimensions | 3.6 × 2.9 × 0.5 cm |
| Weight | 5.0 g |
| Compliance | USA built, NDAA compliant, [Blue Framework listed](https://tyrionprod.servicenowservices.com/gsp?id=framework_list) |

## Pinout

{% hint style="info" %}
**Using the ARKV6X on an ARK PAB Carrier?** See the [ARK Pixhawk Autopilot Bus Carrier Pinout](../ark-pixhawk-autopilot-bus-carrier/pinout.md).
{% endhint %}

For pinout of the ARKV6X board-to-board connectors see the [DS-10 Pixhawk Autopilot Bus Standard](https://github.com/pixhawk/Pixhawk-Standards/blob/master/DS-010%20Pixhawk%20Autopilot%20Bus%20Standard.pdf).

All wiring connectors — GPS, TELEM, CAN, PWM, and the rest — are broken out by the carrier board, not the ARKV6X itself. For the ARK PAB Carrier, see:

{% content-ref url="../ark-pixhawk-autopilot-bus-carrier/pinout.md" %}
[pinout.md](../ark-pixhawk-autopilot-bus-carrier/pinout.md)
{% endcontent-ref %}

## Serial Port Mapping

| UART   | Device     | Port          |
| ------ | ---------- | ------------- |
| USART1 | /dev/ttyS0 | GPS           |
| USART2 | /dev/ttyS1 | TELEM3        |
| USART3 | /dev/ttyS2 | Debug Console |
| UART4  | /dev/ttyS3 | UART4 & I2C   |
| UART5  | /dev/ttyS4 | TELEM2        |
| USART6 | /dev/ttyS5 | PX4IO/RC      |
| UART7  | /dev/ttyS6 | TELEM1        |
| UART8  | /dev/ttyS7 | GPS2          |

## PWM Outputs

The eight outputs sit in three timer groups, and the outputs in one group share a protocol and update rate.

| Outputs | Timer | DShot |
|---------|-------|-------|
| 1–4 | TIM5 | Yes |
| 5–6 | TIM4 | Yes |
| 7–8 | TIM12 | No |

Each output is 3.3 V logic and drives up to 8 mA per pin, staying above 2.9 V high and below 0.4 V low. The [ARK PAB Carrier](../ark-pixhawk-autopilot-bus-carrier/hardware.md#pwm-outputs) adds a 220 Ω series resistor on each output.

## Datasheet

* [ARKV6X](https://github.com/ARK-Electronics/ark-hardware/blob/main/ARKV6X/datasheet/ARKV6X_Datasheet.pdf)

## 3D Model and Case

The ARKV6X Extended Range uses the same board model.

| File | Contents |
|------|----------|
| [ARKV6X\_3D\_Model.step](https://github.com/ARK-Electronics/ark-hardware/raw/main/ARKV6X/model/ARKV6X_3D_Model.step) | Board |
| [ARKV6X\_3D\_PDF.pdf](https://github.com/ARK-Electronics/ark-hardware/raw/main/ARKV6X/model/ARKV6X_3D_PDF.pdf) | Board, 3D PDF |

All files: [ARKV6X in ark-hardware](https://github.com/ARK-Electronics/ark-hardware/tree/main/ARKV6X)
