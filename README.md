# uConsole + Radxa CM5 Cyberdeck Setup

Setup scripts and documentation for the ClockworkPi uConsole (Wi-Fi model) powered by the Radxa CM5 (8 GB RAM) and OpenSourceSDRLab AIO V2 expansion board.

## Hardware & Architecture
- **Host Device:** ClockworkPi uConsole Wi-Fi model
- **Compute Module:** Radxa CM5 (8 GB RAM)
- **Expansion Hardware:** OpenSourceSDRLab AIO V2 expansion board

## Features
- **ADS-B Tracking:** Automated installation of `readsb` and `tar1090` web interface with RTL-SDR and SoapySDR hardware checks.
- **Meshtastic LoRa:** Setup and configuration for Meshtastic mesh communication.
- **Local LLM Inference:** Local AI model running via Ollama.

## Scripts & Usage
- `scripts/01-base-packages.sh`: Installs system updates, base dependencies, and build utilities.
- `scripts/02-sdr-adsb.sh`: Checks RTL-SDR / SoapySDR devices and installs `readsb` & `tar1090`.
- `scripts/03-meshtastic-ollama.sh`: Installs Meshtastic CLI/tools and sets up Ollama for local LLM inference.

### Quick Start
```bash
chmod +x scripts/*.sh
./scripts/01-base-packages.sh
./scripts/02-sdr-adsb.sh
./scripts/03-meshtastic-ollama.sh
```

Refer to `configs/NOTES.md` for service configuration details.
