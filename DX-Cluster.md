# DX Cluster

Log4YM connects to DX cluster nodes via TCP/Telnet to receive real-time DX spots from around the world.

## Setting Up a DX Cluster Connection

### 1. Open Settings

Go to **Settings > DX Cluster** to manage your cluster connections.

### 2. Add a Connection

Click **Add Connection** and fill in:

| Field | Description | Example |
|-------|-------------|---------|
| **Name** | Friendly name for this connection | `VE7CC Europe` |
| **Host** | Cluster node hostname | `de.ve7cc.net` |
| **Port** | Telnet port (usually 23) | `23` |
| **Callsign** | Login callsign (defaults to station callsign) | `EI6LF` |
| **Enabled** | Whether this connection is active | Yes |
| **Auto Reconnect** | Automatically reconnect on disconnect | Yes |

### 3. Popular Cluster Nodes

| Node | Host | Port | Region |
|------|------|------|--------|
| VE7CC (Europe) | `de.ve7cc.net` | 23 | Europe |
| VE7CC (US) | `us.ve7cc.net` | 23 | North America |
| DX Spider | `dxc.ve7cc.net` | 23 | Global |
| AR-Cluster | `arcluster.reversebeacon.net` | 7000 | Global |

### Multiple Connections

You can configure multiple cluster connections simultaneously. Each runs independently and spots are merged and deduplicated automatically (60-second window).

## DX Cluster Panel

The DX Cluster panel shows a real-time feed of spots in an AG-Grid table:

### Columns

| Column | Description |
|--------|-------------|
| **Time** | Spot timestamp (UTC) with age indicator |
| **DX Call** | Spotted station callsign |
| **Frequency** | Frequency in kHz |
| **Band** | Derived band (20m, 40m, etc.) |
| **Mode** | Mode (SSB, CW, FT8, etc.) |
| **Spotter** | Who posted the spot |
| **Comment** | Spot comment text |
| **Country** | DX station's DXCC country |
| **Source** | Which cluster connection |

### Filtering

- **Band Filter** - Multi-select dropdown to show only specific bands (e.g., 20m + 40m)
- **Mode Filter** - Filter by mode (CW, SSB, FT8, etc.)
- Real-time filtering as spots arrive

### Interacting with Spots

**Click on a spot** to:
1. Focus on the DX callsign (triggers QRZ lookup)
2. Auto-populate the Log Entry with callsign, frequency, and mode
3. Show the station on the 2D Map and 3D Globe
4. If a radio is connected and "Follow Radio" is enabled, tune to the spotted frequency

## DX Cluster Map Overlay

Toggle the **DX Cluster overlay** on the 2D Map to see spots as markers on the map. Hover over markers to see spot details.

## Connection Status

The cluster connection status is shown in the panel header:
- **Connected** - Receiving spots
- **Connecting** - Establishing connection
- **Disconnected** - Not connected
- **Error** - Connection failed (check settings)

Use the reconnect button to manually reconnect if needed.

## Spot Processing

Log4YM processes spots with several enhancements:

### Mode Detection

Mode is determined by:
1. **Comment analysis** - Looks for mode keywords (FT8, CW, SSB, RTTY, etc.) in spot comments
2. **Frequency-based inference** - If no mode in comment, infers from the sub-band (e.g., 14.074 MHz = FT8)

### Country Lookup

Each spot's DX callsign is parsed to determine the DXCC country using a comprehensive prefix database (700+ entries).

### Deduplication

Spots from multiple cluster connections are deduplicated using a 60-second sliding window. The dedup key combines the DX callsign, rounded frequency, and minute timestamp.

### Spot Filtering on Server

The cluster connection sends these commands to the node:
- `set/ve7cc` - Enable enhanced CC11 format with country/grid info
- `set/noskimmer` - Disable automated skimmer spots
- `set/noft8` - Disable FT8 digital spots (reduce noise)

## Ephemeral Storage

DX spots are stored in memory only (not in the database). The client keeps the most recent 200 spots for display. This prevents database bloat from high-volume spot feeds.
