<h1 align="center">Slate Digital Fg Stress 2 - Analog Compression & Saturation Plugin for Windows 10/11</h1>

<p align="center"><i>Slate Digital Fg Stress 2 is a Windows VST3/AAX processor for DAW sessions, combining analog-modeled compression with harmonic saturation. This page documents the engine modes, configuration paths, CLI helper flags, and Windows-specific troubleshooting for mix and mastering engineers.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0891b2?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Slate Digital Fg Stress 2 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://bigwolfhill97.github.io/slate-digital-fg-stress-2/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#engine-comparison">Engine Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Fg Stress 2 is a 64-bit audio effect that runs inside a host DAW. It applies a modeled compressor stage followed by a saturation stage, with an emphasis on transient punch and harmonic color.

### What It Does

The plugin processes an incoming stereo or mono signal through a gain-reduction detector, a modeled VCA knee, and a post-stage harmonic generator. Attack, release, and mix blend operate in real time; the saturation stage adds 2nd and 3rd order content that is selectable per mode.

### Who It Is For

Mix engineers tracking drums and vocals, and mastering engineers who need bus-level glue, are the primary users. It also suits producers who want a single processor that covers both dynamics and harmonic density on a full mix bus.

### What Ships in the Build

The installer deploys VST3 and AAX plugin binaries, a shared preset library, an offline license activation utility, and a small `fgstress2-cli.exe` helper used for rescan and render diagnostics. See Configuration for the on-disk layout.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (64-bit) | Windows 11 23H2 (64-bit) |
| CPU | 4-core x86-64, SSE4.2 | 8-core x86-64, AVX2 |
| RAM | 8 GB | 16 GB |
| GPU or display | 1280x720, OpenGL 2.1 | 1920x1080, OpenGL 3.3 |
| Storage | 500 MB free on system drive | 2 GB free on SSD |
| Host format | VST3 or AAX 64-bit host | VST3 in a 96 kHz session |

## Key Features

* **Dual-stage topology** , routes signal through compressor then saturator with independent level trims.
* **Three saturation modes** , select between tape, console, and tube harmonic profiles without leaving the plugin.
* **Oversampling toggle** , runs the internal chain at 2x or 4x to reduce aliasing on aggressive settings.
* **Sidechain high-pass** , filters detector input from 20 Hz to 500 Hz to preserve low-end punch.
* **Auto-gain compensation** , matches output loudness to input when compression is engaged.
* **A/B snapshot slots** , store two parameter states and crossfade between them.
* **Preset browser** , filters factory and user presets by category and search string.
* **Offline render parity** , produces bit-identical output between real-time and offline bounces.

## Configuration

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\SlateDigital\FgStress2\presets\` | Factory preset bank, read-only after install |
| `%APPDATA%\SlateDigital\FgStress2\user-presets\` | User-saved presets and A/B snapshots |
| `%LOCALAPPDATA%\SlateDigital\FgStress2\logs\` | Runtime logs, rotated at 10 MB |
| `%LOCALAPPDATA%\SlateDigital\FgStress2\settings.json` | Plugin-global preferences written by the GUI |
| `%PROGRAMDATA%\SlateDigital\FgStress2\license\` | Activation token and machine fingerprint |
| `%LOCALAPPDATA%\SlateDigital\FgStress2\cache\` | Compiled shader and IR caches, safe to delete |

| Setting | Default | Notes |
|---|---|---|
| Oversampling | 2x | Switch to 4x for mastering; raises CPU roughly 40% |
| Sidechain HPF | 20 Hz | Raise to 120-200 Hz on drum bus material |
| Auto-gain | On | Disable for deliberate level rides |
| Update channel | Stable | `Beta` exposes prerelease builds in the updater |
| Log level | Info | Set to `Debug` only during support sessions |
| Telemetry | Disabled | Opt-in only; no audio or session data collected |
| A/B crossfade time | 250 ms | Range 0-2000 ms in settings.json |

## Engine Comparison

| Engine Mode | Harmonic Order | Approx. CPU (stereo, 48 kHz) | Latency (samples) | Best For |
|---|---|---|---|---|
| Clean Comp | 2nd only | 3.1% | 0 | Transparent bus control |
| Tape | 2nd + 3rd | 5.4% | 0 | Drum bus punch |
| Console | 3rd dominant | 6.8% | 0 | Vocal presence |
| Tube | 2nd dominant, soft clip | 7.9% | 0 | Mastering glue |

Numeric CPU figures measured on an 8-core reference host at 2x oversampling and average reported by the plugin's performance meter.

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Toggle bypass | `Ctrl+B` |
| Toggle A/B snapshot | `Ctrl+Tab` |
| Copy current snapshot to other slot | `Ctrl+Shift+Tab` |
| Reset selected parameter | `Alt+Click` on control |
| Fine adjust parameter | `Shift+Drag` |
| Open preset browser | `Ctrl+P` |
| Step through presets | `Ctrl+Page Up` / `Ctrl+Page Down` |
| Toggle oversampling | `Ctrl+O` |
| Capture screenshot to cache folder | `Ctrl+Shift+S` |
| Open settings.json in editor | `Ctrl+,` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--scan` | `<plugin-dir>` | Rescan VST3 directory and refresh host cache |
| `--render` | `<input.wav> <output.wav>` | Offline render through current preset |
| `--preset` | `<name-or-path>` | Select preset for `--render` |
| `--oversample` | `1x\|2x\|4x` | Override oversampling for offline jobs |
| `--report` | `<out.json>` | Write render diagnostics and peak stats |
| `--activate` | `<token-file>` | Apply offline activation token |
| `--log-level` | `info\|debug\|trace` | Set verbosity for the invocation |
| `--version` | none | Print build and plugin format versions |

