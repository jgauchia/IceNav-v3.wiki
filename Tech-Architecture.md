# Project Architecture

High-level overview of how the IceNav firmware is structured.

## Platform

- **MCU**: ESP32-S3 (Xtensa LX7 dual-core, PSRAM).
- **Framework**: Arduino + ESP-IDF (native IDF used for I2C, SD/VFS, timers, heap).
- **UI**: LVGL 9.x.
- **Display driver**: LovyanGFX.
- **Build system**: PlatformIO.

## Folder layout (firmware)

```
IceNav-v3/
├── src/            main.cpp, hal.cpp        (entry point, HAL init)
├── include/        hal.hpp                  (per-board pin definitions)
├── lib/
│   ├── maps/       vector + raster map render, NAV/NPK reader
│   ├── router/     A* router + ROUTE.bin graph loader
│   ├── gps/        NMEA parsing, autobaud, simulation
│   ├── gui/        LVGL screens and widgets
│   ├── tasks/      FreeRTOS tasks (GPS, sensor, GUI, nav, CLI)
│   ├── storage/    SD + SPIFFS abstraction
│   ├── i2c/        native ESP-IDF I2C master
│   ├── compass/ imu/ bme/ battery/ power/   sensors & power
│   ├── settings/ preferences/               configuration (NVS)
│   ├── gpx/        GPX parsing
│   ├── webfile/    WiFi file server
│   ├── cli/        command-line interface
│   └── tft/ lvgl/ panel/                     display + UI setup
├── boards/         PlatformIO board JSONs
└── platformio.ini  build environments
```

## FreeRTOS tasks

The firmware runs several pinned tasks:

| Task | Core | Role |
|------|:----:|------|
| **GPS** | 0 | Read & parse NMEA, update GPS data |
| **Sensor** | 0 | Compass (high rate), BME/IMU/battery (slow) |
| **Map render** | 0 | Background vector/raster tile rendering |
| **GUI** | 1 | LVGL handler, touch, UI refresh |
| **Nav** | 1 | Route recalculation (A\*) + turn-by-turn |
| **CLI** | 1 | Serial/Telnet command processing |

Shared data is protected with mutexes (GPS, sensor, map, route) and LVGL subjects are used to push values into the UI.

## Map rendering pipeline (vector)

1. The viewport tile grid is enqueued.
2. Tiles are read from SD (`.nav` inside `NPK2` packs) into a PSRAM LRU cache.
3. Features are decoded (delta + zigzag + varint coordinates) into priority layers.
4. Layers are rasterized (scanline polygon fill, thick lines, labels with collision).
5. The sprite is composited to the screen, optionally rotated or 3D-projected.

## Data formats

The on-SD binary formats (NAV tiles, NPK2 packs, ROUTE graph) are shared with the **Tile-Generator** tool — see [SD Card Structure](Tech-SD-Card-Structure) and [Map Generation](Tech-Map-Generation).
