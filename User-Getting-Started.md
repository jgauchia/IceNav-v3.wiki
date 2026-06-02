# Getting Started

This page covers the first power-on and how IceNav acquires a GPS fix.

## Powering on

When the device boots, the splash screen is shown while the firmware initializes the display, SD card, GPS and sensors.

<p align="center"><img src="images/splash.png" width="300"></p>

## Searching for satellites

If no valid GPS fix is available yet, IceNav shows the **satellite search** screen. This is normal on a cold start (first fix can take from a few seconds up to a couple of minutes depending on sky visibility).

<p align="center"><img src="images/searchsat.jpg" width="300"></p>

While waiting for a GPS fix, you can use the icons in the bottom-right corner: tap ![Settings](images/icon_settings.png) to open the settings menu, or ![Skip](images/icon_skip.png) to go directly to satellite info screen without waiting for a fix.

Tips for a faster first fix:

- Use the device **outdoors** with a clear view of the sky.
- Stay still until the first fix is obtained.
- A backup of the last known time is restored from the RTC, which can speed up subsequent fixes.

Once a fix is acquired, the device automatically switches to the [Main Screen](User-Main-Screen).

## What you need

- A compatible **ESP32-S3 board** with touchscreen — see [Supported Boards](Tech-Supported-Boards).
- A **microSD card** containing the map data — see [SD Card Structure](Tech-SD-Card-Structure).
- A **GPS module** connected over UART (some boards integrate it).

## First-time configuration

Most options can be configured from the on-screen [Settings](User-Settings) menu. Advanced defaults (default position, battery thresholds, timezone, GPS pins, etc.) can also be set through the [CLI](Tech-CLI), which is handy for a one-time setup without navigating menus.
