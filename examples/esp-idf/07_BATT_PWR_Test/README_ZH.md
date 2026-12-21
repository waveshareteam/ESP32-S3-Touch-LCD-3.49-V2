# 07_BATT_PWR_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

用 PWR 按键控制电池供电。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 测试关机功能需要配套电池

## 怎么运行

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

开机时屏幕显示 `ON`。使用电池供电时，长按 PWR 可关闭电池供电。

## 常见问题

连接 USB 时，即使电池供电已关闭，开发板也可能继续运行。
