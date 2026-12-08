# ARK Jetson PAB Modalix Bundle

ARK Jetson PAB Carrier, NDAA compliant SiMa.ai Modalix Rev 2 SoM, heatsink and fan. Optional ARKV6X flight controller and NDAA 480GB M.2 NVMe SSD.

<a href="https://arkelectron.com/product/ark-jetson-pab-modalix-bundle/" class="button primary" data-icon="cart-shopping">Buy</a> <a href="https://github.com/ARK-Electronics/ark-hardware/tree/main/ARK_Jetson_PAB_Carrier/model" class="button secondary" data-icon="cube">3D model</a>

The carrier is the same hardware as [ARK Jetson PAB Carrier](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/) — Pixhawk Autopilot Bus flight controller, JST-GH avionics connectors, four CSI camera inputs, and M.2 slots. This page covers SoM differences only.

{% hint style="info" %}
The ARK carrier and the SiMa.ai Modalix SoM are both NDAA compliant.
{% endhint %}

## Modalix Rev 2 SoM

This bundle needs the Rev 2 SoM. The Jetson PAB links the SoM to the flight controller over UART1 (**Telem2**) and USB0, and Rev 2 changes both:

* **UART1** is brought out to the SO-DIMM connector. Rev 1 does not bring it out, so a Rev 1 SoM cannot reach the flight controller over UART on this carrier.
* **USB0** is wired to match the Jetson pinout.

The [ARK Just A Jetson](ark-just-a-jetson-modalix-bundle.md) and [ARK Jetson PAB V3](ark-jetson-pab-v3-modalix-bundle.md) bundles work with Rev 1.

U-Boot identifies the module as `SiMa.ai Modalix SoM 16Gig No UART1 Board` and loads the matching No-UART1 device tree on its own. Leave `fdt_name` unset. The older `modalix-som_16g.dtb` drives the on-module UART switch the other way and takes UART1 off the carrier.

## Carrier Hardware

{% content-ref url="../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/" %}
[ark-jetson-pab-carrier](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/)
{% endcontent-ref %}

Use the PAB [Hardware Reference](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/hardware.md) for pinout, power, and 3D models. Do not use the PAB [Flashing Guide](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/flashing-guide.md) or the [Micro USB Console](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/micro-usb-console.md) gadget login.

## Where to Start

Do not use NVIDIA SDK Manager or L4T. The SoM boots from built-in eMMC; an NVMe SSD is not required.

