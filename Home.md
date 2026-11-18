<h1 align="center">A Tribute to the IBM PC110</h1>

<p align="center">
  <strong>Understand the hardware. Preserve the evidence. Experience the machine.</strong><br />
  The field guide to the 1995 palm-sized PC, its reconstructed electronics, and PC110 Atlas.
</p>

<p align="center">
  <a href="https://apps.apple.com/us/app/pc-110/id6801404183"><img width="144" height="48" align="middle" alt="Download on the App Store" src="https://toolbox.marketingtools.apple.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" /></a>&nbsp;&nbsp;
  <a href="https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas"><img width="162" height="48" align="middle" alt="Get it on Google Play" src="https://raw.githubusercontent.com/ahmadexp/Open-Source-PC110/main/Docs/branding/google-play-badge.svg" /></a>&nbsp;&nbsp;
  <a href="https://apps.microsoft.com/detail/9P4QHSVPL2VF"><img width="133" height="48" align="middle" alt="Get PC110 Atlas from the Microsoft Store" src="https://raw.githubusercontent.com/ahmadexp/Open-Source-PC110/main/Docs/branding/microsoft-store-badge.png" /></a>&nbsp;&nbsp;
  <a href="https://www.meta.com/experiences/pc110-atlas/1424274187425765/"><img width="162" height="48" align="middle" alt="Get PC110 Atlas on the Meta Horizon Store" src="https://raw.githubusercontent.com/ahmadexp/Open-Source-PC110/main/Docs/branding/meta-horizon-store-link.svg" /></a>&nbsp;&nbsp;
  <a href="https://snapcraft.io/pc110-atlas"><img width="162" height="48" align="middle" alt="Get PC110 Atlas from the Snap Store" src="https://raw.githubusercontent.com/ahmadexp/Open-Source-PC110/main/Docs/branding/snap-store-link.svg" /></a>
</p>

<p align="center">
  <a href="https://github.com/ahmadexp/Open-Source-PC110/wiki/Getting-started"><strong>Start here</strong></a> ·
  <a href="https://github.com/ahmadexp/Open-Source-PC110/wiki/Platform-compatibility"><strong>Downloads & compatibility</strong></a> ·
  <a href="https://github.com/ahmadexp/Open-Source-PC110/wiki/Boards-and-schematics"><strong>Explore the boards</strong></a> ·
  <a href="https://github.com/ahmadexp/Open-Source-PC110/wiki/Project-story"><strong>The project story</strong></a>
</p>

---

## A small computer with a remarkable amount inside

The IBM Palm Top PC110 combines a 486SX processor, a VGA display, a Japanese keyboard, a handwriting pad, removable storage, and custom silicon in a compact clamshell. Open-Source PC110 documents how that machine works, from physical copper traces and firmware to the behavior of a running system.

**PC110 Atlas** makes that research approachable through board exploration, schematics, historical material, and, on supported editions, an interactive PC110 that runs your own compatible system media. You can explore the hardware without importing anything.

<p align="center">
  <img width="300" alt="IBM Palm Top PC110 held in one hand" src="https://github.com/user-attachments/assets/035395bb-da18-442e-9486-4e40237b8320" />
  <img width="240" alt="Close-up of a recreated PCB marked Made in KiCad, Monolith 2025" src="https://github.com/user-attachments/assets/a9495e3b-ffd1-410e-bfda-8d170861e6be" />
</p>

## Choose your path

| I want to… | Start with |
| --- | --- |
| Install Atlas and explore a PC110 | [Getting started](Getting-started), then [platform compatibility](Platform-compatibility) |
| Boot PersonaWare or another compatible system | [Media packages and customization](Media-and-customization) |
| Use touch, a mouse, the keyboard, or a folding display | [Controls and foldable displays](Controls-and-foldable-displays) |
| Place a working 3D laptop in my surroundings | [Spatial PC110](Spatial-PC110) |
| See the running machine on a watch | [Watch companions](Watch-companions) |
| Trace a circuit or inspect a layer stack | [Boards and schematics](Boards-and-schematics) |
| Understand graphics, audio, firmware, and custom chips | [System architecture](Chips-firmware-and-system-architecture) |
| Repair an original machine or investigate an upgrade | [Repair and modernization](Repair-and-modernization) |
| Work with DOS tools, serial diagnostics, or FPGA hardware | [Software and FPGA](Software-and-FPGA) |
| Solve a boot, display, input, or installation problem | [Troubleshooting](Troubleshooting) |
| Contribute a finding, correction, or test result | [Contributing and licenses](Contributing-and-licenses) |

## What is current

**November 15, 2026:** updated Google Play, Microsoft Store, Meta Horizon Store, and pending channel availability. Other channel notes below are from October 30.

- **Apple:** the public App Store listing shows **1.0.3**, following the iPhone Duo adaptation in 1.0.2. Apple TV is available as a hardware-reference edition.
- **Android:** [Google Play](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas) lists the optional 3D laptop for Android XR. Mobile and XR are on the active **1.1.6** production track. The last verified Wear OS release was **1.1.5**.
- **Windows:** [Get PC110 Atlas from the Microsoft Store](https://apps.microsoft.com/detail/9P4QHSVPL2VF) for free on x64 PCs running Windows 10 build 19041 or later.
- **Standalone Mac and Windows downloads:** **1.0.3** is published. Homebrew supports Intel and Apple silicon; Chocolatey lists 1.0.3 with **Exempted** status.
- **Raspberry Pi:** the ARM64 review build is available, but the Pi-Apps pull request remains open.
- **Meta Quest:** [Get the free mixed reality exhibit](https://www.meta.com/experiences/pc110-atlas/1424274187425765/). Inspect the 3D laptop, select a key or pointing device for a hardware lesson, then explore the PCB layers and schematics.
- **Hardware research:** the archive includes updated board projects, service-manual corrections, live chip probes, and experimental memory/display/storage firmware work.

See the [full compatibility matrix](Platform-compatibility) and [dated release record](Release-notes) for requirements, evidence, and validation limits.

## The research behind the experience

| Evidence | Where to explore it |
| --- | --- |
| Six recreated board projects, including the keyboard membrane | [KiCad projects](https://github.com/ahmadexp/Open-Source-PC110/tree/main/PCB) |
| Mainboard, PSU, modem, dock, and RAM schematics | [Combined schematic PDF](https://github.com/ahmadexp/Open-Source-PC110/blob/main/PCB/PC110-Schematics-Combined.pdf) |
| Optical scans, copper layers, X-rays, and die images | [Imaging archive](https://github.com/ahmadexp/Open-Source-PC110/tree/main/optical) |
| Chip analysis, ROM studies, and reconstructed interfaces | [Components](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Components) and [Discovery](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery) |
| Bench-oriented reference and power-on diagnosis | [Unofficial service manual](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md) |
| The sanding, scanning, tracing, and decapping journey | [Read the project story](Project-story) |

Research notes distinguish observations from inference. A reconstructed design, a successful emulator boot, and a working physical replacement are different milestones.

## Join the project

Share evidence, compare machines, and help preserve what remains undocumented through [GitHub Discussions](https://github.com/ahmadexp/Open-Source-PC110/discussions), [Discord](https://discord.gg/WvRh6C6WT), or the [IBM PC110 community](https://www.facebook.com/groups/985746629171739).

The project is independent of IBM. Hardware material, application code, third-party components, and the spatial model have different licenses. Start with [credits and licensing](Contributing-and-licenses#licenses-and-ownership) before reusing or redistributing material.
