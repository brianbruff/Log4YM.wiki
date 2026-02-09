# Radio Control

Log4YM supports three methods for connecting to your transceiver for CAT (Computer Aided Transceiver) control:

1. **FlexRadio SmartLink** - Network discovery for FlexRadio SDRs
2. **TCI (Transceiver Control Interface)** - For Expert Electronics radios (SunSDR2 DX, MB1, etc.)
3. **Hamlib** - Universal radio control via serial or network (supports 300+ radio models)

## Rig Control Panel

The **Rig Control** panel provides a unified interface for discovering, connecting, and monitoring radios.

### Radio States

When connected, the panel shows:
- **Frequency** - Current VFO frequency
- **Mode** - Current operating mode (SSB, CW, FT8, etc.)
- **Band** - Derived from frequency
- **TX State** - Transmitting / Receiving indicator

## FlexRadio SmartLink

### Supported Models

- FLEX-5100, FLEX-5200 (Aurora series)
- FLEX-6400, FLEX-6400M, FLEX-6600, FLEX-6600M, FLEX-6700 (Signature series)
- FLEX-8400, FLEX-8600 (Maestro series)

### Setup

1. Open the **Rig Control** panel
2. FlexRadio discovery runs automatically on the local network
3. Discovered radios appear in the list with model, IP, and nickname
4. Click **Connect** to establish a connection

### Slice Selection

FlexRadio SDRs support multiple slices (A, B, C, D). After connecting:
- Available slices are listed with their frequency and mode
- Select which slice to monitor for frequency/mode tracking
- The active slice's frequency drives the Log Entry auto-population

### SmartUnlink Panel

The dedicated **SmartUnlink** panel provides:
- Radio enable/disable toggles
- IP address and model display
- Multi-radio management for stations with multiple FlexRadio units

## TCI (Expert Electronics)

### Supported Radios

Any radio using the TCI protocol, including:
- SunSDR2 DX
- SunSDR2 PRO
- MB1
- Other Expert Electronics SDRs

### Setup

1. Open **Settings > Radio**
2. Under TCI, enter:
   - **Host**: IP of the TCI server (usually `localhost`)
   - **Port**: TCI port (default `50001`)
   - **Name**: Friendly name for the radio
3. Enable **Auto Connect** if desired
4. Click **Connect** in the Rig Control panel

### Instance Selection

TCI supports multiple instances (similar to FlexRadio slices). Select which instance to monitor after connecting.

## Hamlib

Hamlib is a universal library supporting 300+ radio models via serial ports or network connections.

### Setup

1. Open the **Rig Control** panel
2. Click **Add Hamlib Rig**
3. Select your radio model from the searchable dropdown
4. Configure the connection:

**Serial Connection:**

| Setting | Description | Default |
|---------|-------------|---------|
| Serial Port | COM port / device path | Auto-detected |
| Baud Rate | Communication speed | 9600 |
| Data Bits | 5, 6, 7, or 8 | 8 |
| Stop Bits | 1 or 2 | 1 |
| Flow Control | None, Hardware, Software | None |
| Parity | None, Even, Odd, Mark, Space | None |
| PTT Type | None, Rig, DTR, RTS | Rig |

**Network Connection:**

| Setting | Description | Default |
|---------|-------------|---------|
| Hostname | rigctld host | `localhost` |
| Port | rigctld port | `4532` |

### Polling Options

Configure which parameters to poll:

| Option | Description | Default |
|--------|-------------|---------|
| Get Frequency | Poll VFO frequency | Yes |
| Get Mode | Poll operating mode | Yes |
| Get VFO | Poll active VFO | Yes |
| Get PTT | Poll transmit state | Yes |
| Get Power | Poll output power | No |
| Get RIT/XIT | Poll RIT/XIT offset | No |
| Get Key Speed | Poll CW keyer speed | No |
| Poll Interval | Polling rate in ms | 250ms |

### Native Hamlib Library

Log4YM includes native Hamlib bindings for:
- **Windows** (x64/x86)
- **macOS** (ARM64/x64)
- **Linux** (x64)

This provides direct access to the Hamlib rig database and capabilities without requiring external `rigctld` to be running.

## Radio Following

When a radio is connected and "Follow Radio" is enabled in **Settings > Radio**:

- The Log Entry frequency updates in real-time
- Mode changes are tracked automatically
- Band is derived from the current frequency
- When you click a DX cluster spot, the radio tunes to that frequency

### Auto-Reconnect

Enable **Auto Reconnect** in Settings to automatically re-establish the radio connection if it drops. The system will attempt reconnection with exponential backoff.

### Auto-Connect

Set an **Auto-Connect Rig ID** to automatically connect to a specific radio on startup.

## PGXL Amplifier Linking

The PGXL Amplifier can be linked to a TCI radio instance for coordinated band tracking. See [PGXL Amplifier](PGXL-Amplifier) for details.
