# 07_BATT_PWR_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

用 PWR 按键控制电池供电。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 测试关机功能需要配套电池

## 怎么运行

按[仓库首页](../../../../README_ZH.md)列出的版本安装 Arduino-ESP32，选择 **ESP32S3 Dev Module**。将 [lvgl8](../../libraries/lvgl8/) 中的 `lvgl/` 和 `lv_conf.h` 复制到项目文件夹的 `libraries` 目录，只保留这一版 LVGL。

| 工具菜单 | 取值 |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

打开 [07_BATT_PWR_Test.ino](07_BATT_PWR_Test.ino) 并上传。

## 预期现象

开机时屏幕显示 `ON`。使用电池供电时，长按 PWR 可关闭电池供电。

## 常见问题

连接 USB 时，即使电池供电已关闭，开发板也可能继续运行。
