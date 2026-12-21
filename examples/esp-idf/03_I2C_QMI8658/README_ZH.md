# 03_I2C_QMI8658

[English](README.md) | [简体中文](README_ZH.md)

## 功能

读取 QMI8658 的三轴加速度和角速度。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板

## 怎么运行

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

倾斜或转动开发板，观察串口中各轴读数的变化。

## 常见问题

加速度单位为 g，角速度单位为度每秒。
