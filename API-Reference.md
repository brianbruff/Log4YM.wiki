# API Reference

> This page is for developers and third-party plugin authors. For user documentation, see the [User Guide](Home).

Log4YM exposes a **REST API** for data operations and a **SignalR WebSocket hub** for real-time communication.

**Swagger**: In development mode, interactive API docs are available at `http://localhost:5050/swagger`

---

## REST API

Base URL: `http://localhost:5050/api`

### Health

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/health` | Server health check |

### QSOs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/qsos` | List QSOs with filtering and pagination |
| GET | `/qsos/{id}` | Get a specific QSO |
| POST | `/qsos` | Create a new QSO |
| PUT | `/qsos/{id}` | Update an existing QSO |
| DELETE | `/qsos/{id}` | Delete a QSO |
| GET | `/qsos/statistics` | Get QSO statistics |
| POST | `/qsos/search` | Advanced QSO search |

**GET /qsos** query parameters: `callsign`, `band`, `mode`, `startDate`, `endDate`, `page`, `pageSize`

### Settings

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/settings` | Get all user settings |
| POST | `/settings` | Save complete settings |
| PUT | `/settings/station` | Update station settings |
| PUT | `/settings/qrz` | Update QRZ settings |
| PUT | `/settings/appearance` | Update appearance settings |
| PUT | `/settings/map` | Update map settings |
| PUT | `/settings/ai` | Update AI settings |

### QRZ

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/qrz/subscription` | Check XML subscription status |
| PUT | `/qrz/settings` | Update QRZ credentials |
| GET | `/qrz/lookup/{callsign}` | Lookup a callsign |
| POST | `/qrz/upload` | Upload selected QSOs to QRZ |
| POST | `/qrz/sync` | Sync all unsynced QSOs |
| POST | `/qrz/sync/cancel` | Cancel running sync |

### ADIF

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/adif/import` | Import ADIF file (multipart, 50MB max) |
| GET | `/adif/export` | Export QSOs with optional filters |
| POST | `/adif/export` | Export selected QSOs |

### DX Cluster

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/cluster/status` | All cluster connection statuses |
| POST | `/cluster/connect/{id}` | Connect to a cluster |
| POST | `/cluster/disconnect/{id}` | Disconnect |
| POST | `/cluster/reconnect/{id}` | Reconnect |

### AI

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/ai/talk-points` | Generate AI talk points |
| POST | `/ai/chat` | Chat with AI about a callsign |
| POST | `/ai/test-key` | Validate an AI API key |

### External Data

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/spaceweather` | Current SFI, K-index, SSN |
| GET | `/dxpeditions` | Active/upcoming DXpeditions |
| GET | `/contests` | Upcoming contests |
| GET | `/contests/live` | Currently live contests |
| GET | `/dxnews` | DX news headlines |
| GET | `/pota/spots` | Active POTA spots (with coordinate enrichment) |
| GET | `/plugins` | Available plugins list |

### Satellites

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/satellites/tle` | Fetch TLE data for specified satellites |
| GET | `/satellites/list` | List available amateur radio satellites |

### Hamlib

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/hamlib/rotators` | List supported Hamlib rotator models |

### Setup

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/setup/status` | Database configuration status |
| POST | `/setup/test-connection` | Test MongoDB connection |
| POST | `/setup/configure` | Configure MongoDB connection |

---

## SignalR Hub

**Hub URL**: `http://localhost:5050/hubs/log`

Connect using the `@microsoft/signalr` client or any SignalR-compatible client.

### Server → Client Events

#### Logging

| Event | Description |
|-------|-------------|
| `OnCallsignFocused` | User focused on a callsign |
| `OnCallsignLookedUp` | QRZ lookup result with name, grid, bearing, distance |
| `OnQsoLogged` | New QSO logged |
| `OnStationLocation` | Station coordinates |

#### DX Cluster

| Event | Description |
|-------|-------------|
| `OnSpotReceived` | New DX cluster spot |
| `OnSpotSelected` | User clicked a spot |
| `OnClusterStatusChanged` | Cluster connection state change |

#### Radio

| Event | Description |
|-------|-------------|
| `OnRigStatus` | Radio frequency/mode/TX update |
| `OnRadioDiscovered` | Radio found on network |
| `OnRadioRemoved` | Radio no longer available |
| `OnRadioConnectionStateChanged` | Connection state change |
| `OnRadioStateChanged` | Frequency/mode/band update |
| `OnRadioSlicesUpdated` | FlexRadio slices changed |

