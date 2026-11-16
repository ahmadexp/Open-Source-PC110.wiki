# Spatial PC110

Explore an articulated PC110 in 3D. On Meta Quest, the laptop LCD teaches the hardware. On Apple Vision Pro and in the Android XR preview, it displays the running guest.

**Availability:** the Meta Quest exhibit is free on the [Meta Horizon Store](https://www.meta.com/experiences/pc110-atlas/1424274187425765/). Native visionOS is also released. Android XR remains a preview within the Android edition. See [platform compatibility](Platform-compatibility).

## What differs by platform

| Feature | Apple Vision Pro | Meta Quest | Android XR preview |
| --- | --- | --- | --- |
| Laptop appearance | Detailed adapted Comugi model | Detailed adapted Comugi model | Original reconstructed shell |
| Input | Gaze/pinch and supported system input | Tracked controller rays | Spatial app View surfaces |
| Body movement | Drag mode; body or control-bar grip | Hold controller Grip on shell in Drag mode | Separate grip in Drag mode |
| Rotation | Rotate mode; held pinch-and-drag | Hold controller Grip on shell in Rotate mode | Separate grip in Rotate mode |
| Direct lid gesture | Hold the display's top edge | Not implemented | Not implemented |
| Lid controls | 0–180°, endpoint buttons | 0–180° | 0–180° |
| Surroundings | Mixed immersive placement | Optional See-through passthrough | Runtime-dependent Full Space presentation |
| Independent menu | Yes in free placement | Yes | Yes |
| Validation | Simulator plus selected owner headset checks | Build 11 passed virtual-device checks. Physical testing across headset models remains open. | Simulator checks; physical input/performance unverified |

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

## Meta Quest

Install [PC110 Atlas](https://www.meta.com/experiences/pc110-atlas/1424274187425765/) on Meta Quest 2, Quest Pro, Quest 3, and Quest 3S. The exhibit works offline after installation. No system media is needed.

1. **Inspect the laptop.** Aim a tracked controller at a key, the TrackPoint, or the pen pad and press the trigger. The laptop LCD explains that part. Select the LCD or **Next component** to advance the tour.
2. **Follow a circuit.** Select **Explore hardware**, then **PCB explorer**. Choose a board, isolate a copper layer, or spread the layers apart. Open **Schematics** to follow the same component on a schematic sheet.
3. **Explore the history.** Open **History** to follow the PC110 from its 1995 release through the reconstruction of its electronics. Select **Return to 3D laptop** to resume the tour.

Use **Drag** or **Rotate**, aim at the shell, and hold **Grip** to position the model. Release to leave it in place. The stationary menu lets you adjust scale, open or close the lid, and turn **See-through** on to place the laptop in your room. **Import logo** accepts a local PNG or JPEG for the bezel.

## Android XR preview

Choose **Run > 3D PC110** on a compatible XR runtime. The scene reuses the current guest and its local audio.

The separate grip obeys Drag or Rotate mode while the menu remains stationary. Use the lid slider and size controls; direct body pinch and top-edge lid gestures are not implemented. **Return to 2D / Media**, Android Back, or Ctrl+Alt+Esc returns to the flat Run workspace.

This edition uses reconstructed geometry and pictured control surfaces. Do not expect the detailed Vision Pro model or individually articulated keycaps. Physical-headset hit testing and sustained performance still require validation.

## Model credit and source records

The detailed visionOS and Quest model adapts **IBM Palm Top PC110(1995:Japan)** by **Comugi**, under the separate [3D Warehouse model terms](https://3dwarehouse.sketchup.com/tos). It is not MIT-licensed and is not offered as a standalone model export.

[Original model](https://embed-3dwarehouse-classic.sketchup.com/ar-view/acf68875-947f-4f67-9d19-61d6ce9b91bb) · [Android 1.1.5 source record](https://github.com/ahmadexp/PC110_MiSTer/releases/tag/pc110-android-1.1.5) · [licensing overview](Contributing-and-licenses)
