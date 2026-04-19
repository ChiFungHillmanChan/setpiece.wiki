# Roadmap

V0.1 intentionally ships a minimal, shippable slice. Each item below is a candidate for a future `MINOR` release.

## V0.2 — Drag-to-swap + animation

### Drag-to-swap app wiring

`SceneCore.DragSwapController` is already implemented (preview overlay, mouseUp-driven swap via `nearestSlot` detection). What's missing is the app-side `AXObserver` bridge:

1. After each `applyLayout` that places at least one window, iterate `placements` and open an `AXObserver` per unique `pidAccessor`.
2. Subscribe to `kAXMovedNotification` on each placed `AXUIElement`.
3. In the callback, read the current frame via AX, call `DragSwapController.handleWindowMoved(windowID:currentFrame:)`.
4. Unsubscribe + close observers when the user applies a new layout or grants/revokes permission.

Implementation notes:

- `AXObserverCreate` takes a C callback. Bridge via `Unmanaged.passUnretained(self).toOpaque()` → `takeUnretainedValue()`.
- Observers must be added to the current `CFRunLoop` via `CFRunLoopAddSource`.
- Bind observer creation to a `Task { @MainActor ... }` since `AXObserver` callbacks post to the run loop.

### Frame-change animation

AX API has no native animation — `setFrame` is an instant snap. Options:

- Interpolate manually: tween from current frame to target over ~150–200 ms using `CADisplayLink` or `Timer`, setting frame each tick.
- Electron apps flicker with small animated frames; cap the per-tick delta to avoid oscillation.

Ship animation as a Settings toggle (opt-in) until we know it doesn't regress Electron tolerance.

## V0.3 — Per-display layouts

Extend `ScreenResolver` from "active screen" to "all screens":

- Add `ScreenResolver.allScreens() -> [NSScreen]`.
- Change `Coordinator.applyLayout(_:)` to iterate each screen, running the plan/apply pipeline independently.
- UI: optional per-screen preset override (e.g., external mon = Halves, internal = Thirds).

## V0.4 — Settings window + customization

- Standalone Settings window (not a sheet — still menu-bar-only).
- Toggles: Launch at Login, per-preset enable/disable, animation on/off.
- Custom hotkey binding per preset (replace hard-coded `⌘⇧1–7`). Requires a proper key-capture field like [KeyboardShortcuts.swift](https://github.com/sindresorhus/KeyboardShortcuts) or a hand-rolled equivalent.
- Per-app rules (e.g., "always put Slack in slot 3").

## V0.5+ — Nice-to-haves

- **Custom presets** — user draws their own grid in a visual editor.
- **Stage Manager awareness** — detect and respect Stage Manager groups.
- **Notarize the DMG** (if a Developer ID becomes available) so users don't need the Gatekeeper bypass step.
- **Homebrew Cask** submission after notarization.
- **Localization** (currently English only).

## Non-goals

- Mac App Store distribution. Requires App Sandbox enabled, which forbids controlling other apps' windows. This is the same reason Rectangle, Magnet, etc. distribute outside the Store.
- iOS / iPadOS port. No window management APIs apply.
- Cross-platform port. The entire codebase relies on macOS-specific APIs.
