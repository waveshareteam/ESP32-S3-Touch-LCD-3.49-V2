# 09_LVGL_V8_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Run the LVGL 8 widgets demo.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board

## How to Run

Run these commands in this example directory with ESP-IDF activated.

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## Expected Result

Tap the widgets and swipe between pages to test the display and touch input.

## Troubleshooting

The backlight cycle is disabled by default. Set `Backlight_Testing` to `1` in `main/user_config.h` to enable it.
