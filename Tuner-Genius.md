# Tuner Genius

Log4YM provides real-time monitoring and control for the **Tuner Genius XL** automatic antenna tuner.

> Feature implemented by [@EI6JGB](https://github.com/EI6JGB) — see [issue #133](https://github.com/brianbruff/Log4YM/issues/133) and [PR #144](https://github.com/brianbruff/Log4YM/pull/144).

---

## Setup

The Tuner Genius XL is **automatically discovered** on your local network via UDP port **9010**. No manual IP configuration is required — just open the **Tuner Genius** panel and the device appears when it is powered on and reachable.

---

## The Panel

Tuner Genius widget in Log4YM 
<img width="982" height="264" alt="image" src="https://github.com/user-attachments/assets/d3f822d2-3189-4dd0-9e61-c88f758775aa" />


### Header

| Element | Description |
|---------|-------------|
| **Model** | Displays the device model (e.g. `TGXL`) |
| **Connected / Disconnected** | Live connection status badge |

### Device Info Bar

Shows the device name, firmware version, and IP address — e.g. `Tuner Genius XL | v1.1.20 | 10.3.4.66`.

---

## Controls

All three controls are displayed on a single compact row:

![Tuner Genius controls close-up](https://raw.githubusercontent.com/brianbruff/Log4YM/feature/tuner-genius-widget/docs/screenshots/tuner-genius-panel-close.png)

| Button | Active State | Description |
|--------|-------------|-------------|
| **Operate** | Green | Switches the tuner to active operating mode |
| **Standby** | Grey | Puts the tuner in standby |
| **Tuner Inline** | Amber | Tuner is in the signal path; click to bypass |
| **Bypassed** | Amber | Tuner is bypassed; click to put tuner inline |
| **Auto Tune** | Blue | Triggers an automatic tuning cycle; disabled in Standby |

While tuning is in progress the **Auto Tune** button shows a spinning indicator and the label changes to **Tuning...**.

---

## Meters

Fwd PWR, SWR and Matching Network are all shown on a single row for a compact display.

| Meter | Description |
|-------|-------------|
| **Fwd PWR** | Forward (transmitted) power in Watts |
| **SWR** | Standing Wave Ratio — colour-coded green ≤1.5, amber ≤2.0, red >2.0 |
| **Match** | C1, L, C2 bar gauges showing the current matching network position (0–255) |

---

## Radio Inputs

The panel shows the active radio input below the meters:

- **Radio A / Radio B** — frequency in MHz and current band
- In **SO2R** mode, both ports are shown with a selectable active indicator

---

## SO2R Support

When a second radio port (Port B) is detected, the panel switches to SO2R mode showing both **Radio A** and **Radio B** inputs. Click the selector dot next to a radio label to make it the active input.
