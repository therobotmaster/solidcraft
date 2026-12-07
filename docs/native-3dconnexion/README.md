# SolidCraft native 3Dconnexion integration

Use one official 3DxWare integration for SolidCraft on macOS. Preserve the existing six-axis camera controls and add the native application, button and profile experience for both target devices.

| Device | USB VID:PID | Starting evidence |
| --- | --- | --- |
| SpaceMouse Enterprise | `256F:C633` | Previously USB-enumerated. Native integration and LCD still need hardware qualification. |
| SpaceNavigator for Notebooks | `046D:C628` | Previously and currently USB-enumerated. The user rotated a model in the installed SolidCraft. |

## Deliverables and acceptance

- SolidCraft appears and follows focus in 3Dconnexion Settings with a stable application identity.
- Existing six-axis behavior survives for both devices, including focus loss, reconnect and operation with both devices attached.
- Every physical button has a recorded result and retains its intended driver or app behavior. Bind a supported SolidCraft command to every driver-assignable control and check that each gesture fires once.
- Stable SolidCraft command IDs and their labels appear in the native settings picker. Selected commands work from physical buttons and radial menus. Native per-app bindings persist and remain isolated from other apps.
- Enterprise display tiles match native assignments where the supported macOS SDK and driver provide labels or images. Record any verified limit and its evidence.

The [qualification matrix](qualification-matrix.md) tracks results. The [architecture decision](adr-0001-official-3dxware.md) sets the boundary for implementation. The [engineering journal](engineering-journal.md) records the source and SDK investigation.

## Working branch and milestones

Use `feature/native-3dconnexion` in the [engineering fork](https://github.com/therobotmaster/solidcraft). `upstream` points to the [official repository](https://github.com/tangency-labs/solidcraft). Follow the upstream [build and contribution guide](../../CONTRIBUTING.md). Use the installed SolidCraft build as a navigation baseline and a candidate build of the branch for comparisons. Record the exact driver, OS and app build in the matrix. Install 3DxWare from 3Dconnexion separately.

| Milestone | Exit criterion |
| --- | --- |
| Project setup | Fork and branch verified, charter and test plan committed |
| SDK and baseline | Approved SDK samples and terms reviewed, baseline captured on installed versions, both devices tested |
| Recognition and commands | Bundle recognized and one reversible command assignable and executable while navigation passes |
| Full native workflow | Button inventory, profiles and radial menus qualify, LCD result recorded |
| Release candidate | Both devices and rollback qualify on the target macOS/3DxWare combinations, packaging and distribution permissions resolved |

The upstream code is MIT or Apache-2.0. Upstream [brand terms](../../LICENSE-BRAND) govern branded builds, and [attribution](../../ATTRIBUTION.md) records third-party terms.
