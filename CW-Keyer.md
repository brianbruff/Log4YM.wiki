# CW Keyer

Log4YM includes a built-in **CW Keyer** panel for sending Morse code through your connected radio. It supports manual and auto-transmit modes, adjustable speed, and customizable quick macros.

![CW Keyer Panel](images/cw-keyer.png)

---

## Requirements

A radio must be connected via the **Rig** panel (TCI or Hamlib). The CW Keyer routes messages through the connected radio's CW keying interface.

---

## Using the CW Keyer

### Transmission Modes

- **Manual transmit** — Type your message, then click **Transmit** to send it
- **Transmit as you type** — Enable the checkbox to auto-send your message after a 500ms pause. Useful for rapid contest exchanges

### Speed Control

Adjust sending speed from **5 to 60 WPM** using:

- The slider for quick adjustments
- The numeric input for precise values

Speed syncs in real time with your radio.

### Transmit / Stop

- **Transmit** — Sends the current message text as CW
- **Stop** — Halts transmission immediately

A keying status indicator shows when the radio is actively transmitting.

---

## Quick Macros

Six pre-configured macro buttons appear below the message area for common CW exchanges:

| Macro | Default Text |
|-------|-------------|
| **CQ** | `CQ CQ CQ DE {MYCALL} {MYCALL} K` |
| **599** | `TU 599 {MYGRID} {MYGRID} K` |
| **QRZ** | `{MYCALL} QRZ` |
| **73** | `73 GL {MYCALL} SK` |
| **AGN** | `AGN PSE` |
| **QSL** | `QSL TU 73` |

### Variable Substitution

Macros support these variables that are automatically replaced:

| Variable | Replaced With |
|----------|--------------|
| `{MYCALL}` | Your station callsign |
| `{MYGRID}` | Your grid square |

### Editing Macros

Click the **gear icon** in the panel header to open the macro editor. You can customize the text for each of the six macro buttons.

---

## Multi-Radio Support

The CW Keyer automatically detects and connects to your active radio. If multiple radios are configured, it uses the currently selected one from the Rig panel.
