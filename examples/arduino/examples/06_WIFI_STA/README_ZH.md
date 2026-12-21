# 06_WIFI_STA

[English](README.md) | [简体中文](README_ZH.md)

## 功能

以 STA 模式连接 Wi-Fi。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 一个 2.4 GHz Wi-Fi 热点

## 怎么运行

编译前在 `06_WIFI_STA.ino` 中填写网络名称和密码。

按[仓库首页](../../../../README_ZH.md)列出的版本安装 Arduino-ESP32，选择 **ESP32S3 Dev Module**。

| 工具菜单 | 取值 |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

打开 [06_WIFI_STA.ino](06_WIFI_STA.ino) 并上传。将串口监视器设为 115200 波特率。

## 预期现象

连接成功后，串口输出开发板获取的 IP 地址。

## 常见问题

草图会一直等待连接成功。若持续等待，请检查网络名称和密码。
