# Getting Started

## Download & Install

Grab the latest release from the [Releases page](https://github.com/brianbruff/Log4YM/releases/latest):

| Platform | File | Notes |
|----------|------|-------|
| **Windows** | `.exe` installer | 64-bit |
| **macOS** | `.dmg` disk image | Apple Silicon (M1/M2/M3/M4) and Intel builds available |
| **Linux** | `.AppImage` or `.deb` | Ubuntu, Debian, and others |

The desktop app bundles the backend server — it starts automatically when you launch Log4YM.

> **Docker:** You can also run Log4YM with Docker. See [Building from Source](Building-from-Source) for details.

---

## macOS Installation

macOS builds are not signed with an Apple Developer certificate. Remove the quarantine attribute before running:

```bash
xattr -cr /Applications/Log4YM.app
```

If you still get a security warning, go to **System Preferences > Security & Privacy** and click **Open Anyway**.

---

## First Launch

### 1. Choose Your Database

Log4YM supports two storage options:

| Option | Best For | Description |
|--------|----------|-------------|
| **Local (LiteDB)** | Single-machine use | Zero setup — data stored in a local file |
| **Cloud (MongoDB)** | Multi-device sync | Sync logs, settings, and layouts across all your machines |

You can switch between providers at any time in **Settings > Database**.

![Database Settings](images/settings-database.png)

**Using MongoDB Atlas (free cloud tier):**

1. Go to [mongodb.com/atlas](https://www.mongodb.com/atlas) and create a free account
2. Create a free **M0** cluster
3. Set up a database user and whitelist your IP (or `0.0.0.0/0` for anywhere)
4. Copy the connection string into Log4YM
5. Click **Test Connection**, then **Save & Reconnect**

See [Database Setup](Database) for detailed instructions.

### 2. Set Up Your Station

![Settings — Station](images/settings.png)

Fill in your station details in **Settings > Station**:

- **Callsign** — Your amateur radio callsign (required)
- **Operator Name** — Your name
- **Grid Square** — Maidenhead locator (4 or 6 characters). Coordinates are calculated automatically.
- **City** and **Country** — Your location

---

## Next Steps

Once setup is complete, you'll see the main interface:

![Main Interface](images/main-interface.png)

1. **Explore the interface** — Panels can be dragged, resized, and rearranged. See [The Interface](User-Interface).
2. **Connect a DX Cluster** — Start receiving live spots. See [DX Cluster](DX-Cluster).
3. **Log your first QSO** — Type a callsign in the Log Entry panel. See [Logging QSOs](QSO-Logging).
4. **Connect your radio** — Set up CAT control for automatic frequency tracking. See [Radio Control](Radio-Control).
