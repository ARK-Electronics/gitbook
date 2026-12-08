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

U-Boot identifies the module as `SiMa.ai Modalix SoM 16Gig No HDMI No UART1 Board` and loads `modalix-som_16g_nouart1.dtb` on its own. Leave `fdt_name` alone. The older `modalix-som_16g.dtb` drives the on-module UART switch the other way and takes UART1 off the carrier.

## Carrier Hardware

{% content-ref url="../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/" %}
[ark-jetson-pab-carrier](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/)
{% endcontent-ref %}

Use the PAB [Hardware Reference](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/hardware.md) for pinout, power, and 3D models. Do not use the PAB [Flashing Guide](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/flashing-guide.md) or the [Micro USB Console](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/micro-usb-console.md) gadget login.

## Where to Start

Do not use NVIDIA SDK Manager or L4T. The SoM boots from built-in eMMC; an NVMe SSD is not required.

1. Apply the ARK carrier overlay to the running eLxr image from a checkout of [ark-meta-simaai](https://github.com/ARK-Electronics/ark-meta-simaai). The host needs `device-tree-compiler`.

   ```bash
   git clone https://github.com/ARK-Electronics/ark-meta-simaai
   cd ark-meta-simaai
   ./provision.sh PAB sima@<ip>
   ```

   After the reboot, `cat /proc/device-tree/model` reports `ARK Jetson PAB with SiMa Modalix SoM`, and `cat /etc/ark_modalix` reports which overlay the board carries.
2. Install the ARK-OS `modalix` package — see [ARK-OS](ark-jetson-pab-modalix-bundle.md#ark-os).
3. ML tooling — [SiMa.ai Palette](https://developer.sima.ai/) and [SiMa.ai hardware docs](https://developer.sima.ai/hardware).

SiMa eLxr default login: user `sima`, password `edgeai`, hostname `modalix`. ARK-OS services run as `sima`.

## Interface Differences

| Interface | Modalix Rev 2 |
| --------- | ------------- |
| UART1 | Works. SoM UART1 (`/dev/ttyS0`) is flight controller Telem2. See [Flight Controller](ark-jetson-pab-modalix-bundle.md#flight-controller). |
| Flight controller USB | Works (`/dev/ttyACM0`) while no cable is plugged into the Micro USB port |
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

The PAB [Autopilot Connections](../../flight-controller/jetson-pabs/ark-jetson-pab-carrier/autopilot-connections/) page uses the Jetson path `/dev/ttyTHS1` for Telem2. On Modalix it is `/dev/ttyS0`.

For the flight controller's USB to enumerate, VBUS\_SENSE must be driven high. The ARK overlay does this at boot. The USB connection is muxed with the Micro USB port: while a Micro USB cable is connected, the flight controller is disconnected from the SoM. Unplug it and reboot.

PX4 leaves Telem2 off by default. To run MAVLink on it, set [MAV\_1\_CONFIG](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#MAV_1_CONFIG) to TELEM2 (102) and flow control off ([MAV\_1\_FLOW\_CTRL](https://docs.px4.io/main/en/advanced_config/parameter_reference.html#MAV_1_FLOW_CTRL) = 0).

{% hint style="warning" %}
**Telem2 traffic during boot.** Stock SiMa U-Boot uses UART1 as its console. If the flight controller transmits on Telem2 while the SoM boots, U-Boot treats the bytes as a keypress and stops autoboot. A Ctrl-C byte (`0x03`), which MAVLink sends, also aborts the boot script, so Linux never starts.

This is a SiMa.ai software bug, fixed in SiMa.ai's 3.0 release. Until then, the PAB image built from ark-meta-simaai patches U-Boot to ignore console input during boot (see [Recovery](ark-jetson-pab-modalix-bundle.md#recovery)). The overlay installed by `provision.sh` does not change U-Boot. On a SoM with stock U-Boot, keep Telem2 silent: do not run MAVLink or XRCE-DDS on it.
{% endhint %}

Flight-controller CAN, PWM, GPS, and the rest of the avionics connectors are on the flight controller and are unchanged.

## Console

There is no serial console. UART1 belongs to the flight controller, so Linux runs with `console=ttynull`. Log in over Ethernet with SSH.

Do not use the Jetson Micro USB gadget login (`jetson` / `192.168.55.1`). The SoM has no USB device controller at all (`/sys/class/udc` is empty), so no USB gadget networking of any kind is available.

## Recovery

If the eMMC image is unbootable, or to install the U-Boot fix for Telem2, build and flash the PAB image from [ark-meta-simaai](https://github.com/ARK-Electronics/ark-meta-simaai). The build needs about 80 GB of disk. `--netboot` drives `sima-cli` over TFTP. There is no NVIDIA Force Recovery mode on this SoM.

```bash
SETUP_INSTALL_DEPS=1 ./setup.sh
./build.sh PAB
./flash.sh PAB --netboot
```

## Storage

Boots from on-module eMMC. M.2 Key M NVMe is optional extra storage.

## ARK-OS

ARK-OS is a Debian package, not a full OS image. Flash eLxr first, then install the `modalix` platform on the board (user `sima` must exist):

```bash
curl -fSLO https://github.com/ARK-Electronics/ARK-OS/releases/download/v1.3.0/ark-os-modalix-bookworm_1.3.0_arm64.deb
sudo apt-get install -y ./ark-os-modalix-bookworm_1.3.0_arm64.deb
```

Use `apt-get install`, not `dpkg -i` — the package has dependencies (nginx, gstreamer) that only apt resolves.

The package is named `bookworm` while eLxr 12 reports its own codename, `aria`. They are ABI-compatible; the bookworm build is the one to install.

Do not install the `jetson` package.

ARK-UI is at [http://modalix.local](http://modalix.local) (or the board's IP). Do not use `jetson.local` or USB gadget networking.

Compared with [ARK-OS](../../ark-os/) on Jetson:

* No `jtop` / jetson-stats
* No `jetson-can` (no SoM CAN)
* No `rid-transmitter`
* FMU reset / VBUS GPIO helpers are no-ops until mapped
* mavlink-router can use the USB flight-controller path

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
* [ark-meta-simaai](https://github.com/ARK-Electronics/ark-meta-simaai) — ARK carrier device tree and flash tooling
* [ARK-OS](https://github.com/ARK-Electronics/ARK-OS) — `modalix` platform package
