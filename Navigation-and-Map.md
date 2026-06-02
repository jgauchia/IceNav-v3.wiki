This page covers how the map behaves while you move, the different view modes and the on-screen information shown during active navigation. For the static description of the map screen and its widgets, see [Map](Map).

<p align="center"><img src="images/mapnav.png" width="300"></p>

## Follow GPS vs. manual pan

By default the map **follows your GPS position**, keeping the view centred on you and rotating or panning as you move.

- **Pan** — drag on the touchscreen to move the map manually. The map flicks with inertia after releasing and bounces back at the edges.
- While panning, *follow GPS* is suspended so the map stays where you left it.
- **Re-centre** — when the toolbar is dismissed, the map recentres on your current position and resumes GPS tracking automatically.

## Zoom

Use the **+** / **−** buttons on the toolbar or a two-finger **pinch** gesture to change the zoom level. The scale bar reflects the current level. The starting zoom is set by *Default Zoom Level* in [Settings → Map](Settings).

## Map rotation

The map can be kept **north-up** or set to **rotate with your heading**, so "up" is always your direction of travel. The heading source is selectable:

| Mode | Source |
|------|--------|
| **Heading** | GPS course over ground. |
| **Compass** | Digital compass bearing (requires a magnetometer). |

Set the mode with *Map Rotation Mode* (Heading / Compass) in [Settings → Map](Settings).

## Navigation mode

Navigation information is overlaid on the map when a **GPX route** or a **waypoint** is loaded. The active route is drawn as a **blue line** over the map.

| Widget | Description |
|--------|-------------|
| ![Turn-by-turn](images/map_turn_by_turn.png) | **Turn-by-turn** — next manoeuvre icon and the distance to the next turn in metres. |
| ![3D toggle](images/map_toggle_3d.png) | **2D / 3D toggle** — switches the map between flat and pseudo-3D perspective view. Vector maps only. |

> See [Waypoints](Waypoints) and [Tracks & Routes](Tracks-and-Routes) for how to load targets and routes.

## 3D navigation view

With a vector map, IceNav can render a **pseudo-3D perspective** (tilted horizon) that places your position in the lower part of the screen for a driver's-eye view.

<p align="center"><img src="images/3dMap.png" width="300"></p>

- Toggle it live with the **2D / 3D button** on the right side of the map.
- Enable the mode by default with *3D Navigation Map View* in [Settings → Map](Settings).

> The 3D option and its button are only available with vector maps.

## Climb analyzer

When enabled, an overlay at the bottom of the map shows the upcoming climb: remaining distance, elevation gain, current grade, climb category and an elevation profile with your position marked. It activates automatically as you approach a climb along the loaded track.

<p align="center"><img src="images/map_climb.png" width="320"></p>

Enable it with *Climb Analyzer* in [Settings → Map](Settings).
