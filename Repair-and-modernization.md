# Repair and modernization

**Preserve a working reference before changing the machine.** Record the board revision, existing modifications, symptoms, and measurements. The source archive contains both established observations and proposed upgrades; a design file is not proof of a working retrofit.

[Repair entry points](#repair-entry-points) · [Modification map](#modification-map) · [BIOS patch status](#bios-patches-read-the-validation-status) · [Reporting results](#record-a-useful-bench-result)

## Repair entry points

| Symptom or task | Begin with | What to establish |
| --- | --- | --- |
| No power / incomplete startup | [Power sequence](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Power-Sequence/readme.md) | Which step of the documented power chain is missing |
| Battery, front LCD, or charging behavior | [PSU and U6 study](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/PSU-MB-M38), [ULTRACHG analysis](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/ULTRACHG) | Actual power state, connector signals, and controller response |
| Corroded trace or uncertain net | [Board projects](Boards-and-schematics), [optical scans](https://github.com/ahmadexp/Open-Source-PC110/tree/main/optical) | Both endpoints, layer, and continuity evidence |
| Internal display / external VGA mismatch | [F65535 study](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/65535) | Panel type, firmware state, and which output fails |
| Missing PCM or FM audio | [ES488 audio study](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/ES488) | Which digital or analog path is affected |
| Keyboard, Fn, or pointing-device trouble | [Keyboard](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Keyboard), [Trackpoint](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Trackpoint), [Inking](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Inking) | Whether the failure is matrix, controller, host interface, or guest driver |
| CF capacity / boot behavior | [Storage study](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Storage) | Card geometry, partitioning, BIOS path, and guest driver |
| Expansion RAM / POST | [RAM module](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/RAM-Module) | Installed geometry, straps, and observed chipset registers |

The [service manual](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md) is unofficial and documents its confidence levels. A machine can retain powered circuitry while apparently off. Follow its handling and measurement precautions.

## Modification map

| Project | What it explores | Status to keep in mind |
| --- | --- | --- |
| [PC110-ITX](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/PC110-ITX) | Reimplementation in an ITX form factor with assembly-oriented package choices | A redesign project, not a claim of a shipped replacement motherboard |
| [ITX all-in-one](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/PC110-ITX-all-in-one) | Combines motherboard and dock power circuitry | Check project-specific fabrication and validation records |
| [CPU upgrade](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/CPU%20Upgrade) | BGA-to-socket adapter work | Hardware compatibility and timing need the project's own evidence |
| [NewDock](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/NewDock) | Recreated / redesigned docking hardware | Compare connector maps and actual board revision |
| [RAS4](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/RAS4) | Additional internal RAM using the documented signal reassignment | Separate electrical work from BIOS memory-count behavior |
| [TFT](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/TFT) | Replacement panel work and matching firmware changes | Panel wiring and BIOS state must match |
| [Altium projects](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/Altium) | Alternate CAD representation | Conversion is not an independent hardware validation |
| [Modernization roadmap](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Mods/ROADMAP.md) | Memory, displays, wireless, power, controller, and audio ideas | A research roadmap; proposals are not finished products |

Read the component-specific document when a broad roadmap sounds more confident than the patch or hardware validation record.

## BIOS patches: read the validation status

Physical BIOS flashing can leave a machine unable to boot. These are original-hardware research tools, not a required step to use Atlas.

| Project | Intended change | Documented validation boundary |
| --- | --- | --- |
| [Memory count-cap patch](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/32MB-Memory-BIOS-Patch) | Caps POST's memory count, default **28 MB**, for suitable expanded-memory configurations | Disassembly and emulator validation only; the README explicitly says it has not been flashed to a real PC110 |
| [LBA / EDD patch](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/LBA-BIOS-Patch) | Adds selected extended INT 13h disk services and optional CHS translation | Static byte construction only; no runtime or hardware execution is claimed |
| [BIOS Multi-Patcher](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/BIOS-Multi-Patcher) | Menu for display, Windows 256-color, memory, and storage patch operations, plus diagnosis | Read-only diagnosis has hardware evidence; that does not validate every write operation |
| [TFT BIOS patch](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Mods/TFT/bios-patch) | Reproducible panel-configuration change | Follow the current panel-specific validation and recovery requirements |

### Why “32 MB” can mean a 28 MB result

The folder retains the historical name of the memory upgrade. The default patch caps the **reported count at 28 MB** to avoid the problematic top-of-address-space behavior described in the study. It does not create RAM, change the physical module by itself, or make every byte of a larger installation usable.

### Flash prerequisites are hardware-specific

The project documents an original-machine programming interlock involving **AC power, a battery reporting at least 20%, an IBM-marked floppy drive/boot path, and the 12 V programming supply**. Read the current [BIOS-flash study](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/BIOS-Flash) and the exact tool's instructions.

Preserving a boot block is not a guarantee that a failed flash will recover unaided. The experimental patch records explicitly call for a machine recoverable with an external programmer.

### Original hardware versus emulator graphics

The physical-machine Windows 256-color BIOS fix is not a universal cure for a scrambled screen in Atlas. Host rendering, emulated device behavior, guest display drivers, and the imported disk's configuration are separate variables. Use [Atlas troubleshooting](Troubleshooting) for app symptoms before modifying a real BIOS.

## Record a useful bench result

Include:

- Board revision, original or modified hardware, and relevant component markings.
- Firmware hashes and patch state, without posting media you cannot redistribute.
- The measurement location, instrument setup, and observed value or waveform.
- A clear separation between what was measured and the proposed explanation.
- Before/after behavior and a way to reproduce the result.
- Any unsuccessful step that limits the conclusion.

Read-only tools such as **SCAMPRD2**, **ESSPROBE**, and **FNTEST** can provide focused evidence. Their scope is described in [Software and FPGA](Software-and-FPGA).
