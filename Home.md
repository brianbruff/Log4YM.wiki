# Log4YM - Amateur Radio Logging for Young Men

> A modern, modular amateur radio logging application - because Log4OM is for Old Men

**Log4YM** is a next-generation amateur radio logging application built with modern web technologies. It provides a cross-platform, modular, plugin-based architecture that allows operators to customize their logging experience with drag-and-drop dockable panels.

## Key Features

- **Cross-Platform Desktop App** - Runs on Windows, macOS, and Linux via Electron
- **Multi-Device Access** - Also accessible from any browser on the network (tablet, phone, laptop)
- **Drag-and-Drop Panel Layout** - Fully customizable UI with 18+ dockable panels
- **Real-Time DX Cluster** - Live DX spots with filtering, band selection, and map overlay
- **Radio CAT Control** - FlexRadio SmartLink, TCI (Expert Electronics), and Hamlib support
- **Rotator Control** - Hamlib rotctld integration with azimuth visualization on maps
- **Antenna Genius** - 4O3A Antenna Genius device control and monitoring
- **PGXL Amplifier** - Expert Electronics PGXL amplifier monitoring and control
- **QRZ Integration** - Callsign lookups and QRZ Logbook synchronization
- **AI Assistant** - AI-powered talk points and chat (Anthropic Claude or OpenAI GPT)
- **Interactive Maps** - 2D Leaflet maps and 3D WebGL globe with day/night overlay
- **POTA Integration** - Parks on the Air active spot display
- **Space Weather** - Real-time SFI, K-index, and sunspot numbers
- **ADIF Import/Export** - Full ADIF file support with duplicate detection
- **Contest & DXpedition Tracking** - Upcoming contests and active DXpeditions

## Architecture

Log4YM uses a modern client-server architecture:

```
Browser / Electron App
        |
    React Frontend (Vite + TypeScript)
        |
    SignalR WebSocket + REST API
        |
    .NET 10 Backend Server
        |
    MongoDB Database
        |
    Hardware (Radio, Rotator, Antenna Switch, Amplifier)
```

The server runs on your shack PC and connects to all hardware. Clients connect via any web browser or the Electron desktop app.

## Getting Started

1. **[Installation](Getting-Started)** - Download and install Log4YM
2. **[Initial Setup](Getting-Started#initial-setup)** - Configure MongoDB and station settings
3. **[User Interface](User-Interface)** - Learn the panel-based layout system
4. **[QSO Logging](QSO-Logging)** - Start logging contacts

## Quick Links

| Topic | Description |
|-------|-------------|
| [DX Cluster](DX-Cluster) | Connect to DX cluster nodes |
| [Radio Control](Radio-Control) | Setup FlexRadio, TCI, or Hamlib |
| [Rotator Control](Rotator-Control) | Configure rotator integration |
| [QRZ Integration](QRZ-Integration) | Callsign lookups and logbook sync |
| [Maps & Globe](Maps-and-Globe) | 2D and 3D map features |
| [AI Assistant](AI-Assistant) | AI-powered talk points |
| [Settings Reference](Settings) | Complete settings documentation |
| [Building from Source](Building-from-Source) | Developer guide |
| [Architecture](Architecture) | Technical overview |
| [API Reference](API-Reference) | REST and SignalR API docs |
