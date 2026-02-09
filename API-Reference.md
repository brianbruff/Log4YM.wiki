# API Reference

Log4YM exposes a REST API and a SignalR WebSocket hub for real-time communication.

> **Swagger**: In development mode, interactive API docs are available at `http://localhost:5050/swagger`

## REST API Endpoints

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
| GET | `/qsos/statistics` | Get QSO statistics (counts by band, mode, etc.) |
| POST | `/qsos/search` | Advanced QSO search |

**GET /qsos Query Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `callsign` | string | Filter by callsign (partial match) |
| `band` | string | Filter by band (e.g., "20m") |
| `mode` | string | Filter by mode (e.g., "SSB") |
| `startDate` | datetime | Filter QSOs after this date |
| `endDate` | datetime | Filter QSOs before this date |
| `page` | int | Page number (1-based) |
| `pageSize` | int | Results per page |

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
| GET | `/qrz/lookup/{callsign}` | Lookup a callsign via QRZ XML |
| POST | `/qrz/upload` | Upload selected QSOs to QRZ logbook |
| POST | `/qrz/sync` | Sync all unsynced QSOs to QRZ |
| POST | `/qrz/sync/cancel` | Cancel running sync |

### ADIF

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/adif/import` | Import ADIF file (multipart, 50MB max) |
| GET | `/adif/export` | Export QSOs to ADIF with optional filters |
| POST | `/adif/export` | Export selected QSOs to ADIF |

### DX Cluster

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/cluster/status` | Get all cluster connection statuses |
| POST | `/cluster/connect/{id}` | Connect to a cluster |
| POST | `/cluster/disconnect/{id}` | Disconnect from a cluster |
| POST | `/cluster/reconnect/{id}` | Reconnect to a cluster |

### AI

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/ai/talk-points` | Generate AI talk points for a callsign |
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
| GET | `/pota/spots` | Active POTA spots |
| GET | `/plugins` | Available plugins list |

### Setup

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/setup/status` | Database configuration status |
| POST | `/setup/test-connection` | Test MongoDB connection |
| POST | `/setup/configure` | Configure MongoDB connection |

---

## SignalR Hub

Hub URL: `http://localhost:5050/hubs/log`

Connect using the `@microsoft/signalr` client or any SignalR-compatible client.

### Server-to-Client Events

Subscribe to these events to receive real-time updates:

#### Logging Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnCallsignFocused` | `CallsignFocusedEvent` | User focused on a callsign |
| `OnCallsignLookedUp` | `CallsignLookedUpEvent` | QRZ lookup result with name, grid, bearing, distance |
| `OnQsoLogged` | `QsoLoggedEvent` | New QSO logged |
| `OnStationLocation` | `StationLocationEvent` | Station coordinates |

#### DX Cluster Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnSpotReceived` | `SpotReceivedEvent` | New DX cluster spot |
| `OnSpotSelected` | `SpotSelectedEvent` | User clicked a spot |
| `OnClusterStatusChanged` | `ClusterStatusChangedEvent` | Cluster connection state change |

#### Radio Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnRigStatus` | `RigStatusEvent` | Radio frequency/mode/TX update |
| `OnRadioDiscovered` | `RadioDiscoveredEvent` | Radio found on network |
| `OnRadioRemoved` | `RadioRemovedEvent` | Radio no longer available |
| `OnRadioConnectionStateChanged` | `RadioConnectionStateChangedEvent` | Connection state change |
| `OnRadioStateChanged` | `RadioStateChangedEvent` | Frequency/mode/band update |
| `OnRadioSlicesUpdated` | `RadioSlicesUpdatedEvent` | FlexRadio slices changed |

#### Rotator Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnRotatorPosition` | `RotatorPositionEvent` | Current azimuth and movement |

#### Antenna Genius Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnAntennaGeniusDiscovered` | `AntennaGeniusDiscoveredEvent` | Device found on network |
| `OnAntennaGeniusDisconnected` | `AntennaGeniusDisconnectedEvent` | Device disconnected |
| `OnAntennaGeniusStatus` | `AntennaGeniusStatusEvent` | Full device status |
| `OnAntennaGeniusPortChanged` | `AntennaGeniusPortChangedEvent` | Port antenna/band changed |

#### PGXL Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnPgxlDiscovered` | `PgxlDiscoveredEvent` | Amplifier found |
| `OnPgxlDisconnected` | `PgxlDisconnectedEvent` | Amplifier disconnected |
| `OnPgxlStatus` | `PgxlStatusEvent` | Full amplifier status with meters |

