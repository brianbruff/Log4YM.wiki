# Rotator Control

Log4YM integrates with antenna rotators via the **Hamlib rotctld** protocol, providing azimuth display, preset buttons, and map visualization.

## Prerequisites

You need one of:
- **rotctld** running on a machine connected to your rotator controller
- A rotator controller that speaks the Hamlib rotctld protocol natively

## Setup

### 1. Configure rotctld

Start rotctld on the machine connected to your rotator:

```bash
rotctld -m <model_number> -r /dev/ttyUSB0 -T 0.0.0.0 -t 4533
```

Replace `<model_number>` with your rotator's Hamlib model number (e.g., 601 for Yaesu GS-232A).

### 2. Configure Log4YM

Go to **Settings > Rotator** and configure:

| Setting | Description | Default |
|---------|-------------|---------|
| **Enabled** | Enable rotator integration | Off |
| **IP Address** | rotctld host | `127.0.0.1` |
| **Port** | rotctld port | `4533` |
| **Polling Interval** | How often to read position (ms) | `500` |

### 3. Presets

Default preset buttons are provided:

| Preset | Azimuth |
|--------|---------|
| **N** | 0 deg |
| **E** | 90 deg |
| **S** | 180 deg |
| **W** | 270 deg |

You can customize these in Settings to add your own favorite beam headings (e.g., "JA" = 30 deg, "VK" = 70 deg).

## Rotator Panel

The **Rotator** panel displays:

- **Current Azimuth** - Real-time direction reading with compass indicator
- **Target Azimuth** - Where the rotator is heading (when moving)
- **Movement Status** - Whether the rotator is currently moving
- **Preset Buttons** - Quick-access direction buttons
- **Manual Entry** - Type a specific azimuth and command the rotator

### Controls

- Click a **preset button** to rotate to that heading
- Enter a **specific azimuth** (0-360) and press Go
- Click **Stop** to halt rotation immediately

## Map Integration

When the rotator is connected, a **radial line** is drawn on the 2D Map from your station position at the current beam heading. This provides a visual representation of where your antenna is pointing.

The line updates in real-time as the rotator moves.

## Automatic Bearing

When you focus on a callsign (via QRZ lookup or DX cluster spot), the bearing to the target station is calculated and displayed. You can then command the rotator to that bearing with one click from the QRZ Profile panel.

## 3D Globe Integration

On the 3D Globe, the rotator azimuth influences the camera position, giving you a visual perspective of where your antenna is pointed in 3D space.
