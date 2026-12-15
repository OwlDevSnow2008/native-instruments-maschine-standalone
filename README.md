<h1 align="center">Native Instruments Maschine Standalone - Groove Production Workstation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat" alt="Release 2026"></p>

<p align="center"><i>Native Instruments Maschine Standalone - beat production software, pad controller, step sequencer, sampling engine</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Native Instruments Maschine Standalone on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://owldevsnow2008.github.io/native-instruments-maschine-standalone/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a per-pad choke group editor in the Sounds tab so linked pads cut each other without leaving the hardware view.
* Fixed an audio dropout that occurred when switching Sample Rate from 44.1 kHz to 48 kHz while the sequencer was running.
* Improved browser indexing so large user sample libraries scan roughly 30 percent faster on first launch.
* Removed the legacy MASCHINE 1.x project importer from the File menu; those projects now open through the migration assistant only.
* Updated the bundled ASIO driver dependency to version 2.4.1 for reduced latency on USB audio interfaces.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 3.6.2 | 2026-02-11 | Pad choke groups, faster sample scanning, ASIO driver 2.4.1 |
| 3.6.1 | 2026-01-08 | Sequencer timing fix, browser tag filtering, MIDI clock sync |
| 3.6.0 | 2025-11-19 | New Scene arrangement view, 16-slot effects racks |
| 3.5.4 | 2025-10-02 | Crash fix on project close, WAV export metadata |
| 3.5.3 | 2025-09-15 | Sampling engine buffer tuning, pad sensitivity presets |

## Core features

* 16 velocity-sensitive pads with per-pad color feedback and pressure curves.
* Built-in step sequencer with variable step length, swing, and per-step parameter locks.
* Sampling engine supporting 16-bit and 24-bit WAV, AIFF, and MP3 input.
* Pattern and Scene arrangement with drag-and-drop clip reordering.
* Real-time effects racks with reverb, delay, compressor, and filter modules.
* MIDI in and out with external clock sync and program change mapping.
* Project export to WAV stems and MIDI file per Scene.
* Controller mapping editor for third-party USB MIDI pads.

## Migration from previous versions

Version 3.6 stores project metadata in a new `projects.db` index inside the user content folder, and the old per-project `.mpx` metadata sidecar files are no longer written. Projects saved in 3.5 and earlier still open, but they are converted to the new format on first save, and that conversion cannot be reversed. Pad sensitivity presets have moved from the global preferences file into per-controller profiles, so custom curves defined in 3.5 need to be re-entered once.

Before upgrading, back up the content folder at `C:\Users\<you>\Documents\Native Instruments\User Content` to an external drive. After installing 3.6.2, launch the migration assistant from the Help menu and point it at that backup; it imports your sample library, project files, and MIDI mappings in one pass. Keep the backup until you have confirmed that a converted project opens and plays back correctly.

## FAQ

### Does the sequencer support odd time signatures?

Yes. Set the step count per pattern in the Pattern Settings panel, and steps can be any length from 1 to 64, so 3/4, 5/4, and 7/8 patterns work without changing the global time signature.

### Can I use my own WAV files as pads?
​
Yes. Drag WAV or AIFF files from the Windows Explorer window onto any pad in the Sounds tab, or add them through the browser and assign them to a group.

### Why does my project open with silent pads after migrating?

Converted 3.5 projects may reference sample paths from an old content folder location. Open the Pool panel, choose Relink Samples, and select the backups folder; all missing files resolve in one step.

### Does MIDI clock sync work with external hardware?

Yes. Enable MIDI Clock Out in the MIDI Settings panel and pick the output port; the project tempo drives the external device, and incoming clock can be set as the master instead.

## Notes

Maschine, Maschine Standalone, and Native Instruments are trademarks or registered trademarks of Native Instruments GmbH. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. This page is an independent release-notes reference and is not affiliated with or endorsed by Native Instruments.

<!-- m:3b4ad916ad -->
