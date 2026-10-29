# Chips, firmware, and system architecture

The PC110 combines familiar PC components with unusually integrated and sparsely documented custom hardware. The project's value lies in connecting several kinds of evidence: copper traces, chip images, firmware, datasheets, and measurements from a working machine.

This is a reading map, not a substitute for the detailed [service manual](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md).

## The major subsystems

| Component | Role | Read more |
| --- | --- | --- |
| Intel 80486SX, U76 | x86 processor | [CPU debug and headers](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Debug) |
| VLSI VL82C420 “SCAMP IV”, U61 | DRAM control, AT-compatible peripherals, bus and power-management functions | [Chipset](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Chipset), [die analysis](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Components/U61-VL82C420FC5) |
| Bowman, U21 | Custom CPU-side system logic, ROM, interrupt/DMA, and companion interfaces | [Bowman](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Bowman) |
| Pluto, U35 | Custom peripheral decode and board-control glue | [Pluto](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Pluto) |
| Chips & Technologies F65535, U51 | Flat-panel and CRT VGA controller | [Graphics](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/65535) |
| ESS ES488F, U4; Yamaha YM3812 / YM3014B | Digital audio and the separate OPL2 FM path | [Audio](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/ES488) |
| SMC FDC37C665IR, U22 | Super-I/O, including the floppy controller and serial/parallel functions | [Service manual](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md) |
| Ricoh RB5C396, U74 | PC Card controller | [Storage](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Storage) |
| Mitsubishi M38813, U67 | Keyboard-controller firmware and host interface | [Keyboard](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Keyboard) |
| Mitsubishi M38223E4HP, U6 | Power sensing, management, and associated controller behavior | [Power MCU](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/PSU-MB-M38) |
| NEC µPD17137A, U75 | Pointing-device controller | [Pointing device](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Trackpoint) |
| Panasonic MN195001 | Internal fax/modem engine | [Modem](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Modem) |

## Follow a question through the machine

| Question | Evidence path |
| --- | --- |
| Why will the machine not power on? | PSU schematic → J5/J3 inter-board connector → U6 firmware → [power sequence](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Power-Sequence) |
| Why does a larger memory module fail POST? | Module wiring/straps → live chipset registers → BIOS memory-sizing code → [RAM analysis](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/RAM-Module) |
| Why do Japanese glyphs disappear? | Font-ROM dump → banked access → DOS/V or guest configuration → [font-ROM context](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md) |
| Why does a large CF card behave differently in DOS and Windows? | ATA path → BIOS disk services → protected-mode guest driver → [storage study](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Storage) |
| What really decodes a port? | Schematic labels → logic-analyzer evidence → live probe → [service-manual corrections](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md) |
| Is the handwriting pad just a mouse? | Pad wiring → controller ADC/packet behavior → guest driver → [inking study](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Inking) |

## Corrections that matter

### Pluto is not the floppy controller

The July 2026 service-manual revision records logic-analyzer I/O attribution. **U22, the SMC Super-I/O, contains the floppy controller.** Pluto supplies related glue; older descriptions that assign the entire controller to Pluto are misleading.

The measured Pluto decode evidence includes the keyboard/KBC and inking-related branch. A signal's historical name is not proof of its function; the probe work also disproved an earlier interpretation of a supposedly named floppy write signal.

### The observed audio identity is ES488 / SB 2.0

The project's read-only ESS probe found **ES488 identification 0x48**, **DSP version 2.01**, and no decoded mixer registers on the tested machine. That supports an SB 2.0-style mono 8-bit digital-audio description for that configuration, rather than assuming SB Pro stereo.

The sound path also includes a separate Yamaha FM synthesizer, DAC, analog mixing, volume control, speaker amplifier, and headphone-mute circuitry. “No sound” can therefore describe several different paths. Read the [traced audio study](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/ES488/readme.md) before diagnosing a chip replacement.

### Firmware names do not imply interchangeable images

The system BIOS, Japanese font mask ROM, power MCU, keyboard MCU, modem firmware, and storage-controller firmware perform different jobs. Importing one into another slot cannot provide the missing functionality.

| Firmware / technical context | Nominal size | Purpose |
| --- | --- | --- |
| [Intel E28F002BXT](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/BIOS-Flash) | 256 KiB | Main system BIOS |
| [OKI MSM538032E](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md) | 1 MiB | Japanese/system glyph ROM |
| [Eon EN29F040A](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Modem) | 512 KiB | Modem/fax firmware |
| [M38813E4HP](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Keyboard) | Approximately 16 KiB | Keyboard controller |
| [M38223E4HP](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/PSU-MB-M38) | Approximately 16 KiB | Power-sense controller |
| Atmel AT29LV512 | 64 KiB | SanDisk PCMCIA ATA controller |

These descriptions identify firmware roles, not downloadable media packages. Some older project notes reference binary-archive paths that are absent from the current public tree. The links above lead to available technical studies; they do not grant new redistribution rights to proprietary firmware.

## A practical confidence vocabulary

Use the same distinction as the research archive:

- **Verified:** a statement tied to identified bytes, a traced net, or a reported measurement.
- **Strongly inferred:** consistent with the evidence but not independently confirmed.
- **Assumption:** a plausible explanation still requiring a test.

“Verified in an emulator” and “verified on original hardware” must remain distinguishable. A schematic trace can verify connectivity without proving that a replacement implementation meets timing or analog requirements.

Some chapters use source tags such as datasheet, patent, decapsulation, board reconstruction, BIOS disassembly, and hypothesis. Retain those distinctions when quoting a result.

## Primary reading order

1. [Service manual, revision 2.1](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md)
2. [Discovery index](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/README.md)
3. [Live hardware captures](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Live-Dump)
4. [Chip-level investigation](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Components)
5. [Optical/X-ray archive](https://github.com/ahmadexp/Open-Source-PC110/tree/main/optical) and [datasheets](https://github.com/ahmadexp/Open-Source-PC110/tree/main/datasheets)
