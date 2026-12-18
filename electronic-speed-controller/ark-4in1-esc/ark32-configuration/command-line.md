---
description: Configure and flash ARK32 ESCs from a terminal with ark32-cli.
---

# Command Line

`ark32-cli` reads, writes and flashes the ESCs through the flight controller, as the [ARK32 Configurator](https://ark32.arkelectron.com/) does. Download the build for your computer from the [ark32-configurator releases](https://github.com/ARK-Electronics/ark32-configurator/releases), for Linux x64, Linux arm64 or Windows x64. Each archive holds the `ark32-cli` executable and the `node_modules` folder it needs beside it.

```bash
ark32-cli ports
ark32-cli -p /dev/ttyACM0 info
ark32-cli -p /dev/ttyACM0 read --esc all -o esc-backup
ark32-cli -p /dev/ttyACM0 flash --esc all --release v32.5
```

Use the flight controller's port that `ark32-cli ports` lists, such as `COM5` on Windows. On PX4, run `ark32-cli -p /dev/ttyACM0 px4-setup` first if `info` reports that the port only talks MAVLink. `ark32-cli --help` lists every command.

Through ARK-OS, give the companion's address instead of a serial port, here `pi6x.local`. On PX4, each session starts with `px4-setup`, as on the [**ARK32**](../../../ark-os/ark32.md) page:

```bash
ark32-cli -p ws://pi6x.local/ark32-configurator/ws px4-setup
ark32-cli -p ws://pi6x.local/ark32-configurator/ws read --esc all -o esc-backup
```
