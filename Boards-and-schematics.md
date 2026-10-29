# Boards and schematics

**Start with the schematic, locate the component on the board, then use the scans to check the physical evidence.** Atlas is a visual guide; the repository contains the editable designs and full-resolution reference material.

[Board index](#recreated-board-index) · [Reading layers](#reading-the-mainboard-stack) · [Atlas explorer](#using-the-atlas-pcb-explorer) · [Evidence workflow](#from-a-net-to-physical-evidence)

## Recreated board index

The current [PCB index](https://github.com/ahmadexp/Open-Source-PC110/blob/main/PCB/README.md) specifies different KiCad versions by project.

| Board | Function | Copper layers | Project requirement | Source |
| --- | --- | --- | --- | --- |
| Mainboard | CPU, chipset, graphics, memory, storage, and system interfaces | 10 | KiCad 9.0; Alternate KiCad Library | [Mainboard](https://github.com/ahmadexp/Open-Source-PC110/tree/main/PCB/Mainboard) |
| PSU | Power conversion, sensing, and management circuitry | 4 | KiCad 10.0.4; project libraries included | [PSU](https://github.com/ahmadexp/Open-Source-PC110/tree/main/PCB/PSU) |
| Keyboard membrane | Passive key matrix and ribbon connections | 2 + 2 | KiCad 9.0; Alternate KiCad Library | [Keyboard](https://github.com/ahmadexp/Open-Source-PC110/tree/main/PCB/Keyboard) |
| Docking station | Port expansion and associated circuitry | 4 | KiCad 10.0.4; project libraries included | [DockingStation](https://github.com/ahmadexp/Open-Source-PC110/tree/main/PCB/DockingStation) |
| Modem | Internal 14.4 kbps modem/fax board | 6 | KiCad 10.0.4; project libraries included | [Modem](https://github.com/ahmadexp/Open-Source-PC110/tree/main/PCB/Modem) |
| 16 MB RAM module | Memory expansion daughterboard | 4 | KiCad 9.0; Alternate KiCad Library | [RAM-16MB](https://github.com/ahmadexp/Open-Source-PC110/tree/main/PCB/RAM-16MB) |

Use the [Alternate KiCad Library](https://alternatekicadlibrary.com/) where required. Before saving a project with a newer KiCad version, preserve a clean copy and inspect any conversion or missing-library messages.

### Schematic entry points

- [Combined schematic PDF](https://github.com/ahmadexp/Open-Source-PC110/blob/main/PCB/PC110-Schematics-Combined.pdf)
- [Mainboard single-sheet source and PDF](https://github.com/ahmadexp/Open-Source-PC110/tree/main/PCB/Mainboard/Single-Sheet-Schematic)
- [Service manual](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/Service-Manual/readme.md), connecting the sheets to system behavior
- [Datasheet index](https://github.com/ahmadexp/Open-Source-PC110/tree/main/datasheets), including board and connector references

<p align="center">
  <img width="720" alt="Reconstructed PC110 mainboard layout" src="https://github.com/user-attachments/assets/24e71d16-02dd-4cf2-a335-273538d7219c" />
</p>

*The recreated layout connects the scanned physical board to an editable electrical design.*

## Reading the mainboard stack

The optical archive names the layers in this top-to-bottom order:

```text
Top component side
  FC2
  FC1
  IP1   power
  IC1
  IC2
  IC3
  IC4
  IP2   ground
  BC1
  BC2
Bottom component side
```

These are the archive's scan labels. Do not infer a KiCad internal-layer name solely from the scan filename.

The component overlays, mask-removed photographs, and copper exports are different kinds of evidence. A bottom-side photograph may need a mirrored viewing convention, whereas a copper export may already be registered in board coordinates. Mirroring both can introduce the very error an overlay is intended to reveal.

[Mainboard layer archive](https://github.com/ahmadexp/Open-Source-PC110/tree/main/optical/layers) · [Full optical index](https://github.com/ahmadexp/Open-Source-PC110/blob/main/optical/README.md)

## Using the Atlas PCB explorer

The research dataset covers the mainboard, PSU, modem, RAM expansion, and dock. The exact controls differ by edition.

1. Select the board before adjusting the view.
2. Begin with an outside layer and its component overlay.
3. Hide unrelated layers or reduce opacity to follow a particular net.
4. Increase layer spacing to inspect how a via travels through the stack.
5. Rotate or orbit to inspect the underside.
6. Return to 2D or reset the view to compare with the source scan.
7. Open the corresponding schematic sheet to interpret connectivity.

In current desktop releases, **Hardware > 3D PCB** provides rotation/orbit, zoom, layer visibility, X-ray layers, layer spacing, 2D view, and reset. Horizontal drag rotates; vertical drag orbits. Tilt can pass through edge-on to reveal the underside.

The 3D PCB is a projection of registered board layers. It is not the spatial laptop model, and a component image is not a fully modeled solid component.

### Alignment corrections

Current Android and desktop work uses a shared physical coordinate frame for board layers. Bottom assembly artwork is mirrored in texture space only; copper stays in board space. Layer drawing order reverses when viewed from underneath, and the mainboard copper follows the board outline.

When reporting an apparent shifted or flipped layer, include the **board, layer names, view side, opacity, spacing, app version, and screenshot**. An image taken from an oblique underside view without that context is difficult to diagnose.

## From a net to physical evidence

For a display fault, for example:

1. Locate **U51, F65535**, in the mainboard schematic.
2. Follow its display and memory connections.
3. Locate the matching pads and vias in the PCB project.
4. Compare the relevant copper layers and optical scans.
5. Read the [display-controller study](https://github.com/ahmadexp/Open-Source-PC110/blob/main/Discovery/65535/readme.md) for register and panel context.
6. Record whether a conclusion comes from a traced net, disassembly, measurement, or inference.

Do not treat visual proximity as electrical connectivity. Conversely, an apparent break in a damaged or partially sanded scan can be a missing observation rather than proof of an intentional open circuit.

## Beyond the mainboard

The archive also contains modem and PSU internal layers, dock ribbon scans, RAM-module images, package X-rays, and die photography for the CPU and custom chips. Use those sources when the answer is inside a package or on a daughterboard rather than on the visible mainboard surface.

**Next:** [system architecture](Chips-firmware-and-system-architecture) · [repair and modernization](Repair-and-modernization) · [report a correction](Contributing-and-licenses)
