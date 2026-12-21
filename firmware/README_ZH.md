# 固件

[English](README.md) | [简体中文](README_ZH.md)

如已有下列 ESP32-S3-Touch-LCD-3.49-V2 合并镜像，请将它放在当前目录，从 `0x0` 烧录。也可以直接编译并烧录 [ESP-IDF 出厂示例](../examples/factory/README_ZH.md)。

| 文件 | 用途 |
| --- | --- |
| `ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261221.bin` | 出厂固件，恢复开箱演示 |

请先备份 Flash 中的数据，再将 `<PORT>` 换成开发板的串口号。整片擦除会清空已有数据。

```bash
python -m pip install "esptool>=4.8,<5"
python -m esptool --chip esp32s3 --port <PORT> erase_flash
python -m esptool --chip esp32s3 --port <PORT> write_flash 0x0 ESP32-S3-Touch-LCD-3.49-V2_FactoryOnly_20261221.bin
```
