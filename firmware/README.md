# Firmware

[English](README.md) | [简体中文](README_ZH.md)

**For ESP32-S3-Touch-LCD-3.49 V2 only. Do not flash this image on V1.** Check for `Rev1.1` on the PCB or a `V2` label on the case. The filename includes the build date.

| File | Purpose |
| --- | --- |
| [ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261118.bin](ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261118.bin) | Factory firmware, restores the out-of-box demo |

Place the merged image in this directory and flash it at `0x0`. Erasing flash removes all stored data. Back up your data and replace `<PORT>` with the serial port of the board.

```bash
python -m pip install "esptool>=4.8,<5"
python -m esptool --chip esp32s3 --port <PORT> erase_flash
python -m esptool --chip esp32s3 --port <PORT> write_flash 0x0 ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261118.bin
```

The [ESP-IDF factory example](../examples/factory/) uses a different partition layout. Flash the complete merged image and keep its partition table and application together.
