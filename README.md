<div align="center">
  <h1>ESP32-S3-Touch-LCD-3.49-V2</h1>
  <p><strong>ESP32-S3 development board with a 3.49-inch 172 × 640 IPS touchscreen</strong></p>
  <p><strong>English</strong> | <a href="README_ZH.md">简体中文</a></p>
  <p>
    <a href="https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/actions/workflows/build.yml"><img alt="Build" src="https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/actions/workflows/build.yml/badge.svg"></a>
    <a href="https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2"></a>
    <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2"></a>
  </p>
  <p>
    <a href="https://www.waveshare.com/esp32-s3-touch-lcd-3.49.htm">🛒 Product</a> &middot;
    <a href="firmware/">📦 Firmware</a> &middot;
    <a href="examples/esp-idf/">🧩 ESP-IDF</a> &middot;
    <a href="examples/arduino/examples/">🔧 Arduino</a> &middot;
    <a href="https://docs.waveshare.com/ESP32-S3-Touch-LCD-3.49">📖 Documentation</a>
  </p>
  <p><img src="docs/images/esp32-s3-touch-lcd-3.49-v2.jpg" alt="ESP32-S3-Touch-LCD-3.49-V2 development board" width="500"></p>
</div>

---

## ✨ Overview

This repository contains ESP-IDF and Arduino examples, the factory demo and schematics for **V2**. Look for `Rev1.1` on the PCB or a `V2` label on the case. The V1 board uses different backlight wiring.

| Feature | Device / interface |
| --- | --- |
| MCU | ESP32-S3R8, Wi-Fi and Bluetooth LE |
| Memory | 16 MB Flash, 8 MB PSRAM |
| Display | 3.49-inch IPS, 172 × 640, AXS15231B over QSPI |
| Touch | Capacitive, I²C |
| Sensors and clock | QMI8658 six-axis IMU, PCF85063 RTC |
| Audio and storage | ES8311 codec, microSD slot |

## 📦 Quick Start

To restore the **V2** factory firmware, follow the [flashing instructions](firmware/) for the merged `FactoryOnly` image. The filename omits the board revision. Do not use this image on V1.

To build the touchscreen, microSD and audio tests, see the [ESP-IDF factory example](examples/factory/). It uses a different partition layout from the prebuilt firmware.

To try an individual example, follow its README or use a prebuilt package when available.

1. Download the matching `*-combined.zip` from [Releases](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/releases).
2. Extract it and install esptool with `python -m pip install esptool`.
3. Connect the board over USB and identify its serial port.
4. In the extracted folder, run `flash_combined.bat COMx` on Windows or `./flash_combined.sh /dev/ttyACM0` on Linux, substituting your port.
5. Reset the board if it does not restart automatically.

## 🧪 Examples

### ESP-IDF

| Example | Main feature |
| --- | --- |
| [01_ADC_Test](examples/esp-idf/01_ADC_Test/) | Read the battery voltage with the ADC |
| [02_I2C_PCF85063](examples/esp-idf/02_I2C_PCF85063/) | Set and read the PCF85063 real-time clock |
| [03_I2C_QMI8658](examples/esp-idf/03_I2C_QMI8658/) | Read acceleration and angular velocity from the QMI8658 |
| [04_SD_Card](examples/esp-idf/04_SD_Card/) | Write a counter to a microSD card and read it back |
| [05_WIFI_AP](examples/esp-idf/05_WIFI_AP/) | Start a Wi-Fi access point |
| [06_WIFI_STA](examples/esp-idf/06_WIFI_STA/) | Connect to a Wi-Fi network in station mode |
| [07_BATT_PWR_Test](examples/esp-idf/07_BATT_PWR_Test/) | Control battery power with the PWR button |
| [08_Audio_Test](examples/esp-idf/08_Audio_Test/) | Record and play back audio with the touchscreen |
| [09_LVGL_V8_Test](examples/esp-idf/09_LVGL_V8_Test/) | Run the LVGL 8 widgets demo |
| [10_LVGL_V9_Test](examples/esp-idf/10_LVGL_V9_Test/) | Run the LVGL 9 widgets demo |

### Arduino

| Example | Main feature |
| --- | --- |
| [01_ADC_Test](examples/arduino/examples/01_ADC_Test/) | Read the battery voltage with the ADC |
| [02_I2C_PCF85063](examples/arduino/examples/02_I2C_PCF85063/) | Set and read the PCF85063 real-time clock |
| [03_I2C_QMI8658](examples/arduino/examples/03_I2C_QMI8658/) | Read acceleration and angular velocity from the QMI8658 |
| [04_SD_Card](examples/arduino/examples/04_SD_Card/) | Write a counter to a microSD card and read it back |
| [05_WIFI_AP](examples/arduino/examples/05_WIFI_AP/) | Start a Wi-Fi access point |
| [06_WIFI_STA](examples/arduino/examples/06_WIFI_STA/) | Connect to a Wi-Fi network in station mode |
| [07_BATT_PWR_Test](examples/arduino/examples/07_BATT_PWR_Test/) | Control battery power with the PWR button |
| [08_Audio_Test](examples/arduino/examples/08_Audio_Test/) | Record and play back audio with the touchscreen |
| [09_LVGL_V8_Test](examples/arduino/examples/09_LVGL_V8_Test/) | Run the LVGL 8 widgets demo |
| [10_LVGL_V9_Test](examples/arduino/examples/10_LVGL_V9_Test/) | Run the LVGL 9 widgets demo |

The [bundled libraries](examples/arduino/libraries/) include two incompatible LVGL versions. Install only the contents of `lvgl8` for sketches 07–09 or `lvgl9` for sketch 10.

## 🛠️ Development Environment

| Framework | Version | Examples |
| --- | --- | ---: |
| ESP-IDF | `v5.5.7` / `v6.1.1` | 10 |
| Arduino-ESP32 | `3.3.13` | 10 |
| Factory demo (ESP-IDF) | `v5.5.4` | 1 |

## 📚 Resources

- [Schematic](hardware/schematic/)
- [Product page](https://www.waveshare.com/esp32-s3-touch-lcd-3.49.htm)
- [Wiki](https://docs.waveshare.com/ESP32-S3-Touch-LCD-3.49)

## 🤝 Support

- Example or repository problem: [open an issue](https://github.com/waveshareteam/ESP32-S3-Touch-LCD-3.49-V2/issues/new/choose).
- Product usage, hardware or order questions: [Waveshare support](https://service.waveshare.com/).

## 📄 License

Apache License 2.0. See [LICENSE](LICENSE).
