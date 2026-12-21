# 02_I2C_PCF85063

[English](README.md) | [简体中文](README_ZH.md)

## 功能

设置并读取 PCF85063 实时时钟。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板

## 怎么运行

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

串口持续输出日期和时间，秒数随时钟递增。

## 常见问题

每次重启都会调用 `i2c_rtc_setTime`，覆盖原来的时间。
