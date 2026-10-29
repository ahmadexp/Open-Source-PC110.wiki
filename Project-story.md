# A tribute to the IBM PC110

*The story behind the reconstruction, by Ahmad Byagowi. Refreshed with links to the research and applications that grew from it.*

[Why this machine](#a-palm-sized-powerhouse) · [From scans to schematics](#sanding-a-ten-layer-board) · [Inside the chips](#opening-the-silicon) · [What came next](#from-preservation-to-an-interactive-machine) · [Acknowledgments](#thanks-and-acknowledgments)

## A palm-sized powerhouse

The IBM Palm Top PC110 arrived in Japan in 1995. It compressed a 486SX computer, a VGA display, a keyboard, PC Card expansion, and CompactFlash storage into a small clamshell.

What fascinated me was the hardware under that keyboard: unusually packaged chips, undocumented custom logic, a compact arrangement of daughterboards, and a complete PC architecture adapted to a machine that could sit in a palm. Its removable storage and camcorder-style battery also made it unusually interesting to later collectors and experimenters.

The machine deserves more than a photograph and a specification sheet. Understanding it means knowing how its parts connect, how the firmware brings them to life, and why a failure in one small corner can stop the entire system.

<p align="center">
  <img width="480" alt="An IBM Palm Top PC110 held in one hand" src="https://github.com/user-attachments/assets/035395bb-da18-442e-9486-4e40237b8320" />
</p>

## A preservation problem

Aging bridge batteries and corrosion have damaged many surviving boards. When a trace disappears under a component or into an inner layer, an ordinary photograph cannot tell a repairer where it should go. Custom silicon makes that problem harder: there is often no convenient public datasheet describing the signal on the other end.

I began reconstructing the machine so that the knowledge would survive individual units. The aim was to make it possible to inspect, repair, reproduce, and reinterpret the hardware using evidence that others could check.

The archive now also contains a detailed investigation of the power system and the operation-charge utility. Those findings refine earlier explanations of charging behavior. The historical motivation remains the same, but the technical account should improve as new evidence appears.

## Sanding a ten-layer board

The motherboard has ten copper layers in a board roughly a millimeter thick. To expose its hidden routing, I sanded it layer by layer and scanned each exposed surface with a flatbed scanner.

This was destructive and unforgiving. Removing too much material could lose a section of a layer before it was captured. A second board, worked from the opposite side, helped recover gaps left by the first attempt.

The scans became a stack of evidence rather than a finished schematic. They needed alignment, interpretation, and comparison with the intact component sides. X-rays and package imagery supplied another way to examine connections that were difficult to see directly.

[Explore the optical archive](https://github.com/ahmadexp/Open-Source-PC110/tree/main/optical)

## Reconstructing the board in KiCad

With the layer images aligned, I traced pads, vias, tracks, power areas, and the connections between them. This was slow manual work. Damaged copper, uncertain component identities, and routes that appeared to go nowhere repeatedly forced a return to the evidence.

A trace on one layer became more meaningful when it met a via, reached a known pin, or matched a repeated circuit elsewhere. The layout and schematic developed together: each helped identify errors in the other.

The result is an editable reconstruction that can be inspected at the net level. It is intended to preserve the original connections signal by signal, while remaining open to corrections when new measurements reveal a mistake.

<p align="center">
  <img width="720" alt="PC110 mainboard schematic reconstruction" src="https://github.com/user-attachments/assets/9c982810-b3e1-4d82-ad55-4d1de2c18353" />
</p>

## Extracting the schematic

The schematic divides a dense physical machine into understandable systems: processor and clocks, chipset and memory, graphics, firmware, storage, PC Cards, audio, keyboard, power, and docking.

That organization changes the kinds of questions a repairer can ask. Instead of guessing which nearby component might be responsible, it becomes possible to follow a reset line, identify the controller that owns an interface, or compare a measured signal with the firmware's expected sequence.

The mainboard was only part of the work. The PSU, modem, dock, RAM module, and keyboard membrane each needed their own reconstruction. Together they make the machine's external connectors and internal boundaries much less mysterious.

[Board guide](Boards-and-schematics) · [Combined schematic PDF](https://github.com/ahmadexp/Open-Source-PC110/blob/main/PCB/PC110-Schematics-Combined.pdf)

## Opening the silicon

Some questions could not be answered from the board alone. The VL82C420, Bowman, and Pluto needed closer investigation.

With **Fred Nielsen and CLC**, the project used laser-based decapsulation and silicon preparation. **John McMaster** contributed high-resolution die imaging and technical consultation. Those images connected custom packages to recognizable functional blocks and made the undocumented chips less opaque.

The VL82C420 investigation identified the integrated AT-compatible functions behind the chipset. Bowman and Pluto required a combination of die inspection, pin mapping, schematic tracing, and firmware analysis.

Later live measurements proved especially valuable. The July service-manual update, for example, corrected the attribution of the floppy controller: it resides in the Super-I/O, while Pluto provides associated glue. Preservation becomes more useful when a prior hypothesis can be replaced with a documented measurement.

[Chip investigation](https://github.com/ahmadexp/Open-Source-PC110/tree/main/Components) · [System architecture guide](Chips-firmware-and-system-architecture)

## Giving the controllers a voice

The main x86 processor is only one participant. Power management and keyboard behavior depend on small controllers with their own firmware.

**Kevin Moonlight's** microcontroller ROM extraction helped make those systems accessible to disassembly and analysis. The power-sense and keyboard-controller studies connect firmware behavior to board signals, front-panel state, and host interfaces.

The Japanese font ROM, system BIOS, modem flash, and storage-controller firmware add other parts of the story. They are distinct artifacts with distinct purposes. Their analysis helps explain why a familiar-looking PC interface can still depend on very specific PC110 hardware.

[Firmware and chip map](Chips-firmware-and-system-architecture)

## From preservation to an interactive machine

The documentation opened several paths.

- **Repair:** trace missing connections, understand startup, and compare failing hardware with live reference captures.
- **Tools:** turn configuration and diagnostic research into PS2TUI, PS2GUI, and focused probes.
- **Hardware experiments:** study memory expansion, display replacements, new docks, alternative form factors, and firmware modifications.
- **Machine implementations:** use the documented interfaces in software and FPGA work.
- **PC110 Atlas:** let more people explore the boards and schematics, then see how they relate to a running machine.

Atlas now reaches phones, tablets, desktops, watches, and spatial environments in different forms. Some editions run personal system media; others emphasize the reference library. A spatial laptop adds a particularly direct connection between the original object's shape, its controls, and its behavior.

None of these experiences replaces the primary evidence. They provide another way into it.

[Try PC110 Atlas](Getting-started) · [Software and FPGA](Software-and-FPGA) · [Modernization](Repair-and-modernization)

## Thanks and acknowledgments

This project depends on human collaboration and a community willing to share scarce hardware knowledge.

| Contributor | Contribution |
| --- | --- |
| **Kevin Moonlight** | Microcontroller ROM extraction |
| **Mike Lycett** | Fundraising, coordination, and promotion |
| **Nick Rogers** | Debugging and verification |
| **John McMaster** | High-resolution die imaging and technical consultation |
| **CLC / Fred Nielsen** | Decapsulation and silicon preparation |
| **Open hardware and retrocomputing contributors** | Testing, discussion, corrections, encouragement, and documentation |

The detailed spatial laptop separately credits **Comugi** for the original 3D model. See [model and license notes](Contributing-and-licenses).

## Talks and coverage

- [Hackaday: Reverse Engineering the IBM PC110, One PCB at a Time](https://hackaday.com/2025/04/06/reverse-engineering-the-ibm-pc110-one-pcb-at-a-time/)
- [VCFMW20: Archaeology of the IBM PC110](https://www.youtube.com/watch?v=8Uja7g9hQlo)
- [Jeff Geerling's reverse-engineering coverage](https://youtu.be/p7IvioiveOo?t=217)
- [LGR's VCFMW20 visit](https://www.youtube.com/watch?v=yIwXQicYClw&t=7595s)
- [Taka's PC110 work](https://garakutaen.sakura.ne.jp/misc2/MlogmP3.html#e0318)

## Continue the story

The most valuable next contribution can be a corrected net, a readable chip marking, a measured waveform, a verified register dump, or a careful report of an unsuccessful test.

[Explore the repository](https://github.com/ahmadexp/Open-Source-PC110) · [Join the discussion](https://github.com/ahmadexp/Open-Source-PC110/discussions) · [How to contribute](Contributing-and-licenses)
