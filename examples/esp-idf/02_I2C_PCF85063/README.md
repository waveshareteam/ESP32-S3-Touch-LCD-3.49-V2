# 02_I2C_PCF85063

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Set and read the PCF85063 real-time clock.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board

## How to Run

With ESP-IDF activated, run this command in the example directory. The project already targets `esp32s3`.

```bash
idf.py build flash monitor
```

## Expected Result

The serial monitor shows the date and time advancing once the clock is set.

## Troubleshooting

Each restart calls `i2c_rtc_setTime` and overwrites the previous time.
