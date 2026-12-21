# Vision Tray Counter

A Windows desktop prototype for **vision-based tray counting and product-code verification**. It combines Excel order planning, camera acquisition, ONNX-based detection, a PyQt5 interface and a simulated PLC handshake.

**Repository:** `vision-tray-counter`  
**Technology:** Python, PyQt5, ONNX inference, Excel plans, camera and PLC adapters  
**Visibility:** Public  

[Tiếng Việt — Hướng dẫn gốc](README.vi.md) · [Detailed tray counter guide](tray_counter/README.md)

## What it does

- Imports daily product codes and quantities from an Excel plan.
- Selects a product-specific model and detects target, foreign or low-confidence items in a tray.
- Records tray counts, operator actions, recount history and code-level quantity reconciliation.
- Saves PNG evidence and SQLite records; exports Orders, Trays and Events to Excel.
- Supports simulated camera/PLC workflows for development and provides an adapter interface for future real PLC integration.

## Architecture

```mermaid
flowchart LR
    A[Excel plan] --> B[Code and order manager]
    B --> C[Registry and ONNX model]
    D[Camera] --> E[Inspection worker]
    F[SimPLC trigger] --> E
    C --> E
    E --> G[Tray verification and count]
    G --> H[SQLite and image evidence]
    H --> I[Excel report]
    G --> J[SimPLC result]
```

## Project workflow

Load plan → select product model → acquire image → count tray contents → compare target and observed counts → return result.

## Quick start (Windows)

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

Python 3.11 is recommended. From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

Use the default tray counting mode for new development. The legacy tape-inspection UI is a separate mode:

```powershell
.\.venv\Scripts\python.exe main.py --legacy
```

For the current tray workflow, start with SimCamera and SimPLC. The model registry is initially empty: register a compatible trained ONNX model and configure the required classes before expecting product counts. Refer to the [model contract and configuration guide](tray_counter/README.md).

## Configuration

- [settings.yaml](tray_counter/config/settings.yaml): paths, camera settings and operational options.
- [registry.example.json](tray_counter/config/registry.example.json): example per-code/shared model registry.
- [main_window.ui](tray_counter/app/main_window.ui): Qt Designer form loaded at runtime; preserve the controller's widget object names.

An actual camera SDK/driver is required for the corresponding industrial camera. Confirm the transport, address map, timeouts and safety interlocks before connecting real PLC equipment. The current application does **not** control conveyor mechanics.

## Repository structure

| Path | Purpose |
| --- | --- |
| [tray_counter/](tray_counter/) | Default tray UI, counting, models, order management and simulator |
| [app/](app/) | Shared metadata and legacy inspection application |
| [hardware/](hardware/) | Camera and hardware adapters |
| [data/](data/) | Legacy data utilities |
| [res/](res/) | UI resources and legacy model resources |
| [tests/](tests/) | Software and simulator tests |
| [main.py](main.py) | Application entry point |

## Tests and packaging

```powershell
python -m pip install -r requirements-dev.txt
python -m pytest tests -q
```

The Windows build uses [main.spec](main.spec) and [requirements-build.txt](requirements-build.txt). See the [Vietnamese guide](README.vi.md) for packaging instructions.

## Scope and deployment

This repository implements a prototype; actual model accuracy, real PLC communication and line cycle time require separate validation with representative products and hardware. A legacy BYPASS mode deliberately skips inference and is only for controlled maintenance/testing, not evidence of a successful inspection.

Keep operator records, production images, real model/configuration files, passwords and runtime databases out of public commits. Manager and teaching passwords are provided via deployment environment variables; see the existing guides for setup.

## Verification checklist

Validate known-quantity trays, empty trays, uncertain model outputs, plan mismatches and simulated PLC timeout. Hardware acceptance and timing need separate tests.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
