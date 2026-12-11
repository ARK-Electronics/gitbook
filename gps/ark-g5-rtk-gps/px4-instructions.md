# PX4 Instructions

## Single GPS Configuration

Connect the ARK G5 RTK GPS to the flight controller's CAN port using a standard 4-pin JST-GH cable.

### Flight Controller Parameters

Set the following in _QGroundControl_ and reboot the flight controller.

#### Required

| Parameter | Value | Description |
|-----------|-------|-------------|
| [UAVCAN\_ENABLE](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#UAVCAN_ENABLE) | 2 | Enable DroneCAN with dynamic node allocation |
| [UAVCAN\_SUB\_GPS](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#UAVCAN_SUB_GPS) | 1 | Subscribe to DroneCAN GPS messages |
| [UAVCAN\_SUB\_MAG](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#UAVCAN_SUB_MAG) | 1 | Subscribe to DroneCAN magnetometer messages |
| [EKF2\_GPS\_CTRL](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#EKF2_GPS_CTRL) | 7 | Enable GPS fusion (lon/lat + alt + 3D velocity) |

#### Optional

| Parameter | Description |
|-----------|-------------|
| [UAVCAN\_SUB\_BARO](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#UAVCAN_SUB_BARO) | Set to `1` to subscribe to DroneCAN barometer messages |
| [UAVCAN\_SUB\_IMU](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#UAVCAN_SUB_IMU) | Set to `1` to subscribe to DroneCAN `RawIMU` messages. |
| [EKF2\_GPS\_POS\_X](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#EKF2_GPS_POS_X) / [EKF2\_GPS\_POS\_Y](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#EKF2_GPS_POS_Y) / [EKF2\_GPS\_POS\_Z](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#EKF2_GPS_POS_Z) | GPS offset from the vehicle center of gravity (meters) |

### CAN Node Parameters

The node publishes GPS, magnetometer and barometer data with its default parameters. To terminate the bus, fix the node ID, publish IMU data or change the receiver's output rate, PVT modes or dynamics model, see [Node Parameters](firmware.md#node-parameters).

{% hint style="info" %}
The ANT2 connector is not active on the P3. For dual antenna heading from one unit, see the [ARK G5 RTK Heading GPS](../ark-g5-rtk-heading-gps/px4-instructions.md#dual-antenna-heading-configuration) (P3H, P6, P8).
{% endhint %}

***

## Moving Base Heading Configuration

Two ARK G5 RTK GPS units give heading from the baseline between their antennas: the moving base sends its corrections to the rover over CAN, and the rover reports the heading. Mount the antennas at least 30 cm apart.

### CAN Node Parameters

| Parameter | Moving base | Rover |
|-----------|-------------|-------|
| `SEP_MODE` | `1` | `2` |
| `CANNODE_PUB_MBD` | `1` | — |
| `CANNODE_SUB_MBD` | — | `1` (default) |

### Flight Controller Parameters

Apply the [Single GPS Configuration](#single-gps-configuration) flight controller parameters above, plus `UAVCAN_SUB_GPS_R` `1` and `EKF2_GPS_CTRL` `15`, then set where the antennas are mounted:

| PX4 version | Parameters |
|-------------|------------|
| v1.18 and earlier | `EKF2_GPS_YAW_OFF`: clockwise angle in degrees from the vehicle forward axis to the baseline from the moving base's antenna to the rover's |
| `main` | `SENS_GNSSn_ID` and `SENS_GNSSn_OFFX/Y/Z` (antenna position, meters in the body frame) for both units, and `SENS_GNSSn_HDG` `1` (Moving base rover) in the rover's slot |

***

## Fixed Base Configuration

Connect the ARK G5 RTK GPS to the _QGroundControl_ laptop over USB-C. _QGroundControl_ configures it as a base station and forwards its RTCM corrections to the vehicle. Survey-In, a saved base position and the vehicle's parameters are the same as for the [ARK RTK Base](../ark-rtk-base/px4-instructions.md).

***

## Troubleshooting

* See our [GPS Placement](../../knowledge-base/gps-placement.md) guide for mounting best practices, interference sources, and antenna positioning.
