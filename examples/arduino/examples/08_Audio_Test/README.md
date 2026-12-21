# 08_Audio_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Record and play back audio with the touchscreen.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A speaker connected to the board

## How to Run

Install the [Arduino-ESP32 version listed in the repository](../../../../README.md) and select **ESP32S3 Dev Module**. Copy `lvgl/` and `lv_conf.h` from [lvgl8](../../libraries/lvgl8/) into the sketchbook libraries folder. Keep only this LVGL version active.

| Tools menu | Value |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

Open [08_Audio_Test.ino](08_Audio_Test.ino) and upload it.

## Expected Result

Tap Record and speak into the microphone. After `Rec Done`, tap Play to hear the recording.

## Troubleshooting

The recording is held in RAM and is lost on reset.
