<div align="center">
  <img src="assets/LiveEEG.png" alt="LiveEEG Logo" width="180">
</div>

# LiveEEG

Open-source EEG viewer (PySide6 + pyqtgraph) whose **USB/serial packet format is fully user-defined**.
Describe your device in a JSON profile - no code changes - and get a commercial-style workstation.

## Run
```bash
pip install -r requirements.txt
python -m liveeeg          # or: pip install .  &&  liveeeg
```
Pick **Demo signal** to try it without hardware.

## Features
* **Packet format editor** - binary (header/footer, counter, offsets, 1-4 byte int / float, endianness, stride) or CSV text; live byte map, test parser, auto-detect from stream, presets, JSON profiles, optional start/stop commands
* **Time-series view** - stacked channels, scroll or sweep mode, adjustable window and sensitivity (auto-scale), DC removal, markers, per-channel show/hide/rename/colour
* **Filters** (causal, real-time) - high-pass, low-pass (Butterworth / Chebyshev I / Bessel, order 1-10), mains notch 50/60 Hz (+2nd harmonic), re-reference (average / single channel, bad channels excluded). Changing a filter instantly re-filters the buffered history
* **Spectrum** (Welch PSD, dB or linear, band shading, peak frequency), **band power** (delta-gamma, absolute or relative, per channel), **spectrogram**
* **Signal quality** per channel (Good / Fair / Poor / Flat / Saturated; heuristic, not impedance)
* **Recording** to CSV (with marker column) or EDF; **playback** of recorded CSV; keyboard markers (keys 1-9, Ctrl+M)
* **Raw packet monitor** with field-annotated hex and a send box; live sample-rate, dropped-packet and resync counters
* Dark / light theme, dockable panels, settings and layout remembered

Shortcuts: `Space` pause, `Ctrl+R` record, `1`-`9` markers, `Ctrl+M` labelled marker.

## Your own device
See [docs/PACKET_FORMAT.md](docs/PACKET_FORMAT.md). Profiles are shared as small JSON files.

## Test
`python -m pytest tests`  (headless: `QT_QPA_PLATFORM=offscreen`)

## Roadmap ideas
Checksum/CRC verification, impedance-check command hooks, topographic maps (electrode positions), LSL output, BDF export, event detection.

## License
MIT (see `LICENSE`). The GUI uses **PySide6** (Qt for Python, LGPL), so LiveEEG can stay MIT and be used in
commercial projects; Qt is dynamically linked via PySide6. Other dependencies: pyqtgraph (MIT), numpy/scipy/pyserial (BSD).

*Not a medical device.*
