# 10_LVGL_V9_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Run the LVGL 9 widgets demo.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board

## How to Run

Install the [Arduino-ESP32 version listed in the repository](../../../../README.md) and select **ESP32S3 Dev Module**. Copy `lvgl/` and `lv_conf.h` from [lvgl9](../../libraries/lvgl9/) into the sketchbook libraries folder. Keep only this LVGL version active.

| Tools menu | Value |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

Open [10_LVGL_V9_Test.ino](10_LVGL_V9_Test.ino) and upload it.

## Expected Result

Tap the widgets and swipe between pages to test the display and touch input.

## Troubleshooting

The backlight cycle is disabled by default. Set `Backlight_Testing` to `1` in `user_config.h` to enable it.
