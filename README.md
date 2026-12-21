# ESP32-S3 Wi-Fi Penetration Tool (OLED)

A standalone 2.4 GHz Wi-Fi auditing tool for the **ESP32-S3**. It runs entirely on
the chip — no PC required — and is driven either from a small **OLED + buttons**
interface or from a built-in **web UI** served by the board itself.

> **Chip:** this branch (`esp32s3`) targets the **ESP32-S3**. For the classic
> **ESP32** (different pins and target), use the [`main`](../../tree/main) branch.

> **For authorized testing and education only.** Use it only on networks you own or
> have explicit written permission to test. Deauthentication and handshake capture
> are disruptive and may be illegal without consent. You are responsible for how you
> use this firmware.

## Features

- **Deauthentication / DoS** — disconnect clients from a target AP using raw 802.11
  deauth frames.
- **WPA/WPA2 handshake capture** — trigger a reconnect and record the 4-way
  handshake, exported as a `.pcap`.
- **PMKID capture** — collect the PMKID from APs that expose it, exported as an
  `.hccapx` for offline analysis.
- **Passive AP scan** — list nearby access points with BSSID, channel and RSSI.
- **Two ways to control it:**
  - On-device **OLED menu** with three buttons (no computer needed in the field).
  - **Web interface** served from the board's own access point.

## Web interface

Connect to the board's management AP and open `192.168.4.1` in a browser:

![Web interface](doc/images/ui-config.png)

Default management AP:

| | |
|---|---|
| SSID | `ManagementAP` |
| Password | `mgmtadmin` |

## Hardware

- **ESP32-S3** board (tested layout: ESP32-S3-DevKitC-1 / WROOM-1).
- **SSD1306** 128×64 I²C OLED (address `0x3C`).
- 3 push buttons (UP / SELECT / DOWN), wired to 3.3 V (active-high).
- 2 status LEDs (optional).

### Pin map

Defined at the top of [`main/display_ui.c`](main/display_ui.c) — change them to match
your wiring.

| Function        | GPIO | Notes                            |
|-----------------|------|----------------------------------|
| OLED I²C SDA    | 8    | SSD1306 @ `0x3C`                 |
| OLED I²C SCL    | 9    |                                  |
| Button UP       | 10   | active-high, internal pulldown   |
| Button SELECT   | 11   | active-high, internal pulldown   |
| Button DOWN     | 12   | active-high, internal pulldown   |
| LED (green)     | 13   | output, optional                 |
| LED (red)       | 14   | output, optional                 |

These avoid the S3's reserved lines (GPIO19/20 native USB, GPIO26–37 flash/PSRAM,
and the strapping pins).

## Build & flash

Requires **ESP-IDF v5.1 or newer**.

```shell
idf.py set-target esp32s3
idf.py build
idf.py -p <PORT> flash monitor
```

`<PORT>` is e.g. `COM5` on Windows or `/dev/ttyACM0` / `/dev/ttyUSB0` on Linux.
The target is already pinned to `esp32s3` in
[`sdkconfig.defaults`](sdkconfig.defaults); if you previously built for another chip,
delete `sdkconfig` and `build/` first.

### Prebuilt binaries

Don't want to install the toolchain? Prebuilt ESP32-S3 images (ESP-IDF v5.4) are in
[`firmware/`](firmware/) and can be flashed with `esptool` — see
[`firmware/README.md`](firmware/README.md).

## Usage

1. Power the board. It starts the `ManagementAP` access point and the OLED menu.
2. Either join `ManagementAP` and open `192.168.4.1`, or drive the menu with the
   buttons on the board.
3. Pick a target AP, choose an attack, and start it. Captured handshakes / PMKIDs
   can be downloaded from the web UI as `.pcap` / `.hccapx`.

## How frame injection works

The ESP32 Wi-Fi stack normally blocks sending raw deauth/disassoc frames. This
firmware overrides the library's internal sanity check at link time (via
`-Wl,-zmuldefs`) so `esp_wifi_80211_tx` will transmit them. See
[`components/wsl_bypasser`](components/wsl_bypasser). The same mechanism works on the
ESP32-S3.

## Background

Attack theory and frame formats are documented in
[`doc/ATTACKS_THEORY.md`](doc/ATTACKS_THEORY.md).

## Credits & license

Based on the original **esp32-wifi-penetration-tool** by risinek. Released under the
**MIT License** — see [`LICENSE`](LICENSE).
