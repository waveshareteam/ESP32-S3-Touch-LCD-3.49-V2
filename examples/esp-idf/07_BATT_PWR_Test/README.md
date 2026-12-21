# 07_BATT_PWR_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Control battery power with the PWR button.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A compatible battery for the power-off test

## How to Run

Run these commands in this example directory with ESP-IDF activated.

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## Expected Result

The display shows `ON` at startup. With battery power active, hold PWR to turn off the battery supply.

## Troubleshooting

USB power can keep the board running after the battery supply switches off.
