# ADR 0001 — One official 3DxWare integration on macOS

**Status** · Accepted for architecture on 2026-12-07. The API and registration mode for native commands remain open.

## Context

SolidCraft already loads the installed 3Dconnexion Client framework at runtime. It consumes motion and button masks and has an existing direct-HID fallback. USB device recognition and the user's Notebook navigation test establish enough of a baseline to start with the vendor driver. They leave native settings and profile behavior to qualify.

## Decision

Extend the single macOS vendor-driver client for both devices. Keep SolidCraft's existing camera behavior, its established input fallback, and application-side focus checks. Let 3DxWare own native assignment, profiles and radial menus. Route supported commands through SolidCraft's normal UI dispatch with stable identifiers and active-context checks. Qualify the Enterprise LCD through driver-provided labels and images if supported.

Review the official macOS SDK examples and distribution terms before writing bindings. Prototype one command through the documented Action Interface with the client framework while measuring navigation. Establish the necessary app identity, registration mode, command callback, button ownership and per-device connection semantics first. NavLib has command and settings APIs and is an evaluation path if the Client framework cannot meet the requirements. 3Dconnexion identifies NavLib as its newer framework and advises using a single framework per app. Evaluate its camera contract and migration cost before selecting it. Keep a single runtime owner for each stream of motion and button events, and avoid executing native actions a second time through existing raw button shortcuts.

Preserve the existing fallback for systems without a functioning 3DxWare client. A new custom driver requires concrete evidence that the official integration cannot meet the agreed device requirements and a follow-up architecture decision.

## Consequences

Both device models use the same driver-facing integration. Driver and platform feature availability sets the boundary for native settings and LCD behavior. Qualification includes packaged bundle identity, physical button inventory and reconnect while both devices are attached. Use a baseline commit and the matrix to compare or back out changes in registration, event routing or navigation.

SDK/framework files remain on the developer machine. Check upstream's clean-room contribution rules and 3Dconnexion's applicable terms before adding bindings, examples or image assets.
