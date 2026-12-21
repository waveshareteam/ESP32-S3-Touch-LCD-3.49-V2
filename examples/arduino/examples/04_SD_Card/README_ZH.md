# 04_SD_Card

[English](README.md) | [简体中文](README_ZH.md)

## 功能

向 microSD 卡写入计数值并读回。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 启动前插入一张可写的 FAT32 格式 microSD 卡

## 怎么运行

按[仓库首页](../../../../README_ZH.md)列出的版本安装 Arduino-ESP32，选择 **ESP32S3 Dev Module**。

| 工具菜单 | 取值 |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

打开 [04_SD_Card.ino](04_SD_Card.ino) 并上传。将串口监视器设为 115200 波特率。

## 预期现象

串口输出 `rtest` 和逐次递增的计数值。

## 常见问题

程序会反复覆盖卡根目录的 `writeTest.txt`，请先备份同名文件。
