# CLI

IceNav has a basic command-line interface accessible over **Serial** and, optionally, over **Telnet** (port 11000) if enabled. Type `help` to list commands.

<p align="center"><img src="images/cli.png" width="400"></p>

## Commands

| Command | Description |
|---------|-------------|
| `clear` | Clear the shell |
| `info` | Device information |
| `klist` | List user preferences (`all` shows every key) |
| `kset` | Set a user preference |
| `nmcli` | Network manager CLI (`nmcli help` for more) |
| `outnmea` | Toggle raw GPS NMEA output (Ctrl+C to stop) |
| `poweroff` | Enter ESP32 deep sleep |
| `reboot` | Reboot the ESP32 |
| `scshot` | Screenshot to SD or send to PC |
| `webfile` | Enable/disable the web file server |
| `wipe` | Wipe preferences to factory defaults |

## User preferences (`klist` / `kset`)

`klist` shows every user-configurable key, whether it's default or custom, and its value. `kset <KEY> <value>` changes one. This is the fastest way to configure the device without GUI screens.

| Key | Description |
|-----|-------------|
| `defZoom` | Default zoom level |
| `vectMap` | Use vector map (`true`) vs rendered tiles (`false`) |
| `mapSpeed` | Show speed meter on map |
| `mapScale` | Show scale meter on map |
| `mapComp` | Show compass on map |
| `mapCompRot` | Rotate map with compass |
| `showClimb` | Show climb analyzer when following a track |
| `map3D` | Pseudo-3D view when navigating |
| `simNav` | Navigation simulation mode |
| `gpsTX` / `gpsRX` | GPS UART pins |
| `defLAT` / `defLON` | Default position |
| `defBright` | Default screen brightness (0–255) |
| `VmaxBatt` / `VminBatt` | Battery max/min voltage |
| `tempOffs` | Temperature offset (±) |
| `defTZ` | Timezone identifier (e.g. `Europe/Madrid`) |
| `defDecAng` | Magnetic declination angle |
| `kalmanFil` | Enable compass Kalman filter |
| `kalmanQ` / `kalmanR` | Kalman filter process / measurement noise |
| `routeSpeed` | A\* max speed: 130=car, 25=bike, 5=walk (selects ROUTE.bin) |
| `nmeaDbgTile` | Show the NMEA debug tile |

### Example

```bash
klist
kset defZoom 17
kset vectMap true
kset defTZ Europe/Madrid
```

## WiFi setup

Use `nmcli` to manage WiFi connections (needed for the [Web File Server](Tech-Web-File-Server) and time sync). Type `nmcli help` for the available subcommands.
