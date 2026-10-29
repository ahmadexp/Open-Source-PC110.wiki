# Troubleshooting

**First record the platform, channel, and app version.** An old portable package, a store release, and a preview can look similar while using different capabilities.

[Installation](#installation-and-version) · [Media](#media-import) · [Boot](#boot-and-guest-behavior) · [Pointer](#cursor-and-keyboard) · [Full screen](#leaving-full-screen) · [Graphics and audio](#graphics-and-audio) · [Spatial and watch](#spatial-and-watch-problems)

## Installation and version

| Symptom | Action |
| --- | --- |
| Homebrew refuses an untrusted tap | Follow the individual-cask trust instructions in [platform compatibility](Platform-compatibility#mac-with-homebrew). |
| Homebrew app lacks ZIP import, font ROM, 3D PCB, or guest audio | Verify that the running standalone app is **1.0.3**, not an older installation or the separate Mac App Store edition. |
| Windows shows an unknown publisher | Published 1.0.3 MSI/EXE files are not Authenticode signed. Check the release origin and checksum; do not globally disable Windows protections. |
| Chocolatey says “Not all tests have passed” | For 1.0.3, validation and installation verification passed, but scanning is exempt because a file exceeds the scanner limit. Read the exact [package checks](https://community.chocolatey.org/packages/pc110-atlas/1.0.3). |
| Pi-Apps does not list Atlas | Upstream PR #3051 is still open. Use the documented review-build path if you want to test it. |
| Google Play will not install on a TV or 32-bit device | Android TV / Google TV and 32-bit Android are not supported by the current published configuration. |
| A download exists but the store does not show it | Source publication, candidate upload, review, and public release are different milestones. Check the [release record](Release-notes). |

## Media import

| Symptom | Likely distinction / next check |
| --- | --- |
| Required BIOS or disk missing | Use the canonical ZIP filenames and one unambiguous entry per slot. |
| ZIP accepted on iPhone but rejected elsewhere | Android/desktop require raw IMG disks; Apple supports additional second-slot formats. |
| Renamed virtual disk still rejected | A filename change does not convert a disk container. Export a separate raw copy. |
| Duplicate-slot error | Remove duplicate aliases, backup copies, or multiple complete machine packages from the archive. |
| Japanese text missing | Verify the 1 MiB Japanese font-ROM slot and the guest's font/driver setup. |
| Import unavailable | Power off the guest and wait for any existing operation to complete. |
| Import fails near completion | Check free space for staging, installed media, and retained backups, not just ZIP size. |
| Cloud-selected ZIP cannot be read | Make it available locally through the file provider, then retry. |
| Clearing app data seems tempting | Back up first. Clearing data removes private imported media and internal backups. |

[Package layout and limits](Media-and-customization)

## Boot and guest behavior

### PersonaWare stops at a calibration screen

Use the separate pictured handwriting pad. Tap and release the corners requested by the guest. LCD mouse input is not pen-pad calibration input. Some original images expect this sequence before showing the launcher.

### A disk imports but does not boot

Import validates a file's recognized form; it cannot guarantee a working guest. Check that the image is a complete compatible disk rather than a partition-only dump, that the boot slot is correct, and that the firmware/guest configuration is appropriate.

Keep the original source image. Do not blindly reformat it to repair an uncertain boot problem. The hardware repository's internal-disk archive includes different image forms, so inspect provenance rather than assuming every `.img` has an MBR.

### Windows 95 repeatedly starts ScanDisk

An interrupted guest shutdown can leave a disk marked unclean. Let a legitimate check finish when possible, and use Windows' normal shutdown before powering off the emulator.

If menu navigation works but Enter does not, check guest keyboard focus and try both the pictured Enter and the host keyboard. Capture the exact guest screen and app version. Do not disable disk checking or overwrite the source disk merely to conceal the symptom.

### Windows 95 stability

The standalone desktop release still has **experimental Windows 95 support**, with a known intermittent VMM crash and historical DOS text-layout issues. The direct-pointer and keyboard fixes do not establish that these guest issues are resolved.

Report the guest version, image format, relevant installed drivers, and a reproducible sequence. An app crash, a guest exception, a display artifact, and a guest boot configuration problem require different fixes.

## Cursor and keyboard

### Guest cursor does not follow the screen position

1. Interact with the actual guest image, not a black letterbox margin.
2. Confirm the installed version includes direct screen pointing.
3. Check whether the guest is one of the recognized configurations for driver preparation.
4. Allow enough free disk space for a recoverable working-disk backup.
5. Use TrackPoint relative input if the guest format is unsupported.

Direct pointing resumes at the next supported LCD interaction after TrackPoint use. It does not force a guest application to display a cursor that the application has deliberately hidden.

### Up or another key acts incorrectly

On desktop 1.0.3, Up sits above Down and has an independent input region. Confirm which copy of the app is running. Focus the guest surface, then compare the pictured key with the physical key.

Report whether the wrong behavior occurs in the project demo, BIOS, DOS, and/or a particular application. A guest-specific keyboard configuration can differ from a misplaced host hit target.

## Leaving full screen

| Platform | Host exit route |
| --- | --- |
| iPhone / iPad | Display **Exit** or console **Done** |
| Android | **Exit full screen**, system **Back**, or **Ctrl+Alt+Esc** |
| Mac / Windows desktop | Visible **Exit full screen** |
| Android XR | **Return to 2D / Media**, system Back, or Ctrl+Alt+Esc |
| Vision Pro | **2D display** or **Return to window**, according to the desired presentation |
| Wear OS hidden controls | System **Back** restores controls |

On Android, use **Show controls** to reveal the menu. Escape can belong to the guest or release captured mouse input; it is not the universal full-screen exit command.

For Surface Duo, confirm the system has actually spanned the app. For iPhone Duo, use the hinge-lock control or free zoom as described in the [foldable guide](Controls-and-foldable-displays).

## Graphics and audio

### Colored stripes, stale text, or incomplete Windows drawing

Take a screenshot and note whether corruption starts during POST, DOS text, the Windows splash, or the desktop. Include resolution/color settings if visible.

A host app rendering problem and an incompatible guest display driver can produce similar symptoms. Importing a font ROM does not supply a Windows graphics driver. A physical-PC110 BIOS patch is not automatically appropriate to the emulated environment.

### No sound

First check whether the edition provides guest audio. The older portable Linux/desktop core does not gain audio merely because the current Mac and Windows releases have it.

On supported editions, verify that the guest is producing sound, the guest audio driver is compatible, and the host output is audible. Test phone audio before watch transport. For original hardware, PCM, FM, and the analog output path need separate diagnosis.

## Spatial and watch problems

| Symptom | Next step |
| --- | --- |
| Vision Pro Media opens an unexpected view | Check the installed version; the corrected spatial route opens the dedicated personal-media window. |
| Vision Pro window says it cannot be shared | Open **PC110 Display** in shared space; use **Prepare display for sharing** if free placement is active. |
| The spatial menu moves with the laptop | Use the edition's corrected Drag/Rotate control and verify the build. The current free-placement menu is intended to remain fixed. |
| Quest shows the simple model | A source build may lack the separately licensed detailed asset, or a different preview/regular app may be running. |
| Quest See-through is black | Compare Home passthrough, toggle once, record the build, and save the guest before a headset restart. Restart resolved a documented case, but its root cause was not proven. |
| Watch has no frame or audio | Follow the connection and audio checklist in [Watch companions](Watch-companions). |
| PCB layers look flipped or shifted | Include the board, enabled layers, viewing side, opacity, spacing, and version. See [Boards and schematics](Boards-and-schematics). |

## Send a useful report

Use this compact template:

```text
Platform and device:
OS version:
Atlas version and install channel:
Guest or demo:
Media format and relevant drivers:
Steps to reproduce:
Expected result:
Actual result:
Screenshot or short recording:
Does it occur after a fresh app launch?
```

Share screenshots that exclude private guest data. Do not post passwords, signing keys, proprietary disk images, or complete personal media packages.

[Project discussions](https://github.com/ahmadexp/Open-Source-PC110/discussions) · [Desktop package issues](https://github.com/ahmadexp/homebrew-pc110-atlas/issues)
