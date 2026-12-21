# 出厂示例

[English](README.md) | [简体中文](README_ZH.md)

## 功能

通过出厂演示测试触摸屏、传感器、无线扫描、存储卡和音频。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 测试存储和回放功能需准备 microSD 卡和扬声器

## 怎么运行

在本目录使用 ESP-IDF v5.5.4 运行以下命令。

```bash
idf.py build flash monitor
```

## 预期现象

单击 BOOT 切换触摸绘图，双击测试存储卡，长按切换录音和回放界面。屏幕显示测试结果和录音状态。

## 常见问题

启动时会重设 RTC 时间。存储卡测试会覆盖卡根目录的 `sdcardTest.txt`。
