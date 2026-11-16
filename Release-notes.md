# Release record and current work

**November 15, 2026:** Google Play production (mobile and Android XR), Microsoft Store, Meta Horizon Store, and pending distribution checks updated. Other entries include their last verification date.

## Current release snapshot

| Channel | Version / state | Evidence and verification date |
| --- | --- | --- |
| Apple App Store | Public listing **1.0.3**; lists iPhone, iPad, Mac, Vision, TV, and Watch | [Public listing](https://apps.apple.com/us/app/pc-110/id6801404183), checked October 30. Per-platform build numbers are not inferred from the unified page. |
| Google Play, phone/tablet and Android XR | **1.1.6 (12)**, active production track in 178 countries/regions. The XR 3D laptop is included as a preview. | Play Console checked November 15. [Public listing](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas) · [Corresponding source](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.6) |
| Google Play, Wear OS | **1.1.5 (1000011)**, production rollout published October 20 | Play Console confirmation October 30 and [source release](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.5) |
| Mac standalone / Homebrew | **1.0.3**, published October 17 | [Release](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.3), checked October 30 |
| Microsoft Store | Public and free for Windows x64 | [Store listing](https://apps.microsoft.com/detail/9P4QHSVPL2VF), verified November 15, 2026 in the U.S. catalog. Requires Windows 10 build 19041 or later. |
| Windows standalone | **1.0.3**, published October 17 | [Release](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.3), checked October 30 |
| Chocolatey | **1.0.3**, latest, **Exempted** | [Version history and checks](https://community.chocolatey.org/packages/pc110-atlas/1.0.3#versionhistory), checked October 30 |
| Snap | **1.0.0 stable** | [Store listing](https://snapcraft.io/pc110-atlas), checked October 30 |
| Pi-Apps | ARM64 review package downloadable. Upstream catalog inclusion pending. | [Download](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.1) · [PR #3051](https://github.com/Botspot/pi-apps/pull/3051), open with two failing checks, verified November 15. |
| Meta Quest | **Free Early Access release** of the hardware exhibit | [Public store listing](https://www.meta.com/experiences/pc110-atlas/1424274187425765/), checked November 15, 2026. Meta lists it under Learning for Quest 2, Pro, 3, and 3S. |

A timestamp above describes the evidence, not a guarantee that a channel cannot change afterward.

## Recent application improvements

### Direct screen pointing

Current Apple, Android, and standalone Mac/Windows releases connect host mouse/touch position on the guest LCD to the guest pointer in supported configurations. TrackPoint remains available; returning to the LCD resumes direct control automatically.

Recognized PersonaWare and Windows FAT12/FAT16 working disks receive the matching pointer setup with a recoverable backup. Unsupported formats retain relative behavior. See [controls](Controls-and-foldable-displays) and [media recovery](Media-and-customization#backups-and-recovery).

### Desktop 1.0.3

The October 17 Mac/Windows release adds direct screen pointing and the updated keyboard layout, including the corrected Up key. It retains ZIP setup, Japanese font-ROM import, custom console artwork, 4 GiB raw-disk support, guest audio, persistent working-disk writes, and 3D PCB exploration.

Mac packages were verified on local Intel and Apple silicon machines and are signed/notarized. Windows installers and the matching Chocolatey package were built and installation-tested locally. Windows binaries are not Authenticode signed.

Windows 95 remains experimental. The release does not declare the known guest VMM crash or DOS text-layout issues fixed.

[Mac release notes](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/desktop/RELEASE-MACOS-1.0.3.md) · [Mac QA](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/desktop/QA-MACOS-1.0.3.md) · [Windows release notes](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/desktop/RELEASE-WINDOWS-1.0.3.md) · [Windows QA](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/desktop/QA-WINDOWS-1.0.3.md)

### Android and folding displays

The current Android line includes one-file personal-media setup, fold-aware presentation, Surface Duo spanning/hinge refinements, full-screen escape controls, PCB layer alignment work, and direct screen pointing. Version 1.1.5 also improves artwork memory use.

The iPhone Duo adaptation arrived in Apple 1.0.2, with hinge lock/free zoom and adaptive inner/outer-display presentation. Simulator coverage and physical-device validation remain distinct.

[Foldable guide](Controls-and-foldable-displays) · [Android source release](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.5)

### Spatial and watch editions

Native visionOS supports an articulated laptop, independent menu placement, Drag/Rotate controls, live LCD input, and a separate flat display-sharing route. Apple Watch carries the paired iPhone's display, controls, and guest audio.

The Quest education edition, 1.2.0 (build 11), replaces the earlier guest display with component lessons. The detailed laptop opens into a hardware reference with PCB layers, reconstructed schematics, and project history. Wear OS 1.1.5 is public, with physical pairing/audio coverage still limited.

[Spatial guide](Spatial-PC110) · [Watch guide](Watch-companions)

## Hardware documentation updates worth knowing

- The PCB index now distinguishes **KiCad 9.0** projects from **KiCad 10.0.4** projects.
- Service-manual revision **2.1** records live I/O-attribution corrections, including the Super-I/O's ownership of the floppy controller.
- The audio research includes a live ES488/SB 2.0 identification and a traced analog signal path.
- The modernization archive includes memory-count, display, and LBA/EDD firmware work. Several write paths remain explicitly unvalidated on hardware.
- The optical and datasheet directories use lowercase **`optical`** and **`datasheets`** in repository links.

[Board guide](Boards-and-schematics) · [Architecture](Chips-firmware-and-system-architecture) · [Modification validation](Repair-and-modernization#bios-patches-read-the-validation-status)

## What remains open

| Area | Remaining evidence or milestone |
| --- | --- |
| Windows 95 | Resolve and reproduce remaining stability/text issues across supported guest configurations |
| Pi-Apps | Maintainer review and successful upstream PR checks |
| Quest | Broader physical headset checks for controller input, room view, and sustained performance |
| Android XR | Physical headset input, placement, and sustained performance validation |
| Wear OS | Broader paired-device transport, speaker, and recovery checks |
| Fire tablets | Hardware/file-picker validation and Amazon publication |
| iPhone Duo and other foldables | Broader physical-device guest, accessibility, and lifecycle checks |
| IRIX | Real SGI hardware testing |
| Experimental BIOS patches | The hardware/runtime checks required by each patch's own README |

## How to interpret a release

**Source published → binary prepared → uploaded → submitted → approved or exempted → available to users** are separate events. Some channels skip or rename steps, but one event should never stand in for all the others.

Use the [compatibility page](Platform-compatibility) for installation decisions and the [contribution guide](Contributing-and-licenses#keeping-the-wiki-current) when updating this record.
