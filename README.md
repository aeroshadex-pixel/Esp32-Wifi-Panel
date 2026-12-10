# ESP32 Wi-Fi Control & Timing Benchmark (`main.py`)

A self-contained MicroPython application for the ESP32 that broadcasts its own Wi-Fi Access Point (`ESP32-Control` at `192.168.4.1`), serves a password-protected browser control panel, scans nearby Wi-Fi networks, runs immediate password checks or bounded character-range attempts using a constant-memory generator, and streams live status updates and attempt logs.

## Features

- **Plug-and-Use AP & Web UI:** Boots into AP mode (`192.168.4.1`) when saved as `:main.py` on ESP32 flash—no terminal required once uploaded.
- **Password-Protected Panel:** Requires a panel password (`PANEL_PASSWORD`, default `admin`) before showing controls.
- **Network Scanner & Target Selection:** Scans nearby SSIDs via `STA_IF` and lets you pick a target network or type one manually.
- **Immediate Single-Password Check:** Test a specific password right away on attempt `#1` without waiting for a range generator.
- **Constant-Memory Odometer Generator:** Yields combinations incrementally across a chosen character set and min/max length without building large lists in RAM.
- **Live Status & Bounded Attempt Log:** Polls `/status` every second to update link state (`CONNECTED` / `DISCONNECTED`), attempt count, elapsed time (`ms`), match info, and the latest `LOG_LIMIT` (default `80`) log lines.

## Hardware & Firmware Requirements

- **Microcontroller:** ESP32 running MicroPython (`network`, `socket`, `time`).
- **Host Tool (for uploading):** `mpremote` (or Thonny / `ampy`).

## Configuration

Edit the top of `main.py` before uploading if you want to customize defaults:

```python
AP_SSID = "ESP32-Control"
AP_PASSWORD = ""         
PANEL_PASSWORD = "admin"  
LOG_LIMIT = 80            
