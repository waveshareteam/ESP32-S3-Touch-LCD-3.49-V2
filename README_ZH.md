<div align="center">
  <h1>ESP32-S3-Touch-LCD-3.49-V2</h1>
  <p><strong>搭载 3.49 英寸 172 × 640 IPS 触摸屏的 ESP32-S3 开发板</strong></p>
  <p><a href="README.md">English</a> | <strong>简体中文</strong></p>
  <p>
    <a href="https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/actions/workflows/build.yml"><img alt="构建" src="https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/actions/workflows/build.yml/badge.svg"></a>
    <a href="https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2"></a>
    <a href="LICENSE"><img alt="许可证" src="https://img.shields.io/github/license/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2"></a>
  </p>
  <p>
    <a href="https://www.waveshare.com/esp32-s3-touch-lcd-3.49.htm">🛒 产品</a> &middot;
    <a href="firmware/">📦 固件</a> &middot;
    <a href="examples/esp-idf/">🧩 ESP-IDF</a> &middot;
    <a href="examples/arduino/examples/">🔧 Arduino</a> &middot;
    <a href="https://docs.waveshare.net/ESP32-S3-Touch-LCD-3.49/">📖 文档</a>
  </p>
  <p><img src="docs/images/esp32-s3-touch-lcd-3.49-v2.jpg" alt="ESP32-S3-Touch-LCD-3.49-V2 开发板" width="500"></p>
</div>

---

## ✨ 概述

本仓库提供 **V2** 开发板的 ESP-IDF 和 Arduino 示例、出厂演示及原理图。V2 可通过 PCB 上的 `Rev1.1` 丝印或外壳上的 `V2` 标签识别。V1 的背光接线不同，请按板卡版本选择固件。

| 功能 | 器件或接口 |
| --- | --- |
| MCU | ESP32-S3R8，支持 Wi-Fi 和低功耗蓝牙 |
| 存储器 | 16 MB Flash，8 MB PSRAM |
| 显示 | 3.49 英寸 IPS，172 × 640，AXS15231B，QSPI 接口 |
| 触摸 | 电容触摸，I²C 接口 |
| 传感器与时钟 | QMI8658 六轴惯性传感器、PCF85063 实时时钟 |
| 音频与存储 | ES8311 音频编解码器、microSD 卡槽 |

## 📦 快速开始

恢复 **V2** 出厂固件时，请按[烧录说明](firmware/README_ZH.md)使用文件名带 `FactoryOnly` 的合并镜像。文件名省略了版本标识，请勿用于 V1。

如需编译触摸、存储卡和音频测试程序，请参阅 [ESP-IDF 出厂示例](examples/factory/README_ZH.md)。该示例与上述固件使用不同的分区布局。

体验单项功能时，可按下表示例说明自行编译。若已有预编译包，也可按以下步骤烧录。

1. 在 [Releases](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/releases) 下载对应示例和框架版本的 `*-combined.zip`。
2. 解压后运行 `python -m pip install esptool` 安装 esptool。
3. 通过 USB 连接开发板，确认串口号。
4. 在解压目录中，Windows 运行 `flash_combined.bat COMx`，Linux 运行 `./flash_combined.sh /dev/ttyACM0`，将串口替换为实际端口。
5. 若开发板未自动重启，请手动复位。

## 🧪 示例

### ESP-IDF

| 示例 | 主要功能 |
| --- | --- |
| [01_ADC_Test](examples/esp-idf/01_ADC_Test/README_ZH.md) | 用 ADC 测量电池电压 |
| [02_I2C_PCF85063](examples/esp-idf/02_I2C_PCF85063/README_ZH.md) | 设置并读取 PCF85063 实时时钟 |
| [03_I2C_QMI8658](examples/esp-idf/03_I2C_QMI8658/README_ZH.md) | 读取 QMI8658 的三轴加速度和角速度 |
| [04_SD_Card](examples/esp-idf/04_SD_Card/README_ZH.md) | 向 microSD 卡写入计数值并读回 |
| [05_WIFI_AP](examples/esp-idf/05_WIFI_AP/README_ZH.md) | 创建 Wi-Fi 热点 |
| [06_WIFI_STA](examples/esp-idf/06_WIFI_STA/README_ZH.md) | 以 STA 模式连接 Wi-Fi |
| [07_BATT_PWR_Test](examples/esp-idf/07_BATT_PWR_Test/README_ZH.md) | 用 PWR 按键控制电池供电 |
| [08_Audio_Test](examples/esp-idf/08_Audio_Test/README_ZH.md) | 通过触摸屏控制录音和回放 |
| [09_LVGL_V8_Test](examples/esp-idf/09_LVGL_V8_Test/README_ZH.md) | 运行 LVGL 8 控件演示 |
| [10_LVGL_V9_Test](examples/esp-idf/10_LVGL_V9_Test/README_ZH.md) | 运行 LVGL 9 控件演示 |

### Arduino

| 示例 | 主要功能 |
| --- | --- |
| [01_ADC_Test](examples/arduino/examples/01_ADC_Test/README_ZH.md) | 用 ADC 测量电池电压 |
| [02_I2C_PCF85063](examples/arduino/examples/02_I2C_PCF85063/README_ZH.md) | 设置并读取 PCF85063 实时时钟 |
| [03_I2C_QMI8658](examples/arduino/examples/03_I2C_QMI8658/README_ZH.md) | 读取 QMI8658 的三轴加速度和角速度 |
| [04_SD_Card](examples/arduino/examples/04_SD_Card/README_ZH.md) | 向 microSD 卡写入计数值并读回 |
| [05_WIFI_AP](examples/arduino/examples/05_WIFI_AP/README_ZH.md) | 创建 Wi-Fi 热点 |
| [06_WIFI_STA](examples/arduino/examples/06_WIFI_STA/README_ZH.md) | 以 STA 模式连接 Wi-Fi |
| [07_BATT_PWR_Test](examples/arduino/examples/07_BATT_PWR_Test/README_ZH.md) | 用 PWR 按键控制电池供电 |
| [08_Audio_Test](examples/arduino/examples/08_Audio_Test/README_ZH.md) | 通过触摸屏控制录音和回放 |
| [09_LVGL_V8_Test](examples/arduino/examples/09_LVGL_V8_Test/README_ZH.md) | 运行 LVGL 8 控件演示 |
| [10_LVGL_V9_Test](examples/arduino/examples/10_LVGL_V9_Test/README_ZH.md) | 运行 LVGL 9 控件演示 |

[随附库](examples/arduino/libraries/)包含两个版本的 LVGL。示例 07 至 09 使用 `lvgl8`，示例 10 使用 `lvgl9`，请只安装对应目录中的一套文件。

## 🛠️ 开发环境

| 开发框架 | 版本 | 示例数 |
| --- | --- | ---: |
| ESP-IDF | `v5.5.7` / `v6.1.1` | 10 |
| Arduino-ESP32 | `3.3.13` | 10 |
| 出厂示例（ESP-IDF） | `v5.5.4` | 1 |

## 📚 资料

- [原理图](hardware/schematic/)
- [产品页](https://www.waveshare.com/esp32-s3-touch-lcd-3.49.htm)
- [Wiki](https://docs.waveshare.net/ESP32-S3-Touch-LCD-3.49/)

## 🤝 支持

- 产品使用、硬件或订单问题：[微雪技术支持](https://docs.waveshare.net/ESP32-S3-Touch-LCD-3.49/Technical-Support/)。

## 📄 许可证

Apache License 2.0，详见 [LICENSE](LICENSE)。
