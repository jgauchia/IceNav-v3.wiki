# Build & Install

IceNav is built with **PlatformIO**. Install [PlatformIO](http://platformio.org/) (CLI or the VS Code extension) and [git](http://git-scm.com/) first.

## Clone

```bash
git clone https://github.com/jgauchia/IceNav-v3.git
cd IceNav-v3
```

## Build & upload

For the **ICENAV** board (default environment):

```bash
pio run --target upload
```

For any other board, select its environment (see [Supported Boards](Tech-Supported-Boards)):

```bash
pio run -e <environment> --target upload
# e.g. pio run -e MAKERF_ESP32S3 --target upload
```

## Upload assets (SPIFFS)

Icons, fonts and other assets live in a SPIFFS partition. After flashing the firmware, upload them once:

```bash
pio run --target uploadfs
```

## Default coordinates (optional)

Useful for indoor testing. Two ways:

**Via CLI** (after flashing):

```bash
klist
kset defLAT 52.5200
kset defLON 13.4049
```

**Via environment variables** (before building):

```bash
export ICENAV3_LAT=52.5200
export ICENAV3_LON=13.4049
pio run --target upload
```

## Firmware upgrade from SD card

The firmware can also be updated from the SD card via the on-device [Settings → Device → Firmware Upgrade](User-Settings). See the project PR for detailed instructions.

<p align="center"><img src="images/options.png" width="300"></p>

## Build flags reference

Display, touch, sensors, power saving, shared SPI and IMU axis orientation are all selected via build flags in `platformio.ini` (or the board JSON). See [Supported Boards](Tech-Supported-Boards) for the full list.
