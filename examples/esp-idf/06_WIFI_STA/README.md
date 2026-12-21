# 06_WIFI_STA

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Connect to a Wi-Fi network in station mode.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A 2.4 GHz Wi-Fi access point

## How to Run

Set the SSID and password in `components/esp_wifi_bsp/esp_wifi_bsp.c` before building.

Run these commands in this example directory with ESP-IDF activated.

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## Expected Result

The serial monitor prints the IP address assigned to the board.

## Troubleshooting

If you see `disconnected`, check the credentials and restart the board.
