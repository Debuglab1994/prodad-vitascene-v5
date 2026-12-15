<h1 align="center">Prodad Vitascene V5 - Video Effects Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2563eb?style=flat" alt="Release 2026"></p>

<p align="center"><i>Prodad Vitascene V5 - video transitions, filter presets, GPU effects, keyframe animation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Prodad Vitascene V5 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Download for Windows 10/11</h2>

<p align="center">
  <a href="https://debuglab1994.github.io/prodad-vitascene-v5/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added 34 new transition presets in the Light Leaks and Film Burns categories, available from the Effects Browser.
* Fixed a crash when applying GPU-accelerated glow to 10-bit HEVC footage in timeline preview.
* Improved keyframe editor responsiveness when scrubbing clips longer than 30 minutes.
* Updated the bundled OFX host bridge to version 4.2 for wider host compatibility.
* Removed the legacy 32-bit render path and dropped support for project files saved before version 4.0.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 5.2.0 | 2026-02-18 | 34 new presets, GPU glow fix, keyframe editor speed |
| 5.1.2 | 2026-01-27 | Color grading fixes, preset search, export speed |
| 5.1.1 | 2025-12-09 | Memory leak fixed, OFX bridge update, UI scaling |
| 5.1.0 | 2025-11-11 | 500+ preset library, batch apply, mask controls |
| 5.0.3 | 2025-10-02 | Startup crash fix, LUT import path corrected |

## Core features

* Includes over 500 transitions and filter presets organized into browsable categories.
* Uses GPU acceleration for real-time preview of effects at half and full resolution.
* Supports keyframe animation of transition parameters, masks, and filter intensity.
* Works as an OFX plugin inside common Windows editing hosts and compositors.
* Offers blend modes, edge feathering, and light direction controls on every transition.
* Supports importing custom LUTs and exporting favorite presets between machines.
* Renders effects at up to 4K resolution with 8-bit and 10-bit color pipelines.
* Saves applied effects as reusable stacks for repeated use across a project.

## Migration from previous versions

Version 5 uses a new preset file format (.vsp5) and stores user settings under the shared AppData location instead of the old per-user folder. Presets created in version 4 and earlier are read only and cannot be edited in place, and the old 32-bit render path is no longer available, so projects that relied on it will re-render through the GPU path.

Before upgrading, export your custom presets from the Preset Manager and copy the old settings folder to a backup location. After installing V5, run the Import Legacy Presets command from the Preset Manager to convert them to .vsp5, then confirm your host application scans the new plugin folder before opening existing projects.
​
## FAQ

### Can I keep Vitascene V4 installed alongside V5?

Yes. The two versions install into separate plugin folders, so a host can list both, though only one should be enabled per project to avoid conflicting parameter names.

### Which editing hosts detect the V5 plugin automatically?
​
Any OFX-compatible Windows host that supports plugin rescanning will list Vitascene V5 after a restart. Hosts that cache plugin lists may need a manual refresh from their effects settings.

### Why do my old custom transitions appear grayed out?

They are legacy entries displayed for reference. Convert them with Import Legacy Presets in the Preset Manager, and the converted copies become fully editable.

### Does GPU acceleration require a specific render setting in my host?

If your host offers a choice between software and GPU processing, select GPU. Vitascene V5 falls back to software rendering automatically when the host forces CPU mode.

## Notes
​
Prodad and Vitascene are trademarks of ProDAD GmbH. Plugin compatibility depends on the host application's OFX implementation and its supported plugin versions. Refer to the vendor documentation for licensing terms.

<!-- m:58d7aa83b7 -->

