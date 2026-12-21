# 09_LVGL_V8_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

运行 LVGL 8 控件演示。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板

## 怎么运行

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

点击控件或滑动切换页面，检查屏幕显示和触摸响应。

## 常见问题

默认关闭背光循环测试。如需启用，将 `main/user_config.h` 中的 `Backlight_Testing` 设为 `1`。
