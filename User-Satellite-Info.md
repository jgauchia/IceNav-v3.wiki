# Satellite Info

The satellite screen shows the constellation currently in view: a sky plot (azimuth/elevation) and signal strength (SNR) bars per satellite, along with fix quality values (DOP).

<p align="center"><img src="images/satelliteinfo.png" width="300"></p>

- **Sky radar** — position of each satellite by azimuth and elevation.
- **SNR bars** — signal-to-noise ratio of each tracked satellite.
- **DOP** — HDOP / PDOP / VDOP dilution-of-precision values; lower is better.

> GSV satellite data may be reported at ~1 Hz while position (GGA/RMC) updates faster, so the constellation view refreshes about once per second.
