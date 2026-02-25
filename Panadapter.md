# Panadapter (N1MM+ Spectrum Display)

> **Experimental feature** — Tested with Thetis (ANAN / Hermes Lite 2). Other N1MM+ compatible sources should work but are untested.

The Panadapter panel displays a real-time spectrum and waterfall from any application that supports the **N1MM+ Spectrum Display** UDP protocol. See your band activity at a glance and click to tune your radio.

![Panadapter showing spectrum and waterfall on 40m](images/panadapter.jpg)

---

## What You Get

- **Spectrum graph** — Real-time FFT amplitude display across your receiver's bandwidth
- **Waterfall** — Scrolling 2D spectrogram with a black-blue-cyan-green-yellow-red-white colormap
- **Frequency axis** — Auto-scaled MHz labels showing the receiver's span
- **VFO indicator** — Red dashed line showing your current radio frequency
- **Click-to-tune** — Click anywhere on the spectrum or waterfall to tune your radio to that frequency
- **Pause/resume** — Freeze the waterfall to inspect a signal, then resume scrolling

---

## Compatible Sources

The panadapter receives pre-computed FFT data (not raw I/Q) over UDP. Any software that implements the N1MM+ Spectrum Display protocol can drive it:

| Source | Status |
|--------|--------|
| **Thetis** (ANAN / Hermes Lite 2) | Tested |
| FlexRadio SmartSDR | Should work (untested) |
| Icom RS-BA1 / native | Should work (untested) |
| SDRPlay SDRuno | Should work (untested) |
| CW Skimmer | Should work (untested) |
| RTL-SDR (via compatible software) | Should work (untested) |

---

## Setup

### 1. Enable the Spectrum Listener

1. Open **Settings > Spectrum Display**
2. Toggle **Enable Spectrum Listener** on
3. Note the **UDP Listen Port** (default: `13064`)
4. Optionally set **Accept from IP** to restrict packets to a single source machine

### 2. Configure Your Source Application

The source application must send N1MM+ Spectrum Display UDP packets to the IP address of the machine running Log4YM.

#### Thetis Setup

1. In Thetis, go to **Setup > Network**
2. Enable N1MM spectrum/waterfall output
3. Set **Destination IP** to the IP address of your Log4YM machine (e.g. `192.168.1.50`)
4. Set **Destination Port** to `13064` (or whatever you configured in Log4YM)

> **Important:** The default Thetis broadcast address (`255.255.255.255`) does not reliably reach other machines. Use the direct IP address of your Log4YM machine instead.

#### Same Machine

If Thetis and Log4YM are on the same computer, set the destination IP to `127.0.0.1`.

#### Different Machines

If Thetis runs on a separate PC (common with ANAN radios), set the destination IP to the LAN address of the Log4YM machine. Make sure UDP port 13064 is not blocked by a firewall on either machine.

### 3. Add the Panadapter Panel

1. Click the **+** button on any tab bar in Log4YM
2. Search for **Panadapter** or browse the Equipment category
3. Click to add the panel

You should see the spectrum and waterfall appear as soon as both sides are running.

---

## Using the Panadapter

### Click-to-Tune

Click anywhere on the spectrum or waterfall to tune your radio to that frequency. This works with any connected radio (FlexRadio, TCI, or Hamlib).

### Pause / Resume

Click the pause button in the panel header to freeze the waterfall. This is useful for inspecting a specific signal. Click again to resume live scrolling.

### Reading the Display

- **Top portion** — Spectrum line graph showing current signal amplitudes
- **Bottom portion** — Waterfall where time scrolls downward and signal strength is shown by color intensity
- **Red dashed line** — Your radio's current VFO frequency

---

## Settings Reference

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Spectrum Listener** | Off | Start/stop the UDP listener |
| **UDP Listen Port** | `13064` | Port to receive N1MM+ Spectrum Display packets on |
| **Accept from IP** | _(blank)_ | Only accept packets from this IP address. Leave blank to accept from any host. |

See [Settings](Settings) for the full settings reference.

---

## Troubleshooting

### No spectrum data appearing

1. Verify the source application is sending to the correct IP and port
2. Check that the spectrum listener is enabled in Settings
3. If using a source IP filter, make sure it matches the sending machine's address
4. Check your firewall — UDP port 13064 must be open on the Log4YM machine
5. On macOS, you may need to allow incoming connections when prompted

### Waterfall looks noisy or blank

- Make sure the source radio is actually receiving (antenna connected, not in TX)
- Check that the source application's FFT output is enabled and producing data

### Click-to-tune not working

- Verify that your radio is connected in the Rig Control panel
- Click-to-tune works with FlexRadio, TCI, and Hamlib connections
