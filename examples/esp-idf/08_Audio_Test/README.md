# 08_Audio_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Record and play back audio with the touchscreen.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A speaker connected to the board

## How to Run

Run these commands in this example directory with ESP-IDF activated.

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## Expected Result

Tap Record and speak into the microphone. After `Rec Done`, tap Play to hear the recording.

## Troubleshooting

The recording is held in RAM and is lost on reset.
