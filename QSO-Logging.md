# Logging QSOs

The **Log Entry** panel is where you record contacts. It's designed to be fast — most fields are filled in automatically so you can focus on operating.

![Log Entry and Log History](images/log-history.png)

---

## Making a Contact

### 1. Type the Callsign

Enter the callsign of the station you're working. When you press Tab or Enter:

- A **QRZ lookup** fetches the operator's name, location, and photo (if QRZ is configured)
- The **2D Map** and **3D Globe** show the station's location with bearing and distance
- **AI talk points** are generated to help conversation (if AI is configured)

### 2. Check the Auto-Filled Fields

Many fields fill in automatically:

| Field | Filled From |
|-------|------------|
| **Frequency** | Your connected radio |
| **Band / Mode** | Your radio, or the DX spot you clicked |
| **Name** | QRZ lookup |
| **RST** | Defaults to 59/59 for SSB, 599/599 for CW |
| **Date / Time** | Current UTC time |

You can always edit any field manually.

### 3. Click "Log QSO"

The contact is saved to your database, appears in the Log History, and is optionally synced to QRZ Logbook.

---

## Handy Features

### Time Lock

Click the lock icon next to the timestamp to freeze it. This is useful during contests when you need to log several contacts at the same time.

### Name Lock

Lock the operator name to prevent QRZ lookups from overwriting it — handy when the on-air operator differs from the registered callsign holder.

### DX Cluster One-Click Logging

Click any spot in the DX Cluster panel to:
- Fill the callsign, frequency, and mode automatically
- Trigger a QRZ lookup
- Tune your radio to the spotted frequency (if connected)

### Radio Following

With "Follow Radio" enabled (the default), your radio's frequency, mode, and band are tracked in real time. Change frequency on the radio and the Log Entry updates instantly.

---

## Log History

The **Log History** panel shows all your logged contacts in a searchable, sortable table.

### At a Glance

The summary bar at the top shows your totals: **QSOs**, **Countries (DXCC)**, **Grid Squares**, and **QSOs Today**.

### Searching & Filtering

- **Search** by callsign or operator name
- **Filter** by band, mode, or date range
- **Sort** by clicking any column header

### Working with QSOs

- **Click a row** to focus on that callsign — the maps, QRZ profile, and AI chat all update
- **Edit** or **Delete** a QSO using the icons that appear on hover
- **Import** and **Export** ADIF files using the buttons in the header
- **Push to QRZ** to sync selected contacts to your QRZ logbook
