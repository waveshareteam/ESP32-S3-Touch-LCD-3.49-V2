# 08_Audio_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

通过触摸屏控制录音和回放。

## 硬件需求

- ESP32-S3-Touch-LCD-3.49-V2 开发板
- 连接到开发板的扬声器

## 怎么运行

激活 ESP-IDF 环境后，在本示例目录运行以下命令。

```bash
idf.py set-target esp32s3
idf.py build flash monitor
```

## 预期现象

点击录音并对着麦克风说话。显示“录音完成”后点击播放，扬声器会回放刚才的录音。

## 常见问题

录音保存在内存中，复位后会丢失。
