# 01_ADC_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

用 ADC 测量电池电压。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 测量电池电压时需接入电池

## 怎么运行

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

串口输出 ADC 原始值和换算后的电压。

## 常见问题

采样来自电池检测电路。仅用 USB 供电时，读数不能反映电池电量。
