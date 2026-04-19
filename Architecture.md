# Architecture

## Two-layer split (V0.2)

```
SceneCore (Swift Package)      pure logic, unit-testable without Xcode
└── Sources/SceneCore/
    ├── AX/                    Accessibility API wrappers
    ├── Animation/             Clock, FrameInterpolator, AnimationRunner (V0.2)
    ├── Display/               NSScreen helpers
    ├── Interaction/           Carbon hotkey + AX drag-swap
    ├── Layout/                Slot, Layout, LayoutEngine, Plan, Geometry,
    │                            LayoutTemplate, CustomLayout, PresetSeeds, LayoutStore (V0.2)
    └── Settings/              AnimationConfig, HotkeyBinding, SettingsStore, Cancellable (V0.2)

SceneApp (Xcode target)        thin SwiftUI/AppKit shell + settings window
└── SceneApp/SceneApp/
    ├── Animation/             WindowAnimator (CVDisplayLink + AX bridge) (V0.2)
    ├── Settings/              SettingsWindowController + SettingsRoot + 4 tabs +
    │                            LayoutEditorView + HotkeyCaptureView (V0.2)
    ├── Stores/                LayoutStoreViewModel + SettingsStoreViewModel (V0.2)
    ├── SceneAppApp.swift      @main + MenuBarExtra
    ├── AppDelegate.swift
    ├── Coordinator.swift      orchestration layer
    ├── MenuBarContentView.swift
    ├── OnboardingView.swift + OnboardingWindowController.swift
    └── NotificationHelper.swift
```

**Rule of thumb:** anything you want a unit test for goes in `SceneCore`. Anything that touches `NSApp`, `MenuBarExtra`, `NSWindow`, `CVDisplayLink`, or SwiftUI binding goes in `SceneApp`.

Why the split:
- `SceneCore` is pure enough that `swift test` runs all 92 unit tests without a code-signed bundle — contributors without Apple Developer accounts can verify logic, including the V0.2 animation state machine via mock clock + recording sink.
- Xcode project stays small. `project.pbxproj` churn is minimal because `PBXFileSystemSynchronizedRootGroup` auto-includes new Swift files under `SceneApp/SceneApp/`.
- V0.3 work (drag-swap app wiring, per-display layouts, AI / NL input) slots into existing boundaries without restructuring.

## Framework neutrality (V0.2 invariant)

`Sources/SceneCore/` has **no `import Combine`, no `import SwiftUI`, no `ObservableObject`**. Stores expose a closure-based observation API:

```swift
// In SceneCore
public func onChange(_ handler: @escaping () -> Void) -> Cancellable
```

`Cancellable` is SceneCore's own lightweight token (closure-based, deinit calls cancel). SwiftUI binding lives in `SceneApp/SceneApp/Stores/*ViewModel.swift` adapters:

```swift
@MainActor
final class LayoutStoreViewModel: ObservableObject {
    let store: LayoutStore
    @Published private(set) var layouts: [CustomLayout] = []
    private var token: Cancellable?

    init(store: LayoutStore) {
        self.store = store
        self.layouts = store.layouts
        self.token = store.onChange { [weak self] in
            Task { @MainActor in self?.layouts = self?.store.layouts ?? [] }
        }
    }
}
```

This isolation makes the SceneCore bundle reusable from non-SwiftUI hosts (CLI tool, future XPC service, tests) without dragging in Combine.

## Animation engine split (V0.2)

The hard part — state machine, interruption, cancellation, frame math — lives in pure SceneCore and is deterministically testable. The thin AppKit bridge owns the display link.

**`AnimationRunner` (SceneCore, pure)**
- `start(tracks:, config:)`, `tick(now:)`, `interrupt(newTargets:, config:, now:)`, `cancel()`
- Holds `lastEmitted: [CGWindowID: CGRect]` so interrupt mid-flight uses the currently-interpolated frame as the new start (no jump)
- Writes via injected `WindowFrameSink` protocol; reads time via injected `Clock`
- Unit-tested via `MockClock` + `RecordingSink` (8 tests cover lifecycle, interrupt, cancel, rapid retrigger)

