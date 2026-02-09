# PGXL Amplifier

Log4YM provides monitoring and control for the **Expert Electronics PGXL** solid-state amplifier.

---

## Setup

Like the Antenna Genius, the PGXL is **automatically discovered** on your network. Just open the **PGXL Amplifier** panel and the device appears.

---

## What the Panel Shows

### Live Meters

| Meter | What It Shows |
|-------|--------------|
| **Forward Power** | Output power (dBm / Watts) |
| **Return Loss** | Reflected power (dB) |
| **SWR** | Standing Wave Ratio |
| **Drive Power** | Input from the radio |
| **PA Current** | Power amplifier current draw |
| **Temperature** | Amplifier temperature |

### Status

- **Operating / Standby** mode
- **Transmitting** indicator
- **Current band**
- **Bias A / Bias B** settings

### Alerts

The panel highlights warning conditions:
- **High SWR** — Antenna mismatch
- **Over Temperature** — Amplifier overheating
- **Over Current** — PA current limit exceeded

---

## Controls

- **Operate** — Switch the amplifier to active mode
- **Standby** — Bypass the amplifier

---

## TCI Radio Pairing

If you're using an Expert Electronics radio (SunSDR, MB1), you can pair the PGXL with a TCI radio instance for coordinated band tracking. The pairing is saved between sessions.

For stations using both FlexRadio and PGXL, you can disable FlexRadio slice pairing to prevent conflicts.
