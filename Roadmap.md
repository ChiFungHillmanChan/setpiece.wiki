# Roadmap

V0.1 shipped a minimal slice (7 hardcoded layouts, hotkeys, AX permission, DMG). V0.2 (April 2026) added customization and smooth animation. Each item below is a candidate for a future `MINOR` release.

## Shipped

### V0.2 — Customization & smooth animation (April 2026)

- **11 grid templates** — `single`, `2-col`/`3-col`, `2-row`/`3-row`, `2×2`/`3×2` grid, plus 4 L-shape variants. Each editable via proportion sliders.
- **Custom layouts** — save / rename / delete; persisted as JSON in `~/Library/Application Support/Scene/layouts.json`. The 7 V0.1 presets become editable seeds with stable UUIDs.
- **Per-layout custom hotkeys** with **block-save** conflict policy (single owner per chord; matches macOS System Settings precedent).
- **Smooth animation** — position+size simultaneous interpolation. User-tunable: enable toggle, duration 100-500ms, easing (Linear / Ease Out / Spring). Falls back to instant when 7+ windows are visible (perf safety).
- **Settings window** — SwiftUI sidebar nav with Layouts / Hotkeys / Animation / About tabs. `NSApp.activationPolicy` toggles between `.regular` (window open) and `.accessory` (window closed) so a Dock icon only appears while settings are visible.
- **AX permission fix** — `forceRecheck()` via `AXIsProcessTrustedWithOptions(prompt: false)` for the running-process trust cache trap.
- **66 new SceneCore unit tests** (total 92, was 26 in V0.1) — including mock-clock tests for animation interruption / cancellation / rapid retrigger.

## Deferred to V0.3+

### V0.3 — Drag-to-swap + per-display layouts

#### Drag-to-swap app wiring

`SceneCore.DragSwapController` is already implemented (preview overlay, mouseUp-driven swap via `nearestSlot` detection) — has been since V0.1. What's missing is the app-side `AXObserver` bridge:

1. After each `applyLayout` that places at least one window, iterate `placements` and open an `AXObserver` per unique `pidAccessor`.
2. Subscribe to `kAXMovedNotification` on each placed `AXUIElement`.
3. In the callback, read the current frame via AX, call `DragSwapController.handleWindowMoved(windowID:currentFrame:)`.
4. Unsubscribe + close observers when the user applies a new layout or grants/revokes permission.

Implementation notes:

- `AXObserverCreate` takes a C callback. Bridge via `Unmanaged.passUnretained(self).toOpaque()` → `takeUnretainedValue()`.
- Observers must be added to the current `CFRunLoop` via `CFRunLoopAddSource`.
- Bind observer creation to a `Task { @MainActor ... }` since `AXObserver` callbacks post to the run loop.

#### Per-display layouts

Extend `ScreenResolver` from "active screen" to "all screens":

- Add `ScreenResolver.allScreens() -> [NSScreen]`.
- Change `Coordinator.applyLayout(_:)` to iterate each screen, running the plan/apply pipeline independently.
- UI: per-screen preset override (e.g., external mon = Halves, internal = Thirds). Likely a new column in the Layouts tab or a separate "Displays" tab.

## V0.4 — AI / pattern-aware layouts

The differentiator vs EpycZones / Rectangle. Lives in two phases:

### Phase 1: Pattern learning

- Background logger watches user-driven `setFrame` calls (manual drag-to-resize).
- Weekly LLM pass surfaces patterns: "I noticed you usually have Cursor at 70% + Chrome at 30% on weekday afternoons. Save as a preset?"
- Local-first: ship with an Anthropic API key option (BYOK) so users without API access still get the manual-save fallback.

### Phase 2: Natural-language input

- New hotkey (default ⌘⇧Space) opens a small input box.
- User types: "cursor 大左邊, chrome 同 claude 疊喺右"
- LLM parses → layout JSON → applied via the same `Coordinator.applyLayout(custom:)` path
- Killer demo: works in Cantonese / Chinglish / any language

## V0.5+ — Nice-to-haves

- **Per-app rules** — e.g., "always put Slack in slot 4" regardless of which preset is fired.
- **Launch at Login** UI toggle (currently no UI; users can add to Login Items manually).
- **Stage Manager awareness** — detect and respect Stage Manager groups.
- **Free-form canvas-drag layout editor** — the EpycZones approach. V0.2 deliberately picked the constrained "grid template + sliders" mechanic instead because it produces cleaner animation paths and a smaller Settings UI surface.
- **Notarize the DMG** (if a Developer ID becomes available) so users don't need the Gatekeeper bypass step.
- **Homebrew Cask** submission after notarization.
- **Localization** (currently English-only UI; Chinese strings would be a natural first port given the README is bilingual).

## Non-goals

- Mac App Store distribution. Requires App Sandbox enabled, which forbids controlling other apps' windows. This is the same reason Rectangle, Magnet, EpycZones, etc. distribute outside the Store.
- iOS / iPadOS port. No window management APIs apply.
- Cross-platform port. The entire codebase relies on macOS-specific APIs.
