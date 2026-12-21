# 01_ADC_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

用 ADC 测量电池电压。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 测量电池电压时需接入电池

## 怎么运行

按[仓库首页](../../../../README_ZH.md)列出的版本安装 Arduino-ESP32，选择 **ESP32S3 Dev Module**。

| 工具菜单 | 取值 |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

打开 [01_ADC_Test.ino](01_ADC_Test.ino) 并上传。将串口监视器设为 115200 波特率。

## 预期现象

串口输出 ADC 原始值和换算后的电压。

## 常见问题

采样来自电池检测电路。仅用 USB 供电时，读数不能反映电池电量。
