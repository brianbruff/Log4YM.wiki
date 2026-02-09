# Antenna Genius

Log4YM provides native integration with the **4O3A Antenna Genius** automatic antenna switch, allowing you to monitor and control antenna selection from within the logging application.

## Overview

The Antenna Genius is a network-connected antenna switching system that automatically selects the best antenna for your operating frequency. Log4YM discovers these devices on your local network and provides real-time status monitoring and manual antenna selection.

## Setup

No special configuration is required. Antenna Genius devices are **automatically discovered** on your local network via their broadcast protocol.

1. Ensure your Antenna Genius is connected to the same network as the Log4YM server
2. Open the **Antenna Genius** panel
3. Discovered devices will appear automatically

## Antenna Genius Panel

### Device Information

The panel shows for each discovered device:
- **Device Name** - User-configured name
- **Serial Number** - Unique device identifier
- **IP Address** - Network address
- **Firmware Version** - Current firmware
- **Connection Status** - Connected/Disconnected

### Port Status

The Antenna Genius has two radio ports (A and B). For each port, the panel displays:

| Indicator | Description |
|-----------|-------------|
| **Auto** | Whether automatic antenna selection is active |
| **Source** | What's controlling antenna selection |
| **Band** | Current band detected |
| **RX Antenna** | Currently selected receive antenna |
| **TX Antenna** | Currently selected transmit antenna |
| **Transmitting** | TX state indicator |
| **Inhibited** | Whether TX is inhibited |

### Antenna Selection

Click on an antenna to manually select it for a port. The available antennas are shown with their band capabilities:
- TX band mask - Bands the antenna can transmit on
- RX band mask - Bands the antenna can receive on

### Real-Time Updates

All port changes (band changes, antenna switches, TX/RX transitions) are broadcast in real-time via SignalR, so the panel stays current without polling.

## Multiple Devices

If you have multiple Antenna Genius units, each will be discovered and displayed separately. You can monitor and control all of them from the same panel.
