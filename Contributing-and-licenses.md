# Contributing, credits, and licenses

Good preservation work makes a result easier for the next person to verify. A small correction with clear evidence can be more useful than a broad claim.

## Where to contribute

| Contribution | Best destination |
| --- | --- |
| Schematic, PCB, connector, or hardware finding | [Open-Source-PC110](https://github.com/ahmadexp/Open-Source-PC110) |
| Question, comparison, or proposed investigation | [GitHub Discussions](https://github.com/ahmadexp/Open-Source-PC110/discussions) |
| Desktop installer or package problem | [Desktop distribution issues](https://github.com/ahmadexp/homebrew-pc110-atlas/issues) |
| FPGA implementation work | [PC110_MiSTer](https://github.com/ahmadexp/PC110_MiSTer) |
| Historical background or community discussion | [Discord](https://discord.gg/WvRh6C6WT), [Facebook community](https://www.facebook.com/groups/985746629171739) |

## Hardware and research contributions

Include the board revision, component designator or net, exact source path, and evidence. A good correction identifies both the old interpretation and the observation that changes it.

For measurements, retain the instrument setup and raw capture. For firmware findings, specify the image hash and address convention. For scans, record the viewing side, orientation, scale, and alignment method.

Use **verified**, **inferred**, and **unverified** deliberately. A source-code assertion, a static byte check, a simulated run, and a physical hardware measurement are different evidence types.

Avoid silently converting a whole CAD project when submitting one small net correction. State the KiCad version and any library changes so reviewers can distinguish the intended fix from format churn.

## Application reports and testing

Start with the [troubleshooting report template](Troubleshooting#send-a-useful-report). Identify the distribution channel as well as the version: the Mac App Store and Homebrew apps, for example, are separate editions.

Useful test coverage includes:

- Fold/unfold and rotation while the guest remains active.
- Direct LCD input after using TrackPoint, including at the image edges.
- Full-screen entry and exit with touch, mouse, keyboard, and accessibility controls.
- Media import cancellation, rejection, and preservation of previous files.
- PCB top/underside alignment and layer selection.
- Watch disconnection/reconnection and audio interruptions.
- Spatial lid endpoints, stationary menus, and independent guest-input targets.

Use the project demo or synthetic media for public evidence where possible. Personal guest files stay private.

## Keeping the wiki current

For a release update, record:

1. The platform and distribution channel.
2. Version and build number where relevant.
3. Whether it is a source release, uploaded candidate, submitted review, approved package, or publicly downloadable release.
4. The date and source of that observation.
5. Feature changes and remaining validation limits.

An approved phone release does not approve an Amazon build. A successful install test does not validate a complete guest operating system. A source archive does not mean a store binary is available.

Update the [compatibility table](Platform-compatibility), [release record](Release-notes), and affected how-to page together. Keep the source documents linked near detailed claims.

## Licenses and ownership

| Material | Governing source |
| --- | --- |
| Open-Source-PC110 hardware project, board/schematic material, and project documentation | [Project LICENSE](https://github.com/ahmadexp/Open-Source-PC110/blob/main/LICENSE): **CC BY-NC 4.0**, with the creator's stated separate commercial rights |
| Original Atlas application code | [Application licensing record](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/LICENSING.md): **MIT**, subject to the scope stated there |
| Bundled third-party libraries, runtimes, and dependencies | Their own notices, licenses, and corresponding-source obligations; see the release's [source and runtime records](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/desktop/packaging/RUNTIME-SOURCES.md) |
| Detailed visionOS / Quest laptop model by **Comugi** | Separate [3D Warehouse terms](https://3dwarehouse.sketchup.com/tos); not MIT and not a standalone model/source download |
| IBM firmware, PersonaWare, DOS, Windows, and personal guest files | Their respective owners' rights; the application license does not relicense them |
| IBM and other product names, logos, and marks | Their respective owners; no affiliation or endorsement is implied |

Publicly accessible research material is not automatically unrestricted for every use. Read the actual license files and preserve attribution and notices when reusing material.

The model adaptation is packaged as part of the interactive application. It is not offered as an exportable asset. Public source builds retain a reconstructed fallback shell when the separately licensed asset is absent.

Atlas releases do not include proprietary operating-system or PersonaWare media. The presence of historical firmware analysis in the research archive does not change the terms governing a reader's own media.

## Human acknowledgments

**Ahmad Byagowi** leads the Open-Source PC110 project.

The project credits **Kevin Moonlight** for microcontroller ROM extraction, **Mike Lycett** for fundraising and coordination, **Nick Rogers** for debugging and verification, **John McMaster** for die imaging and consultation, **CLC / Fred Nielsen** for decapsulation and silicon preparation, and the wider hardware and retrocomputing community for contributions.

**Comugi** created the original detailed spatial laptop model. Its adaptation carries separate notices and does not imply the creator's endorsement.

[Read the project story](Project-story) · [Original model](https://embed-3dwarehouse-classic.sketchup.com/ar-view/acf68875-947f-4f67-9d19-61d6ce9b91bb)

## Privacy when sharing evidence

Remove personal files, account information, and unrelated device details from screenshots and logs. Supply hashes, sizes, formats, and reproducible steps instead of uploading entire private guest disks. Never include signing credentials or service API keys in a report.
