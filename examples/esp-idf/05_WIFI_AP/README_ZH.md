# 05_WIFI_AP

[English](README.md) | [简体中文](README_ZH.md)

## 功能

创建 Wi-Fi 热点。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 可连接 Wi-Fi 的手机或电脑

## 怎么运行

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

用手机或电脑连接 `waveshare_esp32`，串口会显示接入设备的信息。

## 常见问题

热点名称和密码在 `main/softap_example_main.c` 中设置。
