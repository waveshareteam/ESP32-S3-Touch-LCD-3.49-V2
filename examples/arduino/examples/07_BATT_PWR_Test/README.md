# 07_BATT_PWR_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Control battery power with the PWR button.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A compatible battery for the power-off test

## How to Run

Install the [Arduino-ESP32 version listed in the repository](../../../../README.md) and select **ESP32S3 Dev Module**. Copy `lvgl/` and `lv_conf.h` from [lvgl8](../../libraries/lvgl8/) into the sketchbook libraries folder. Keep only this LVGL version active.

| Tools menu | Value |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

Open [07_BATT_PWR_Test.ino](07_BATT_PWR_Test.ino) and upload it.

## Expected Result

The display shows `ON` at startup. With battery power active, hold PWR to turn off the battery supply.

## Troubleshooting

USB power can keep the board running after the battery supply switches off.
