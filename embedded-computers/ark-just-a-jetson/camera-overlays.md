# Camera Overlays

The ARK Just A Jetson has **2× 4-lane CSI ports** on 22-pin FFC connectors. Camera configuration is managed through device tree overlays, and the image ships with the **IMX219 dual** overlay active — IMX219 cameras work on both ports out of the box.

## Supported Cameras

| Sensor | Resolution | Overlay | Status |
| --- | --- | --- | --- |
| IMX219 | 3280x2464 | Camera IMX219 Dual | Working (default) |
| IMX477 | 4056x3040 | Camera IMX477 Dual | Working |
| IMX708 | 4608x2592 | Camera IMX708 Dual | Working |
| OV64B40 (FLIR Hadron EO) | 9248x6936 | Camera FLIR Hadron EO CAM0 2-lane, CAM1 4-lane | Working, through the [ARK Hadron Adapter](../../cameras/ark-hadron-adapter/jetson-setup.md) |
| FLIR Boson+ (thermal, MIPI) | 640x512 | Camera FLIR Boson+ CAM0, CAM1 | Working, through the [ARK Boson Adapter](../../cameras/ark-boson-adapter/jetson-setup.md) |

See [cameras.md](https://github.com/ARK-Electronics/ark_jetson_kernel/blob/main/docs/cameras.md) in the kernel repo for sensor details, verification commands, and known issues.

## Switching Overlays

On the [ARK-UI](http://jetson.local) **Video** page, pick an overlay under the video, click **Apply**, then **Reboot**. This needs [ARK-OS 1.6.0 or later](../../ark-os/README.md#installing-and-updating-ark-os).

From the command line, list the overlays available on your Jetson:

```bash
sudo /opt/nvidia/jetson-io/config-by-hardware.py -l
```

Apply one and reboot:

```bash
sudo /opt/nvidia/jetson-io/config-by-hardware.py -n 2="Camera IMX477 Dual"
sudo reboot
```

## Verifying a Camera

Check that the sensor is detected:

```bash
nvargus_nvraw --lps
```

ARK-OS also ships `check_cameras.sh` (on `PATH`) which stream-tests every connected CSI camera, and the [ARK-UI](http://jetson.local) **Video** page shows a live stream of the first camera.

## Custom Overlays

To build your own camera overlay — or install one on an already-flashed system — follow [camera\_overlays.md](https://github.com/ARK-Electronics/ark_jetson_kernel/blob/main/docs/camera_overlays.md) in the kernel repo.
