# 04_SD_Card

[English](README.md) | [简体中文](README_ZH.md)

## 功能

向 microSD 卡写入计数值并读回。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 启动前插入一张可写的 FAT32 格式 microSD 卡

## 怎么运行

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

串口输出 `rtest` 和逐次递增的计数值。

## 常见问题

程序会反复覆盖卡根目录的 `writeTest.txt`，请先备份同名文件。
