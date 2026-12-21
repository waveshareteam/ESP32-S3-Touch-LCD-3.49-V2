# 03_I2C_QMI8658

[English](README.md) | [简体中文](README_ZH.md)

## 功能

读取 QMI8658 的三轴加速度和角速度。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板

## 怎么运行

按[仓库首页](../../../../README_ZH.md)列出的版本安装 Arduino-ESP32，选择 **ESP32S3 Dev Module**。将 [SensorLib](../../libraries/SensorLib/) 复制到项目文件夹的 `libraries` 目录。

| 工具菜单 | 取值 |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

打开 [03_I2C_QMI8658.ino](03_I2C_QMI8658.ino) 并上传。将串口监视器设为 115200 波特率。

## 预期现象

倾斜或转动开发板，观察串口中各轴读数的变化。

## 常见问题

加速度单位为 g，角速度单位为度每秒。
