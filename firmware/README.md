# Firmware

[English](README.md) | [简体中文](README_ZH.md)

The merged image for ESP32-S3-Touch-LCD-3.49-V2 starts at `0x0`. The date in the filename is the build date.

| File | Purpose |
| --- | --- |
| [ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20260603.bin](ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20260603.bin) | Factory firmware, restores the out-of-box demo |

Back up the data on the board first. Replace `<PORT>` with the serial port of the board. Erasing flash removes all stored data.

```bash
python -m pip install "esptool>=4.8,<5"
python -m esptool --chip esp32s3 --port <PORT> erase_flash
python -m esptool --chip esp32s3 --port <PORT> write_flash 0x0 ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20260603.bin
```

The factory firmware source is in [`examples/factory`](../examples/factory/).
