# Calibration

Two calibrations are available from the [Settings](User-Settings) menu: touchscreen and compass.

## Touchscreen calibration

If touch input feels offset or inaccurate, run **Touch Calibration**. Follow the on-screen targets (usually the corners) by tapping them as precisely as possible. The resulting calibration is stored and applied automatically on next boot.

<p align="center"><img src="images/touchcal.jpg" width="300"></p>

> Touch calibration only applies to resistive/SPI touch controllers. Capacitive panels (e.g. FT5x06, GT911) generally don't need it.

## Compass calibration

If your board has a magnetometer (compass), calibrate it to get an accurate heading. **Compass Calibration** guides you to rotate the device through all orientations so it can measure and compensate for hard/soft-iron offsets.

<p align="center"><img src="images/compasscal.jpg" width="300"></p>

Steps:

1. Start the calibration from Settings.
2. Slowly rotate the device in all directions (figure-8 motion works well) until enough samples are collected.
3. The computed offsets are saved automatically.

### Magnetic declination

For true-north accuracy you can set the **declination angle** for your region via the [CLI](Tech-CLI) preference `defDecAng`. A **Kalman filter** smooths the heading and can be tuned (`kalmanFil`, `kalmanQ`, `kalmanR`).

The calibrated heading is used by the compass indicator and, if enabled, to rotate the map — see [Navigation & Map](User-Navigation-and-Map#map-rotation).
