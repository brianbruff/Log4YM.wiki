# Settings Reference

Access Settings via the gear icon or **Cmd/Ctrl + ,**. All settings are persisted to MongoDB (never localStorage) for security and multi-device consistency.

## Station

Your station identity and location.

| Setting | Description | Default |
|---------|-------------|---------|
| **Callsign** | Your amateur radio callsign | (required) |
| **Operator Name** | Your name | |
| **Grid Square** | Maidenhead locator (4 or 6 chars) | |
| **Latitude** | Auto-calculated from grid, or override manually | |
| **Longitude** | Auto-calculated from grid, or override manually | |
| **City** | Your city/town | |
| **Country** | Your country | |

## QRZ

QRZ.com integration settings.

| Setting | Description | Default |
|---------|-------------|---------|
| **Username** | QRZ callsign for XML lookups | |
| **Password** | QRZ password (stored obfuscated) | |
| **Enabled** | Enable/disable callsign lookups | Off |
| **API Key** | QRZ Logbook API key for QSO upload | |
| **Has XML Subscription** | Auto-detected; cached for efficiency | |

## Radio

Radio CAT control settings.

| Setting | Description | Default |
|---------|-------------|---------|
| **Follow Radio** | Auto-populate freq/mode/band from connected radio | On |
| **Active Rig Type** | Currently active radio type: TCI, Hamlib, or None | None |
| **Auto Reconnect** | Reconnect automatically if connection drops | Off |
| **Auto-Connect Rig ID** | Rig to connect to on startup | |

### TCI Settings

| Setting | Description | Default |
|---------|-------------|---------|
| **Host** | TCI server hostname/IP | `localhost` |
| **Port** | TCI server port | `50001` |
| **Name** | Friendly name for this radio | |
| **Auto Connect** | Connect on startup | Off |

## Rotator

Rotator control via Hamlib rotctld.

| Setting | Description | Default |
|---------|-------------|---------|
| **Enabled** | Enable rotator integration | Off |
| **IP Address** | rotctld hostname/IP | `127.0.0.1` |
| **Port** | rotctld port | `4533` |
| **Polling Interval** | Position poll rate (100-5000 ms) | `500` |
| **Presets** | Named direction presets | N(0), E(90), S(180), W(270) |

## Map

Map display configuration.

| Setting | Description | Default |
|---------|-------------|---------|
| **Tile Layer** | Map style: Dark, OSM, Satellite, Terrain | `dark` |

> Additional map overlay settings (day/night, gray line, sun/moon markers) are configured directly from the map panel controls.

## DX Cluster

Manage multiple DX cluster connections.

Each connection has:

| Setting | Description | Default |
|---------|-------------|---------|
| **Name** | Friendly connection name | |
| **Host** | Cluster node hostname | |
| **Port** | Telnet port | `23` |
| **Callsign** | Login callsign (null = use station callsign) | |
| **Enabled** | Active/inactive toggle | On |
| **Auto Reconnect** | Reconnect on disconnect | Off |

## AI

AI assistant configuration.

| Setting | Description | Default |
|---------|-------------|---------|
| **Provider** | `anthropic` or `openai` | `anthropic` |
| **API Key** | Provider API key (stored obfuscated) | |
| **Model** | Specific model to use | `claude-sonnet-4-5-20250929` |
| **Auto-Generate Talk Points** | Generate on callsign focus | On |
| **Include QRZ Profile** | Send QRZ data to AI | On |
| **Include QSO History** | Send previous QSOs to AI | On |
| **Include Spot Comments** | Send cluster comments to AI | Off |

## Appearance

Visual theme settings.

| Setting | Description | Default |
|---------|-------------|---------|
| **Theme** | `dark`, `light`, or `system` | `dark` |
| **Compact Mode** | Reduce padding/spacing | Off |

## Header

Header bar configuration.

| Setting | Description |
|---------|-------------|
| **Time Format** | 12-hour or 24-hour for local time |
| **Size Multiplier** | Scale header from 0.75x to 1.5x |
| **Show Weather** | Display temperature and wind |
| **Weather Location** | Coordinates for weather data |

## Database

MongoDB connection (configured during initial setup).

| Setting | Description | Default |
|---------|-------------|---------|
| **Connection String** | MongoDB URI | `mongodb://localhost:27017` |
| **Database Name** | Database to use | `Log4YM` |

The **Test Connection** button verifies connectivity and shows available databases.
