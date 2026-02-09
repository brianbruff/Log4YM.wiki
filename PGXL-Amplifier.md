# PGXL Amplifier

Log4YM provides monitoring and control for the **Expert Electronics PGXL** solid-state amplifier.

## Overview

The PGXL amplifier is a network-connected linear amplifier. Log4YM discovers it automatically on your network and provides real-time meter readings, operating mode control, and TCI radio pairing.

## Setup

Like the Antenna Genius, no special configuration is needed:

1. Ensure the PGXL is on the same network as the Log4YM server
2. Open the **PGXL Amplifier** panel
3. The device will be discovered automatically

## PGXL Panel

### Meters Display

The panel shows real-time meter readings:

| Meter | Description | Unit |
|-------|-------------|------|
| **Forward Power** | Output power | dBm / Watts |
| **Return Loss** | Reflected power | dB |
| **SWR** | Standing Wave Ratio | Ratio |
| **Drive Power** | Input drive level | dBm |
| **PA Current** | Power amplifier current draw | Amps |
| **Temperature** | Amplifier temperature | Celsius |

### Status Indicators

| Indicator | Description |
|-----------|-------------|
| **Operating** | Whether the amplifier is in Operate mode |
| **Transmitting** | Active TX state |
| **Band** | Current operating band |
| **Bias A / Bias B** | Bias settings for each PA module |

### Controls

- **Operate** - Switch to Operate mode (amplifier active)
- **Standby** - Switch to Standby mode (amplifier bypassed)

### Alert Indicators

The panel highlights warning conditions:
- **High SWR** - SWR exceeds safe threshold
- **Over Temperature** - Amplifier is too hot
- **Over Current** - PA current exceeds limit

## TCI Radio Pairing

If you're using a TCI-compatible radio (Expert Electronics SunSDR, MB1, etc.), you can pair the PGXL with a TCI radio instance:

- **Side A** - Link to TCI instance for coordinated operation
- **Side B** - Link to a second TCI instance (if applicable)

The pairing configuration persists between sessions. You can also disable the pairing from the panel.

## FlexRadio Integration

For stations using both FlexRadio and PGXL, you can disable the FlexRadio slice pairing to prevent conflicts with the TCI pairing.
