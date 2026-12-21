# 01_ADC_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Read the battery voltage with the ADC.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A connected battery for voltage measurements

## How to Run

Run these commands in this example directory with ESP-IDF activated.

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## Expected Result

The serial monitor prints the raw ADC reading and the calculated voltage.

## Troubleshooting

The voltage comes from the battery sensing circuit, so a USB-only reading does not indicate battery charge.