#### Rotator

| Event | Description |
|-------|-------------|
| `OnRotatorPosition` | Current azimuth and movement state |

#### Antenna Genius

| Event | Description |
|-------|-------------|
| `OnAntennaGeniusDiscovered` | Device found on network |
| `OnAntennaGeniusDisconnected` | Device disconnected |
| `OnAntennaGeniusStatus` | Full device status |
| `OnAntennaGeniusPortChanged` | Port antenna/band changed |

#### PGXL

| Event | Description |
|-------|-------------|
| `OnPgxlDiscovered` | Amplifier found |
| `OnPgxlDisconnected` | Amplifier disconnected |
| `OnPgxlStatus` | Full amplifier status with meters |

#### Hamlib

| Event | Description |
|-------|-------------|
| `OnHamlibRigList` | Available rig models |
| `OnHamlibRigCaps` | Rig capabilities |
| `OnHamlibSerialPorts` | Available serial ports |
| `OnHamlibConfigLoaded` | Saved rig configuration |
| `OnHamlibStatus` | Connection status |

#### SmartUnlink

| Event | Description |
|-------|-------------|
| `OnSmartUnlinkRadioAdded` / `Updated` / `Removed` | Radio changes |
| `OnSmartUnlinkStatus` | Full radio list |

#### CW Keyer

| Event | Description |
|-------|-------------|
| `OnCwKeyerState` | CW keyer state update (keying status, speed, message) |

#### Sync

| Event | Description |
|-------|-------------|
| `OnQrzSyncProgress` | QRZ sync progress update |

### Client → Server Methods

#### Logging

| Method | Description |
|--------|-------------|
| `FocusCallsign` | Trigger QRZ lookup |
| `SelectSpot` | Select a DX cluster spot |

#### Radio Control

| Method | Description |
|--------|-------------|
| `StartRadioDiscovery` / `StopRadioDiscovery` | Radio discovery |
| `ConnectRadio` / `DisconnectRadio` | Radio connection |
| `SelectRadioSlice` | Select FlexRadio slice |
| `SelectRadioInstance` | Select TCI instance |
| `RequestRadioStatus` | Get current radio states |

#### Hamlib

| Method | Description |
|--------|-------------|
| `GetHamlibRigList` | Get supported rig models |
| `GetHamlibRigCaps` | Get rig capabilities |
| `GetHamlibSerialPorts` | Get available serial ports |
| `ConnectHamlibRig` / `DisconnectHamlibRig` | Hamlib connection |
| `GetHamlibConfig` / `DeleteHamlibConfig` | Config management |

#### TCI

| Method | Description |
|--------|-------------|
| `ConnectTci` / `DisconnectTci` | TCI connection |
| `DeleteTciConfig` | Delete TCI config |

#### Rotator

| Method | Description |
|--------|-------------|
| `CommandRotator` | Move rotator to azimuth |
| `StopRotator` | Stop rotator movement |
| `RequestRotatorStatus` | Get current position |

#### Antenna Genius

| Method | Description |
|--------|-------------|
| `SelectAntenna` | Select antenna for port |
| `RequestAntennaGeniusStatus` | Get device status |

#### PGXL

| Method | Description |
|--------|-------------|
| `SetPgxlOperate` / `SetPgxlStandby` | Mode control |
| `DisablePgxlFlexRadioPairing` | Disable FlexRadio pairing |
| `RequestPgxlStatus` | Get amplifier status |

#### CW Keyer

| Method | Description |
|--------|-------------|
| `SendCwMessage` | Send a CW message |
| `StopCwMessage` | Stop CW transmission |
| `SetCwSpeed` | Set keyer speed (WPM) |
| `RequestCwKeyerState` | Get current keyer state |

#### SmartUnlink

| Method | Description |
|--------|-------------|
| `AddSmartUnlinkRadio` / `UpdateSmartUnlinkRadio` / `RemoveSmartUnlinkRadio` | Radio management |
| `SetSmartUnlinkRadioEnabled` | Enable/disable radio |
| `RequestSmartUnlinkStatus` | Get all radios |

---

## Third-Party Plugins

Log4YM supports third-party plugins using the same SignalR and REST APIs documented above. Plugins can be written in any language that supports HTTP requests and WebSocket connections.
