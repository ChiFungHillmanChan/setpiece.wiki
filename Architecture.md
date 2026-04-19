# Architecture

## Two-layer split

```
SceneCore (Swift Package)      pure logic, unit-testable without Xcode
└── Sources/SceneCore/
    ├── AX/                    Accessibility API wrappers
    ├── Display/               NSScreen helpers
    ├── Interaction/           Carbon hotkey + AX drag-swap
    └── Layout/                Slot, Layout, LayoutEngine, Plan, Geometry

SceneApp (Xcode target)        thin SwiftUI/AppKit shell
└── SceneApp/SceneApp/
    ├── SceneAppApp.swift      @main + MenuBarExtra
    ├── AppDelegate.swift
    ├── Coordinator.swift      orchestration layer
    ├── MenuBarContentView.swift
    ├── OnboardingView.swift + OnboardingWindowController.swift
    └── NotificationHelper.swift
```

**Rule of thumb:** anything you want a unit test for goes in `SceneCore`. Anything that touches `NSApp`, `MenuBarExtra`, or `NSWindow` lifecycle goes in `SceneApp`.

Why split this way:
- `SceneCore` is pure enough that `swift test` runs all 26 unit tests without a code-signed bundle — contributors without Apple Developer accounts can still verify logic.
- Keeps the Xcode project small. Only 7 files live in the shell, so `project.pbxproj` churn stays minimal.
- Future V0.2 work (drag-swap wiring, animation) slot into existing boundaries without restructuring.

## Core flow

`Coordinator.applyLayout(_:)` is the one orchestration entry point. Every path (menu click, global hotkey, drag-swap) ends up here.

```
applyLayout(id)
  ↓
AXPermission.check()               ← gated at orchestration, not inside LayoutEngine
  ├─ denied → OnboardingWindowController.show(); STOP
  └─ granted ↓
ScreenResolver.activeScreen()      ← screen under the mouse (V0.1)
  ↓
AXWindowEnumerator.listVisibleWindows(on:)
  ↓ filters: current Space, layer==0, not minimized, not fullscreen, center on this screen
windows: [AXWindow]  (z-ordered, frontmost first)
  ↓
LayoutEngine.plan(windows, visibleFrame, layout)   ← PURE function
  ├─ windows.count == slots.count → all placed
  ├─ windows.count  > slots.count → first N placed, remainder → toMinimize
  └─ windows.count  < slots.count → N placed, leftEmptySlotCount > 0
  ↓
LayoutEngine.apply(plan, on: windows, electronTolerancePx: 5)
  ├─ Plan.isEmpty → Outcome.noWindows → NotificationHelper.notifyNoWindows()
  └─ else → setFrame each placement, ±5px retry, minimize overflow
```

## Key design decisions

### Coordinate convention: `screen.visibleFrame` everywhere

Every layout-touching function uses `visibleFrame` — the rect that excludes the menu bar and Dock. Filter, plan, apply, and drag-swap all use the same rect so windows can never be planned outside the usable area.

Never use `screen.frame` in layout math. It includes menu bar / Dock, which causes windows to slide underneath them.

### Percentage-based slots

`Slot.rect` values are unit rects (`0 ≤ x,y,width,height ≤ 1`). `slot.absoluteRect(in: visibleFrame)` materializes pixels. This lets the 7 presets work on any resolution without changes.

### Permission boundary

`LayoutEngine` never sees `.noPermission`. Permission failures bubble up from `AXWindowEnumerator.listVisibleWindows` as `EnumerationError.permissionDenied`, caught by `Coordinator`, which reopens the onboarding window. Keeping `LayoutEngine` permission-agnostic makes its pure function easy to test.

### Frontmost window → slot 1

Caller (`AXWindowEnumerator`) is responsible for passing windows in z-order. `LayoutEngine.plan` trusts the order and maps `windows[i] → slots[i]`. This means the window you just clicked is always slot 1 (top-left for Quads, full-left for Halves, etc.), which matches user expectation.

### Overflow = minimize (not ignore)

When windows.count > slots.count, the extras get minimized (sent to Dock). The alternative — "leave them alone" — produces a messy screen where the unaffected windows still float over the grid. Explicit V0.1 decision.

### Underflow = empty slots (not rescale)

When windows.count < slots.count, extra slots stay empty rather than auto-shrinking the layout. Example: 2 windows on Quads → top-left and top-right filled, bottom row empty. We considered auto-falling back to Halves but it's surprising: users expect "I pressed Quads, I get Quads."

### Electron tolerance: one retry

Electron apps (Cursor, VS Code, Slack) often settle ±3–5 px off the target rect. We do exactly one retry with a compensating offset. Multiple retries tend to oscillate without converging; one retry catches most cases.

### Multi-display: active-screen only in V0.1

Picks the screen under the mouse. Windows on other displays don't move. V0.2 extends to per-display layouts.

## Why Carbon for hotkeys

`RegisterEventHotKey` is deprecated but remains the only API that works for menu-bar apps that need global hotkeys. `NSEvent.addGlobalMonitorForEvents` can't consume events, so the keystroke would still reach the frontmost app. All known window managers (Rectangle, Magnet, etc.) use Carbon for the same reason.

## AX API gotchas

- `CGWindowListCopyWindowInfo` uses top-left origin; `NSScreen` uses bottom-left. `AXWindowEnumerator.flip(_:screen:)` handles the conversion when checking which screen a window's center falls on.
- AX and CGWindowList occasionally report slightly different frames for the same window. The enumerator tolerates ±2 px when matching a `CGWindowID` to an `AXUIElement`.
- Apple's **System Settings** has a hard minimum window size and ignores AX size requests below it. Position still snaps correctly. This is not a Scene bug; document it as a known quirk.

## Concurrency

- Most of SceneCore is sync and non-actor-isolated.
- `DragSwapController` is `@MainActor` because it instantiates `NSWindow` for the preview overlay.
- `Coordinator` is `@MainActor` because it touches `NSApp`, `NSScreen`, and UI state.
- `AppDelegate.coordinator` is a lazy property — it gets initialized on first access, which happens during `applicationDidFinishLaunching` on the main thread, so the main-actor boundary is crossed cleanly.
- Files that declare `@Published` / `ObservableObject` **must `import Combine`** explicitly if they don't also import SwiftUI (e.g., `Coordinator.swift`, `AppDelegate.swift`).
