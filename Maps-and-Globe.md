# Maps & Globe

Log4YM includes two map visualizations: a 2D interactive map powered by Leaflet and a 3D globe powered by Three.js/WebGL.

## 2D Map (Leaflet)

### Tile Layers

Switch between map styles in **Settings > Map**:

| Layer | Description |
|-------|-------------|
| **Dark** (default) | Dark-themed map tiles ideal for low-light shack environments |
| **OSM** | Standard OpenStreetMap tiles |
| **Satellite** | Satellite/aerial imagery |
| **Terrain** | Topographic terrain map |

### Markers

| Marker | Color | Description |
|--------|-------|-------------|
| **Station** | Cyan glow | Your station position (from Settings > Station) |
| **Target** | Orange | Focused callsign location (from QRZ lookup) |
| **POTA Spots** | Green triangle | Active Parks on the Air activations |
| **DX Cluster Spots** | Various | DX spots plotted on map (toggleable) |

### Day/Night Overlay

Toggle the day/night overlay to visualize the solar terminator line on the map:

- **Dark fill** shows the night side of Earth
- **Dashed orange line** marks the terminator (sunrise/sunset boundary)
- Updates based on current UTC time
- Configurable opacity in Settings

### Gray Line Overlay

The gray line (twilight zone) overlay shows enhanced propagation zones:

| Zone | Color | Description |
|------|-------|-------------|
| **Enhanced DX** | Highlighted band | The prime gray line propagation zone (0 to +/-5 degrees solar altitude) |
| **Civil Twilight** | Light | Sun 0 to -6 degrees below horizon |
| **Nautical Twilight** | Medium | Sun -6 to -12 degrees below horizon |
| **Astronomical Twilight** | Dark | Sun -12 to -18 degrees below horizon |

Both overlays handle world wrapping seamlessly (rendered at -360, 0, and +360 longitude).

### Sun and Moon Markers

Optional markers show the current sub-solar and sub-lunar points on the map. Toggle these in Settings.

### Rotator Azimuth Line

When a rotator is connected, a radial line extends from your station position showing the current antenna beam heading. This updates in real-time as the rotator moves.

### DX Cluster Map Overlay

Toggle the DX cluster overlay to see spots as markers on the map. Hover over markers for spot details (callsign, frequency, mode, time).

### POTA Spots

When the POTA panel has spots, they can optionally appear on the map as green triangle markers with park reference information on hover.

## 3D Globe (Three.js/WebGL)

The 3D Globe provides a stunning visualization of your station and contacts:

### Features

- **Station Marker** - Your position on the globe
- **Target Marker** - Focused callsign location with great circle path
- **Great Circle Animation** - Animated arc showing the signal path between your station and the target
- **Dynamic Camera** - Camera animates based on the distance to the target station:
  - < 500 km: 2-second transition
  - 500-5000 km: Progressive transition
  - > 5000 km: 5-second transition
- **Rotator Integration** - Camera angle can follow rotator azimuth
- **Fullscreen Mode** - Double-click or use the fullscreen button to expand

### Requirements

The 3D Globe requires WebGL support in your browser. If WebGL is unavailable, a fallback message is displayed.

> **Note**: For remote access (non-localhost), WebGL requires a secure context (HTTPS). Use `VITE_HTTPS=true npm run dev` during development, or access via localhost.

## Map Settings

Configure map options in **Settings > Map**:

| Setting | Description |
|---------|-------------|
| Tile Layer | Map style (Dark, OSM, Satellite, Terrain) |
| Day/Night Overlay | Show/hide the day/night terminator |
| Day/Night Opacity | Transparency of the night overlay |
| Gray Line Overlay | Show/hide the gray line zones |
| Gray Line Opacity | Transparency of the gray line |
| Show Sun Marker | Sub-solar point on map |
| Show Moon Marker | Sub-lunar point on map |
