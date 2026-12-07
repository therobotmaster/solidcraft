# macOS qualification matrix

Record the SolidCraft commit or release, bundle ID, macOS build and architecture, 3DxWare version, connection state and test evidence with each run. Use a disposable sample document and a test profile so settings and document changes are reversible.

**Baseline** means the behavior was observed before this branch. **Pending** means the acceptance check has yet to run. **N/A** means the device lacks the hardware.

| Check | Acceptance | Enterprise `256F:C633` | Notebook `046D:C628` |
| --- | --- | --- | --- |
| USB enumeration | Match VID and PID in the macOS USB/HID listing | Baseline from earlier dual-device inventory | Baseline from earlier inventory and local HID check |
| Basic navigation | Move the cap and confirm the intended model responds | Pending | Baseline user report, model rotated |
| Six-axis regressions | Exercise both directions on X/Y/Z and Rx/Ry/Rz. Compare direction, speed, orbit pivot, dead zone and stop-on-release with the baseline | Pending | Pending |
| Other navigation input | Mouse and trackpad orbit, pan and zoom retain baseline behavior. Cap movement produces no duplicate wheel zoom | Pending | Pending |
| Focus and recovery | Switch to another app and between SolidCraft windows. Unplug/reconnect, relaunch and sleep/wake. Only the focused model responds and keys never stick | Pending | Pending |
| Existing fallback | Verify behavior with the vendor helper absent on a test setup and when it returns. Exercise the existing fallback and verify motion comes from one source at a time | Pending | Pending |
| Native app recognition | Focus the packaged app. 3Dconnexion Settings selects SolidCraft by its expected identity, switches away and returns on focus, and recognizes it after relaunch | Pending | Pending |
| Complete button inventory | Record assignment and result per physical key, including modifiers, views, Menu/Fit and rotation toggle on Enterprise. Verify press, release and driver-supported hold behavior, with one intended action | Pending, 31 advertised keys including 12 function keys | Pending, both physical buttons |
| Command registration | Native picker shows stable command IDs via readable labels and categories. Assign a reversible view command, exercise it, reassign it and retest after restart | Pending | Pending |
| Native profiles | Save different SolidCraft and control-app assignments and speed/axis settings. Verify settings follow app focus, persist after restart and restore correctly | Pending | Pending |
| Radial menus | Create a native menu for this app and invoke it from an assignable key. Test a SolidCraft command, a driver action and cancel, then restart and repeat | Pending | Pending |
| LCD labels | Change each of the 12 supported numbered assignments, observe matching tiles, check fallback labels and switch focus away and back | Pending SDK and runtime validation | N/A |
| LCD images | Where supported, match each numbered tile to the command image and verify fallback when an image is absent | Pending SDK and runtime validation | N/A |
| Dual devices | Test each alone, both attached, alternating button and motion input, overlapping input, and unplugging either while the other is in use. Look for false disconnects, duplicate events and leaked assignments | Pending | Pending |

For each key, log its physical label, advertised assignability in Settings, default action, assigned test action, and observed press/release/hold behavior. Capture the corresponding tile for numbered Enterprise keys. For any unavailable feature, record driver and SDK versions, the failed check or documented limit, and the resulting behavior.

Use the [Enterprise product specifications](https://3dconnexion.com/us/product/spacemouse-enterprise/) and [button assignment guide](https://3dconnexion.com/manuals/spacemouse-enterprise/en/Manual_3Dconnexion-SpaceMouse-Enterprise_EN.pdf#page=9) for the device inventory.

## Run record

| Date | App build / bundle ID | macOS / architecture | 3DxWare | Device(s) and connection | Check | Result and evidence |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-07 | 0.56.0 / `io.tangencylabs.solidcraft` | 27.2.1 (26B131) / arm64 | 10.8.4 | Notebook over USB | USB enumeration | Baseline, local HID inventory reported `046D:C628` |
