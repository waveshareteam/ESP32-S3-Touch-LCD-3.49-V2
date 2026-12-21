# 02_I2C_PCF85063

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Set and read the PCF85063 real-time clock.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board

## How to Run

Run these commands in this example directory with ESP-IDF activated.

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## Expected Result

The serial monitor shows the date and time advancing once the clock is set.

## Troubleshooting

Each restart calls `i2c_rtc_setTime` and overwrites the previous time.
