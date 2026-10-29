# Spatial PC110

A spatial edition places an articulated PC110 laptop in a 3D environment, with a live guest display and interactive controls. It is distinct from the **3D PCB explorer**, which separates and rotates board layers.

**Availability:** native visionOS is released. Meta Quest is not publicly released on the Horizon Store. Android XR's spatial mode remains a preview within the Android edition. See [platform compatibility](Platform-compatibility).

## What differs by platform

| Feature | Apple Vision Pro | Meta Quest preview | Android XR preview |
| --- | --- | --- | --- |
| Laptop appearance | Detailed adapted Comugi model | Detailed adapted model in packaged candidates; source fallback also exists | Original reconstructed shell |
| Input | Gaze/pinch and supported system input | Tracked controller rays | Spatial app View surfaces |
| Body movement | Drag mode; body or control-bar grip | Hold controller Grip on shell in Drag mode | Separate grip in Drag mode |
| Rotation | Rotate mode; held pinch-and-drag | Hold controller Grip on shell in Rotate mode | Separate grip in Rotate mode |
| Direct lid gesture | Hold the display's top edge | Not implemented | Not implemented |
| Lid controls | 0–180°, endpoint buttons | 0–180° | 0–180° |
| Surroundings | Mixed immersive placement | Optional See-through passthrough | Runtime-dependent Full Space presentation |
| Independent menu | Yes in free placement | Yes | Yes |
| Validation | Simulator plus selected owner headset checks | Selected Quest Pro checks; performance and broader hardware gaps remain | Simulator checks; physical input/performance unverified |

The spatial model is an artistic reconstruction, not a precision mechanical scan.

## Apple Vision Pro

### Enter the laptop

Choose **3D PC110** from the main controls or guest-display window. The laptop uses the same guest, media, display, and audio session as the flat view. Opening it does not boot a second machine.

The mixed immersive view supports free placement. **Return to window** restores a shared-space volume; **Move freely** reopens free placement. Other applications' windows are hidden during the immersive experience.

### Move and rotate

- Select **Drag mode** to move the laptop without intentionally changing its angle.
- Select **Rotate mode** to turn it in place.
- In Rotate mode, pinch and hold the body or lower display bezel, then move left/right to turn and up/down to tilt. Keep holding during the movement.
- The white grip below the control bar provides the same selected operation.
- The menu and grip stay in their room-space location while the laptop moves.
- **Reset view** restores the initial pose and size.

The top display edge, live LCD, keyboard, and pointer controls are separate targets. Grabbing a key or the screen should perform its input action rather than move the chassis.

### Open and close the lid

Use the angle control, **Close lid**, or **Open fully**. For a direct gesture, pinch and hold the **very top edge of the display**, then move it around the hinge. The base remains in place, and the angle is constrained to the supported range.

A closed lid hides the live LCD. Scale choices include true size and enlarged views; “true size” follows the supplied model's approximately 158 mm chassis width.

### Use the guest

Look at a key and pinch. The live LCD accepts pointing input; TrackPoint and colored mouse buttons remain available. **Drag lock** holds a guest mouse button and is separate from the laptop's Drag/Rotate mode.

**Media** opens the dedicated personal-media window alongside the laptop. **2D display** opens the flat guest display. Both retain the running session.

### Share the flat display

On visionOS 26+, open **PC110 Display** through **Guest display** or **2D display**. The route returns to shared space before presenting the flat window.

Use the system **Share Window** action by the window handle. If necessary, choose **Prepare display for sharing** to leave free placement first. This is ordinary view-only window sharing, not remote input or synchronized guest sessions. The 3D volume is not made shareable by this route.

Close private guest content before sharing. Returning to an immersive experience can interrupt sharing.

## Meta Quest preview

The packaged detailed model includes the articulated lid, individual keyboard controls, status LCD, and live display. The casing and keycaps were darkened while preserving legends and colored controls.

1. Use the fixed **Switch to Rotate / Switch to Drag** button.
2. Aim at the shell and hold the controller's **Grip**.
3. Move or turn the laptop according to the selected mode.
4. Release to keep the pose. Use the menu's recenter/reset action deliberately when needed.

Tracked controllers are required. Hand tracking and a direct top-bezel lid gesture are not implemented.

### See-through

The See-through switch displays the current state and the action to turn it on or off. On supported headsets it places the room behind the laptop and menu.

During owner testing, a persistent black background remained even in a room-only diagnostic scene. Restarting the headset restored the room view, confirmed by both the owner and runtime presentation evidence. The precise original runtime cause was not established.

If it recurs, compare the headset's Home passthrough with the app, toggle See-through once, and record the exact build. Save the guest before restarting the headset. A successful API call alone does not prove that the room was visible.

### Personal logo

The Quest model has a blank logo area by default. **Import logo** accepts an authorized PNG or JPEG; **Replace logo** and **Remove logo** manage it locally. The decal follows the lid and preserves its aspect ratio. This does not replace the complete laptop model.

If a source build shows a simpler shell, the separately licensed detailed asset may be absent. The fallback is intentional; a public source archive is not a standalone distribution of the licensed model.

### Review and performance limits

As last confirmed October 27, the Horizon Store review requested changes under its content criterion concerning emulators. A reconsideration request explains the educational hardware-reference scope while acknowledging the guest-running functionality. No approval or public release is confirmed.

Build 10 adds direct controller-ray pointing at the LCD but has not replaced the submitted build or completed physical-headset validation. Earlier short Quest Pro samples also showed limited application frame rates; the system compositor rate is not a substitute for measured app performance.

## Android XR preview

Choose **Run > 3D PC110** on a compatible XR runtime. The scene reuses the current guest and its local audio.

The separate grip obeys Drag or Rotate mode while the menu remains stationary. Use the lid slider and size controls; direct body pinch and top-edge lid gestures are not implemented. **Return to 2D / Media**, Android Back, or Ctrl+Alt+Esc returns to the flat Run workspace.

This edition uses reconstructed geometry and pictured control surfaces. Do not expect the detailed Vision Pro model or individually articulated keycaps. Physical-headset hit testing and sustained performance still require validation.

## Model credit and source records

The detailed visionOS and Quest model adapts **IBM Palm Top PC110(1995:Japan)** by **Comugi**, under the separate [3D Warehouse model terms](https://3dwarehouse.sketchup.com/tos). It is not MIT-licensed and is not offered as a standalone model export.

[Original model](https://embed-3dwarehouse-classic.sketchup.com/ar-view/acf68875-947f-4f67-9d19-61d6ce9b91bb) · [Quest 1.1.1 source record](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-quest-1.1.1-10) · [Android 1.1.5 source record](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.5) · [licensing overview](Contributing-and-licenses)
