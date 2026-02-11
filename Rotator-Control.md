# Rotator Control

Log4YM connects to your antenna rotator through the **Hamlib rotctld** protocol, giving you real-time azimuth display, preset buttons, and map integration.

---

## What You Need

A rotator controller supported by [Hamlib](https://hamlib.github.io/). Log4YM can connect in two ways:

- **Network** — Connect to an existing **rotctld** daemon via TCP (default)
- **Serial** — Direct serial port connection to the rotator controller

---

## Setup

Go to **Settings > Rotator** to configure your rotator.

![Rotator Settings](images/rotator-settings.png)

### 1. Enable Rotator Control

Toggle **Enable Rotator Control** to turn on the integration.

### 2. Select Your Rotator Model

Choose your rotator from the dropdown list of **50+ Hamlib-supported models**, or click **Browse Models** to search by manufacturer or model name. Supported models include Yaesu GS-232A/B, SPID, M2 RC2800, Hy-Gain, Prosistel, and many more.

### 3. Choose Connection Type

| Type | Description |
|------|-------------|
| **Network** | Connect to an existing rotctld TCP server. Use this if rotctld runs on the same or a remote machine. |
| **Serial** | Direct serial port connection. Log4YM manages the rotator directly without needing a separate rotctld daemon. |

### 4. Configure Connection

| Setting | Default | Description |
|---------|---------|-------------|
| **IP Address** | `127.0.0.1` | Where rotctld is running (Network mode) |
| **Port** | `4533` | rotctld port |
| **Polling Interval** | 500ms | How often to read the position (100-5000ms) |
| **Rotator ID** | `default` | Identifier for this rotator (useful with multiple rotators) |

Click **Test Connection** to verify connectivity before saving.

### Setup Help

Click the **"Need help setting up rotctld?"** banner at the top of the Rotator settings for platform-specific installation instructions (Windows, Linux, macOS).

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
