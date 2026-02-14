# Space Weather & Data

Log4YM provides real-time propagation data and external information feeds to help you make the most of band conditions.

![Propagation Heatmap](images/propagation.png)

---

## Space Weather

### In the Header Bar

Three key propagation indices are always visible in the header bar, updated every 15 minutes:

| Index | What It Means | Good Values |
|-------|--------------|-------------|
| **SFI** (Solar Flux Index) | Higher = better HF propagation | Above 100 |
| **K** (K-Index) | Lower = quieter geomagnetic conditions | 0-2 |
| **SSN** (Sunspot Number) | Higher = more ionization | Above 50 |

Values are color-coded: **green** (good), **yellow** (moderate), **red** (poor/storm).

Data comes from NOAA Space Weather Prediction Center with a fallback to the HamQSL feed.

### Solar Panel

The dedicated **Solar** panel provides a larger display with additional context.

---

## Weather

The header bar can optionally show your local **temperature** and **wind speed**, powered by the free Open-Meteo API (no API key needed). Enable it in **Settings > Header Bar > Show Weather**.

---

## DXpeditions

The **DXpeditions** panel tracks active and upcoming amateur radio DXpeditions, sourced from the NG3K ADXO database. It shows the top 50 operations with entity, callsign, dates, and operator information.

---

## Contests

The **Contests** panel shows:

- **Upcoming contests** — Events in the next 7 days with dates and exchange requirements
- **Live contests** — Contests currently in progress, so you know what activity to expect on the bands

---

## POTA (Parks on the Air)

The **POTA** panel shows currently active Parks on the Air activations with callsign, frequency, mode, and park details. POTA activators are plotted as **green pine tree markers** on the 2D Map with their geographic park locations. Park coordinates are automatically enriched from the POTA API and cached for 24 hours to minimize API calls.

---

## DX News

The 2D Map includes a scrolling **DX News** ticker at the bottom, showing the latest headlines about DXpeditions and amateur radio activities sourced from dxnews.com.
