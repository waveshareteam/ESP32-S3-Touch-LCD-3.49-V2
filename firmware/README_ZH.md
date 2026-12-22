# 固件

[English](README.md) | [简体中文](README_ZH.md)

**仅适用于 ESP32-S3-Touch-LCD-3.49 V2，请勿用于 V1。** 可通过 PCB 上的 `Rev1.1` 丝印或外壳上的 `V2` 标签识别。文件名中的日期为编译日期。

| 文件 | 用途 |
| --- | --- |
| [ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261118.bin](ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261118.bin) | 出厂固件，恢复开箱演示 |

将合并镜像放在当前目录，从 `0x0` 烧录。整片擦除会清空 Flash，请先备份数据，再将下方的 `<PORT>` 替换为开发板串口。

```bash
python -m pip install "esptool>=4.8,<5"
python -m esptool --chip esp32s3 --port <PORT> erase_flash
python -m esptool --chip esp32s3 --port <PORT> write_flash 0x0 ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261118.bin
```

本镜像与 [ESP-IDF 出厂示例](../examples/factory/README_ZH.md)的分区布局不同。请使用完整的合并镜像，避免混用两者的分区表和应用。
