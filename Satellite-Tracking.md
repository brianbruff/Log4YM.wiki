# Satellite Tracking

Log4YM can display **real-time positions and orbital tracks** of amateur radio satellites on the 2D Map.

![Satellite Tracking on Map](images/satellite-tracking.png)

---

## Enabling Satellite Tracking

Click the **satellite icon** on the right side of the 2D Map to toggle the satellite overlay on or off. The button toggles between "Show Satellites" and "Hide Satellites".

---

## What You'll See

When enabled, the map displays:

- **Satellite markers** — Purple/magenta diamond icons showing each satellite's current position
- **Orbital tracks** — Polylines showing the projected orbit path for the next 90 minutes
- **Footprint circles** — Dashed circles showing the satellite's coverage area (radio horizon)
- **Real-time updates** — Positions refresh every 5 seconds

---

## Supported Satellites

Log4YM tracks popular amateur radio satellites including:

| Satellite | NORAD ID | Description |
|-----------|----------|-------------|
| **ISS** | 25544 | International Space Station — FM voice repeater |
| **AO-91** | — | AMSAT Fox-1B — FM repeater |
| **AO-92** | — | AMSAT Fox-1D — FM repeater |
| **SO-50** | — | SaudiSat — FM repeater |
| **RS-44** | — | Russian amateur satellite |
| **PO-101** | — | Diwata-2 — FM repeater |
| **IO-117** | — | GreenCube — digipeater |
| **TEVEL 1-8** | — | Israeli communication satellites |

---

## How It Works

- Satellite positions are calculated using **SGP4 propagation** from Two-Line Element (TLE) data
- TLE data is fetched from **Celestrak** and cached for 6 hours
- **Look angles** (azimuth, elevation, range) are calculated relative to your station location
- **Eclipse detection** shows when a satellite is in Earth's shadow

---

## Tips

- Set your station coordinates accurately in **Settings > Station** for correct look angles
- Satellite tracking works best when zoomed out to see orbital tracks across the map
- The overlay can be combined with other map layers (day/night, DX cluster spots, POTA markers)
