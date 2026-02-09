# Architecture

Log4YM is built as a modern web application with a .NET backend, React frontend, and Electron desktop wrapper.

## High-Level Overview

```
+-----------------------------------------------------------+
|                    Electron Desktop App                     |
|  +-------------------------------------------------------+ |
|  |              React Frontend (Vite + TS)                | |
|  |  +----------+ +----------+ +----------+ +----------+  | |
|  |  | Log Entry| | DX       | | Map      | | Rig      |  | |
|  |  | Plugin   | | Cluster  | | Plugin   | | Plugin   |  | |
|  |  +----------+ +----------+ +----------+ +----------+  | |
|  |  FlexLayout (drag-and-drop panels) | Zustand (state)   | |
|  +----------------------------+---+---+------------------+ |
|                               |   |   |                    |
|              REST API --------+   |   +--- SignalR WS      |
|                                   |                        |
|  +-------------------------------------------------------+ |
|  |             .NET 10 Backend Server                     | |
|  |  +----------+ +----------+ +----------+ +----------+  | |
|  |  | QSO      | | QRZ      | | DX       | | AI       |  | |
|  |  | Service  | | Service  | | Cluster  | | Service  |  | |
|  |  +----------+ +----------+ +----------+ +----------+  | |
|  |  +----------+ +----------+ +----------+ +----------+  | |
|  |  | FlexRadio| | TCI      | | Hamlib   | | Rotator  |  | |
|  |  | Service  | | Service  | | Service  | | Service  |  | |
|  |  +----------+ +----------+ +----------+ +----------+  | |
|  |  +----------+ +----------+                             | |
|  |  | Antenna  | | PGXL     |                             | |
|  |  | Genius   | | Amplifier|                             | |
|  |  +----------+ +----------+                             | |
|  +---------------------------+---------------------------+ |
|                              |                             |
+------------------------------|-----------------------------+
                               |
                    +----------+-----------+
                    |       MongoDB        |
                    |  qsos | settings     |
                    |  layouts | plugins   |
                    +-----------------------+
```

## Project Structure

```
Log4YM/
├── src/
│   ├── Log4YM.Server/          # .NET 10 backend
│   │   ├── Controllers/        # REST API controllers
│   │   ├── Hubs/               # SignalR hubs
│   │   ├── Services/           # Business logic services
│   │   ├── Models/             # Server-side models
│   │   └── Program.cs          # Entry point
│   ├── Log4YM.Web/             # React frontend
│   │   ├── src/
│   │   │   ├── plugins/        # Panel components (18+)
│   │   │   ├── components/     # Shared UI components
│   │   │   ├── store/          # Zustand state stores
│   │   │   ├── hooks/          # React hooks (SignalR, theme)
│   │   │   ├── api/            # SignalR service & REST client
│   │   │   ├── utils/          # Maidenhead, solar calcs
│   │   │   └── App.tsx         # Main layout orchestrator
│   │   └── vite.config.ts      # Vite config with proxy
│   ├── Log4YM.Desktop/         # Electron wrapper
│   │   ├── main.js             # Main process
│   │   ├── preload.js          # IPC bridge
│   │   ├── updater.js          # Auto-update checker
│   │   └── electron-builder.yml
│   ├── Log4YM.Contracts/       # Shared DTOs and events
│   │   ├── Models/             # Data models
│   │   └── Events/             # SignalR event records
│   └── Log4YM.Server.Tests/    # Backend tests
├── docs/prds/                  # Product requirement docs
├── Dockerfile.dev              # Dev container
├── docker-compose.dev.yml      # Full dev stack
└── Log4YM.sln                  # .NET solution
```

## Technology Stack

### Frontend

| Technology | Purpose |
|-----------|---------|
| **React 18** | UI framework |
| **TypeScript** | Type-safe JavaScript |
| **Vite** | Build tool with HMR |
| **FlexLayout-React** | Drag-and-drop dockable panels |
| **Zustand** | State management (3 stores) |
| **@microsoft/signalr** | Real-time communication |
| **@tanstack/react-query** | Data fetching and caching |
| **Leaflet** | 2D interactive maps |
| **Three.js** | 3D WebGL globe |
| **AG-Grid** | High-performance data tables |
| **Tailwind CSS** | Utility-first styling |
| **Lucide React** | Icon library |

### Backend

| Technology | Purpose |
|-----------|---------|
| **.NET 10** | Server framework |
| **ASP.NET Core** | Web API and middleware |
| **SignalR** | WebSocket communication |
| **MongoDB.Driver** | Database access |
| **Serilog** | Structured logging |
| **Native Hamlib** | Radio control via P/Invoke |

### Desktop

| Technology | Purpose |
|-----------|---------|
| **Electron 33** | Desktop wrapper |
| **electron-builder** | Cross-platform packaging |
| **electron-log** | File logging |

### Database

| Technology | Purpose |
|-----------|---------|
| **MongoDB 7+** | Document store for QSOs, settings, layouts |

## Communication Patterns

### SignalR (Real-Time)

All real-time communication flows through a single SignalR hub (`/hubs/log`):

- **Server-to-Client**: Events broadcast to all connected clients (spots, radio state, rotator position)
- **Client-to-Server**: Commands invoked by the frontend (focus callsign, command rotator, select antenna)
- **Reconnection**: Automatic with exponential backoff (1s, 2s, 4s, 8s, 16s, max 30s)
- **Rehydration**: On reconnect, the client reloads settings and requests all device statuses

### REST API

Standard HTTP endpoints for CRUD operations:
- QSO management (create, read, update, delete, search)
- Settings management
- ADIF import/export
- QRZ sync operations
- External data (space weather, contests, DXpeditions, POTA)

### Event Bus

Internal .NET event system distributes hardware events to the SignalR hub for broadcasting.

## State Management

### Frontend Stores (Zustand)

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
4. `useSignalRConnection` hook handles event and updates Zustand store
5. React components subscribed to store re-render

## Database Schema

### Collections

| Collection | Description | Key Indexes |
|-----------|-------------|-------------|
| `qsos` | QSO records | callsign, date (desc), band+mode, DXCC, grid, sync status |
| `settings` | User settings | Single "default" document |
| `pluginSettings` | Plugin configuration | Plugin ID |
| `layouts` | Saved UI layouts | Layout ID |
| `smartunlink_radios` | SmartUnlink device configs | Device ID |

### Connection Management

- Lazy initialization (doesn't block startup)
- Connection timeout: 5 seconds
- Server selection timeout: 5 seconds
- Socket timeout: 10 seconds

## Security

- **Electron**: Context isolation enabled, no Node.js in renderer
- **IPC**: Secure preload bridge with contextBridge
- **Credentials**: Stored obfuscated in MongoDB (QRZ password, AI API keys)
- **CORS**: Configured for local development (all origins allowed)
- **External Links**: Open in default browser, not in Electron
- **API Keys**: Planned authentication system for third-party plugins

## Platform Support

| Platform | Architecture | Format |
|----------|-------------|--------|
| Windows | x64, x86 | NSIS installer |
| macOS | ARM64 (Apple Silicon) | DMG, ZIP |
| Linux | x64 | AppImage, DEB |

The backend includes platform-specific native libraries (Hamlib) for each supported OS.
