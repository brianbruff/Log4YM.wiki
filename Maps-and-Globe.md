# Maps & Globe

Log4YM includes two map views: an interactive **2D Map** and a **3D Globe**. Both show your station location, target stations, and various overlays.

![2D Map with Day/Night Overlay](images/2d-map.png)

---

## 2D Map

The 2D Map is powered by Leaflet and provides a familiar flat-map view.

### What You'll See

- **Your station** — A glowing cyan dot at your grid square location
- **Target station** — An orange marker showing who you're focused on, with a line to your station
- **DX Cluster spots** — Toggle the cluster overlay to see spots as markers (click the map icon in the DX Cluster panel)
- **POTA park markers** — Green pine tree markers showing Parks on the Air activator locations, with coordinates automatically looked up from the POTA API
- **Satellite tracking** — Real-time positions and orbital tracks of amateur radio satellites ([details](Satellite-Tracking))
- **Rotator bearing** — A line showing your antenna direction (when a rotator is connected)
- **DX News ticker** — Scrolling headlines about DXpeditions and radio news at the bottom of the map

### Map Styles

Switch between map styles using the layers button on the map:

| Style | Best For |
|-------|----------|
| **Dark** | Low-light shack environments (default) |
| **Satellite** | Realistic aerial imagery |
| **OSM** | Standard OpenStreetMap detail |
| **Terrain** | Topographic features |

### Day/Night & Gray Line

Click the sun icon on the map to toggle propagation overlays:

- **Day/Night** — Shows the dark side of the Earth with a dashed terminator line
- **Gray Line** — Highlights the twilight zones where enhanced propagation occurs. The gray line is divided into civil, nautical, and astronomical twilight bands

Both overlays update in real time based on UTC.

### Satellite Tracking

Click the **satellite icon** on the map to toggle the satellite overlay. When enabled, you'll see real-time positions and orbital tracks of amateur radio satellites (ISS, AO-91, SO-50, and more). See [Satellite Tracking](Satellite-Tracking) for full details.

### POTA Park Markers

When POTA spots are loaded, activator locations are plotted as green pine tree markers on the map. Park coordinates are automatically enriched from the POTA API and cached for 24 hours.

---

## 3D Globe

The 3D Globe uses WebGL to render a rotating Earth with your contacts plotted in 3D.

### Features

- **Great circle paths** — Animated arcs show the signal path between your station and the target
- **Compass rose** — Shows your current azimuth and bearing
- **Smart camera** — The view automatically zooms and pans based on the distance to the target station
- **Rotator integration** — The camera angle can follow your antenna rotator heading
- **Fullscreen** — Click the expand icon or double-click to go fullscreen

### Requirements

The 3D Globe needs WebGL support in your browser. All modern browsers and the Electron desktop app support this.

> **Note:** If accessing Log4YM remotely (not on localhost), WebGL requires HTTPS. The desktop app handles this automatically.
