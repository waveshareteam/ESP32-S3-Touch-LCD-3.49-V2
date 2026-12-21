# 04_SD_Card

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Write a counter to a microSD card and read it back.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A writable FAT32 microSD card inserted before startup

## How to Run

Install the [Arduino-ESP32 version listed in the repository](../../../../README.md) and select **ESP32S3 Dev Module**. 

| Tools menu | Value |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

Open [04_SD_Card.ino](04_SD_Card.ino) and upload it. Set the serial monitor to 115200 baud.

## Expected Result

The serial monitor prints `rtest` with an increasing counter.

## Troubleshooting

Each write replaces `writeTest.txt` in the root of the card. Back up any file with that name first.
