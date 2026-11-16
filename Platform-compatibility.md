# PC110 Atlas platform compatibility

**Checked November 15, 2026:** Google Play production (mobile and Android XR), Microsoft Store, Meta Horizon Store, and the preview and pending channels below. Other channel dates are in the [release record](Release-notes).

[Released editions](#released-editions) · [Previews](#previews-and-pending-channels) · [Feature differences](#edition-differences) · [Installation](#install-or-update)

## Released editions

| Platform / channel | Requirements | Availability and scope |
| --- | --- | --- |
| **iPhone and iPad** | iOS / iPadOS 17+ | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183). Public listing shows **1.0.3**. Hardware reference, personal-media workflow, and interactive console. |
| **iPhone Duo adaptation** | Supported Duo environment using the native iOS edition | Included since **1.0.2**: adaptive console, hinge alignment, inner/outer-display transitions. Simulator and geometry checks are documented; complete physical-device validation remains outstanding. |
| **Apple Watch** | watchOS 10+, paired iPhone | [App Store companion](https://apps.apple.com/us/app/pc-110/id6801404183). Live display, remote controls, PersonaWare shortcuts, and guest audio from the iPhone. |
| **Apple Vision Pro** | visionOS 2+ | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183). Native spatial edition with an interactive 3D laptop and local guest session. |
| **Meta Quest** | Meta Quest 2, Quest Pro, Quest 3, and Quest 3S with tracked controllers | Free Early Access release on the [Meta Horizon Store](https://www.meta.com/experiences/pc110-atlas/1424274187425765/). Includes the detailed laptop, component lessons, PCB explorer, schematics, and history. |
| **Apple TV** | tvOS 17+ | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183). Hardware, schematics, and history reference with Siri Remote navigation. No guest execution or media import. |
| **Mac App Store** | macOS 14+, Apple M1 or later | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183). Separate from the standalone desktop distribution. |
| **Mac standalone / Homebrew** | macOS 12+; Intel x64 or Apple silicon ARM64 | **1.0.3**, published October 17. [Downloads](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.3). Both architectures are Developer ID signed, notarized, and stapled. |
| **Windows / Microsoft Store** | Windows 10 build 19041 or later, x64 | [PC110 Atlas](https://apps.microsoft.com/detail/9P4QHSVPL2VF), free. |
| **Windows standalone** | Windows 10+ x64 | **1.0.3** [MSI and EXE](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.3). Built and tested on Windows 11 x64. Installers are not Authenticode signed. |
| **Windows / Chocolatey** | Windows 10+ x64 | [**1.0.3**](https://community.chocolatey.org/packages/pc110-atlas/1.0.3) is listed as latest with **Exempted** status. Validation and installation verification passed; scanning has a file-size exemption. |
| **Android phones, tablets, and foldables** | Android 8.0+ with a 64-bit ARM64 or x86-64 runtime | [Google Play](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas), **1.1.6 (12)**, active in production. Includes ZIP import, direct screen pointing, keyboard/mouse input, and fold-aware layouts. |
| **Android XR** | Compatible 64-bit Android XR headset | Included in the [Google Play production app](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas), **1.1.6**. The optional Full Space laptop is a preview tested in the XR simulator. Physical input, placement, and sustained performance still need headset testing. See [spatial controls](Spatial-PC110#android-xr-preview). |
| **Wear OS / PC110 Live** | Wear OS 3+; paired compatible Android phone with Google Play services | [Google Play companion](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas), **1.1.5**, production rollout published October 20. Physical pairing/audio coverage remains limited. |
| **Chromebooks and Android handhelds** | Compatible 64-bit Android runtime and Google Play availability | Included in the Android edition: resizable workspace and optional gamepad controls. Real-device coverage varies; Intel runtime, ChromeOS, and controller combinations need broader testing. |
| **Linux / Snap** | amd64 or arm64 Linux desktop with snapd | [Snap Store](https://snapcraft.io/pc110-atlas), **1.0.0 stable**. Portable edition. |
| **Linux / APT** | Compatible amd64 or arm64 graphical Linux system | [Signed repository setup](https://ahmadexp.github.io/homebrew-pc110-atlas/). Published portable packages; not automatically updated to the Mac/Windows feature set. |
| **Linux / YUM or DNF** | Compatible x86_64 or aarch64 graphical RPM system | [Signed repository setup](https://ahmadexp.github.io/homebrew-pc110-atlas/). Check the package version and distribution requirements. |
| **Pinokio** | Pinokio 8.2+ and a supported macOS, Windows x64, or Linux x64/ARM64 installation | [Public launcher](https://github.com/ahmadexp/pc110-atlas-pinokio). Launches the appropriate installed edition; it does not create feature parity between platforms. |

The unified Apple listing establishes the listed platform requirements and current listing version. It does not imply that every Apple platform uses the same binary build number.

## Previews and pending channels

| Target | Current position | Evidence / access |
| --- | --- | --- |
| **Amazon Fire tablets** | ARM64 build for API 26+, ready for Fire hardware testing. Simulator checks passed. File selection and boot on a physical Fire tablet still need verification. | [Android source release](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.6). No public Amazon Appstore listing verified. |
| **Raspberry Pi / Pi-Apps** | The 1.0.1 ARM64 review package is available to install manually and was tested on Raspberry Pi 5. The catalog request is open. Both upstream PR checks stopped at checkout, before app validation. | [Download the ARM64 package](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.1) · [Six passing fork tests](https://github.com/ahmadexp/pi-apps/actions/runs/35410295929) · [Pi-Apps PR #3051](https://github.com/Botspot/pi-apps/pull/3051) |
| **IRIX / Unix X11** | Experimental IRIX 6.5 MIPS n32 source kit. Linux X11 frontend checks do not establish operation on an SGI workstation. | [Source release](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/irix-v1.0.0), [build guide](https://github.com/ahmadexp/homebrew-pc110-atlas/blob/main/unix/README.md) |
| **Web browser** | WebAssembly build works locally. Guest boot, framebuffer output, keyboard input, disk export, and restart passed on November 15. | Public hosting URL unverified. |
| **Samsung Tizen / Family Hub** | Browser prototype tested in desktop Chromium. A signed native package and physical device test are still outstanding. | Samsung received the Family Hub partnership request on October 13. Partner approval and a public listing remain unconfirmed. |
| **PlayStation** | Concept plan drafted. Developer registration is incomplete in the latest project record. | No console build or public download verified. |

**Not currently supported:** Android TV / Google TV store installation, Android Auto or Automotive, 32-bit Android runtimes, and Amazon Vega OS. A 64-bit CPU alone does not establish a 64-bit Android operating system.

## Edition differences

| Capability | Current Apple guest-capable editions | Android 1.1.5 | Mac/Windows desktop 1.0.3 | Published portable Linux 1.0.0 |
| --- | --- | --- | --- | --- |
| Hardware and schematic reference | Yes | Yes | Yes | Yes |
| Bring personal BIOS and disks | Yes | Yes | Yes | Yes, with portable-core limits |
| One-file ZIP setup | Yes | Yes | Yes | Do not assume newer import features |
| Direct screen pointing | Supported guests | Supported guests | Supported guests | Portable input behavior |
| Guest audio | Supported runtime and guest | Supported runtime and guest | Yes | No |
| Persistent guest disk changes | Private working media | Private working media | Private working media | Not provided by the portable core |
| Windows 95 | Image/driver dependent | Image/driver dependent | **Experimental; known stability issues** | Not supported |
| Freestanding 3D laptop | Native visionOS | Android XR preview | No; 3D **PCB** exploration is different | No |
| Watch transport | iPhone to Apple Watch | Android phone to Wear OS | No | No |

The Raspberry Pi 1.0.1 candidate uses a different runtime from the published portable Linux packages. Read its own test record. The Quest hardware exhibit and the Apple TV reference edition do not run guest software. Watch companions use the paired phone.

## Install or update

### Mac with Homebrew

For a new installation:

```sh
brew install --cask ahmadexp/pc110-atlas/pc110-atlas
```

If Homebrew reports an untrusted tap when using the short cask name, explicitly trust the individual cask:

```sh
brew tap ahmadexp/pc110-atlas
brew trust --cask ahmadexp/pc110-atlas/pc110-atlas
brew install --cask pc110-atlas
```

The trust command applies to Homebrew versions with tap-trust support. Trusting a cask permits Homebrew to evaluate its package definition. See [Homebrew's tap-trust guide](https://docs.brew.sh/Tap-Trust).

Update an existing installation:

```sh
brew update
brew upgrade --cask pc110-atlas
```

Shut down the guest first. Back up personal media. Ordinary desktop updates preserve media; Homebrew's `--zap` removes application data.

### Windows with Microsoft Store

Open [PC110 Atlas in the Microsoft Store](https://apps.microsoft.com/detail/9P4QHSVPL2VF) on a compatible Windows PC and select **Get**. The listing names **Ahmad Byagowi** as the publisher.

### Windows with Chocolatey

```powershell
choco install pc110-atlas
```

For an existing installation:

```powershell
choco upgrade pc110-atlas
```

The [package page](https://community.chocolatey.org/packages/pc110-atlas/1.0.3) records the current checks. “Exempted” is not a claim that a malware scan passed.

### Linux with Snap

```sh
sudo snap install pc110-atlas
```

For DEB/RPM distributions, follow the [maintained repository instructions](https://ahmadexp.github.io/homebrew-pc110-atlas/), including signing-key setup and supported distributions.

### Direct downloads

Select the installer for your architecture from the [desktop release](https://github.com/ahmadexp/homebrew-pc110-atlas/releases/tag/desktop-v1.0.3), and compare it with `SHA256SUMS` from that release. Do not substitute the Mac release for a Linux package or assume an ARM64 installer works on a 32-bit OS.

**Next:** [media setup](Media-and-customization) · [known limitations](Troubleshooting) · [dated release evidence](Release-notes)
