# 03_I2C_QMI8658

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Read acceleration and angular velocity from the QMI8658.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board

## How to Run

Run these commands in this example directory with ESP-IDF activated.

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## Expected Result

Tilt or rotate the board and watch the three axes change in the serial monitor.

## Troubleshooting

Acceleration is printed in g and angular velocity in degrees per second.
