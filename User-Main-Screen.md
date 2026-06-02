# Main Screen

The main screen is the navigation view: a map centered on your position, surrounded by status indicators and a notification bar.

<p align="center"><img src="images/navscreen.png" width="300"></p>

## Map area

The central area shows the map. Depending on your configuration it can be:

- **Rendered map** — pre-rendered PNG tiles.
- **Vector map** — proprietary `.nav` tiles drawn on the device, with optional **3D view**.

<p align="center">
<img src="images/rendermap.png" width="240">
<img src="images/vectormap.png" width="240">
</p>

A position arrow marks your current location and heading. See [Navigation & Map](User-Navigation-and-Map) for panning, zoom and 3D mode.

## On-map indicators

Several optional overlays can be shown on top of the map (toggled in [Settings → Map](User-Settings)):

- **Speed** — current speed indicator.
- **Map scale** — distance scale of the current zoom level.
- **Compass** — heading indicator; the map can optionally rotate with it.
- **Climb analyzer** — elevation profile shown while following a track.

<p align="center"><img src="images/mapnav.png" width="300"></p>

## Notification bar

The top bar shows system status: GPS fix, number of satellites, battery level, WiFi state, time, and temperature (if a barometric sensor is present).

## Toolbar

On-screen buttons provide quick access to zoom, the [Settings](User-Settings) menu and other actions. Layout and available buttons may vary slightly per board/screen size.
