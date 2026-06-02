# Supported Boards

IceNav targets **ESP32-S3** boards with at least a **320×480** touchscreen. Any such board can in principle be supported.

## Boards

| Board | FLASH | PSRAM | PlatformIO env | Support |
|-------|:-----:|:-----:|----------------|---------|
| ICENAV (custom ESP32-S3) | 16M | 8M | `ICENAV_BOARD` | ✔️ Full |
| ESP32-S3 (generic) | 16M | 8M | `ESP32S3_N16R8` | ✔️ Full |
| ELECROW ESP32 Terminal | 16M | 8M | `ELECROW_ESP32` | ✔️ Full [^1] |
| MAKERFABS ESP32-S3 | 16M | 2M | `MAKERF_ESP32S3` | 🚧 Testing |
| LILYGO T-DECK | 16M | 8M | `TDECK_ESP32S3` | ✔️ Full |
| LILYGO T-DECK PLUS | 16M | 8M | `TDECK_ESP32S3` | 🚧 Testing |
| LILYGO T4-S3 | 16M | 8M | `T4_S3` | 🚧 Testing |

[^1]: On ELECROW the UART is shared with USB; GPS pins are remapped. See `hal.hpp`.

> If a board has a BOOT button (GPIO0), power-saving can be enabled with the `-DPOWER_SAVE` build flag.

## Screen / touch controllers

| Driver | Resolution | Bus | Touch | Build flag |
|--------|:----------:|-----|-------|------------|
| ILI9488 | 320×480 | SPI | XPT2046 | `-DILI9488_XPT2046_SPI` |
| ILI9488 | 320×480 | SPI | FT5x06 | `-DILI9488_FT5x06_SPI` |
| ILI9488 | 320×480 | 8-bit | — | `-DILI9488_NOTOUCH_8B` |
| ILI9488 | 320×480 | 16-bit | FT5x06 | `-DILI9488_FT5x06_16B` |
| ILI9341 | 320×240 | SPI | XPT2046 | `-DILI9341_XPT2046_SPI` |
| ILI9341 | 320×240 | SPI | — | `-DILI9341_NOTOUCH_SPI` |

> If the TFT shares the SPI bus with the SD card, add `-DSPI_SHARED`.

## Optional modules

| Part | Type | Build flag |
|------|------|------------|
| — | Battery monitor | `-DADC1` / `-DADC2` + `-DBATT_PIN=ADCn_CHANNEL_x` |
| AT6558D | GPS | `-DAT6558D_GPS` |
| HMC5883L | Compass | `-DHMC5883L` |
| QMC5883 | Compass | `-DQMC5883` |
| MPU9250 | IMU (compass) | `-DIMU_MPU9250` |
| MPU6050 | IMU | `-DMPU6050` |
| BME280 | Temp / Pressure / Humidity | `-DBME280` |

Pinouts are defined per board in `include/hal.hpp`; build flags live in `platformio.ini`.

## IMU axis configuration

For tilt-compensated heading (`-DMPU6050` / `-DIMU_MPU9250`), the mounting orientation is set with sign flags (`-DIMU_ACCEL_X_SIGN`, `_Y_SIGN`, `_Z_SIGN`, each `1` or `-1`). If tilting causes the heading to drift, invert the affected axis. Set them in the board JSON `extra_flags` or in `platformio.ini`.

## T-Deck gallery

<p align="center">
<img src="images/tdeck/main.png" width="240">
<img src="images/tdeck/map.png" width="240">
<img src="images/tdeck/satellites03.png" width="240">
</p>
