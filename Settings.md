# Settings

Open Settings with the **gear icon** in the status bar or press **Cmd/Ctrl + ,**.

All settings are saved to MongoDB — they persist across sessions and are never stored in browser localStorage.

![Settings Dialog](images/settings.png)

---

## Station

Your station identity and location.

| Setting | Description |
|---------|-------------|
| **Callsign** | Your amateur radio callsign (required) |
| **Operator Name** | Your name |
| **Grid Square** | Maidenhead locator (4 or 6 characters). Entering a grid square auto-calculates coordinates. |
| **Latitude / Longitude** | Auto-calculated from your grid square, or enter manually. Auto-fill only happens when coordinates are empty or were previously auto-filled — manually entered coordinates are preserved. |
| **City** | Your city or town |
| **Country** | Your country |

---

## QRZ.com

| Setting | Description |
|---------|-------------|
| **Username** | Your QRZ callsign |
| **Password** | Your QRZ password (stored securely) |
| **Enabled** | Toggle callsign lookups on/off |
| **API Key** | QRZ Logbook API key for uploading QSOs |

See [QRZ Integration](QRZ-Integration) for setup details.

---

## Rotator

| Setting | Default | Description |
|---------|---------|-------------|
| **Enabled** | Off | Turn on rotator integration |
| **Rotator Model** | — | Select from 50+ Hamlib-supported models or browse by manufacturer |
| **Connection Type** | Network | Network (TCP to rotctld) or Serial (direct connection) |
| **IP Address** | `127.0.0.1` | rotctld hostname (Network mode) |
| **Port** | `4533` | rotctld port |
| **Polling Interval** | 500ms | How often to read position (100-5000ms) |
| **Rotator ID** | `default` | Identifier for this rotator |

See [Rotator Control](Rotator-Control) for setup details.

---

## Database

![Database Settings](images/settings-database.png)

| Setting | Default | Description |
|---------|---------|-------------|
| **Provider** | Local | **Local** (LiteDB file) or **Cloud** (MongoDB) |
| **Connection String** | — | MongoDB URI (Cloud mode only) |
| **Database Name** | `Log4YM` | Which database to use (Cloud mode only) |

Choose **Local** for zero-setup single-machine use, or **Cloud** to sync across devices via MongoDB.

Click **Test Connection** to verify connectivity, then **Save & Reconnect** to apply changes.

See [Database Setup](Database) for detailed instructions including MongoDB Atlas setup.

---

## Appearance

| Setting | Default | Description |
|---------|---------|-------------|
| **Theme** | Dark | Dark, Light, or System |
| **Compact Mode** | Off | Reduce padding and spacing throughout the UI |

---

## Map

| Setting | Default | Description |
|---------|---------|-------------|
| **Satellite Tracking** | Off | Show amateur radio satellite positions and orbital tracks on the 2D Map |

See [Satellite Tracking](Satellite-Tracking) for details on the satellite overlay.

---

## Header Bar

| Setting | Description |
|---------|-------------|
| **Time Format** | 12-hour or 24-hour for local time |
| **Size Multiplier** | Scale the header from 0.75x to 1.5x |
| **Show Weather** | Display temperature and wind speed |
| **Weather Location** | Coordinates for weather data (defaults to your station location) |

---

## Chat AI

| Setting | Default | Description |
|---------|---------|-------------|
| **Provider** | Anthropic | Anthropic or OpenAI |
| **API Key** | — | Your provider API key (stored securely) |
| **Model** | Claude Sonnet 4.5 | Which AI model to use |
| **Auto-Generate Talk Points** | On | Generate talk points when focusing on a callsign |
| **Include QRZ Profile** | On | Send QRZ data to the AI |
| **Include QSO History** | On | Send previous QSOs with the station |
| **Include Spot Comments** | Off | Include DX cluster comments |

See [AI Assistant](AI-Assistant) for setup details.

---

## Spectrum Display

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Spectrum Listener** | Off | Start/stop the N1MM+ Spectrum Display UDP listener |
| **UDP Listen Port** | `13064` | Port to receive spectrum data on |
| **Accept from IP** | _(blank)_ | Only accept packets from this IP address. Leave blank to accept from any host. |

> **Experimental feature.** Tested with Thetis (ANAN / Hermes Lite 2). Other N1MM+ compatible sources (FlexRadio, Icom, SDRPlay, CW Skimmer, etc.) should work but are untested.

See [Panadapter](Panadapter) for setup instructions and usage details.

---

## About

Shows the current version, license information, and links.
