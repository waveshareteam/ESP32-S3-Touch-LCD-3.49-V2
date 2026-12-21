# 09_LVGL_V8_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

运行 LVGL 8 控件演示。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板

## 怎么运行

按[仓库首页](../../../../README_ZH.md)列出的版本安装 Arduino-ESP32，选择 **ESP32S3 Dev Module**。将 [lvgl8](../../libraries/lvgl8/) 中的 `lvgl/` 和 `lv_conf.h` 复制到项目文件夹的 `libraries` 目录，只保留这一版 LVGL。

| 工具菜单 | 取值 |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

打开 [09_LVGL_V8_Test.ino](09_LVGL_V8_Test.ino) 并上传。

## 预期现象

点击控件或滑动切换页面，检查屏幕显示和触摸响应。

## 常见问题

默认关闭背光循环测试。如需启用，将 `user_config.h` 中的 `Backlight_Testing` 设为 `1`。
