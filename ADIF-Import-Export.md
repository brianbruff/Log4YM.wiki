# ADIF Import / Export

Log4YM supports **ADIF** (Amateur Data Interchange Format) — the standard file format used by virtually all logging software — for importing and exporting your QSO data.

---

## Importing QSOs

### How to Import

1. Click **Import** in the Log History panel header
2. Select your ADIF file (`.adi`, `.adif`, or `.xml` — up to 50 MB)
3. Choose your import options:
   - **Duplicate Detection** — Skips QSOs that already exist (matched by callsign + date/time + band)
   - **QRZ Sync Status** — Marks imported QSOs as "Not Synced" so you can upload them to QRZ later
4. Click **Import**

All standard ADIF fields are mapped, and any extra fields your file contains are preserved — nothing is lost during import.

---

## Exporting QSOs

### Export All

1. Click **Export** in the Log History panel header
2. Optionally filter by date range, band, or mode
3. Download the generated `.adi` file

### Export Selected

Select specific QSOs in the Log History table, then click **Export** to save just those contacts.

The export includes a standard ADIF v3 header and all fields in the proper format.

---

## Compatibility

Log4YM's ADIF files work with:

- Log4OM, N1MM Logger, DXLog, WSJT-X, JTDX
- LoTW (TQSL), eQSL, QRZ Logbook, Club Log
- And most other amateur radio logging software
