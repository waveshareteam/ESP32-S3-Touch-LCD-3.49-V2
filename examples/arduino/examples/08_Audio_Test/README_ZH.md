# 08_Audio_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

通过触摸屏控制录音和回放。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 连接到开发板的扬声器

## 怎么运行

按[仓库首页](../../../../README_ZH.md)列出的版本安装 Arduino-ESP32，选择 **ESP32S3 Dev Module**。将 [lvgl8](../../libraries/lvgl8/) 中的 `lvgl/` 和 `lv_conf.h` 复制到项目文件夹的 `libraries` 目录，只保留这一版 LVGL。

| 工具菜单 | 取值 |
| --- | --- |
| USB CDC On Boot | Enabled |
| Flash Size | 16MB (128Mb) |
| Partition Scheme | 16M Flash (3MB APP/9.9MB FATFS) |
| PSRAM | OPI PSRAM |

打开 [08_Audio_Test.ino](08_Audio_Test.ino) 并上传。

## 预期现象

点击录音并对着麦克风说话。显示“录音完成”后点击播放，扬声器会回放刚才的录音。

## 常见问题

录音保存在内存中，复位后会丢失。
