# 03_I2C_QMI8658

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Read acceleration and angular velocity from the QMI8658.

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

Open [03_I2C_QMI8658.ino](03_I2C_QMI8658.ino) and upload it. Set the serial monitor to 115200 baud.

## Expected Result

Tilt or rotate the board and watch the three axes change in the serial monitor.

## Troubleshooting

Acceleration is printed in g and angular velocity in degrees per second.
