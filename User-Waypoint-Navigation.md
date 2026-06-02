# Waypoint Navigation

The waypoint navigation screen is shown as a swipe tile when a waypoint is loaded. It guides you toward the target with real-time distance and bearing updates.

<p align="center"><img src="images/navscreen.png" width="300"></p>

## Information displayed

- **Navigation to** — name of the active waypoint.
- **Lat / Lon** — coordinates of the target waypoint.
- **Distance** — straight-line distance to the waypoint, updated continuously from GPS data.
- **Bearing arrow** — a red arrow pointing toward the waypoint. It rotates as you move so it always indicates the correct direction to go.

## Arrival

When the distance reaches zero (or within arrival threshold), the bearing arrow is replaced by a checkered flag indicating you have reached the destination.

<p align="center"><img src="images/navscreen2.png" width="300"></p>

> This tile is only visible when a waypoint is loaded. Once navigation is stopped or the waypoint is cleared, the tile is hidden.
