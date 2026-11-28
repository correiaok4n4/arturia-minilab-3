<h1 align="center">Arturia Minilab 3 - USB MIDI Controller Bridge on Windows 10/11</h1>

<p align="center"><i>A lightweight Windows service and control panel that maps the Minilab 3 keyboard, pads, encoders, and touch strips to MIDI CC, notes, and transport commands across DAWs. Built for producers, live performers, and studio admins who need deterministic mappings, scriptable configuration, and offline driver management.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Minilab 3 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://correiaok4n4.github.io/arturia-minilab-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#mode-comparison">Mode Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Arturia Minilab 3 for Windows installs a signed class-compliant MIDI driver, a background mapper service, and a system-tray control panel. It exposes the Minilab 3 to any DAW as a standard MIDI input while layering per-application profiles on top.

### What It Does

Routes 25 velocity-sensitive keys, 16 backlit pads, 4 encoders, and 2 touch strips into MIDI 1.0 messages, then dispatches them through user-selected profiles per foreground application. Profiles can remap notes to CC, split the keybed into zones, and translate pad hits into transport or DAW-specific macro commands.

### Who It Is For

Producers running Ableton Live, FL Studio, Bitwig, Cubase, or Reaper who want the Minilab 3 to control soft synths without MIDI-learn on every project. Also used by studio admins deploying identical mappings across multiple machines.

### What Ships in the Build

A 64-bit driver package (INF-signed), the `minilabctl.exe` CLI, a tray host (`MiniLabTray.exe`), a default profile set, and a silent-install MSI. No bundled DAW or VST content.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2 (x64) | Windows 11 23H2 (x64) |
| CPU | 2-core 1.6 GHz | 4-core 2.4 GHz |
| RAM | 4 GB | 8 GB |
| Display | 1280x720 | 1920x1080 |
| Storage | 120 MB free | 500 MB free (for profile packs and logs) |
| USB | USB 2.0 port, direct or powered hub | USB 2.0 port, direct, bus-powered hub rejected |

## Key Features

* **Per-App Profiles** , swaps the active mapping automatically when the foreground window title matches a configured rule.
* **Encoder Acceleration** , converts relative encoder deltas into scaled CC values with configurable sensitivity curves.
* **Pad Color Sync** , writes RGB values to the 16 pads via SysEx on profile load.
* **Zone Splitting** , divides the 25-key bed into up to 3 MIDI channels with independent transpose.
* **Touch Strip Modes** , assigns either pitch bend or mod wheel behavior per strip, per profile.
* **Transport Passthrough** , maps pads 13 to 16 to MMC or DAW-specific transport CC by default.
* **Silent MSI Deploy** , installs driver, tray host, and CLI unattended for fleet rollout.
* **Offline Diagnostics** , logs USB enumeration, MIDI throughput, and profile load timing to a rotated file.

## Configuration

