# Software, diagnostics, and FPGA work

The preservation project supports several complementary ways to study a PC110: an accessible Atlas application, focused tools on original hardware, serial diagnostics, and experimental machine implementations.

## Choose the right project

| Project | Purpose | Entry point |
| --- | --- | --- |
| **PC110 Atlas** | Hardware reference, board/schematic exploration, history, and guest execution on supported editions | [Getting started](Getting-started) |
| **PC110-EMU** | Experimental PC110 implementation built around documented machine artifacts; native and portable frontends | [Repository](https://github.com/ahmadexp/PC110-EMU) |
| **PC110_MiSTer** | FPGA implementation targeting MiSTer / DE10-Nano, based on ao486 infrastructure | [Repository](https://github.com/ahmadexp/PC110_MiSTer) |
| **PS2TUI / PS2GUI** | System-management and diagnostic interfaces for original hardware | [Software directory](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Software) |
| **COMrade** | Serial bridge between a modern host and a DOS or Windows 95 agent | [Project integration](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Software/COMrade) |
| **Pinokio launcher** | Convenient launcher for supported installed Atlas editions | [Public launcher](https://github.com/ahmadexp/pc110-atlas-pinokio) |

The repository hosting a release is not always the source tree represented by its automatic “Source code” archive. Use the **named corresponding-source asset** attached to a specific application release.

## Tools on original hardware

### PS2TUI

[PS2TUI](https://github.com/ahmadexp/PS2TUI) presents system-management functions through a text interface. It turns the documented and hidden configuration groups of IBM's command-line utility into menus and provides native read paths for battery, configuration, dumps, and diagnostics.

Read operations and write operations have different consequences. Some changes invoke original IBM utilities; BIOS-writing operations have the separate prerequisites described in [Repair and modernization](Repair-and-modernization).

### PS2GUI

[PS2GUI](https://github.com/ahmadexp/PS2GUI) provides an Easy-Setup-style graphical interface in **640 × 480, 16-color VGA mode 12h**. It supports keyboard navigation and the guest mouse interface, with native diagnostic/read paths and configuration groups derived from the same research.

Its appearance is useful for historical context, but it is a project tool rather than the original BIOS setup program.

### Focused probes

| Tool | What it records | Research connection |
| --- | --- | --- |
| [SCAMPRD2](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Software/SCAMPRD2) | Chipset configuration window and a Pluto strap byte | Memory-module geometry and identification |
| [ESSPROBE](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Software/ESSPROBE) | DSP version, ESS family ID, and mixer reads | Observed ES488 / SB 2.0 behavior |
| [FNTEST](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Software/FNTEST) | Raw keyboard scancodes | Whether Fn produces a host-visible event |

These tools are documented as read-only probes. Their results apply to the tested machine and configuration; preserve the raw output alongside a conclusion.

### COMrade

The [COMrade integration](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Software/COMrade) supports serial bring-up, console/screen capture, file transfer, keyboard injection, and low-level diagnostics through a resident agent. A separate Win32 agent supports Windows 95 operations.

Serial access can expose memory, files, and I/O operations. Use the documented protocol and understand a command's effect before issuing writes. The [live-dump archive](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Discovery/Live-Dump) shows how the bridge supplied evidence for the research.

## MiSTer: the hardware implementation

The documented milestone is a **zero-error POST, navigable IBM Easy-Setup, and unattended PC DOS J7.0/V boot to PersonaWare V1.0**.

The project covers a 486-class execution environment, the AT peripheral set, the stock-style memory configuration, BIOS mapping, Japanese font-ROM banking, and PC110-specific interfaces. It explicitly describes itself as an engineering core rather than a cycle-exact replacement for the entire original planar.

That distinction matters: a successful boot validates a useful path through the design, not every timing case or peripheral. Read the current project notes for measured behavior versus placeholders, build requirements, and media preparation.

[MiSTer project](https://github.com/ahmadexp/PC110_MiSTer)

## Building and studying Atlas releases

For reproducibility, match the **version, architecture, source asset, runtime, and dependency notices** to the binary under test.

- [Mac/Windows desktop 1.0.3](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.3): installers, checksums, source bundles, and validation records.
- [Android / Wear 1.1.5](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.5): corresponding source for the phone and watch releases.
- [Meta Quest hardware exhibit](https://www.meta.com/experiences/pc110-atlas/1424274187425765/): the released education edition. The [build 10 source archive](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-quest-1.1.1-10) documents an earlier preview with guest execution.
- [Pi review build 1.0.1](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.1): ARM64 candidate and associated test record.
- [Unix / IRIX source kit](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/irix-v1.0.0): experimental C/X11 edition.

The separately licensed detailed spatial model is excluded from standalone source exports. A source build can therefore use the reconstructed fallback shell while a packaged candidate contains the detailed model.

**Next:** [architecture](Chips-firmware-and-system-architecture) · [release evidence](Release-notes) · [contribution and license rules](Contributing-and-licenses)
