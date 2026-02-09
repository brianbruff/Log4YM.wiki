# QRZ Integration

Log4YM connects to QRZ.com for two things: **looking up callsigns** (to get operator details and photos) and **syncing your log** to QRZ Logbook.

---

## Setting Up QRZ

Go to **Settings > QRZ.com** to enter your credentials.

### For Callsign Lookups

You need a **QRZ XML Subscription** (a paid add-on from QRZ.com). Enter your QRZ username and password, then toggle lookups on. Log4YM detects your subscription status automatically.

> Your password is stored securely (obfuscated) in the database — never in plain text.

### For Logbook Sync

To upload QSOs to your QRZ logbook, you need a **QRZ API Key**:

1. Log in at QRZ.com
2. Go to **My Logbook > Settings > QRZ Logbook API**
3. Copy your API key
4. Paste it into the API Key field in Log4YM settings

---

## Callsign Lookups

Whenever you focus on a callsign — by typing it in Log Entry, clicking a DX spot, or clicking a row in Log History — Log4YM queries QRZ and shows the result in the **QRZ Profile** panel:

- **Photo** of the operator
- **Name**, **country** (with flag), and **grid square**
- **Bearing** and **distance** from your station
- **CQ Zone** and **ITU Zone**
- Link to the full **QRZ.com profile**

The lookup results also populate the Log Entry fields (name, grid, country) and position the maps to show the station's location.

---

## QRZ Logbook Sync

### Uploading Individual QSOs

Select contacts in the Log History and click **Push to QRZ** to upload them.

### Batch Sync

From the Log History header, click **Push to QRZ** to sync all unsynced or modified contacts. A progress indicator shows the current status.

- You can **cancel** an in-progress sync at any time
- **Duplicates** on QRZ are handled gracefully — they're treated as updates

### Sync Status

Each QSO shows its sync state in the Log History:

| Status | Meaning |
|--------|---------|
| **Not Synced** | Hasn't been uploaded yet |
| **Synced** | Uploaded and matches QRZ |
| **Modified** | Edited locally since the last sync |

Only "Not Synced" and "Modified" contacts are uploaded during a batch sync, so it's efficient even with a large log.

---

## Troubleshooting

| Problem | What to Do |
|---------|-----------|
| "No XML subscription" | Check that your QRZ subscription is active |
| Sync failures | Verify your API key is correct |
| Missing location data | Some QRZ records don't have coordinates |
| Session errors | These resolve automatically — Log4YM refreshes sessions in the background |
