# Satellites & Sensors

IceNav can show detailed GNSS information and the state of the onboard sensors.

## Satellite info

The satellite screen shows the constellation currently in view: a sky plot (azimuth/elevation) and signal strength (SNR) bars per satellite, along with fix quality values (DOP).

<p align="center"><img src="images/satelliteinfo.png" width="300"></p>

- **Sky radar** — position of each satellite by azimuth and elevation.
- **SNR bars** — signal-to-noise ratio of each tracked satellite.
- **DOP** — HDOP / PDOP / VDOP dilution-of-precision values; lower is better.

> GSV satellite data may be reported at ~1 Hz while position (GGA/RMC) updates faster, so the constellation view refreshes about once per second.

## Compass

If a magnetometer is present, the compass screen shows the current heading. Accuracy depends on calibration — see [Calibration](User-Calibration).

<p align="center"><img src="images/compass.png" width="300"></p>

## Sensor info

The sensor info screen reports readings from the optional onboard sensors:

<p align="center"><img src="images/sensorinfo.png" width="300"></p>

- **Barometric** (e.g. BME280) — temperature, pressure, humidity, barometric altitude.
- **IMU** (e.g. accelerometer/gyro) — motion data used for features such as auto-pause/orientation.
- **Battery** — voltage and charge level.

> Available sensors depend on the board and what is populated — see [Supported Boards](Tech-Supported-Boards). A temperature **offset** can be set via the [CLI](Tech-CLI) (`tempOffs`).

## NMEA debug

For diagnostics, a **NMEA debug** tile can display the raw sentences coming from the GPS module. Enable it in [Settings → Device](User-Settings) (or the `nmeaDbgTile` preference).

<p align="center"><img src="images/nmeadebug.png" width="300"></p>
