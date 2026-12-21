# 05_WIFI_AP

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Start a Wi-Fi access point.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A phone or computer with Wi-Fi

## How to Run

Install the [Arduino-ESP32 version listed in the repository](../../../../README.md) and select **ESP32S3 Dev Module**. 

| Tools menu | Value |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

Open [05_WIFI_AP.ino](05_WIFI_AP.ino) and upload it. Set the serial monitor to 115200 baud.

## Expected Result

Connect to `ESP32_AP` and check the serial monitor for client information.

## Troubleshooting

The network name and password are set in `05_WIFI_AP.ino`.
