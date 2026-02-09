# QRZ Integration

Log4YM integrates with QRZ.com for two purposes:

1. **Callsign Lookups** - Retrieve operator details, photos, and location data
2. **QRZ Logbook Sync** - Upload and synchronize QSOs with your QRZ logbook

## Setup

### QRZ XML Subscription (for Lookups)

Callsign lookups require a **QRZ XML Subscription** (paid service from QRZ.com).

Go to **Settings > QRZ** and enter:

| Setting | Description |
|---------|-------------|
| **Username** | Your QRZ callsign |
| **Password** | Your QRZ password |
| **Enabled** | Toggle lookups on/off |

Log4YM automatically detects whether you have an active XML subscription and caches this status.

> **Security**: Your QRZ password is stored obfuscated in MongoDB (not in plain text).

### QRZ Logbook API Key (for Sync)

To upload QSOs to your QRZ logbook, you need a **QRZ API Key**:

1. Log in to QRZ.com
2. Go to **My Logbook > Settings > QRZ Logbook API**
3. Generate or copy your API key
4. Paste it in **Settings > QRZ > API Key**

## Callsign Lookups

When you focus on a callsign (type in Log Entry, click a DX spot, etc.), Log4YM:

1. Authenticates with QRZ XML API (session cached for 1 hour)
2. Retrieves the full callsign record
3. Broadcasts the result to all panels via SignalR

### QRZ Profile Panel

The **QRZ Profile** panel displays:

| Field | Description |
|-------|-------------|
| **Photo** | QRZ profile image |
| **Callsign** | With country flag emoji |
| **Name** | Operator name |
| **Country** | DXCC country |
| **Grid** | Maidenhead locator |
| **DXCC** | DXCC entity number |
| **CQ Zone** | CQ zone number |
| **ITU Zone** | ITU zone number |
| **State** | US state (if applicable) |
| **Bearing** | Short path bearing from your station |
| **Long Path** | Long path bearing (short path + 180 degrees) |
| **Distance** | Great circle distance |
| **QRZ Link** | Click to open the full QRZ.com profile |

### Coordinate Handling

Log4YM handles a QRZ quirk where some records return coordinates in microdegrees instead of decimal degrees. The system automatically detects and converts these.

### Biography Caching

QRZ biographies are fetched separately and cached for 24 hours to reduce API calls. They're used by the AI assistant for generating talk points.

## QRZ Logbook Sync

### Manual Upload

Select specific QSOs from the Log History and click **Upload to QRZ** to manually push them.

### Batch Sync

From **Settings > QRZ**, click **Sync to QRZ** to upload all unsynced or modified QSOs:

- A progress bar shows the sync status with the current callsign
- Parallel upload with configurable concurrency (default 5 simultaneous)
- Duplicate QSOs on QRZ are handled gracefully (treated as REPLACE = success)
- You can cancel an in-progress sync

### Sync Status Tracking

Each QSO tracks its QRZ sync state:

| Status | Meaning |
|--------|---------|
| **Not Synced** | QSO has not been uploaded to QRZ |
| **Synced** | QSO is uploaded and matches QRZ |
| **Modified** | QSO was edited locally after being synced |

The sync process only uploads QSOs with status "Not Synced" or "Modified", making it efficient for incremental updates.

### ADIF Format

QSOs are converted to ADIF format for upload:
- Frequency is converted from Hz to MHz
- All standard ADIF fields are included
- QRZ returns a Log ID which is stored for future reference

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Session expired" errors | Log4YM auto-refreshes sessions; this should resolve automatically |
| "No XML subscription" | Verify your QRZ subscription is active |
| Sync failures | Check the API key is correct; verify QRZ.com is accessible |
| Missing coordinates | Some QRZ records lack location data |
