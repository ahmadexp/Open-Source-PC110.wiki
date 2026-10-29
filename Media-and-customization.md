# Media packages and customization

**Keep your original files outside the app.** Atlas imports private working copies; reinstalling, clearing app data, or removing it with a data-cleanup option can remove those copies and their internal backups.

[ZIP layout](#a-portable-starting-package) · [Platform limits](#formats-and-validation-differ-by-edition) · [Japanese font ROM](#japanese-font-rom) · [Artwork](#custom-console-artwork) · [Recovery](#backups-and-recovery)

## A portable starting package

For a package that includes the files expected by the Apple workflow, use a conventional unencrypted ZIP containing:

```text
PC110 Personal Media.zip
├── Firmware/
│   ├── pc110_bios.bin
│   ├── MSM538032E@SOP44.BIN
│   ├── M38223E4HP@QFP80.BIN
│   └── M38813E4HP@QFP64.bin
└── Boot Media/
    ├── Personaware.img
    └── SecondHDD.img
```

| File | Purpose | Required? |
| --- | --- | --- |
| `Firmware/pc110_bios.bin` | System BIOS | Yes for this personal-media package |
| `Firmware/MSM538032E@SOP44.BIN` | Japanese glyph ROM used by compatible software | Required in an Apple media ZIP; optional on Android/desktop, recommended for DOS/V and PersonaWare |
| `Firmware/M38223E4HP@QFP80.BIN` | Power-controller firmware | Required in an Apple media ZIP; optional on desktop; skipped by Android |
| `Firmware/M38813E4HP@QFP64.bin` | Keyboard-controller firmware | Required in an Apple media ZIP; optional on desktop; skipped by Android |
| `Boot Media/Personaware.img` | Primary boot disk | Yes |
| `Boot Media/SecondHDD.img` | Optional second media slot | No |

The name `Personaware.img` identifies the primary slot; it does not prove that the disk contains PersonaWare. Use a compatible bootable image. A ZIP of loose DOS or Windows files is not a disk image.

**Apple's package importer requires all four firmware files plus the primary boot disk.** Its Advanced Import workflow manages individual slots separately. Android and desktop require only the BIOS and primary disk in a media ZIP; Android skips the MCU files from an otherwise compatible Apple package.

An enclosing folder and case differences are accepted. Avoid multiple machine packages or duplicate aliases in one ZIP. The importer must identify one unambiguous file per slot.

### Import the package

1. Shut down the guest and power off the emulator.
2. Open **Run > Personal media** on Android/desktop, or **Your PC110 media > Package Import** on Apple.
3. Choose **Import ZIP package** or the package picker.
4. Select the archive and wait for validation to finish.
5. Read the result. Files that were skipped are not necessarily errors, but required files must be present.
6. Select the boot disk and power on. Import itself does not automatically boot the guest.

Use **Advanced import** to replace an individual slot. Package backup behavior does not necessarily apply to individual imports.

## Formats and validation differ by edition

| Item | Apple native media workflow | Android 1.1.5 | Mac/Windows desktop 1.0.3 |
| --- | --- | --- | --- |
| BIOS | Expected 256 KiB; recognized firmware hashes are checked | Nonempty, up to 1 MiB; this is not Apple's known-ROM allowlist | Package BIOS is exactly 256 KiB |
| Japanese font ROM | Expected 1 MiB; recognized hash checked | Exactly 1 MiB | Exactly 1 MiB with the expected FONT header |
| Primary boot disk | Raw IMG; documented range 1 MiB through 4 GiB | Nonempty raw IMG, whole 512-byte sectors, up to 4 GiB | Raw IMG, whole 512-byte sectors, up to 4 GiB |
| Additional media | Supports the documented second-slot raw/floppy/ISO and supported container formats | Raw IMG only; select the disk to boot | Raw IMG only |
| Power / keyboard MCU dumps | Required by ZIP package import; individually manageable in Advanced Import | Skipped | Optional; retained and used by the portable core, not substituted for native device emulation |
| Custom shell artwork | Separate customization ZIP picker | Do not assume Apple/desktop artwork ZIP parity | Artwork-only ZIP or combined media/artwork ZIP |

On Apple, the second-media slot accepts the documented `SecondHDD.img`, `.ima`, `.iso`, `.qcow2`, `.vhd`, `.vhdx`, or `.vmdk` forms. Container support has format restrictions, including monolithic sparse VMDK; it is not arbitrary support for every virtual-disk variant.

**Android and desktop require raw disk images.** Renaming a QCOW2, VHD, VHDX, or VMDK file to `.img` does not convert it. Export a separate raw copy with an appropriate disk-image tool. Keep the original unchanged.

Android's second HDD is a selectable boot slot, not a promise of simultaneous attachment of two drives. Disk-size acceptance also does not override the guest's BIOS geometry, partition, or filesystem limits.

### Controller firmware and desktop aliases

The controller firmware paths, required for an Apple media ZIP and optional for desktop, are:

```text
Firmware/
  M38223E4HP@QFP80.BIN
  M38813E4HP@QFP64.bin
```

The expected power-MCU and keyboard-MCU sizes are **16,254** and **16,255 bytes**, respectively. These are separate from the system BIOS.

Desktop aliases include `PC110-BIOS.rom`, `PC110-FONT.rom`, `PC110-POWER.bin`, `PC110-KEYBOARD.bin`, `HDD-1.img`, and `HDD-2.img`. Android accepts `PC110-BIOS.rom`, `HDD-1.img`, and `HDD-2.img`. Do not include both an alias and its canonical name for the same slot.

## Japanese font ROM

The font ROM is not a host-language setting or a Windows font installed on your modern computer. It provides the original PC110 Japanese glyph data that compatible guest software accesses.

- Put your authorized dump at `Firmware/MSM538032E@SOP44.BIN` in the ZIP.
- On current Mac/Windows desktop, use **Run > Personal media > Advanced import > Japanese font ROM** for a separate import.
- On Apple, use the **Japanese font ROM** slot in Advanced Import.
- On Android, use the corresponding font-ROM control under Advanced import.

Power off before replacing media. If Japanese text is missing, verify this slot before changing display drivers. Correct font data alone does not fix an incompatible guest driver or corrupted disk.

## Custom console artwork

The current desktop edition accepts **Import custom shell ZIP**, or a `Customization` folder inside the full media package:

```text
Customization/
  console-background.png
  console-overlay.png
```

Each image must be a **1086 × 1448 PNG**, at most **20 MiB**. An artwork-only ZIP is limited to **40 MiB compressed**. Supply one image or both.

On Apple, open the separate **Your console artwork** section and select **Choose Customization ZIP**. It uses the same image names and dimensions. **Restore Previous** recovers the preceding artwork, and **Use Built-in** returns to the bundled appearance. A media-package import does not replace this separate artwork-import step.

The overlay sits above the background. An overlay-only import uses the bundled console underneath. The live LCD remains above both images, and input stays aligned to the established keyboard, pointer, and pen-pad positions. The reference LCD rectangle begins at **(221, 100)** and measures **675 × 481** artwork pixels.

Custom artwork changes the flat console's appearance. It does not create new key positions or replace a spatial laptop model. Use art you are entitled to reproduce. Quest has a separate local **Import logo** workflow described in [Spatial PC110](Spatial-PC110).

## Backups and recovery

Current Android and desktop ZIP importers stage and validate recognized entries before replacing the installed media set. They reject unsafe paths, duplicate slots, damaged recognized entries, and invalid sizes. Unknown files are skipped rather than executed.

- At most **1,024 ZIP entries** are accepted.
- The compressed full-package limit is **8 GiB plus 64 MiB**.
- Allow space for the archive, extracted files, and retained backups.
- Omitted optional media is preserved by the package importers.
- Previous media is retained in private `media-backups/package-<identifier>` directories.
- Interrupted directory replacement has a recovery path at the next startup.

These private backups are not a substitute for an external copy of your source package. Android does not provide a package-backup restore/export button in this implementation.

On desktop, manual restoration requires the app to be closed: first preserve the current `media` directory, then restore the desired backup as `media`. Consult the [desktop media guide](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/desktop/MEDIA-PACKAGES.md) for the exact edition before changing its files.

### Direct-pointer preparation is separate

Recent releases prepare a pointer driver on recognized PersonaWare or Windows FAT12/FAT16 **working disks**, with a recoverable copy of the prior disk. Original imported source files remain unchanged. Allow additional free space for a full disk copy. Unsupported formats retain relative input instead of receiving speculative edits.

See [direct pointing](Controls-and-foldable-displays#direct-screen-pointing) and [Troubleshooting](Troubleshooting).

## Source references

[Desktop package specification](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/desktop/MEDIA-PACKAGES.md) · [Android 1.1.5 corresponding source](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.5) · [Apple release listing](https://apps.apple.com/us/app/pc-110/id6801404183)
