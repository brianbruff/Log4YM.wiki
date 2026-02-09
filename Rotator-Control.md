# Rotator Control

Log4YM connects to your antenna rotator through the **Hamlib rotctld** protocol, giving you real-time azimuth display, preset buttons, and map integration.

---

## What You Need

A rotator controller running **rotctld** (part of [Hamlib](https://hamlib.github.io/)), or a controller that natively speaks the rotctld protocol.

Start rotctld on the machine connected to your rotator:

```
rotctld -m <model_number> -r /dev/ttyUSB0 -T 0.0.0.0 -t 4533
```

Replace `<model_number>` with your rotator's Hamlib model (e.g., 601 for Yaesu GS-232A).

---

## Setup

Go to **Settings > Rotator** and configure:

| Setting | Default | Description |
|---------|---------|-------------|
| **Enabled** | Off | Turn on rotator integration |
| **IP Address** | `127.0.0.1` | Where rotctld is running |
| **Port** | `4533` | rotctld port |
| **Polling Interval** | 500ms | How often to read the position |

### Direction Presets

Log4YM comes with default presets for N (0), E (90), S (180), and W (270). You can customize these to add your favorite beam headings — for example, "JA" at 30 degrees or "VK" at 70 degrees.

---

## Using the Rotator

The **Rotator** panel shows:

- **Current azimuth** with a compass indicator
- **Movement status** — whether the rotator is turning
- **Preset buttons** — one click to rotate to a saved heading
- **Manual entry** — type a specific azimuth (0-360) and press Go
- **Stop button** — halts rotation immediately

### Automatic Bearing

When you focus on a callsign, Log4YM calculates the bearing from your station. You can command the rotator to that bearing with one click from the QRZ Profile panel.

---

## Map Integration

When connected, a **bearing line** appears on the 2D Map extending from your station at the current antenna heading. It updates in real time as the rotator moves.

On the 3D Globe, the rotator azimuth influences the camera angle, giving you a visual sense of where your antenna is pointed.
