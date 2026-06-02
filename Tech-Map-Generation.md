# Map Generation

Vector maps and routing graphs for IceNav are produced by the **Tile-Generator** toolset: [jgauchia/Tile-Generator](https://github.com/jgauchia/Tile-Generator). It converts OpenStreetMap **PBF** extracts into the binary formats IceNav reads from the SD card.

> Rendered PNG tiles are produced differently (e.g. with Maperitive) — see [SD Card Structure](Tech-SD-Card-Structure).

## Outputs

| Tool | Output | Goes to SD as |
|------|--------|---------------|
| `nav_generator` | `Z<zoom>.nav` (NPK2 packs) | `NAVMAP/` |
| `route_generator` | `ROUTE.bin` per profile | `ROUTE/{CAR,BIKE,WALK}/` |

## Dependencies

The generator is a C++17 toolset built with CMake. On Ubuntu/Debian:

```bash
sudo apt-get install -y build-essential cmake \
    libosmium2-dev libgeos-dev libgdal-dev \
    libbz2-dev zlib1g-dev libexpat1-dev
```

- **Libosmium** — PBF parsing
- **GEOS** — geometry (clipping, simplification, unions)
- **GDAL/OGR** — shapefile support (ocean/water polygons)

## Build

```bash
cd Tile-Generator
mkdir -p build && cd build
cmake ..
make -j$(nproc)
```

## Generate vector maps

```bash
./nav_generator <input.pbf> <output_dir> <features.json> [--zoom min-max] [--water-shp <path>]
```

The pipeline runs in passes: scan relations (boundaries/water), extract features, integrate water polygons, then clip/simplify and pack tiles ordered by a **Hilbert curve** with **binary deduplication** of identical tiles.

## Generate routing graphs

```bash
./route_generator <input.pbf> <output_dir>
```

This produces `ROUTE/CAR/ROUTE.bin`, `ROUTE/BIKE/ROUTE.bin` and `ROUTE/WALK/ROUTE.bin`, each a cell-indexed road graph used by the on-device A\* router.

## Copy to SD

Place the outputs into the SD folder structure from [SD Card Structure](Tech-SD-Card-Structure). For huge rendered-tile sets, use the mass-copy script described there.

> The binary formats are shared between this tool and the firmware. Keep both in sync when the format changes (the project keeps a single format contract for this reason).