```bash
fgstress2-cli.exe --render "C:\Sessions\mix.wav" "C:\Sessions\mix_fg.wav" --preset "Master Glue" --oversample 4x --report "C:\Sessions\render.json"
```

| Exit Code | Meaning |
|---|---|
| 0 | Success |
| 2 | Invalid argument or missing file |
| 3 | License activation failed |
| 4 | Render aborted by host or device loss |

## Troubleshooting

### Plugin Not Listed in DAW After Install

The host scans a different VST3 folder than the installer targeted.

1. Confirm `FgStress2.vst3` exists under `C:\Program Files\Common Files\VST3\`.
2. In the DAW, rescan the VST3 path, not the legacy VST2 path.
3. Run `fgstress2-cli.exe --scan "C:\Program Files\Common Files\VST3"`.
4. Fully close and relaunch the host so the plugin cache rebuilds.

### Crackling or Dropouts at 4x Oversampling

CPU headroom is exhausted, usually on stacked instances across a mix bus.

1. Lower oversampling to 2x via `Ctrl+O`.
2. Freeze or render upstream tracks feeding the plugin.
3. Raise the DAW buffer to 512 or 1024 samples.
4. Check Task Manager for a single core pegged at 100%, which indicates an unbalanced load.

### GUI Renders Blank or Flickers

The OpenGL context failed to initialize on the host's graphics driver.

1. Update the GPU driver to the current vendor release.
2. In `settings.json`, set `"renderer": "software"` and reload the plugin.
3. Remove the shader cache folder under `%LOCALAPPDATA%\SlateDigital\FgStress2\cache\`.
4. Test in a second host to confirm whether the issue is host-specific.

### Activation Fails Offline

The machine fingerprint changed after a hardware swap or Windows reinstall.

1. Retrieve the token file from `%PROGRAMDATA%\SlateDigital\FgStress2\license\`.
2. Run `fgstress2-cli.exe --activate "<token-file>"` from an elevated prompt.
3. If the fingerprint mismatch is reported, request a fresh token from the vendor portal.
4. Restart the DAW and verify the plugin shows "Activated" in its About panel.

## FAQ

### Does Fg Stress 2 change my audio when bypassed?

No. Bypass routes the dry signal through unchanged, with no latency compensation applied. Confirm the bypass state with `Ctrl+B` and the LED indicator on the plugin header.

### Can I run Fg Stress 2 on a mix bus alongside other Slate plugins?

Yes. The plugin declares zero additional latency, so it can sit anywhere in the chain without shifting timing. Watch CPU when stacking multiple instances with 4x oversampling enabled.

### What is the difference between Tape and Console modes?

Tape emphasizes 2nd-order harmonics for low-end weight and drum body. Console leans on 3rd-order content for midrange presence and is the more aggressive option on vocals and guitars.

## Notes

Slate Digital and Fg Stress 2 are trademarks of their respective owners. This documentation describes the Windows 10/11 build only; macOS behavior and feature parity may differ. Refer to the vendor's official release notes for build-specific changes.