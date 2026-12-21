# 05_WIFI_AP

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Start a Wi-Fi access point.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A phone or computer with Wi-Fi

## How to Run

With ESP-IDF activated, run this command in the example directory. The project already targets `esp32s3`.

```bash
idf.py build flash monitor
```

## Expected Result

Connect to `waveshare_esp32` and check the serial monitor for client information.

## Troubleshooting

The network name and password are set in `main/softap_example_main.c`.
