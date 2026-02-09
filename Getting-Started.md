# Getting Started

## Prerequisites

- **MongoDB** (v7+ recommended) - Used for storing QSOs, settings, and layouts
- **Node.js 20+** (only for building from source)
- **.NET 10 SDK** (only for building from source)

## Installation

### Desktop App (Recommended)

Download the latest release for your platform from the [GitHub Releases](https://github.com/brianbruff/Log4YM/releases/latest) page:

| Platform | Format | Notes |
|----------|--------|-------|
| **Windows x64** | NSIS Installer | Most Windows PCs |
| **Windows x86** | NSIS Installer | 32-bit Windows |
| **macOS ARM64** | DMG / ZIP | Apple Silicon (M1/M2/M3/M4) |
| **Linux x64** | AppImage / DEB | Ubuntu, Debian, and others |

The desktop app bundles the .NET backend server - it starts automatically when you launch Log4YM.

### Docker (Development/Server)

For running Log4YM as a server accessible from any browser:

```bash
git clone https://github.com/brianbruff/Log4YM.git
cd Log4YM
docker compose -f docker-compose.dev.yml up
```

This starts:
- **Nginx** reverse proxy on port 8080
- **.NET backend** with hot reload
- **Vite frontend** with HMR
- **MongoDB** on port 27017

Access the app at `http://localhost:8080`.

## Initial Setup

When you first launch Log4YM, a setup wizard guides you through the essential configuration.

### 1. MongoDB Connection

The setup wizard will ask for your MongoDB connection details:

- **Connection String**: `mongodb://localhost:27017` (default for local MongoDB)
- **Database Name**: `Log4YM` (default)

You can test the connection before proceeding. The wizard will verify connectivity and show available databases.

> **Tip**: If running MongoDB in Docker alongside Log4YM Desktop, use `mongodb://localhost:27017`. If using a remote MongoDB instance (e.g., MongoDB Atlas), paste your full connection string.

### 2. Station Settings

After database setup, configure your station:

| Setting | Description | Example |
|---------|-------------|---------|
| **Callsign** | Your amateur radio callsign | `EI6LF` |
| **Operator Name** | Your name | `Brian` |
| **Grid Square** | Maidenhead locator (4 or 6 char) | `IO63` |
| **Latitude** | Auto-calculated from grid, or manual | `53.35` |
| **Longitude** | Auto-calculated from grid, or manual | `-6.26` |
| **City** | Your city/town | `Dublin` |
| **Country** | Your country | `Ireland` |

### 3. Optional Integrations

These can be configured later from the Settings panel:

- **QRZ.com** - Enter your QRZ credentials for callsign lookups (requires XML subscription)
- **DX Cluster** - Add cluster connections to receive live DX spots
- **Radio** - Connect to your transceiver via FlexRadio SmartLink, TCI, or Hamlib
- **Rotator** - Connect to your rotator via hamlib rotctld
- **AI** - Configure an API key for AI-powered talk points

## First Steps After Setup

1. **Open the Settings panel** (gear icon or Cmd/Ctrl+,) and verify your station info
2. **Add a DX Cluster connection** to start receiving spots (see [DX Cluster](DX-Cluster))
3. **Try logging a QSO** by typing a callsign in the Log Entry panel (see [QSO Logging](QSO-Logging))
4. **Customize your layout** by dragging panel tabs and adding new panels (see [User Interface](User-Interface))

## Checking for Updates

Log4YM checks for updates on startup (silently - only notifies when an update is available). You can also check manually via **Help > Check for Updates**.

When an update is available, you'll be prompted to download the latest release from GitHub.

## Default Ports

| Service | Port | Purpose |
|---------|------|---------|
| .NET Backend | 5050 | REST API and SignalR hubs |
| Vite Dev Server | 5173 | Frontend with hot reload (dev only) |
| MongoDB | 27017 | Database |
