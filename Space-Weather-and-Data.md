# Space Weather & Data

Log4YM provides real-time propagation data and external information feeds to help you make the most of band conditions.

## Space Weather

### Header Bar Display

The header bar shows three key propagation indices, updated every 15 minutes:

| Index | Full Name | Good Values | Source |
|-------|-----------|-------------|--------|
| **SFI** | Solar Flux Index | Higher = better HF propagation (>100 is good) | NOAA SWPC |
| **K** | Planetary K-Index | Lower = quieter geomagnetic conditions (0-2 is good) | NOAA SWPC |
| **SSN** | Sunspot Number | Higher = more ionization, better HF (>50 is good) | NOAA SWPC |

### Color Coding

Values are color-coded to quickly indicate conditions:
- **Green** - Good conditions
- **Yellow** - Moderate conditions
- **Red** - Poor conditions or geomagnetic storms

### Solar Panel

The dedicated **Solar Panel** plugin provides a larger display of space weather data with additional context.

### Data Sources

- **Primary**: NOAA Space Weather Prediction Center
- **Fallback**: HamQSL XML feed (if NOAA is unavailable)
- **Cache**: 15-minute TTL to avoid excessive API calls

## Weather Display

The header bar optionally shows local weather:

| Data | Description |
|------|-------------|
| **Temperature** | Current temperature at your station location |
| **Wind Speed** | Current wind speed |

Weather data comes from the **Open-Meteo API** (free, no API key required) based on your station coordinates configured in Settings.

Enable weather display in **Settings > Header > Show Weather**.

## DXpeditions

The **DXpeditions** panel tracks active and upcoming amateur radio DXpeditions:

- Sourced from the NG3K ADXO (Announced DX Operations) database
- Shows the top 50 active/upcoming operations
- Displays entity, callsign, dates, and operator information
- 30-minute cache to reduce API load

## Contests

The **Contests** panel shows:

### Upcoming Contests
- Lists contests happening in the next 7 days (configurable)
- Shows contest name, dates, and exchange requirements

### Live Contests
- Highlights contests that are currently in progress
- Useful for knowing what activity to expect on the bands

## POTA (Parks on the Air)

The **POTA** panel displays currently active Parks on the Air activations:

| Field | Description |
|-------|-------------|
| **Callsign** | Activator's callsign |
| **Frequency** | Spotted frequency |
| **Mode** | Operating mode |
| **Park** | Park reference and name |
| **Grid** | Park grid square |
| **Location** | Latitude/longitude for map display |

POTA spots can optionally be displayed on the 2D map as green triangle markers.

Data comes from the official POTA API.

## DX News

A **DX News** ticker can display headlines from dxnews.com, keeping you informed about the latest DX activities and announcements.
