# Firmware

[English](README.md) | [简体中文](README_ZH.md)

If you have the merged ESP32-S3-Touch-LCD-3.49-V2 image listed below, place it in this directory and flash it at `0x0`. You can also build and flash the [ESP-IDF factory demo](../examples/factory/) directly.

| File | Purpose |
| --- | --- |
| `ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261221.bin` | Factory firmware, restores the out-of-box demo |

Back up the data on the board first. Replace `<PORT>` with the serial port of the board. Erasing flash removes all stored data.

```bash
python -m pip install "esptool>=4.8,<5"
python -m esptool --chip esp32s3 --port <PORT> erase_flash
python -m esptool --chip esp32s3 --port <PORT> write_flash 0x0 ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261221.bin
```
