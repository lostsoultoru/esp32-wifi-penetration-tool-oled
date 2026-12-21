# Prebuilt firmware (ESP32)

Built with ESP-IDF v5.4 for the classic ESP32. Flash without setting up a toolchain
using [esptool](https://github.com/espressif/esptool).

## Option A — single merged image (easiest)

```shell
esptool --chip esp32 -p <PORT> -b 460800 write_flash 0x0 esp32-wifi-oled-merged.bin
```

## Option B — separate images

```shell
esptool --chip esp32 -p <PORT> -b 460800 write_flash \
  0x1000  bootloader.bin \
  0x8000  partition-table.bin \
  0x10000 esp32-wifi-penetration-tool.bin
```

`<PORT>` is e.g. `COM5` on Windows or `/dev/ttyUSB0` on Linux.

Note: on the classic ESP32 the bootloader goes at `0x1000` (on the S3 it is `0x0`).

These images use the default pin map (OLED I²C on GPIO 32/33, buttons on 21/19/18). If
your wiring differs, change the `#define`s in
[`../main/display_ui.c`](../main/display_ui.c) and rebuild.
