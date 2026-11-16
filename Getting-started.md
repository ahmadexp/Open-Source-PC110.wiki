# Getting started

**There are two ways in: explore the research immediately, or bring your own media to run a compatible system.** An original PC110 is not required to browse the Atlas.

[Choose an edition](#1-choose-an-edition) · [First tour](#2-take-a-first-tour) · [First boot](#3-run-your-own-system) · [Original hardware](#working-with-an-original-pc110)

## 1. Choose an edition

Use [platform compatibility](Platform-compatibility) to pick the correct download. The Apple App Store, Google Play, Microsoft Store, Meta Horizon Store, and desktop packages have separate release schedules and capabilities.

- **iPhone or iPad:** install PC 110 from the App Store.
- **Android phone, tablet, or foldable:** install PC110 from Google Play on a compatible 64-bit device.
- **Mac:** choose the App Store edition for supported Apple silicon Macs, or the standalone/Homebrew edition for Intel and Apple silicon.
- **Windows:** install [PC110 Atlas from the Microsoft Store](https://apps.microsoft.com/detail/9P4QHSVPL2VF) on an x64 PC running Windows 10 build 19041 or later. The standalone installer and Chocolatey package are also available.
- **Meta Quest:** install [PC110 Atlas](https://www.meta.com/experiences/pc110-atlas/1424274187425765/) and open the 3D laptop. Point at the TrackPoint and press the trigger for a first lesson. See the [Quest walkthrough](Spatial-PC110#meta-quest).
- **Apple Vision Pro:** use the native visionOS edition for a spatial laptop.
- **Apple TV:** use the reference edition to explore hardware, history, and schematics with the remote.
- **Watch:** install the companion alongside the appropriate phone app. The phone runs the guest.

A download marked *preview*, *source only*, or *under review* is not a public store release.

## 2. Take a first tour

Navigation names differ slightly between editions, but the research follows the same structure.

1. **Hardware:** choose a board, identify the major components, and compare top and bottom views.
2. **PCB:** show copper layers, adjust visibility, and separate the stack where the 3D explorer is available.
3. **Schematics:** follow a functional sheet and identify the same component or net on the PCB.
4. **History or archive:** read how the machine was built and how its documentation was reconstructed.
5. **Run:** try the supplied project demo where available. It requires no proprietary system media.

For a useful first circuit, follow the display controller from the [architecture guide](Chips-firmware-and-system-architecture) into the mainboard schematic and then its physical position on the board. The app's visual explorer and the repository's editable source serve complementary purposes.

## 3. Run your own system

A supported guest needs compatible firmware and a bootable disk image. The easiest starting point is a ZIP package prepared from files you are entitled to use.

1. Keep an independent backup of the source files.
2. Open **Run**, then **Personal media** or **Your PC110 media**.
3. Select **Package Import** on Apple, or **Import ZIP package** on current Android/desktop editions.
4. Choose the ZIP using the system file picker. Let a cloud provider finish downloading it if necessary.
5. Read the result before powering on. Correct missing files, duplicate slots, or rejected formats.
6. Select the imported boot disk and start the machine.
7. Click or touch the emulated LCD to position the guest cursor. Use the pictured keyboard or a host keyboard for input.

See the [package layout and per-platform limits](Media-and-customization). A ZIP accepted by one edition can contain disk formats another edition cannot use.

**PersonaWare handwriting calibration uses the separate pictured pen pad.** If the guest asks for corner calibration, tapping the LCD is not equivalent. The [controls guide](Controls-and-foldable-displays) explains the distinction.

## 4. Keep the session comfortable

Use the full console when you want the original keyboard and controls, or the display-only view for a larger guest screen. On supported foldables, span or expand the app before enabling hinge alignment. On visionOS, the 2D display and 3D laptop share one running guest.

Full-screen escape routes are documented in [Troubleshooting](Troubleshooting#leaving-full-screen). Do not use a forced application exit as the normal way to leave full screen.

When finished, shut down Windows or the guest system normally, then power off the emulated machine. Keep a separate backup before replacing media or installing an update.

## Working with an original PC110

Start with the [unofficial service manual](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md), the [repair guide](Repair-and-modernization), and the [board index](Boards-and-schematics). Check the actual board revision and the evidence behind a finding before applying it to your machine.

Firmware modification is not part of ordinary Atlas setup. The physical-machine BIOS patches have their own prerequisites and validation limits.

## What to read next

| Next step | Guide |
| --- | --- |
| Put BIOS, Japanese font ROM, and disks in one package | [Media and customization](Media-and-customization) |
| Understand direct pointing, modifiers, and full-screen controls | [Controls and foldables](Controls-and-foldable-displays) |
| Work with a 3D laptop or paired watch | [Spatial PC110](Spatial-PC110), [watch companions](Watch-companions) |
| Identify a failure and collect useful evidence | [Troubleshooting](Troubleshooting) |