This bundle runs SiMa.ai eLxr 3.0.1 (Debian 13). Ethernet works on stock eLxr, so everything below runs over SSH from a Debian or Ubuntu host. The host needs [sima-cli](https://developer.sima.ai/) 2.1.21 or newer and `device-tree-compiler`.

1. If the SoM is on an earlier 3.0 release, update it from the host. Leave off `--yes`: when `sima-cli` flags the overlay, `--yes` resets it and removes installed software such as ARK-OS.

   ```bash
   sima-cli update --ip <ip> -v 3.0.1
   ```

   A SoM on SiMa 2.1.x needs 2.1.3 and a netboot to 3.0 first — see the [ark-meta-simaai README](https://github.com/ARK-Electronics/ark-meta-simaai#sima-release).
2. Apply the ARK carrier overlay from a checkout of [ark-meta-simaai](https://github.com/ARK-Electronics/ark-meta-simaai):

   ```bash
   git clone https://github.com/ARK-Electronics/ark-meta-simaai
   cd ark-meta-simaai
   ssh-keygen -R <ip>
   ./provision.sh PAB sima@<ip>
   ```

   After the reboot, `cat /proc/device-tree/model` reports `ARK Jetson PAB with SiMa Modalix SoM`.
3. Install ARK-OS — see [ARK-OS](ark-jetson-pab-modalix-bundle.md#ark-os).
4. ML tooling — [SiMa.ai Palette](https://developer.sima.ai/) and [SiMa.ai hardware docs](https://developer.sima.ai/hardware).

{% hint style="warning" %}
**Provision again after every `sima-cli update`.** eLxr 3.0 has two boot slots, and an update boots the other slot with a stock boot partition, so the overlay is gone. The SSH host key changes too: run `ssh-keygen -R <ip>` before `./provision.sh`. Check `/proc/device-tree/model` to see whether the overlay is loaded.
{% endhint %}

SiMa eLxr default login: user `sima`, password `edgeai`, hostname `modalix`. ARK-OS services run as `sima`.

## Interface Differences

| Interface | Modalix Rev 2 |
| --------- | ------------- |
| UART1 | Works. SoM UART1 (`/dev/ttyS0`) is flight controller Telem2. See [Flight Controller](ark-jetson-pab-modalix-bundle.md#flight-controller). |
| Flight controller USB | Works (`/dev/ttyACM0`) while no cable is plugged into the Micro USB port |
| Ethernet | Gigabit. Works on stock eLxr; the overlay is not needed for Ethernet. |
| Cameras | All four CSI inputs work as 2-lane ports. Verified with four IMX219 cameras at 1920×1080 (`/dev/video0` to `/dev/video3`). |
| Mini DisplayPort | No output. The connector is wired for Jetson DisplayPort, and ARK-sold Modalix SoMs do not include HDMI. |
| M.2 Key M | NVMe works |
| M.2 Key E | No PCIe |
| CAN | No SoM CAN. The carrier's Jetson CAN port does not work. Flight controller CAN on the avionics connectors is unchanged. |
| Console | No serial console. Log in over Ethernet with SSH. |
| Micro USB | No function. The SoM has no USB device controller, and while a cable is plugged in the flight controller USB is disconnected from the SoM. |

Do not install the Jetson Wi-Fi 6E / Remote ID M.2 option — M.2 Key E has no PCIe on Modalix.

## Flight Controller

| Path | Modalix device path | Flight Controller |
| ---- | ------------------- | ----------------- |
| USB | `/dev/ttyACM0` | USB |
| Serial | `/dev/ttyS0` | Telem2 |

MAVLink works in both directions over both paths. This was tested on eLxr 3.0.1 with PX4 on an ARK flight controller: the flight controller's HEARTBEAT arrives, and a request for `AUTOPILOT_VERSION` is answered.

The PAB [Autopilot Connections](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/autopilot-connections/) page uses the Jetson path `/dev/ttyTHS1` for Telem2. On Modalix it is `/dev/ttyS0`.

### USB

For the flight controller's USB to enumerate, VBUS\_SENSE must be driven high. The ARK overlay does this at boot. The USB connection is muxed with the Micro USB port: while a Micro USB cable is connected, the flight controller is disconnected from the SoM. Unplug it and reboot.

ARK-OS's `mavlink-router` uses the USB path.

### Serial

PX4 leaves Telem2 off by default. To run MAVLink on it, set:

| Parameter | Value |
| --------- | ----- |
| [MAV\_1\_CONFIG](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#MAV_1_CONFIG) | TELEM2 (102) |
| [MAV\_1\_MODE](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#MAV_1_MODE) | Onboard (2) |
| [SER\_TEL2\_BAUD](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#SER_TEL2_BAUD) | 921600 |

Then open `/dev/ttyS0` at 921600 on the SoM.

{% hint style="warning" %}
**Telem2 traffic during boot on older SiMa releases.** U-Boot in SiMa releases before eLxr 3.0 treats bytes arriving on UART1 as a keypress and stops autoboot, so a flight controller transmitting on Telem2 keeps Linux from starting. SiMa.ai fixed this in eLxr 3.0. Run 3.0.1; on an older release, keep Telem2 silent while the SoM boots.
{% endhint %}

Flight-controller CAN, PWM, GPS, and the rest of the avionics connectors are on the flight controller and are unchanged.

## Console

There is no serial console. UART1 belongs to the flight controller, so Linux runs with `console=ttynull`. Log in over Ethernet with SSH.

Do not use the Jetson Micro USB gadget login (`jetson` / `192.168.55.1`). The SoM has no USB device controller at all (`/sys/class/udc` is empty), so no USB gadget networking of any kind is available.

## Recovery

eLxr 3.0 keeps two boot slots. After an update, the slot that is not running holds the previous release as a fallback.

To reflash eLxr, use SiMa's netboot through `scripts/flash_netboot.sh` in [ark-meta-simaai](https://github.com/ARK-Electronics/ark-meta-simaai). The Rev 2 SoM has no console to stop U-Boot by hand, so set `DEVKIT_IP` to the board's address: `sima-cli` then reboots the board into netboot over SSH and flashes it. Afterwards, update to 3.0.1 and provision the overlay again. There is no NVIDIA Force Recovery mode on this SoM.

```bash
DEVKIT_IP=<ip> ./scripts/flash_netboot.sh
sima-cli update --ip <ip> -v 3.0.1
ssh-keygen -R <ip>
./provision.sh PAB sima@<ip>
```

## Storage

Boots from on-module eMMC. M.2 Key M NVMe is optional extra storage.

## ARK-OS

ARK-OS is a Debian package, not a full OS image. Install the `modalix` platform, not the `jetson` package.

{% hint style="info" %}
The published package, `ark-os-modalix-bookworm`, is built for Debian 12 (SiMa 2.1.x). SiMa eLxr 3.0 is Debian 13, and a Debian 13 build is not published yet. Check the [ARK-OS releases](https://github.com/ARK-Electronics/ARK-OS/releases) before installing.
{% endhint %}

Use `apt-get install`, not `dpkg -i` — the package has dependencies (nginx, gstreamer) that only apt resolves. ARK-OS stays installed across `sima-cli update` as long as the overlay is not reset.

ARK-UI is at [http://modalix.local](http://modalix.local) (or the board's IP). Do not use `jetson.local` or USB gadget networking.

Compared with [ARK-OS](../../ark-os/) on Jetson:

* No `jtop` / jetson-stats
* No `jetson-can` (no SoM CAN)
* No `rid-transmitter`
* FMU reset helpers (`reset_fmu_fast.py`, `reset_fmu_wait_bl.py`) fail with a busy-line error: the PAB overlay holds `FMU_RST_REQ` low
* VBUS helpers do nothing, because the overlay already holds VBUS\_SENSE high
* mavlink-router uses the USB flight-controller path

{% content-ref url="../../ark-os/" %}
[ark-os](../../ark-os/)
{% endcontent-ref %}

## Performance

Vendor peak ratings, not a lab benchmark:

| Module                      | Peak TOPS                 | Rated power |
| --------------------------- | ------------------------- | ----------- |
| SiMa.ai Modalix             | 50 TOPS (BF16/INT8/INT16) | sub-10W     |
| NVIDIA Jetson Orin Nano 8GB | 40 TOPS; Super 67 TOPS    | 25W         |
| NVIDIA Jetson Orin NX 16GB  | 100 TOPS; Super 157 TOPS  | 40W         |

Modalix has higher TOPS per watt than Orin Nano Super and Orin NX Super at those rated points. Peak TOPS on Super NX is higher.

## External

* [SiMa.ai MLSoC Family](https://sima.ai/mlsoc-family/)
* [SiMa.ai Developer Center (Palette)](https://developer.sima.ai/)
* [SiMa.ai Hardware Docs](https://developer.sima.ai/hardware)
* [ark-meta-simaai](https://github.com/ARK-Electronics/ark-meta-simaai) — ARK carrier device tree, provisioning and netboot scripts
* [ARK-OS](https://github.com/ARK-Electronics/ARK-OS) — `modalix` platform package
