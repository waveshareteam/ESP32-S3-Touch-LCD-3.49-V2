# 05_WIFI_AP

[English](README.md) | [简体中文](README_ZH.md)

## 功能

创建 Wi-Fi 热点。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 可连接 Wi-Fi 的手机或电脑

## 怎么运行

按[仓库首页](../../../../README_ZH.md)列出的版本安装 Arduino-ESP32，选择 **ESP32S3 Dev Module**。

| 工具菜单 | 取值 |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

打开 [05_WIFI_AP.ino](05_WIFI_AP.ino) 并上传。将串口监视器设为 115200 波特率。

## 预期现象

用手机或电脑连接 `ESP32_AP`，串口会显示接入设备的信息。

## 常见问题

热点名称和密码在 `05_WIFI_AP.ino` 中设置。
