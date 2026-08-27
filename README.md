# PiBot Pendant V4 for FluidNC

[<img src="docs/images/pibot-pendant-v4.jpg" alt="PiBot Pendant V4" height="400">](https://www.pibot.com/pibot-cnc-pendant-v4)

Product page: [PiBot CNC Pendant V4](https://www.pibot.com/pibot-cnc-pendant-v4)

This branch is dedicated to the **PiBot Pendant V4**, a capacitive-touch CNC pendant for [FluidNC](https://github.com/bdring/FluidNC).

It is based on the [FluidDial](https://github.com/bdring/FluidDial) firmware with PiBot-specific hardware support and optimizations:

- FT5x06 capacitive touch controller on I2C bus 1 (SDA=GPIO 32, SCL=GPIO 25)
- Touch detection uses polling mode for robust operation
- UART link to FluidNC fixed at **1 Mbps** (`[env:pibot]` sets `-DFNC_BAUD=1000000`)

[Download pre-built firmware →](https://github.com/abcpibot/FluidDial/releases)

## Overview

PiBot Pendant V4 supports two connection modes — **WiFi** and **Wired (UART)** — for communicating with FluidNC.

In WiFi mode the pendant connects to FluidNC over WebSockets on your local network. In Wired mode it uses the physical UART serial connection. The active mode is persisted across reboots and can be switched at any time from the Connection Settings screen.

### Features
- **DRO** — real-time X/Y/Z work coordinate display with configurable decimal places
- **Homing** — single-axis or full-machine homing with per-axis status feedback
- **Jogging** — multi-axis jog with encoder control, configurable step size, and one-tap axis zeroing
- **Probing** — Z-probe routine with configurable travel, feed rate, retract, and tool offset
- **SD File** — browse and run G-code files directly from the FluidNC SD card
- **Macros** — store and execute custom G-code macros from the pendant
- **Captive portal setup** — configure WiFi credentials directly from your phone or browser
- **Battery indicator** *(experimental)*

---

## Getting Started

### 1. Flash the Firmware

The easiest way is to download the latest release:

- `pibot_<version>_1m_merged.bin` — 1 Mbps version

Flash directly to offset `0x0` with [esptool](https://github.com/espressif/esptool):

```sh
esptool.py --chip esp32 write_flash 0x0 pibot_<version>_1m_merged.bin
```

Or flash straight from the browser with the
[PiBot Web Installer](https://abcpibot.github.io/pibot-pendantV4-fluiddial-webinstall/).

Or use the [Flash Download Tools](https://www.espressif.com/en/support/download/other-tools) and select the file with address `0x0`.

> **Tip:** If the board is not in download mode, hold the **BOOT** button while connecting USB or starting the upload.

### 2. First Boot — Choose Connection Mode

On first boot, the pendant displays a **Connection Mode** setup screen. Tap **Wired** or **WiFi** to choose your transport. This choice is saved and can be changed later from the Connection Settings screen.

<img src="docs/images/connectionModeScene.png" width="240" alt="Connection Mode selection screen">

### 3. WiFi Setup — Captive Portal

If you selected WiFi, the pendant starts an open access point named **"FluidDial"**.

<img src="docs/images/apModeScene.png" width="240" alt="AP Mode screen showing SSID and browser address"> <img src="docs/images/captive-portal.jpg" width="240" alt="Captive portal — WiFi and FluidNC configuration form">

1. Connect your phone or computer to the **FluidDial** Wi-Fi network
2. Open a browser and navigate to **192.168.4.1**
3. The captive portal will appear — scan for your home/shop network and select it
4. Enter your WiFi password and the hostname or IP address of your FluidNC machine
5. Tap **Save** — the pendant will restart, connect to your network, and establish a WebSocket connection to FluidNC

> **Tip:** If connecting to FluidNC's own default AP network, use these defaults:
>
> | Field | Value |
> |---|---|
> | SSID | FluidNC |
> | Password | 12345678 |
> | Hostname | 192.168.0.1 |

> **mDNS:** You can use a hostname like `fluidnc.local` instead of an IP address. The pendant resolves `.local` names automatically via mDNS.

### Connection Settings

The Connection Settings screen shows the current WiFi status and lets you switch modes or reconfigure.

**Connected:**

<img src="docs/images/connectedScene.png" width="240" alt="Connection settings — connected to FluidNC">

Shows the connected network name, FluidNC address, and WebSocket status. Press **Setup** (green) to re-enter AP mode if you need to change credentials.

- **Back** (red) — return to the menu
- **More** (orange) — display orientation settings, restart, and sleep
- **Switch to Wired / Switch to WiFi** button — toggle connection mode and restart

---

## Screens

### Main Menu

The main menu uses a circular pie layout. Each wedge navigates to a function.

<img src="docs/images/mainScene.png" width="240" alt="Main menu pie layout">

### Jog Scene

Displays X/Y/Z work coordinates. The active jog axis is highlighted in green. Rotate the encoder to jog. The red digit shows the currently editable decimal place.

<img src="docs/images/jogScene.png" width="240" alt="Jog scene with X axis selected">

### Probe Scene

Configurable Z-probe routine. All parameters are editable on-screen before running.

<img src="docs/images/probeScene.png" width="240" alt="Probe scene showing configurable parameters">

| Parameter | Description |
|---|---|
| Offset | Tool length offset applied after probing |
| Max Travel | Maximum distance to travel looking for the probe |
| Feed Rate | Probing speed (mm/min) |
| Retract | Distance to retract after contact |
| Axis | Axis to probe (typically Z) |

---

## PiBot Build Guide

Requires [PlatformIO](https://platformio.org/). Install the PlatformIO IDE extension for VS Code or use the CLI.

### Build environment

| Environment | Baud rate | Use case |
|---|---|---|
| `pibot` | 1 Mbps | The PiBot Pendant V4 build (upstream `[env:pibot]`) |

The former `pibot_1m` / `pibot_115k` aliases are gone. `pibot_1m` was only an
alias for `pibot`, which already sets `-DFNC_BAUD=1000000`, and the 115200
variant is discontinued.

### Build complete firmware image (includes LittleFS assets)

```sh
pio run -e pibot -t build_merged
```

Output:
- `.pio/build/pibot/merged-flash.bin`

This merged image contains the bootloader, partition table, firmware, and UI assets. Flash it to offset `0x0`.

### Upload directly

```sh
pio run -e pibot --target upload
```

> **Note:** per-developer settings such as `upload_port` belong in
> `platformio.local.ini`, which is gitignored. Create it locally if you need it:
>
> ```ini
> [env:pibot]
> upload_port = /dev/tty.usbserial-XXXX   ; or COMx on Windows
> ```
>
> Without that file PlatformIO auto-detects the port.
