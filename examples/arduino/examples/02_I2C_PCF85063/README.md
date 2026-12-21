# 02_I2C_PCF85063

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Set and read the PCF85063 real-time clock.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board

## How to Run

Install the [Arduino-ESP32 version listed in the repository](../../../../README.md) and select **ESP32S3 Dev Module**. Copy [SensorLib](../../libraries/SensorLib/) into the sketchbook libraries folder.

| Tools menu | Value |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

Open [02_I2C_PCF85063.ino](02_I2C_PCF85063.ino) and upload it. Set the serial monitor to 115200 baud.

## Expected Result

The serial monitor shows the date and time advancing once the clock is set.

## Troubleshooting

Each restart calls `i2c_rtc_setTime` and overwrites the previous time.
