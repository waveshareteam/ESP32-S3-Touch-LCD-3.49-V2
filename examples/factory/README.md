# Factory demo

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Test the touchscreen, sensors, wireless scanning, microSD card and audio in the factory demo.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A microSD card and speaker for storage and playback tests

## How to Run

Use ESP-IDF v5.5.4 in this directory.

```bash
idf.py build flash monitor
```

## Expected Result

Press BOOT once to toggle touch drawing, twice to test the card, or hold it to switch to audio. The screen displays test results and recording status.

## Troubleshooting

Startup resets the RTC. The card test overwrites `sdcardTest.txt` in the root of the card.
