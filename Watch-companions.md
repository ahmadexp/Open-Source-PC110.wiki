# Watch companions

**The phone runs the PC110; the watch is a remote display and input surface.** Firmware and guest disk images remain on the phone. A watch is not a standalone host for the original system.

| Companion | Phone | Minimum watch system | Distribution |
| --- | --- | --- | --- |
| Apple Watch companion | Paired iPhone | watchOS 10 | [App Store](https://apps.apple.com/us/app/pc-110/id6801404183) |
| PC110 Live for Wear OS | Paired compatible Android phone with Google Play services | Wear OS 3 | [Google Play](https://play.google.com/store/apps/details?id=org.opensourcepc110.atlas) |

## Apple Watch

1. Install the phone app and its watch companion.
2. Open Atlas on the paired iPhone and start a guest or the available demo.
3. Keep the phone session available and open **Live** on the watch.
4. Tap the live display to point and select, or use the pointer and keyboard controls.
5. Open the PersonaWare shortcuts when using a compatible PersonaWare session.

The companion includes shortcuts for the sixteen original PersonaWare launcher applications. They do not install PersonaWare or supply its media.

### Full-screen display

Tap the expansion button on the Live preview. Use the magnifier to enlarge the guest or return to fitting the complete display. The **ellipsis** shows or hides the controls. The view avoids adding a redundant custom close-circle over the guest.

The fit view preserves the full 4:3 guest image. A watch screen's shape and rounded corners mean a filled display can crop content; enlargement cannot create additional guest pixels.

The Digital Crown provides relative vertical pointer movement in the live console. Left/right click, Enter, Escape, and the keyboard/shortcut surfaces remain useful when an old interface is too small to touch precisely.

### Audio

Guest audio is transported from the iPhone session. Verify audible guest output on the phone before diagnosing the watch path. Keep the devices connected and check watch volume, output routing, and active audio interruptions.

Apple Watch live audio was confirmed working in owner testing. That result does not establish identical behavior on every watch model or connection condition.

## Wear OS / PC110 Live

1. Install compatible phone and watch builds from the same distribution.
2. Pair the devices through their normal system setup.
3. On the phone, open **Run**, start the guest, and select **Enable watch link**.
4. On the watch, open PC110 Live and tap **Link**. Select the phone if more than one is available.
5. Tap or drag the live screen for pointer input. **Keys**, Enter, and Esc send guest input.
6. Hold the screen to hide controls; **Back** restores them.
7. Use the audio control to opt into guest audio. Tap **Link** again to disconnect.

The link is not enabled simply by opening the phone app. The Amazon/Fire build omits this Google-services-based transport.

### What is transferred

The Wear companion receives a compact live JPEG preview, up to 320 × 240 at 4 frames per second, plus optional 11.025 kHz mono guest audio. This is a small-screen remote view, not the full-resolution local display or a high-frame-rate stream.

Transport uses Google's paired-device Data Layer. It does not expose an app-hosted public server. Leaving Run, backgrounding the sharing session, or stopping the watch link ends sharing; reconnection is manual.

### Validation limits

Version 1.1.5 reached production with the Android phone release on October 20. Round, square, rectangular, and large-text layouts have been checked, and protocol/audio queues have automated coverage. Physical Data Layer pairing, speaker output, and Bluetooth recovery still need broader device testing.

Published availability is not a claim that all watch/phone pairs have been validated.

## If the watch is blank or silent

| Symptom | Check first |
| --- | --- |
| Waiting for display | Is the guest running and producing a frame on the phone? |
| Phone visible but input ignored | Is the guest active, and is the companion connected to the intended phone/build? |
| Wear cannot find the phone | Is **Enable watch link** on, Run open, and Google Play services available? |
| Image works but no audio | Is the guest producing sound, and is watch audio enabled where required? Check output volume and interruptions. |
| Stops after leaving the phone app | Live transport is foreground/session dependent; it is not an unattended background service. |
| Cursor does not match touch | Check the supported guest pointer setup in the [controls guide](Controls-and-foldable-displays). |

Do not solve a connection problem by deleting the phone app or clearing its data before backing up personal media.

**Related:** [platform requirements](Platform-compatibility) · [media setup](Media-and-customization) · [troubleshooting](Troubleshooting)
