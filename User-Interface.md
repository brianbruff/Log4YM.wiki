# The Interface

Log4YM uses a **drag-and-drop panel layout** — every panel can be moved, resized, stacked as tabs, or removed to create your ideal operating setup.

![Main Interface](images/main-interface.png)

---

## Working with Panels

### Adding a Panel

Click the **+** button on any tab bar to open the **Add Panel** dialog. Panels are organized into categories — Logging, Maps & Navigation, Radio & Equipment, and Information — making it easy to find what you need. Use the **search filter** at the top to quickly find a specific panel by name.

![Panel Picker](images/panel-picker.png)

Panels already in your layout are greyed out to prevent duplicates. Click any available panel to add it to the tabset.

### Moving Panels Around

- **Drag a tab** to reposition it — drop it on another tab bar to stack as a tab, or drop between panels to create a new split
- **Resize** by dragging the borders between panels
- **Maximize** a panel by clicking the expand icon in the top-right corner of any tab group
- **Close** a panel by clicking the X on its tab

### Saving Your Layout

Your layout is automatically saved and restored when you reopen Log4YM. You can also save multiple named layouts and switch between them.

---

## Available Panels

Log4YM comes with **18+ panels** you can add to your workspace:

### Logging
| Panel | What It Does |
|-------|-------------|
| **Log Entry** | The main logging form — enter callsigns, set band/mode, and log QSOs |
| **Log History** | Browse and search your entire QSO log with filtering and statistics |

### Maps
| Panel | What It Does |
|-------|-------------|
| **2D Map** | Interactive satellite map showing your station, target location, DX spots, and day/night overlay |
| **3D Globe** | A rotating 3D globe with great circle paths and compass rose |

### DX & Spotting
| Panel | What It Does |
|-------|-------------|
| **DX Cluster** | Live DX spot feed with band/mode filtering |
| **DXpeditions** | Active and upcoming DXpedition tracker |
| **POTA** | Parks on the Air active spots |

### Equipment
| Panel | What It Does |
|-------|-------------|
| **Rig Control** | Connect and monitor your radio (FlexRadio, TCI, or Hamlib) |
| **CW Keyer** | Send Morse code with macros and speed control ([details](CW-Keyer)) |
| **Rotator** | Antenna rotator display and control |
| **Antenna Genius** | 4O3A antenna switch monitoring and control |
| **PGXL Amplifier** | Expert PGXL amplifier meters and status |
| **SmartUnlink** | FlexRadio multi-radio management |
| **Panadapter** | N1MM+ spectrum and waterfall display with click-to-tune ([details](Panadapter)) |

### Information
| Panel | What It Does |
|-------|-------------|
| **QRZ Profile** | Station details, photo, flag, bearing, and distance for the focused callsign |
| **Solar** | Space weather indices (SFI, K-index, SSN) |
| **Contests** | Upcoming and currently active contests |
| **AI Chat** | AI-powered talk points and conversation assistant |
| **Analog Clock** | UTC/local analog clock display |

---

## Header Bar

![Header Bar](images/header-bar.png)

The header bar runs along the top and always shows:

- **Your callsign** and version number
- **UTC time** and date
- **Local time** — click to toggle between 12-hour and 24-hour display
- **Space weather** — SFI, K-index, and SSN (updated every 15 minutes, color-coded green/yellow/red)
- **Local weather** (optional) — temperature and wind speed from Open-Meteo

You can adjust the header size (0.75x to 1.5x) in **Settings > Header Bar**.

---

## Status Bar

The bottom bar shows:
- Your **callsign** and **grid square**
- **UTC time**
- **Settings** button (gear icon)
- **Connection status** — whether the app is connected to the backend server

---

## Themes

Log4YM supports three themes in **Settings > Appearance**:

- **Dark** (default) — Dark background with amber accents and a subtle CRT scanline effect
- **Light** — Clean light background with purple accents
- **System** — Follows your operating system's dark/light preference

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Cmd/Ctrl + ,` | Open Settings |
| `Escape` | Clear QSO form |
| `F11` | Toggle fullscreen |
