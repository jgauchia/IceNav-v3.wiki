<p align="center"><img src="images/icenav_logo.png" width="250"></p>

# IceNav — Wiki

**IceNav** is an open-source GPS navigator for **ESP32-S3** based boards, featuring a touchscreen, maps (rendered PNG tiles or proprietary vector tiles), waypoint and calculated-route (A\*) navigation, compass, sensors and GPX track logging.

This wiki is organized into two sections:

- **User Guide** — how to use the device: screens, navigation, settings, calibration. No technical background required.
- **Technical / Structure Documentation** — how the project is built: architecture, SD card formats, building, CLI and map generation. For developers and advanced users.

---

## 🧭 User Guide

| Page | Contents |
|------|----------|
| [Getting Started](User-Getting-Started) | Power-on, satellite search, first run |
| [Main Screen](User-Main-Screen) | Compass, widgets, swipe navigation |
| [Map](User-Map) | Map view, pan, zoom, 3D mode, follow GPS |
| [Waypoint Navigation](User-Waypoint-Navigation) | Navigate to a loaded waypoint |
| [Satellite Info](User-Satellite-Info) | Sky plot, SNR bars, DOP values |
| [NMEA Debug](User-NMEA-Debug) | Raw NMEA sentences from the GPS module |
| [Navigation & Map](User-Navigation-and-Map) | Pan, zoom, 3D mode, follow GPS |
| [Waypoints](User-Waypoints) | Create, list, edit and navigate to waypoints |
| [Tracks & Routes](User-Tracks-and-Routes) | Load GPX, route navigation, climb analyzer |
| [Settings](User-Settings) | Settings menu: map, device, sensors |
| [Calibration](User-Calibration) | Touchscreen and compass calibration |
| [Satellites & Sensors](User-Satellites-and-Sensors) | Satellite info, sensors (compass, IMU, BME) |

## 🛠️ Technical Documentation

| Page | Contents |
|------|----------|
| [Project Architecture](Tech-Architecture) | Folder structure, FreeRTOS tasks, modules |
| [Supported Boards](Tech-Supported-Boards) | Compatible hardware and feature matrix |
| [SD Card Structure](Tech-SD-Card-Structure) | Folders and map/route formats on the SD card |
| [Build & Install](Tech-Build-and-Install) | PlatformIO, environments, flashing firmware |
| [CLI](Tech-CLI) | Serial/Telnet commands and user preferences |
| [Web File Server](Tech-Web-File-Server) | Upload/manage files over WiFi |
| [Map Generation](Tech-Map-Generation) | Build tiles and routing graphs with Tile-Generator |

---

> **Note**: the screenshots in this wiki come from the project itself. Some features depend on the board and installed sensors (compass, IMU, barometer) — see [Supported Boards](Tech-Supported-Boards).
