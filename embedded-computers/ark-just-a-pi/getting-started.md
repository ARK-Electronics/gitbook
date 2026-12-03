# Getting Started

## What's Pre-Installed

Bundles that include a CM5 ship pre-imaged:

* **OS**: Raspberry Pi OS (64-bit) with the carrier configuration baked in and [ARK-OS](https://github.com/ARK-Electronics/ARK-OS) pre-installed
* **Credentials**: Username `pi`, password `raspberry`, hostname `just-a-pi`

{% hint style="info" %}
If `raspberry` is rejected, try `pi`, since older images used that password. If neither works, rewrite the card with the current image from the [Flashing Guide](flashing-guide/README.md).
{% endhint %}

{% hint style="info" %}
The default password is well known — change it (`passwd`) before putting the device on a network you don't control.
{% endhint %}

If you are installing your own Compute Module, follow the [Flashing Guide](flashing-guide/README.md) first.

## Connecting

### Option 1: WiFi Hotspot

On first boot, if no known WiFi network is available, the Pi brings up a hotspot:

* **Network**: `just-a-pi-<serial>`
* **Password**: `password`

Connect to the hotspot, open [http://just-a-pi.local](http://just-a-pi.local), and join your WiFi network from the **Connections** page:

<figure><img src="../../.gitbook/assets/ark-ui-connections-justapi.png" alt=""><figcaption><p>ARK-UI Connections page</p></figcaption></figure>

Once the Pi is on your network:

```bash
ssh pi@just-a-pi.local
```

If mDNS is not available on your network, use the Pi's IP address instead.

### Option 2: Ethernet

ETH1 and ETH2 are two ports of a built-in Ethernet switch, so the Pi sees both of them as one interface, `eth0`.

The Pi requests an address over DHCP, so plug either port into a network with a DHCP server. On a network without one, such as a radio and a flight controller wired straight to the carrier, give `eth0` and each device a static IP address on the same subnet.

You can use an [ARK Ethernet Adapter](../../accessories/ark-ethernet-adapter/README.md) to get an RJ45 jack.

### Option 3: Serial Debug Console

The **UART0 Debug** connector (6-pin JST-GH) exposes the Compute Module's serial console at 3.3V. Connect a 3.3V USB-to-serial adapter to reach the console before the network is configured. See the [Pinout](hardware.md#pinout) for the connector pin assignments.

## ARK-UI Web Interface

ARK-OS hosts a web UI at [http://just-a-pi.local](http://just-a-pi.local) for managing the device: system info, network connections, services, and video streaming. See [ARK-OS](using-ark-os.md).

## Next Steps

* [ARK-OS](using-ark-os.md) – The pre-installed services and web UI
* [Flashing Guide](flashing-guide/README.md) – Image the Compute Module
* [Hardware Reference](hardware.md) – Specifications, pinout and block diagram
