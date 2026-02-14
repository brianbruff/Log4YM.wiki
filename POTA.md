# POTA (Parks on the Air)

The POTA panel shows currently active Parks on the Air activations in real time.

![POTA Activators](images/pota.png)

---

## Overview

The panel displays a live feed of POTA activator spots with:

| Column | Description |
|--------|-------------|
| **Time** | When the spot was reported, with relative age |
| **Activator** | The activator's callsign |
| **Park** | Park reference (e.g., US-6949, ES-1390) |
| **Freq** | Operating frequency in MHz |
| **Mode** | CW, SSB, FT8, etc. |
| **Location** | State/region codes for the park |
| **Comments** | Spotter comments and signal reports |

Click any row to tune your radio to the activator's frequency and load their callsign into the Log Entry panel.

---

## Map Overlay

POTA activators can be shown on the 2D Map as **green pine tree markers** at their park's geographic location. Toggle the overlay with the map icon in the POTA panel header.

Park coordinates are automatically fetched from the POTA API and cached for 24 hours.

---

## Data Source

Spots are sourced from the POTA API and update automatically. The panel header shows the total number of currently active activations.
