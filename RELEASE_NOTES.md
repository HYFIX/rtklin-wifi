# RTK-LINK WIFI — Release Notes

## v1.0.0

RTK-LINK WIFI is a cross-platform (Windows/Mac) desktop utility for provisioning HYFIX devices with Wi-Fi credentials over a USB serial connection.

### Supported devices

- HYFIX MCM100 RTK base station
- HYFIX MCM200 RTK base station
- HYFIX MGW200 RTK base station and RTK rover
- HYFIX GEO-MEASURE RTK rover
- HYFIX GEO-PULSE RTK rover

### What it does

1. **Connect over USB** — lists all detected serial ports and pre-selects the correct one automatically. HYFIX devices enumerate as an FTDI USB-serial adapter with multiple COM ports; the app sorts FTDI ports first and picks the lowest-numbered one, since that's consistently the correct command interface.
2. **Reads device identity** — on connect, automatically queries the device's serial number and firmware version and displays them, along with its current Wi-Fi connection status and IP address once online.
3. **Scans Wi-Fi networks** — lists the Wi-Fi networks visible to the host computer (Windows via `netsh`, macOS via `system_profiler`), so you pick the hotspot from your own machine's view rather than typing an SSID by hand.
4. **Provisions the device** — select a network, enter its password, and the app sends the SSID/password to the device over serial. A live status readout (and a reminder to wait for the Wi-Fi light to turn solid green) confirms when the device has actually joined the network, instead of just trusting that the send succeeded.

### Safety and reliability

- **Identity verification gate** — sending Wi-Fi credentials (or querying live Wi-Fi status) is blocked until the app has confirmed it's actually talking to a genuine device: the serial number must match the expected MAC-derived format, and a firmware version reply must be present. This avoids provisioning attempts against a port that isn't actually the target hardware.
- **Clean, safe logging** — the on-screen activity log shows human-readable status ("Device serial number: ...", "Device Wi-Fi status: ...") rather than the device's raw wire protocol, so the command format used to talk to the hardware isn't exposed just by watching the app run.
- **Correct serial line handling** — the app explicitly disables `hupcl` on the serial connection so opening the port doesn't toggle DTR and trigger an unintended reset on the device's ESP32-based hardware.

### Known limitations

- Windows builds are currently shipped as a portable folder (`win-unpacked`) rather than a signed NSIS installer. Producing a signed installer requires either Windows Developer Mode or an elevated terminal on the build machine, due to a symlink-privilege requirement in the packaging tool's code-signing helper — unrelated to the app itself.
- The exact reply format for `WIFISTATUS` beyond `status,ip` hasn't been fully specified by firmware yet; the app parses it defensively and falls back to showing the raw status text if the format doesn't match.
