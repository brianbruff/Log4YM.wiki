# QSO Logging

The **Log Entry** panel is the heart of Log4YM, providing a streamlined QSO logging experience with smart auto-population.

## Logging a Contact

### 1. Enter the Callsign

Type the callsign of the station you're working in the callsign field. As you type (or when you press Tab/Enter):

- A **QRZ lookup** is triggered automatically (if QRZ is configured)
- The **QRZ Profile** panel populates with station details
- The **2D Map** and **3D Globe** show the target station's location
- **Bearing and distance** are calculated from your station
- **AI talk points** are generated (if AI is configured and auto-generate is enabled)

### 2. Auto-Populated Fields

Many fields are automatically filled:

| Field | Source |
|-------|--------|
| **Frequency** | Connected radio (if "Follow Radio" is enabled) |
| **Band** | Derived from frequency or manual selection |
| **Mode** | Connected radio or manual selection |
| **Name** | QRZ lookup |
| **Grid** | QRZ lookup |
| **Country** | QRZ lookup |
| **RST Sent/Rcvd** | Defaults based on mode (59/59 for SSB, 599/599 for CW) |
| **Date/Time** | Current UTC date and time |

### 3. Submit the QSO

Click the **Log** button (or press Enter when focused on the last field) to save the contact. The QSO is:

1. Saved to MongoDB
2. Broadcast to all connected clients via SignalR
3. Shown in the Log History panel
4. Optionally uploaded to QRZ Logbook (if sync is configured)

## Log Entry Features

### Time Locking

Click the lock icon next to the time field to "freeze" the time. This is useful during contest operation when you need to log multiple contacts at the same time.

### Name Locking

Similarly, lock the operator name to prevent it from being overwritten by QRZ lookups. Useful when the on-air operator differs from the QRZ listing.

### RST Entry

- Enter signal reports manually or use the defaults
- The optional **+** suffix is supported for enhanced reports

### DX Cluster Integration

When you click a spot in the DX Cluster panel:
- The **callsign** is filled in the Log Entry
- The **frequency** and **mode** are set from the spot
- A QRZ lookup is triggered
- If a radio is connected with "Follow Radio", it tunes to the spotted frequency

### Radio Following

When "Follow Radio" is enabled in Settings:
- **Frequency** updates in real-time from your radio
- **Mode** is tracked and set automatically
- **Band** is derived from the current frequency
- Changes to frequency/mode on the radio immediately reflect in the log entry

## Log History

The **Log History** panel displays a scrollable table of all logged QSOs using AG-Grid:

### Columns

- Date/Time (UTC)
- Callsign
- Frequency
- Band
- Mode
- RST Sent / Received
- Name
- Country
- Grid
- QRZ Sync Status

### Filtering

- **Band filter** - Multi-select dropdown to show specific bands
- **Mode filter** - Multi-select dropdown to show specific modes
- **Search** - Quick text search across callsigns

### Pagination

Results are paginated for performance. Navigate between pages or adjust page size.

### Interaction

- **Click a row** to focus on that callsign (triggers QRZ lookup, map update, etc.)
- **Hover** to highlight the callsign across other panels

## QSO Statistics

The statistics view shows aggregated data about your log:
- Total QSO count
- QSOs by band
- QSOs by mode
- DXCC entities worked
- Grid squares worked
- Recent activity trends

## QSO Data Model

Each QSO stores comprehensive information:

| Field | Description |
|-------|-------------|
| `call` | Callsign (uppercase) |
| `qso_datetime` | Contact date/time (UTC) |
| `band` | Band (e.g., "20m", "40m") |
| `mode` | Mode (e.g., "SSB", "CW", "FT8") |
| `freq` | Frequency in Hz |
| `rst_sent` / `rst_rcvd` | Signal reports |
| `name` | Operator name |
| `country` | DXCC country |
| `gridsquare` | Maidenhead locator |
| `dxcc` | DXCC entity number |
| `comment` / `notes` | Free-text fields |
| `qrzSyncStatus` | NotSynced / Synced / Modified |

Additional contest fields (serial sent/received, exchange) and QSL tracking (paper, LoTW, eQSL) are also supported.
