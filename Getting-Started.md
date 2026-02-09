# Getting Started

## What You Need

- **MongoDB** (version 7 or newer) — Log4YM uses MongoDB to store your QSOs, settings, and layouts.
  [Download MongoDB Community Edition](https://www.mongodb.com/try/download/community) or use a free [MongoDB Atlas](https://www.mongodb.com/atlas) cloud instance.

That's it! The desktop app includes everything else.

---

## Download & Install

Grab the latest release for your platform from the [Releases page](https://github.com/brianbruff/Log4YM/releases/latest):

| Platform | File | Notes |
|----------|------|-------|
| **Windows** | `.exe` installer | 64-bit (most PCs) or 32-bit available |
| **macOS** | `.dmg` disk image | Apple Silicon (M1/M2/M3/M4) |
| **Linux** | `.AppImage` or `.deb` | Ubuntu, Debian, and others |

The desktop app bundles the backend server — it starts automatically when you launch Log4YM.

> **Tip:** You can also run Log4YM with Docker for a fully containerized setup. See [Building from Source](Building-from-Source) for details.

---

## First Launch — Setup Wizard

When you open Log4YM for the first time, a setup wizard walks you through two steps:

### Step 1: Connect to MongoDB

Enter your MongoDB connection details:

- **Connection String** — `mongodb://localhost:27017` for a local install
- **Database Name** — `Log4YM` (the default)

Click **Test Connection** to verify everything works before continuing.

### Step 2: Set Up Your Station

![Settings — Station](images/settings.png)

Fill in your station details:

- **Callsign** — Your amateur radio callsign (required)
- **Operator Name** — Your name
- **Grid Square** — Your Maidenhead locator (4 or 6 characters). Latitude and longitude are calculated automatically.
- **City** and **Country** — Your location

---

## Next Steps

Once the setup wizard is complete, you'll see the main Log4YM interface:

![Main Interface](images/main-interface.png)

Here's what to do next:

1. **Explore the interface** — Panels can be dragged, resized, and rearranged. See [The Interface](User-Interface) to learn more.
2. **Connect a DX Cluster** — Start receiving live spots. See [DX Cluster](DX-Cluster).
3. **Log your first QSO** — Type a callsign in the Log Entry panel. See [Logging QSOs](QSO-Logging).
4. **Connect your radio** — Set up CAT control for automatic frequency and mode tracking. See [Radio Control](Radio-Control).

---

## Checking for Updates

Log4YM checks for updates silently on startup. When a new version is available, you'll see a notification with a link to download it. You can also check manually via **Help > Check for Updates**.
