# 04_SD_Card

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Write a counter to a microSD card and read it back.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A writable FAT32 microSD card inserted before startup

## How to Run

With ESP-IDF activated, run this command in the example directory. The project already targets `esp32s3`.

```bash
idf.py build flash monitor
```

## Expected Result

The serial monitor prints `rtest` with an increasing counter.

## Troubleshooting

Each write replaces `writeTest.txt` in the root of the card. Back up any file with that name first.
