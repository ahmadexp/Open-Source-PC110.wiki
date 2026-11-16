# Controls and foldable displays

The flat console connects the pictured PC110 controls to the same guest as the display-only view. Resizing, zooming, and folding should change the presentation without creating another machine.

[Direct pointing](#direct-screen-pointing) · [Keyboard](#keyboard-and-pointer-controls) · [Full screen](#full-screen-and-zoom) · [Surface Duo](#surface-duo-and-duo-2) · [iPhone Duo](#iphone-duo) · [Gamepads](#android-gamepads)

## Direct screen pointing

**Point where you want the guest cursor to go.** In current supported native releases, host mouse movement over the emulated LCD and touch on that LCD map to guest coordinates automatically.

1. Move the host cursor onto the actual guest image, or touch a point on it.
2. The guest cursor follows that position when a compatible guest driver is active.
3. Click or tap to select. Supported held-touch/drag input positions the cursor before pressing the guest button.
4. Use the pictured TrackPoint whenever relative movement is more convenient.
5. Return to the LCD to resume direct pointing. No optional alignment switch is required.

The same image rectangle is used for drawing and coordinate mapping. Letterbox margins outside the guest image are not guest coordinates. Zoom, lid position, or rotation must be accounted for by the relevant presentation.

### Why the guest driver matters

The host knows where a touch occurred, but an old guest can still interpret input as relative mouse motion. Recent releases prepare the matching driver for recognized PersonaWare and Windows FAT12/FAT16 working disks. The previous working disk is preserved; startup configuration backups are also retained.

That preparation is deliberately limited. FAT32, unsupported containers, unfamiliar directory layouts, and other operating systems are not automatically rewritten. Relative TrackPoint input remains available. Guest applications may hide or constrain their cursor, so matching the host's visible pointer is not meaningful in every program or BIOS screen.

On Meta Quest, aim a controller at the laptop and press the trigger to select a component lesson. Selecting the LCD advances the tour. See [Quest controls](Spatial-PC110#meta-quest).

## Keyboard and pointer controls

| Control | Meaning |
| --- | --- |
| Pictured JIS keyboard | Sends the PC110 key mapping, including its distinctive Enter key and function layer |
| Host keyboard | Sends supported physical keys while the guest input surface has focus |
| Red TrackPoint | Relative pointer movement |
| Blue pointer buttons | Left mouse button |
| Green pointer buttons | Right mouse button |
| Handwriting / signature pad | Separate pen-pad input, not a mouse click on the LCD |
| Spatial **Drag lock** | Holds the guest's left mouse button; unrelated to moving the laptop in the room |

Desktop **1.0.3** uses the revised keyboard artwork and hit regions: **Up is above Down**, separate from Ro and Right Shift. Both pictured and physical Up were checked. If a key appears stale, verify the installed edition and version before treating it as a guest problem.

Modifier behavior depends on the input surface. In visionOS, Shift, Ctrl, Alt, and Fn are one-shot selections; lock keys toggle. Release held input before switching applications. Focus changes and scene transitions release controls in the supported paths to avoid a stuck guest key.

### PersonaWare calibration

Some original images stop at handwriting-pad calibration before the launcher appears. Respond on the **pictured pen pad**, following the guest's prompts for upper-left, upper-right, lower-left, and lower-right. Tap and release each requested corner. Use the actual lower edge for the bottom corners.

A guest waiting for this input is not necessarily stuck booting. Clicking the LCD cannot substitute for the pad's own input channel.

## Full screen and zoom

| Edition | Enter / adjust | Leave |
| --- | --- | --- |
| Apple flat display | Open the guest display or expand the console; use available fit/zoom controls | Use the display's **Exit** or console's **Done** control |
| Android | **Run > Full screen**; **Show controls** expands the floating menu | **Exit full screen**, Android **Back**, or **Ctrl+Alt+Esc** |
| Mac/Windows desktop | Full-screen console or **Display only / Show PC110 console** | Visible **Exit full screen** control |
| Apple Watch | Expansion button on **Live**; choose fit or zoom | Use watchOS dismissal/navigation; the ellipsis shows or hides controls |
| Wear OS | Hold the live screen to hide controls | **Back** restores them |

On Android, Escape releases captured host mouse input when capture is active. Otherwise it remains a guest key. Use the explicit host exit route rather than assuming Esc always leaves full screen.

## Surface Duo and Duo 2

The operating system must first place the app across both screens. Atlas cannot make a single-screen window span merely by drawing a wider console.

1. Open the app and span it using the Surface Duo system gesture, or enable **Settings > Surface Duo features > Span apps automatically** for PC110.
2. A separate preview installation has its own spanning entry.
3. Enter full screen and use **Align hinge** for the whole pictured laptop.
4. Use **Separate panels** if independently arranged display and keyboard panes are more useful.
5. Rotate the device to the posture you prefer, then check that the screen and keyboard remain on their intended sides.

The aligned console uses one shared transform for artwork and touch targets. The floating controls avoid reserving an entire toolbar row; expanding their menu should not resize or shift the hinge mapping.

Surface Duo 2 was used for owner testing of spanning, full-screen refinements, PersonaWare boot, and control placement. This does not establish coverage of every foldable device, launcher, posture, or accessibility setting.

## iPhone Duo

The native iOS adaptation was released in **1.0.2** and retained in later versions. It follows system-reported display changes and the division region rather than guessing the hinge from a fixed screen midpoint.

- The expanded console defaults to hinge lock when the inner display reports a suitable division.
- A horizontal fold places the lid above the keyboard.
- A vertical fold rotates the console clockwise, placing the lid to the right of the keyboard.
- The lock control switches between hinge alignment and free pan/zoom.
- Closing to the outer display restores ordinary upright presentation.
- The running console and keyboard state are retained across supported size changes.

Simulator checks covered open, book, and closed poses, rotation, lock/unlock, exit controls, and retained key state. They do not establish physical-device guest performance or audio reliability. This implementation and Surface Duo spanning are different platform mechanisms.

## Android gamepads

Guest gamepad control is opt-in; ordinary controller navigation remains useful for the app interface.

| Control in guest mode | Guest action |
| --- | --- |
| Left stick | Pointer movement |
| D-pad / hat | Arrow keys |
| A or Start | Enter |
| B | Escape |
| X | Space |
| Y | Tab |
| L1 / R1 | Left / right mouse button |
| Select | Switch guest control / app navigation |

System Home, volume, and Back remain system controls. Physical controller mappings vary, and broad USB/Bluetooth validation is still incomplete.

**Related:** [media and driver preparation](Media-and-customization) · [spatial controls](Spatial-PC110) · [input troubleshooting](Troubleshooting)
