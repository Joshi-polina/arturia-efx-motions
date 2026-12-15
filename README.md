<h1 align="center">Arturia Efx Motions - Motion Effects Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Arturia Efx Motions - motion effects plugin, multi-effects morphing, LFO modulation, beat-synced processing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Arturia Efx Motions on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Setup Button</h2>

<p align="center">
  <a href="https://joshi-polina.github.io/arturia-efx-motions/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release
​
* Added a Motion Sequencer lane that lets you draw per-step effect amounts across up to 32 steps and sync them to host tempo.
* Fixed an issue where preset morphing could produce a level jump when switching between presets with different effect chain lengths.
* Improved CPU usage on multi-core systems during playback with long LFO cycles and high modulation depths.
* Changed the Morph slider so it snaps to stored morph positions in the preset browser and shows the active preset name in the header.
* Updated the bundled factory preset library to 420 presets with new categories for rhythmic gating and modulated delay.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Motion Sequencer lane, preset morph snapping, CPU improvements |
| 2026.2 | 2026-01-09 | New LFO shapes, beat-sync fixes, preset browser search |
| 2025.6 | 2025-11-21 | Effect chain reordering, undo history for Motion page |
| 2025.4 | 2025-09-30 | Rhythmic gate engine, MIDI learn for Morph slider |
| 2025.2 | 2025-07-14 | Initial motion effects engine, factory preset library |
​
## Core features

* Morph between up to eight effect slots in a single continuous chain.
* Drive any parameter from tempo-synced LFOs with selectable waveforms and phase offsets.
* Apply beat-synced rhythmic processing including gating, stutter, and pattern playback.
* Edit and reorder effect slots directly on the Motion page with per-slot dry/wet control.
* Browse and audition presets with tag filtering, morph positions, and A/B comparison.
* Map external MIDI controllers to macro knobs, the Morph slider, and effect bypass toggles.
* Run as VST3, VST2, and AAX in 64-bit Windows DAWs at sample rates up to 192 kHz.

## Migration from previous versions

Version 2026.3 changes the preset file format to include Motion Sequencer step data. Presets saved in 2025.x still load and play correctly, but step data is empty until you save them again. The settings folder moved from `Documents\Arturia\Efx Motions` to `%APPDATA%\Arturia\Efx Motions`, and the old default random-morph mode was removed in favor of the stored morph positions.

Back up your existing `Documents\Arturia\Efx Motions` folder before upgrading. Install 2026.3 over the previous version, then launch the plugin once so it copies your presets and MIDI mappings into the new `%APPDATA%` location. Resave any presets you want to keep with the Motion Sequencer data, and re-check host automation assignments for the Morph slider.

## FAQ

### Why does my preset sound different after updating to 2026.3?
​
The Morph slider now snaps to stored morph positions instead of interpolating freely, so presets with fixed morph points land on exact values. Drag the slider manually or set the morph mode to free in the Motion page if you need the old behavior.
​
### Can I copy Motion Sequencer patterns between presets?

Yes. Right-click a step in the Motion Sequencer lane and choose Copy Pattern, then paste it into another preset or slot. Patterns are stored per effect slot and carry step count and tempo division with them.

### Does the plugin still respond to MIDI clock from the host?

MIDI clock sync continues to work, and the tempo division menu now includes dotted and triplet values for LFO and gate rates. Enable Sync to Host in the LFO panel and pick a division from the rate menu.

### Where are my MIDI mappings stored now?

MIDI mappings moved to `%APPDATA%\Arturia\Efx Motions\Mappings` as part of the settings folder change. The first launch after upgrading migrates mappings from the old Documents location automatically.

## Notes

Arturia and Efx Motions are trademarks of Arturia. Windows is a trademark of Microsoft Corporation. Version numbers, release dates, and feature details in this document refer to the plugin build distributed for Windows 10 and 11 and may differ from other platforms.

<!-- m:fa4ce023a1 -->