#### Hamlib Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnHamlibRigList` | `HamlibRigListEvent` | Available rig models |
| `OnHamlibRigCaps` | `HamlibRigCapsEvent` | Rig capabilities |
| `OnHamlibSerialPorts` | `HamlibSerialPortsEvent` | Available serial ports |
| `OnHamlibConfigLoaded` | `HamlibConfigLoadedEvent` | Saved rig configuration |
| `OnHamlibStatus` | `HamlibStatusEvent` | Hamlib connection status |

#### SmartUnlink Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnSmartUnlinkRadioAdded` | `SmartUnlinkRadioAddedEvent` | Radio added |
| `OnSmartUnlinkRadioUpdated` | `SmartUnlinkRadioUpdatedEvent` | Radio updated |
| `OnSmartUnlinkRadioRemoved` | `SmartUnlinkRadioRemovedEvent` | Radio removed |
| `OnSmartUnlinkStatus` | `SmartUnlinkStatusEvent` | Full radio list |

#### Sync Events

| Event | Payload | Description |
|-------|---------|-------------|
| `OnQrzSyncProgress` | `QrzSyncProgressEvent` | QRZ sync progress update |

### Client-to-Server Methods

Invoke these methods from the client:

#### Logging

| Method | Parameters | Description |
|--------|-----------|-------------|
| `FocusCallsign` | `CallsignFocusedEvent` | Trigger QRZ lookup |
| `SelectSpot` | `SpotSelectedEvent` | Select a DX cluster spot |

#### Radio Control

| Method | Parameters | Description |
|--------|-----------|-------------|
| `StartRadioDiscovery` | `StartRadioDiscoveryCommand` | Begin radio discovery |
| `StopRadioDiscovery` | `StopRadioDiscoveryCommand` | Stop discovery |
| `ConnectRadio` | `ConnectRadioCommand` | Connect to radio |
| `DisconnectRadio` | `DisconnectRadioCommand` | Disconnect from radio |
| `SelectRadioSlice` | `SelectRadioSliceCommand` | Select FlexRadio slice |
| `SelectRadioInstance` | `SelectRadioInstanceCommand` | Select TCI instance |
| `RequestRadioStatus` | (none) | Get current radio states |

#### Hamlib

| Method | Parameters | Description |
|--------|-----------|-------------|
| `GetHamlibRigList` | (none) | Get supported rig models |
| `GetHamlibRigCaps` | `modelId: int` | Get rig capabilities |
| `GetHamlibSerialPorts` | (none) | Get available serial ports |
| `GetHamlibConfig` | (none) | Get saved config |
| `ConnectHamlibRig` | `HamlibRigConfigDto` | Connect with config |
| `DisconnectHamlibRig` | (none) | Disconnect Hamlib rig |
| `DeleteHamlibConfig` | (none) | Delete saved config |

#### TCI

| Method | Parameters | Description |
|--------|-----------|-------------|
| `ConnectTci` | `host, port, name` | Connect to TCI server |
| `DisconnectTci` | (none) | Disconnect TCI |
| `DeleteTciConfig` | (none) | Delete TCI config |

#### Rotator

| Method | Parameters | Description |
|--------|-----------|-------------|
| `CommandRotator` | `RotatorCommandEvent` | Move rotator to azimuth |
| `StopRotator` | (none) | Stop rotator movement |
| `RequestRotatorStatus` | (none) | Get current position |

#### Antenna Genius

| Method | Parameters | Description |
|--------|-----------|-------------|
| `SelectAntenna` | `SelectAntennaCommand` | Select antenna for port |
| `RequestAntennaGeniusStatus` | (none) | Get device status |

#### PGXL

| Method | Parameters | Description |
|--------|-----------|-------------|
| `SetPgxlOperate` | `SetPgxlOperateCommand` | Switch to operate mode |
| `SetPgxlStandby` | `SetPgxlStandbyCommand` | Switch to standby |
| `DisablePgxlFlexRadioPairing` | `DisablePgxlFlexRadioPairingCommand` | Disable FlexRadio pairing |
| `RequestPgxlStatus` | (none) | Get amplifier status |

#### SmartUnlink

| Method | Parameters | Description |
|--------|-----------|-------------|
| `AddSmartUnlinkRadio` | `SmartUnlinkRadioDto` | Add a radio |
| `UpdateSmartUnlinkRadio` | `id, SmartUnlinkRadioDto` | Update radio config |
| `RemoveSmartUnlinkRadio` | `id: string` | Remove a radio |
| `SetSmartUnlinkRadioEnabled` | `id, enabled` | Enable/disable radio |
| `RequestSmartUnlinkStatus` | (none) | Get all radios |

---

## Third-Party Plugin API

Log4YM is designed to support third-party plugins using the same SignalR and REST APIs documented above. Plugins can be written in any language that supports:

- HTTP requests (for REST API)
- WebSocket connections (for SignalR)

See the [Architecture](Architecture) page for the planned API key authentication system.
