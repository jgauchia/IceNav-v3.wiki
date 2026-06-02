# SD Card Structure

IceNav reads all map and route data from a microSD card. There are three independent data sets: **rendered tiles**, **vector maps**, and **routing graphs**.

## Rendered map tiles (PNG)

Pre-rendered 256×256 PNG tiles, e.g. generated with [Maperitive](http://maperitive.net/) (`generate-tiles minzoom=6 maxzoom=17`). Copy the resulting `Tiles` folder content into a `MAP` directory:

```
📁 MAP
   └── 📁 <zoom>            (number)
          └── 📁 <tile X>   (number)
                 └── 🗺️ <tile Y>.png
```

<p align="center"><img src="images/maperitive_zone_selection.jpg" width="400"></p>

## Vector maps (NAV / NPK2)

Proprietary vector tiles produced by the **nav_generator** tool ([jgauchia/Tile-Generator](https://github.com/jgauchia/Tile-Generator)). One packed container per zoom level:

```
📁 NAVMAP
   └── 🗺️ Z<zoom>.nav        (NPK2 pack: header + Hilbert index + tile data)
```

Vector maps are smaller and render with styling/labels on the device, and support the 3D view. See [Map Generation](Tech-Map-Generation).

## Routing graphs (A\*)

Routing graphs produced by the **route_generator** tool, one per profile:

```
📁 ROUTE
   ├── 📁 CAR
   │      └── 🔀 ROUTE.bin
   ├── 📁 BIKE
   │      └── 🔀 ROUTE.bin
   └── 📁 WALK
          └── 🔀 ROUTE.bin
```

The active profile is chosen in [Settings → Device](User-Settings); see [Tracks & Routes](User-Tracks-and-Routes).

## Other folders

- **GPX tracks** — `.gpx` files used by [Tracks & Routes](User-Tracks-and-Routes).
- Waypoints are stored on the SD card as well.

## Mass-copying tiles

Rendered maps can contain **millions of small files**. The repo includes an optimized `rsync`-based script (`tools/mass_copy/rsync_copy.sh`) to copy them to the SD far faster than a normal file copy, with progress, resume and integrity checks. See the tool's README in the repository.
