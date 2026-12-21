# 06_WIFI_STA

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Connect to a Wi-Fi network in station mode.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A 2.4 GHz Wi-Fi access point

## How to Run

Set the SSID and password in `06_WIFI_STA.ino` before building.

Install the [Arduino-ESP32 version listed in the repository](../../../../README.md) and select **ESP32S3 Dev Module**. 

| Tools menu | Value |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

Open [06_WIFI_STA.ino](06_WIFI_STA.ino) and upload it. Set the serial monitor to 115200 baud.

## Expected Result

The serial monitor prints the IP address assigned to the board.

## Troubleshooting

The sketch waits until it connects. Check the SSID and password if it keeps waiting.
