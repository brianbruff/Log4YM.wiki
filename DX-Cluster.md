# DX Cluster

The DX Cluster panel gives you a live feed of DX spots from around the world. See what's being worked, click a spot to tune your radio and start logging.

![DX Cluster](images/dx-cluster.png)

---

## Connecting to a Cluster

Open the DX Cluster panel and click the gear icon to set up a connection:

1. Click **Add Cluster**
2. Fill in the details:

| Field | Example |
|-------|---------|
| **Name** | `VE7CC Europe` |
| **Host** | `de.ve7cc.net` |
| **Port** | `23` |
| **Callsign** | Leave blank to use your station callsign |

3. Toggle **Enabled** and optionally **Auto-reconnect**
4. Click **Connect**

### Popular Cluster Nodes

| Name | Host | Port | Coverage |
|------|------|------|----------|
| VE7CC Europe | `de.ve7cc.net` | 23 | Europe |
| VE7CC US | `us.ve7cc.net` | 23 | North America |
| AR-Cluster | `arcluster.reversebeacon.net` | 7000 | Worldwide |

You can connect to **up to 4 clusters** simultaneously. Spots from all connections are merged and duplicates are automatically removed.

---

## Using Spots

The spot feed shows:
- **Time** — When the spot was posted (with an age indicator)
- **DX Call** — The spotted station
- **Frequency / Band / Mode** — Where they're operating
- **Spotter** — Who posted the spot
- **Country** — The DX station's country (with flag)

### Filtering

Use the **Band** and **Mode** dropdowns to show only the spots you care about. You can also type in the search box to find a specific callsign, country, or spotter.

### Clicking a Spot

When you click a spot, several things happen at once:
- The **callsign** fills into the Log Entry
- The **frequency and mode** are set
- A **QRZ lookup** is triggered
- Your **radio tunes** to the frequency (if connected)
- The **maps** show the station's location

---

## Map Overlay

Click the map icon in the DX Cluster header to show spots as markers on the 2D Map. Hover over a marker to see spot details.

---

## How Spots Are Processed

Behind the scenes, Log4YM enhances the raw spot data:

- **Mode detection** — If the spot doesn't include a mode, Log4YM infers it from the frequency (e.g., 14.074 MHz = FT8)
- **Country lookup** — Each callsign is resolved to a DXCC country
- **Deduplication** — Identical spots from multiple cluster connections are merged automatically

Spots are kept in memory only (not saved to the database) to keep things fast and lightweight. The most recent 200 spots are displayed.