**`WindowAnimator` (SceneApp, thin bridge)**
- Implements `WindowFrameSink` via `AXUIElementSetAttributeValue` for position + size
- Owns `CVDisplayLink` (60fps); each tick is dispatched to main and calls `runner.tick(now: CACurrentMediaTime())`
- Manages display-link lifecycle (start, invalidate on cancel/finish, single-link guarantee on rapid retrigger)

```
Coordinator.applyLayout(custom)
  ↓
windows.count > 6 OR animation.disabled?
  ├─ yes → LayoutEngine.apply(plan, on:) — instant snap (no jank for many windows)
  └─ no  → WindowAnimator.animate(windows, placements, config)
            ↓
            AnimationRunner.start(tracks, config)
            CVDisplayLink @ 60fps
              ↓
              each tick:
                let now = CACurrentMediaTime()
                runner.tick(now: now)
                  ↓ for each track:
                    frame = FrameInterpolator(start, target, easing, t)
                    sink.write(windowID, frame)  → AXUIElement.setAttribute(position) + (size)
              t >= 1: snap exact target, isFinished = true → invalidate display link
```

## Core flow

`Coordinator.applyLayout(_ custom: CustomLayout)` is the orchestration entry point. Every path (menu click, global hotkey from any layout's bound chord, future drag-swap, future NL input) ends up here.

```
applyLayout(custom)
  ↓
AXPermission.forceRecheck()        ← uses AXIsProcessTrustedWithOptions(prompt: false)
  ├─ denied → OnboardingWindowController.show(); STOP
  └─ granted ↓
ScreenResolver.activeScreen()      ← screen under the mouse
  ↓
AXWindowEnumerator.listVisibleWindows(on:)
  ↓ filters: current Space, layer==0, not minimized, not fullscreen, center on this screen
windows: [AXWindow]  (z-ordered, frontmost first)
  ↓
LayoutEngine.plan(windows, visibleFrame, custom.toLayout())   ← PURE function
  ├─ windows.count == slots.count → all placed
  ├─ windows.count  > slots.count → first N placed, remainder → toMinimize
  └─ windows.count  < slots.count → N placed, leftEmptySlotCount > 0
  ↓
shouldAnimate = settings.animation.enabled && windows.count <= 6
  ├─ yes → WindowAnimator.animate(...) + minimize overflow synchronously
  └─ no  → LayoutEngine.apply(plan, on: windows) all-instant
```

## V0.2 customization model

- **`LayoutTemplate`** (enum, 11 cases): `single, twoCol/threeCol, twoRow/threeRow, grid2x2/grid3x2, lShape{Left,Right,Top,Bottom}`. Each defines `expectedProportionsCount`, `slotCount`, `defaultProportions`, and a pure `slots(proportions:) -> [Slot]`. Sanitization clamps values to `[0.05, 0.95]`, enforces a min-gap on 3-way splits to prevent zero-area slots, and falls back to `0.5` on `NaN`.
- **`CustomLayout`** (Codable struct): `id: UUID, name, template, slotProportions, hotkey?, isPresetSeed, isModified`. `toLayout()` builds a `Layout` value the engine can plan against.
- **`PresetSeeds.all`**: V0.1's 7 layouts as stable-UUID `CustomLayout` seeds. UUIDs use the `11111111-000N-0000-0000-000000000N` format so they're inspectable in JSON dumps. Slot equivalence with V0.1 is pinned by `testSeedSlotsMatchV01Layouts` — the safety net that lets routing swap from `LayoutID` to `UUID` without behavioral change.
- **`LayoutStore`**: atomic JSON write to `~/Library/Application Support/Scene/layouts.json`. First launch seeds the 7 presets and writes `knownSeedUUIDs` (used by `applyFutureSeeds(...)` to ensure deleted seeds stay deleted across versions). `update(...)` and `insert(...)` enforce **block-save hotkey conflict**: throws `.hotkeyConflict(existingLayoutID:)` when a chord collides; UI surfaces the conflicting layout's name. `resetSeed(...)` restores geometry only — the user-set hotkey is never reset.

## V0.2 settings model

- **`AnimationConfig`** (Codable): `enabled, durationMs (clamped 100-500), easing`. Default = enabled / 250ms / easeOut.
- **`EasingCurve`**: `.linear / .easeOut / .spring`.
- **`HotkeyBinding`** (Codable): `keyCode: UInt32, modifiers: Set<HotkeyModifier>`. Includes `carbonModifiers: UInt32` bridge for `RegisterEventHotKey`, a `displayString` (⌘⇧A glyphs), and `conflicts(with:)` for store-side enforcement.
- **`SettingsStore`**: persists to `~/Library/Application Support/Scene/settings.json`. Closure-based observation drives `SettingsStoreViewModel`.

## Settings window lifecycle

The app is menu-bar-only by default (`NSApp.activationPolicy = .accessory`). Opening Settings toggles to `.regular` so a Dock icon appears; `windowWillClose` toggles back to `.accessory`. `SettingsWindowController` is lazy on `AppDelegate` and reuses the same window across opens (`window.isReleasedWhenClosed = false`).

## Permission boundary

`LayoutEngine` never sees `.noPermission`. Permission failures bubble up from `AXWindowEnumerator.listVisibleWindows` as `EnumerationError.permissionDenied`, caught by `Coordinator`, which reopens the onboarding window. Keeping `LayoutEngine` permission-agnostic makes its pure function easy to test.

**Important V0.2 fix:** `AXIsProcessTrusted()` (the V0.1 path) can return a stale `false` for the lifetime of the process when permission is granted while the app is running. Use `AXPermission.forceRecheck()` (which calls `AXIsProcessTrustedWithOptions(prompt: false)`) for poll loops and explicit re-check buttons. The onboarding view also surfaces a "Quit Scene" hint after two failed re-checks for the rare case where macOS still requires a relaunch.

## Coordinate convention: `screen.visibleFrame` everywhere

Every layout-touching function uses `visibleFrame` — the rect that excludes the menu bar and Dock. Filter, plan, apply, animate, and drag-swap all use the same rect so windows can never be planned outside the usable area. **Never use `screen.frame`** in layout math; it includes menu bar / Dock.

## Module-name and type-name collisions

Two collisions to know about (both worked around by `import` qualification):

1. **`SceneCore` enum vs `SceneCore` module name**: `Sources/SceneCore/SceneCore.swift` declares `public enum SceneCore`, which shadows the module name in member lookup. `SceneCore.Cancellable` resolves to the enum, not the module, and errors. Workaround: `import class SceneCore.Cancellable` brings only that class into top-level scope, shadowing `Combine.Cancellable` for the file.
2. **`WindowRef` ambiguity**: AppKit transitively imports `ApplicationServices`, which has a QuickDraw `WindowRef` typedef. In SceneApp files, use `import protocol SceneCore.WindowRef` plus `typealias SceneWindowRef = WindowRef` to disambiguate.

## Why Carbon for hotkeys

`RegisterEventHotKey` is deprecated but remains the only API that works for menu-bar apps that need global hotkeys. `NSEvent.addGlobalMonitorForEvents` can't consume events, so the keystroke would still reach the frontmost app. All known window managers (Rectangle, Magnet, EpycZones, etc.) use Carbon for the same reason.

## Concurrency

- Most of SceneCore is sync and non-actor-isolated (so it stays usable from any host).
- `AnimationRunner` is class-based and not `@MainActor` — the SceneApp bridge is responsible for ensuring `tick()` is called on main.
- `DragSwapController` is `@MainActor` because it instantiates `NSWindow` for the preview overlay.
- `Coordinator` and `WindowAnimator` are `@MainActor`.
- `AppDelegate.coordinator` and `AppDelegate.settingsWindow` are lazy properties — initialized on first access on the main thread.
- Files that declare `@Published` / `ObservableObject` **must `import Combine`** explicitly if they don't also import SwiftUI.
