# Radio Control

Log4YM can connect to your transceiver for automatic frequency and mode tracking. Three connection methods are supported:

- **TCI** — For Expert Electronics radios (SunSDR2, MB1, etc.)
- **Hamlib** — Universal support for 300+ radio models via serial or network

---


## TCI (Expert Electronics)

### Supported Radios

Any radio with TCI support: SunSDR2 DX, SunSDR2 PRO, MB1, and other Expert Electronics SDRs.

### How to Connect

1. Go to **Settings > Radio > TCI**
2. Enter the **Host** (usually `localhost`), **Port** (default `50001`), and a **Name**
3. Enable **Auto Connect** if you want it to connect on startup
4. Click **Connect** in the Rig Control panel

---

## Hamlib

Hamlib supports over 300 radio models through serial ports or network connections.

### How to Connect

1. Open the **Rig Control** panel
2. Click **Add Hamlib Rig**
3. Search for your radio model in the dropdown
4. Configure the connection:

**For serial connections** — Choose your COM port, baud rate, and serial parameters.

**For network connections** — Enter the `rigctld` hostname and port (default `localhost:4532`).
Flex Radio should use 'Flex Radio Stable 6xxxxx' and use the network port (Not COM!)

Log4YM includes native Hamlib libraries for Windows, macOS, and Linux, so you don't need to install anything separately.

---

## Radio Following

Once connected, enable **Follow Radio** (it's on by default) and your Log Entry will track your radio in real time:

- **Frequency** updates as you tune
- **Mode** changes automatically (SSB, CW, FT8, etc.)
- **Band** is derived from the frequency

When you click a DX cluster spot, the radio tunes to that frequency automatically.

### Auto-Reconnect

Enable **Auto Reconnect** in settings to automatically re-establish the connection if it drops.
