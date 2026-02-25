# Architecture

> This page covers the technical architecture. For user documentation, see the [User Guide](Home).

Log4YM is a modern web application with a **.NET 10 backend**, **React frontend**, **Electron desktop wrapper**, and **MongoDB** database.

---

## High-Level Overview

```
┌─────────────────────────────────────────────────────┐
│                 Electron Desktop App                 │
│  ┌───────────────────────────────────────────────┐  │
│  │          React Frontend (Vite + TS)           │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐      │  │
│  │  │ Log Entry│ │ DX       │ │ Map / 3D │ ...  │  │
│  │  │ Plugin   │ │ Cluster  │ │ Globe    │      │  │
│  │  └──────────┘ └──────────┘ └──────────┘      │  │
│  │  FlexLayout (panels)  │  Zustand (state)      │  │
│  └───────────────┬───────┼───────────────────────┘  │
│          REST API│       │SignalR WebSocket          │
│  ┌───────────────┴───────┼───────────────────────┐  │
│  │          .NET 10 Backend Server                │  │
│  │  QSO · QRZ · DX Cluster · AI · FlexRadio     │  │
│  │  TCI · Hamlib · Rotator · AntennaGenius · PGXL│  │
│  │  Spectrum (N1MM+ UDP)                        │  │
│  └───────────────────────┼───────────────────────┘  │
└──────────────────────────┼──────────────────────────┘
                           │
                    ┌──────┴──────┐
                    │   MongoDB   │
                    │ QSOs · Settings │
                    │ Layouts · Plugins │
                    └─────────────┘
```

---

## Technology Stack

### Frontend

| Technology | Purpose |
|-----------|---------|
| React 18 + TypeScript | UI framework |
| Vite | Build tool with hot module replacement |
| FlexLayout-React | Drag-and-drop dockable panel system |
| Zustand | State management (4 stores) |
| @microsoft/signalr | Real-time communication |
| @tanstack/react-query | Data fetching and caching |
| Leaflet | 2D interactive maps |
| Three.js | 3D WebGL globe |
| AG-Grid | High-performance data tables |
| Tailwind CSS | Utility-first styling |

### Backend

| Technology | Purpose |
|-----------|---------|
| .NET 10 / ASP.NET Core | Web API and middleware |
| SignalR | WebSocket communication |
| MongoDB.Driver | Database access |
| Serilog | Structured logging |
| Native Hamlib (P/Invoke) | Radio control |

### Desktop

| Technology | Purpose |
|-----------|---------|
| Electron 33 | Desktop wrapper |
| electron-builder | Cross-platform packaging |

---

## Project Structure

```
src/
├── Log4YM.Server/           # .NET backend
│   ├── Controllers/         # 12 REST API controllers
│   ├── Hubs/                # SignalR hub (LogHub)
│   ├── Services/            # 18+ business logic services
│   └── Program.cs           # Startup and DI config
├── Log4YM.Web/              # React frontend
│   ├── src/plugins/         # 18+ panel components
│   ├── src/store/           # Zustand state stores
│   ├── src/hooks/           # SignalR hooks
│   ├── src/api/             # API client + SignalR service
│   └── src/components/      # Shared components
├── Log4YM.Desktop/          # Electron app
│   ├── main.js              # Main process
│   ├── preload.js           # IPC security bridge
│   └── updater.js           # GitHub release updater
├── Log4YM.Contracts/        # Shared DTOs
│   ├── Models/              # MongoDB document models
│   └── Events/              # SignalR event records
└── Log4YM.Server.Tests/     # Unit + integration tests
```

---

## Communication Patterns

### SignalR (Real-Time)

All real-time communication flows through a single hub (`/hubs/log`):

- **Server → Client**: Events broadcast to all connected clients (spots, radio state, rotator position)
- **Client → Server**: Commands invoked by the frontend (focus callsign, command rotator, select antenna)
- **Reconnection**: Automatic with exponential backoff (1s → 2s → 4s → 8s → 16s → max 30s)
- **Rehydration**: On reconnect, the client reloads settings and requests all device statuses

### REST API

Standard HTTP endpoints for CRUD operations: QSO management, settings, ADIF import/export, QRZ sync, and external data feeds.

---

## State Management (Zustand)

| Store | Purpose |
|-------|---------|
| **appStore** | Runtime state: connections, focused callsign, device statuses, spots |
| **settingsStore** | User preferences synced with MongoDB |
| **layoutStore** | FlexLayout panel configuration |
| **setupStore** | Database setup wizard state |

### Data Flow

1. Hardware change detected by backend service
2. Service emits event via internal event bus
3. SignalR hub broadcasts to all connected clients
4. `useSignalRConnection` hook updates Zustand store
5. React components subscribed to store re-render

---

## Database Collections

| Collection | Description |
|-----------|-------------|
| `qsos` | QSO records (indexed on callsign, date, band+mode, DXCC, grid, sync status) |
| `settings` | Single "default" settings document |
| `pluginSettings` | Per-plugin configuration |
| `layouts` | Saved UI layouts |
| `smartunlink_radios` | SmartUnlink device configs |

---

## Security

- **Electron**: Context isolation enabled, no Node.js access in renderer
- **IPC**: Secure preload bridge with contextBridge
- **Credentials**: Stored obfuscated in MongoDB (QRZ password, AI API keys)
- **External links**: Open in default browser, not in Electron

---

## Platform Support

| Platform | Architecture | Format |
|----------|-------------|--------|
| Windows | x64, x86 | NSIS installer |
| macOS | ARM64 | DMG, ZIP |
| Linux | x64 | AppImage, DEB |

The backend includes platform-specific native Hamlib libraries for each OS.
