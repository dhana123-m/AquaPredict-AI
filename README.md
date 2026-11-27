# AquaPredict-AI

AI-driven water-level monitoring and prediction platform. This repository contains the project's full-stack structure: ESP32 firmware for a Digital Water Level Recorder (DWLR), backend services, an AI model workspace, a dashboard, database assets, Docker deployment files, and documentation.

> **Current status:** the repository holds the project scaffold and the initial PlatformIO firmware skeleton. Most component folders are placeholders and will be filled in as the system is implemented. Empty folders are kept in Git with `.gitkeep` files so the complete directory structure is preserved.

## Repository structure

| Path | Purpose |
| --- | --- |
| `ai-model/` | Training scripts, datasets, notebooks, and exported models for water-level forecasting |
| `backend/` | API/server code that ingests sensor readings and serves predictions |
| `dashboard/` | Web UI for live monitoring, history, and forecast visualization |
| `database/` | Schemas, migrations, and database setup scripts |
| `docker/` | Container and compose configuration for local/deployed stacks |
| `docs/` | Project documentation, architecture notes, and reports |
| `firmware/AquaPredict-DWLR/` | PlatformIO project for the ESP32-based Digital Water Level Recorder |

## Firmware: AquaPredict-DWLR

- **Platform:** Espressif ESP32 (`esp32dev`)
- **Framework:** Arduino
- **Config:** `firmware/AquaPredict-DWLR/platformio.ini`
- **Source:** `firmware/AquaPredict-DWLR/src/` (application code to be added)
- **Headers:** `firmware/AquaPredict-DWLR/include/`
- **Private libraries:** `firmware/AquaPredict-DWLR/lib/`

### Build and upload

Install [PlatformIO](https://platformio.org/) (VS Code extension or PlatformIO Core CLI), then:

```bash
cd firmware/AquaPredict-DWLR
pio run                  # build the firmware
pio run -t upload        # flash the ESP32 (adjust the port in platformio.ini if needed)
pio device monitor       # open the serial monitor
```

The generated `.pio/` build files and `.vscode/` editor configuration are included in this repository snapshot.

## Intended data flow

1. ESP32 DWLR devices collect water-level readings and publish them.
2. The backend receives, validates, and stores readings in the database.
3. The AI model consumes historical data and generates forecasts.
4. The dashboard presents live levels, history, and predictions to users.

## Getting started with the rest of the stack

The `ai-model/`, `backend/`, `dashboard/`, `database/`, `docker/`, and `docs/` folders are ready for their respective implementations. Add setup instructions and dependency manifests (for example `requirements.txt` or `package.json`) alongside the code in each folder as it is developed.

## License

To be decided.
