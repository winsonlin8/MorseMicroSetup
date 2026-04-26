# Morse Micro MM8108 Project (PlatformIO)

This repository contains MM8108 test applications and setup notes for running them in VS Code + PlatformIO.

Official SDK repository: https://github.com/MorseMicro/mm-iot-sdk

## Repository Layout

- `mm-iot-sdk-mm8108/` - local SDK used by this repo
- `ping/` - ping test project
- `udp_iperf/` - UDP iPerf test project
- `Setup Guide/` - Wi-Fi HaLow router/web setup guide
- `mm data analysis/` - Jupyter notebooks and collected CSVs for data rate, power, and penetration analysis

## SDK + Board Setup

The projects are configured for MM8108 EKH05 targets. Supported PlatformIO environments:

- `mm-mm8108-ekh05` (default)
- `mm-mm8108-ekh05-sdio`
- `mm-ekh18-wb55`

Both `ping/platformio.ini` and `udp_iperf/platformio.ini` point to:

- `platform = ${PROJECT_DIR}/../mm-iot-sdk-mm8108`

MM8108 BCF used in both projects (set in each `config.hjson`):

- `$MMIOT_ROOT/morsefirmware/bcf_mf15457.mbin`

## One-Time VS Code / PlatformIO Setup

1. Install VS Code and the PlatformIO extension.
2. Open this repository root in VS Code.
3. In PlatformIO, open either `ping/` or `udp_iperf/` as the active project.
4. Connect the MM8108 board over USB/debug interface.

## Build / Flash / Configstore Workflow

Use this same workflow for both projects. Commands can be run from the terminal or from the **PlatformIO sidebar** in VS Code — each target below appears under the active environment's task list. Replace `mm-mm8108-ekh05` with your environment if different.

### If You Changed Only `config.hjson`

```bash
pio run -e mm-mm8108-ekh05 -t erase_configstore
pio run -e mm-mm8108-ekh05 -t program_configstore
```

In the PlatformIO UI: **Custom** → **Erase Config Store**, then **Custom** → **Program Config Store**.

### If You Changed Only C Source Code

```bash
pio run -e mm-mm8108-ekh05
pio run -e mm-mm8108-ekh05 -t upload
```

In the PlatformIO UI: status bar **Build** (✓), then **Upload** (→). Or use **Upload and Monitor** to flash and open the serial monitor in one step.

### If You Changed Both Code and Config

```bash
pio run -e mm-mm8108-ekh05
pio run -e mm-mm8108-ekh05 -t upload
pio run -e mm-mm8108-ekh05 -t erase_configstore
pio run -e mm-mm8108-ekh05 -t program_configstore
```

## App-Specific Guides

- See `ping/README.md` for ping behavior, tunables, and target IP selection.
- See `udp_iperf/README.md` for iPerf modes, tunables, and server/client IP setup.
- See `Setup Guide/README.md` for router/AP setup.
