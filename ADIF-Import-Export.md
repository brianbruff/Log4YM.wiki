# ADIF Import/Export

Log4YM supports importing and exporting QSO data in the standard **ADIF** (Amateur Data Interchange Format) used by virtually all logging software.

## Supported Formats

| Format | Extension | Support |
|--------|-----------|---------|
| ADIF v3 | `.adi`, `.adif` | Import & Export |
| ADIF XML | `.xml` | Import |

## Importing QSOs

### How to Import

1. Go to **Settings** or use the import function
2. Select your ADIF file (up to 50MB)
3. Configure import options:

| Option | Description |
|--------|-------------|
| **Duplicate Detection** | Skip QSOs that already exist in the database (matched by callsign + date/time + band) |
| **Mark QRZ Sync Status** | Set imported QSOs as "Not Synced" so they can be uploaded to QRZ |

4. Click **Import**

### Field Mapping

Log4YM maps standard ADIF fields to its data model:

| ADIF Field | Log4YM Field | Notes |
|------------|-------------|-------|
| `CALL` | `call` | Normalized to uppercase |
| `QSO_DATE` | `qso_datetime` | Combined with TIME_ON |
| `TIME_ON` | `time_on` | HHMM format |
| `TIME_OFF` | `time_off` | Optional |
| `BAND` | `band` | e.g., "20M" |
| `MODE` | `mode` | e.g., "SSB", "CW" |
| `FREQ` | `freq` | Converted to Hz internally |
| `RST_SENT` | `rst_sent` | Signal report sent |
| `RST_RCVD` | `rst_rcvd` | Signal report received |
| `NAME` | `name` | Operator name |
| `COUNTRY` | `country` | DXCC country name |
| `GRIDSQUARE` | `gridsquare` | Maidenhead locator |
| `DXCC` | `dxcc` | DXCC entity number |
| `CONT` | `cont` | Continent code |
| `COMMENT` | `comment` | QSO comments |
| `NOTES` | `notes` | Additional notes |
| `QSL_SENT` | `qsl.paperSent` | Paper QSL status |
| `QSL_RCVD` | `qsl.paperReceived` | Paper QSL status |
| `LOTW_QSL_SENT` | `qsl.lotwSent` | LoTW status |
| `LOTW_QSL_RCVD` | `qsl.lotwReceived` | LoTW status |
| `EQSL_QSL_SENT` | `qsl.eqslSent` | eQSL status |
| `EQSL_QSL_RCVD` | `qsl.eqslReceived` | eQSL status |
| `CONTEST_ID` | `contest.id` | Contest identifier |
| `SRX` / `STX` | `contest.serialRcvd` / `contest.serialSent` | Contest serial numbers |
| `SRX_STRING` / `STX_STRING` | `contest.exchange` | Contest exchange |
| `STATE` | `station.state` | US state |
| `CQZ` | `station.cqZone` | CQ zone |
| `ITUZ` | `station.ituZone` | ITU zone |

### Unmapped Fields

Any ADIF fields not in the mapping above are preserved as extra data in the MongoDB document. This ensures no data is lost during import, even for non-standard fields.

## Exporting QSOs

### Export All

Export your entire log to an ADIF file:

1. Use the export function
2. Optionally filter by date range, band, or mode
3. Download the generated `.adi` file

### Export Selected

Select specific QSOs from the Log History and export just those records.

### Export Format

The exported ADIF file includes:
- Standard ADIF v3 header with program name and version
- All mapped fields with proper ADIF formatting
- Frequency in MHz (converted from internal Hz storage)
- Proper date/time formatting (YYYYMMDD / HHMM)

## Compatibility

Log4YM's ADIF implementation is compatible with:
- Log4OM
- N1MM Logger
- DXLog
- WSJT-X
- JTDX
- LoTW (TQSL)
- eQSL
- QRZ Logbook
- Club Log
- And most other amateur radio logging software
