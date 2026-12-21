# 06_WIFI_STA

[English](README.md) | [简体中文](README_ZH.md)

## 功能

以 STA 模式连接 Wi-Fi。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 一个 2.4 GHz Wi-Fi 热点

## 怎么运行

编译前在 `components/esp_wifi_bsp/esp_wifi_bsp.c` 中填写网络名称和密码。

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

连接成功后，串口输出开发板获取的 IP 地址。

## 常见问题

若串口显示 `disconnected`，请检查网络名称和密码，再重启开发板。
