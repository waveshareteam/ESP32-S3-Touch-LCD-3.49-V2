# 01_ADC_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Read the battery voltage with the ADC.

## Hardware Required

- ESP32-S3-Touch-LCD-3.49-V2 development board
- A connected battery for voltage measurements

## How to Run

Install the [Arduino-ESP32 version listed in the repository](../../../../README.md) and select **ESP32S3 Dev Module**. 

| Tools menu | Value |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

Open [01_ADC_Test.ino](01_ADC_Test.ino) and upload it. Set the serial monitor to 115200 baud.

## Expected Result

The serial monitor prints the raw ADC reading and the calculated voltage.

## Troubleshooting

The voltage comes from the battery sensing circuit, so a USB-only reading does not indicate battery charge.
