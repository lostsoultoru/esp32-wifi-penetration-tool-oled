# Prebuilt firmware (ESP32-S3)

Built with ESP-IDF v5.4 for ESP32-S3. Flash without setting up a toolchain using
[esptool](https://github.com/espressif/esptool).

## Option A — single merged image (easiest)

```shell
esptool --chip esp32s3 -p <PORT> -b 460800 write_flash 0x0 esp32s3-wifi-oled-merged.bin
```

## Option B — separate images

```shell
esptool --chip esp32s3 -p <PORT> -b 460800 write_flash \
  0x0     bootloader.bin \
  0x8000  partition-table.bin \
  0x10000 esp32-wifi-penetration-tool.bin
```

`<PORT>` is e.g. `COM5` on Windows or `/dev/ttyACM0` / `/dev/ttyUSB0` on Linux.

These images use the default pin map (OLED I²C on GPIO 8/9, buttons on 10–12). If
your wiring differs, change the `#define`s in
[`../main/display_ui.c`](../main/display_ui.c) and rebuild.
