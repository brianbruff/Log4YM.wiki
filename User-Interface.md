# User Interface

Log4YM uses a **flexible, panel-based layout** powered by FlexLayout-React. Every panel (called a "plugin") can be dragged, resized, stacked as tabs, or removed to create your ideal operating environment.

## Panel System

### Adding Panels

Click the **+** button on any tabset (group of tabs) to add a new panel. You'll see a list of all available plugins.

### Rearranging Panels

- **Drag a tab** to move it to a different tabset or create a new split
- **Drop between panels** to create horizontal or vertical splits
- **Drop on a tabset** to add as a new tab
- **Double-click a tab** to maximize/restore a panel

### Saving Layouts

Your panel layout is automatically saved to MongoDB and persists across sessions. You can save multiple named layouts and switch between them.

## Available Panels (Plugins)

Log4YM comes with 18+ built-in panels:

### Core Logging

| Panel | Description |
|-------|-------------|
| **Log Entry** | QSO logging form with auto-population from radio, QRZ lookups, and cluster spots |
| **Log History** | Scrollable QSO table with filtering by band, mode, and date |

### Maps & Visualization

| Panel | Description |
|-------|-------------|
| **2D Map** | Interactive Leaflet map with station position, target markers, day/night overlay, and DX spots |
| **3D Globe** | Three.js WebGL globe with great circle paths and rotator integration |

### DX & Spotting

| Panel | Description |
|-------|-------------|
| **DX Cluster** | Real-time DX spot feed with band/mode filtering and AG-Grid table |
| **DXpeditions** | Active and upcoming DXpedition tracker |
| **POTA** | Parks on the Air active spot listings |

### Equipment Control

| Panel | Description |
|-------|-------------|
| **Rig Control** | Radio discovery, connection, and monitoring (FlexRadio/TCI/Hamlib) |
| **Rotator** | Rotator azimuth display and control with preset buttons |
| **Antenna Genius** | 4O3A Antenna Genius device monitoring and antenna selection |
| **PGXL Amplifier** | Expert PGXL amplifier meters, mode control, and status |
| **SmartUnlink** | FlexRadio multi-radio management |

### Information

| Panel | Description |
|-------|-------------|
| **QRZ Profile** | Callsign details with photo, country flag, grid, bearing, and distance |
| **Solar Panel** | Space weather indices (SFI, K-index, SSN) with color-coded alerts |
| **Contests** | Upcoming and live contest listings |
| **Analog Clock** | UTC/local time analog clock display |

### Advanced

| Panel | Description |
|-------|-------------|
| **AI Chat** | AI-powered talk points and conversation assistant |

## Header Bar

The header bar is always visible at the top and displays:

- **UTC Time** - Always in 24-hour format
- **Local Time** - Clickable to toggle 12h/24h display
- **Space Weather** - SFI, K-index, and SSN indices (updated every 15 minutes)
- **Weather** (optional) - Local temperature and wind from Open-Meteo API

The header size can be scaled from 0.75x to 1.5x in Settings.

## Status Bar

The bottom status bar shows:
- SignalR connection state (Connected / Reconnecting / Disconnected)
- Current radio frequency and mode (when connected)

## Themes

Log4YM supports three theme modes accessible from Settings > Appearance:

- **Dark** (default) - Dark background with glass-morphism panels and amber accents
- **Light** - Light background with clean panels and purple accents
- **System** - Follows your OS dark/light mode preference

The dark theme includes a subtle CRT scanline effect for a retro ham radio aesthetic.

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Cmd/Ctrl + ,` | Open Settings |
| Standard browser shortcuts | Cut, Copy, Paste, Undo, Redo |
| `F11` | Toggle fullscreen |