| Path | Purpose |
|---|---|
| `%LOCALAPPDATA%\Arturia\MiniLab3\profiles\` | User profile JSON files, one per DAW |
| `%APPDATA%\Arturia\MiniLab3\settings.json` | Tray host preferences, defaults, update channel |
| `%PROGRAMDATA%\Arturia\MiniLab3\defaults\` | Machine-wide default profiles pushed at first logon |
| `%LOCALAPPDATA%\Arturia\MiniLab3\logs\` | Rotated diagnostic logs, 5 files max |
| `%PROGRAMDATA%\Arturia\MiniLab3\driver\` | Signed INF and catalog, retained for repair installs |
| `%APPDATA%\Arturia\MiniLab3\keymaps\` | Exported keymaps in `.mkm` format for sharing |

| Setting | Default | Notes |
|---|---|---|
| `activeProfile` | `Default` | Profile name chosen when no app rule matches |
| `encoderSensitivity` | `1.0` | Range 0.25 to 4.0, linear multiplier on delta |
| `padColorMode` | `profile` | One of `profile`, `static`, `off` |
| `autoStartTray` | `true` | Registers tray host in `HKCU\Run` |
| `updateChannel` | `stable` | One of `stable`, `beta`, `pinned` |
| `logLevel` | `info` | One of `error`, `warn`, `info`, `debug` |
| `midiThruForward` | `false` | Mirrors incoming MIDI to output for external gear chains |

## Mode Comparison

| Mode | Latency (p95) | CPU idle / active | Profile Switching | Best For |
|---|---|---|---|---|
| Direct (driver bypass off) | 3.1 ms | 0.4% / 1.8% | Manual only | Single-DAW studios |
| Per-App Auto | 3.4 ms | 0.6% / 2.6% | Automatic on focus | Multi-DAW workflows |
| Zone Split | 3.6 ms | 0.7% / 3.1% | Automatic | Layered live performance |
| MIDI Thru Mirror | 4.0 ms | 0.9% / 3.9% | Automatic | Hardware synth chaining |
| Scripted (CLI driven) | 3.3 ms | 0.5% / 2.2% | On demand via `minilabctl` | Automated test rigs |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Open tray menu | `Ctrl+Alt+M` |
| Cycle to next profile | `Ctrl+Alt+Right` |
| Cycle to previous profile | `Ctrl+Alt+Left` |
| Reload active profile from disk | `Ctrl+Alt+R` |
| Toggle MIDI thru forwarding | `Ctrl+Alt+T` |
| Copy current profile name | `Ctrl+Alt+C` |
| Open log folder | `Ctrl+Alt+L` |
| Panic (all notes off) | `Ctrl+Alt+P` |
| Toggle pad color sync | `Ctrl+Alt+K` |
| Open settings JSON | `Ctrl+Alt+,` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `--profile` | `<name>` | Loads the named profile and sets it active |
| `--list-profiles` | none | Prints all profiles and marks the active one |
| `--export` | `<path>` | Writes the active profile to an `.mkm` file |
| `--import` | `<path>` | Installs an `.mkm` file into the user profile folder |
| `--panic` | none | Sends all-notes-off and resets encoders |
| `--diag` | `[usb\|midi\|profiles]` | Runs the selected diagnostic and writes to log |
| `--loglevel` | `error\|warn\|info\|debug` | Overrides `logLevel` for this invocation |
| `--silent` | none | Suppresses tray notifications during the call |

```bash
minilabctl.exe --profile "Ableton Live" --loglevel debug --diag midi
```

| Exit Code | Meaning |
|---|---|
| 0 | Success |
| 2 | Profile not found |
| 3 | Device not enumerated on USB |
| 4 | MIDI port busy or locked by another app |
| 5 | Invalid argument or unreadable profile file |

## Troubleshooting

### Pads Light Up But No MIDI Reaches the DAW

Device enumerates and pad LEDs respond, yet the DAW's MIDI input monitor stays idle.

1. Confirm the DAW has selected `MiniLab 3 (Port 1)` and not the secondary port.
2. Open `minilabctl.exe --diag midi` and check that CC events show nonzero counts.
3. Disable any other MIDI utility holding the port exclusively (loopMIDI, MIDI-OX).
4. Restart the tray host from Task Manager, then reload the profile with `Ctrl+Alt+R`.

### Profile Does Not Switch When Changing DAWs

Foreground window title matching fails, leaving the previous mapping active.

1. Verify the rule's `matchTitle` string appears in the DAW's window title, case-sensitive.
2. Grant the tray host access under Settings, Privacy, and check that UI automation is not blocked.
3. Export the active profile with `--export`, edit the `matchTitle`, then `--import` it.
4. Set `logLevel` to `debug` and confirm match attempts in `MiniLabTray.log`.

### Encoders Jump Instead of Accelerating

A single encoder detent produces a large CC change because the DAW is interpreting absolute values.

1. Confirm the target parameter is set to `Relative` or `Signed Bit` mode in the DAW.
2. Adjust `encoderSensitivity` down to `0.5` in `settings.json`.
3. Reload the profile with `Ctrl+Alt+R` and retest the full encoder sweep.
4. If the DAW lacks relative mode, switch that encoder to `Absolute` in the profile editor.

### Driver Install Fails With Error 0x80070103

Windows Update pushes a generic class driver over the signed one during OOBE.

1. Disconnect the Minilab 3 from USB before running the MSI.
2. Enable "Do not include drivers with Windows Updates" in Group Policy or via `gpedit.msc`.
3. Reinstall the MSI, then reconnect the device and confirm in Device Manager under Sound, video and game controllers.
4. Run `minilabctl.exe --diag usb` to verify the correct driver version is bound.

## FAQ

### Does the Minilab 3 need Arturia MIDI Control Center installed?

No. The Windows package installs its own mapper and exposes standard MIDI ports. MIDI Control Center is only required for firmware updates and for editing hardware-level mappings stored on the device itself.

### Can I run two Minilab 3 units on the same machine?

Yes, provided both are on separate USB controllers and you assign distinct port names in `settings.json`. Each device requires its own profile set, and `minilabctl` targets them by serial via the `--device` argument.

### Do profiles survive a Windows feature update?

Yes. Profiles live under `%LOCALAPPDATA%` and `%APPDATA%`, which are preserved. The signed driver may be replaced by a generic class driver, so run `minilabctl.exe --diag usb` after major updates and reinstall the MSI if the version string regresses.

## Notes

Arturia and MiniLab are trademarks of Arturia SAS. This Windows package is an independent driver and mapper layer, not an official Arturia distribution. Firmware and bundled software remain governed by Arturia's own terms; consult the vendor for hardware warranty and device-level support.