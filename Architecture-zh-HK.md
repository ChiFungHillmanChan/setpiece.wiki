# 架構（Architecture）

> English version: [Architecture](Architecture)

## 雙層分法（V0.2）

```
SceneCore (Swift Package)      純邏輯，唔使 Xcode 就 unit test 得
└── Sources/SceneCore/
    ├── AX/                    Accessibility API wrappers
    ├── Animation/             Clock, FrameInterpolator, AnimationRunner（V0.2）
    ├── Display/               NSScreen helpers
    ├── Interaction/           Carbon hotkey + AX drag-swap
    ├── Layout/                Slot, Layout, LayoutEngine, Plan, Geometry,
    │                            LayoutTemplate, CustomLayout, PresetSeeds, LayoutStore（V0.2）
    └── Settings/              AnimationConfig, HotkeyBinding, SettingsStore, Cancellable（V0.2）

SceneApp (Xcode target)        薄 SwiftUI/AppKit shell + 設定視窗
└── SceneApp/SceneApp/
    ├── Animation/             WindowAnimator（CVDisplayLink + AX bridge）
    ├── Settings/              SettingsWindowController + SettingsRoot + 4 個 tab +
    │                            LayoutEditorView + HotkeyCaptureView
    ├── Stores/                LayoutStoreViewModel + SettingsStoreViewModel
    ├── SceneAppApp.swift      @main + MenuBarExtra
    ├── AppDelegate.swift
    ├── Coordinator.swift      orchestration 層
    ├── MenuBarContentView.swift
    ├── OnboardingView.swift + OnboardingWindowController.swift
    └── NotificationHelper.swift
```

**Rule of thumb：** 想寫 unit test 嘅嘢就入 `SceneCore`。用到 `NSApp`、`MenuBarExtra`、`NSWindow`、`CVDisplayLink`、SwiftUI binding 嘅就入 `SceneApp`。

點解要分：
- `SceneCore` 夠純，`swift test` 跑 92 個 unit test 都唔使 signed bundle——冇 Apple Developer account 嘅 contributor 都 verify 到 logic（包括 V0.2 嘅 animation 狀態機，用 mock clock + recording sink 測試）。
- Xcode project 細。`project.pbxproj` 改動最少，因為 `PBXFileSystemSynchronizedRootGroup` 自動 include `SceneApp/SceneApp/` 下面新加嘅 Swift 檔。
- V0.3 工作（drag-swap app wiring、per-display layout、AI / NL input）直接入返現有邊界，唔使 restructure。

## Framework neutrality（V0.2 invariant）

`Sources/SceneCore/` **冇 `import Combine`、冇 `import SwiftUI`、冇 `ObservableObject`**。Store 用 closure-based observation API：

```swift
// SceneCore 入面
public func onChange(_ handler: @escaping () -> Void) -> Cancellable
```

`Cancellable` 係 SceneCore 自己嘅輕量級 token（closure-based，deinit 自動 cancel）。SwiftUI binding 住喺 `SceneApp/SceneApp/Stores/*ViewModel.swift` adapter：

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

呢個 isolation 令 SceneCore bundle 可以喺非-SwiftUI host 用（CLI tool、未來嘅 XPC service、test），唔需要拖埋 Combine 入嚟。

## Animation engine split（V0.2）

最複雜嘅部分——狀態機、interrupt、cancel、frame 數學——住喺純 SceneCore，可以 deterministic 噉 test。薄 AppKit bridge 負責管 display link。

**`AnimationRunner`（SceneCore，純）**
- `start(tracks:, config:)`、`tick(now:)`、`interrupt(newTargets:, config:, now:)`、`cancel()`
- 記住 `lastEmitted: [CGWindowID: CGRect]`，所以 interrupt 中途用緊嘅 interpolated frame 做新 start（唔會 jump）
- 用 injected `WindowFrameSink` protocol 寫；用 injected `Clock` 讀時間
- 用 `MockClock` + `RecordingSink` unit test（8 個 test cover lifecycle / interrupt / cancel / rapid retrigger）

**`WindowAnimator`（SceneApp，薄 bridge）**
- Implement `WindowFrameSink`，用 `AXUIElementSetAttributeValue` 寫 position + size
- 擁有 `CVDisplayLink`（60fps）；每個 tick dispatch 去 main，call `runner.tick(now: CACurrentMediaTime())`
- 管 display link lifecycle（start、cancel/finish 時 invalidate、rapid retrigger 時保證單一 link）

```
Coordinator.applyLayout(custom)
  ↓
windows.count > 6 或 animation.disabled？
  ├─ yes → LayoutEngine.apply(plan, on:) — 即時 snap（多窗口時防 jank）
  └─ no  → WindowAnimator.animate(windows, placements, config)
            ↓
            AnimationRunner.start(tracks, config)
            CVDisplayLink @ 60fps
              ↓
              每個 tick：
                let now = CACurrentMediaTime()
                runner.tick(now: now)
                  ↓ 對每個 track：
                    frame = FrameInterpolator(start, target, easing, t)
                    sink.write(windowID, frame)  → AXUIElement.setAttribute(position) + (size)
              t >= 1：snap 去確切 target，isFinished = true → invalidate display link
```

## 核心 flow

`Coordinator.applyLayout(_ custom: CustomLayout)` 係**唯一**嘅 orchestration 入口。所有路徑（menu click、任何 layout bind 嘅 hotkey、未來 drag-swap、未來 NL input）最終都去呢度。

```
applyLayout(custom)
  ↓
AXPermission.forceRecheck()        ← 用 AXIsProcessTrustedWithOptions(prompt: false)
  ├─ denied → OnboardingWindowController.show()；STOP
  └─ granted ↓
ScreenResolver.activeScreen()      ← 滑鼠所在 screen
  ↓
AXWindowEnumerator.listVisibleWindows(on:)
  ↓ filter：當前 Space、layer==0、唔 minimized、唔 fullscreen、center 喺呢個 screen
windows: [AXWindow]  （z-order，frontmost 行頭）
  ↓
LayoutEngine.plan(windows, visibleFrame, custom.toLayout())   ← 純函數
  ├─ windows.count == slots.count → 全部 placed
  ├─ windows.count  > slots.count → 前 N 個 placed，其餘 → toMinimize
  └─ windows.count  < slots.count → N 個 placed，leftEmptySlotCount > 0
  ↓
shouldAnimate = settings.animation.enabled && windows.count <= 6
  ├─ yes → WindowAnimator.animate(...) + 同步 minimize overflow
  └─ no  → LayoutEngine.apply(plan, on: windows) 全部即時
```

## V0.2 customization model

- **`LayoutTemplate`**（enum，11 case）：`single, twoCol/threeCol, twoRow/threeRow, grid2x2/grid3x2, lShape{Left,Right,Top,Bottom}`。每個 case 定義 `expectedProportionsCount`、`slotCount`、`defaultProportions`，加一個純 `slots(proportions:) -> [Slot]`。Sanitize 將 value clamp 去 `[0.05, 0.95]`，3-way split 強制 min-gap 防 zero-area slot，`NaN` fallback 到 `0.5`。
- **`CustomLayout`**（Codable struct）：`id: UUID, name, template, slotProportions, hotkey?, isPresetSeed, isModified`。`toLayout()` 整個 `Layout` value 俾 engine plan。
- **`PresetSeeds.all`**：V0.1 嘅 7 個 layout 變成 stable-UUID `CustomLayout` seed。UUID 用 `11111111-000N-0000-0000-000000000N` format 方便喺 JSON dump 入面睇。Slot 等價性由 `testSeedSlotsMatchV01Layouts` pin 住——呢個 test 係 routing 由 `LayoutID` 改用 `UUID` 而行為唔變嘅安全網。
- **`LayoutStore`**：atomic JSON 寫入 `~/Library/Application Support/Scene/layouts.json`。第一次 launch seed 7 個 preset 同寫 `knownSeedUUIDs`（俾 `applyFutureSeeds(...)` 用，確保跨 version 刪咗嘅 seed 唔會自動回歸）。`update(...)` 同 `insert(...)` 強制 **block-save hotkey 衝突**：撞 chord 會抛 `.hotkeyConflict(existingLayoutID:)`，UI surface 撞咗邊個 layout 嘅名。`resetSeed(...)` 只 reset 比例——user 設嘅 hotkey 唔會被 touch。

## V0.2 settings model

- **`AnimationConfig`**（Codable）：`enabled, durationMs（clamp 去 100-500）, easing`。Default = enabled / 250ms / easeOut。
- **`EasingCurve`**：`.linear / .easeOut / .spring`。
- **`HotkeyBinding`**（Codable）：`keyCode: UInt32, modifiers: Set<HotkeyModifier>`。包括 `carbonModifiers: UInt32` bridge 俾 `RegisterEventHotKey` 用、`displayString`（⌘⇧A glyph）、`conflicts(with:)` 俾 store 強制執行。
- **`SettingsStore`**：persist 入 `~/Library/Application Support/Scene/settings.json`。Closure-based observation 推 `SettingsStoreViewModel`。

## 設定視窗 lifecycle

App default 係 menu-bar-only（`NSApp.activationPolicy = .accessory`）。開 Settings 切去 `.regular`（Dock icon 出現）；`windowWillClose` 切返 `.accessory`。`SettingsWindowController` 喺 `AppDelegate` lazy，跨次開 reuse 同一個 window（`window.isReleasedWhenClosed = false`）。

## Permission 邊界

`LayoutEngine` 永遠唔會見到 `.noPermission`。Permission 失敗由 `AXWindowEnumerator.listVisibleWindows` 抛 `EnumerationError.permissionDenied`，`Coordinator` catch 之後重開 onboarding window。`LayoutEngine` 對 permission 冇認識，令純函數好易 test。

**V0.2 重要 fix：** `AXIsProcessTrusted()`（V0.1 用嘅 path）喺 app 行緊嗰陣俾人授 permission，個 process 成個 lifetime 都會見到 stale `false`。Polling loop 同 explicit re-check 掣應該用 `AXPermission.forceRecheck()`（call `AXIsProcessTrustedWithOptions(prompt: false)`）。Onboarding view 連續 re-check 兩次都 fail 嘅話，會出多一個「Quit Scene」hint，cover macOS 罕見要求 process 重啟嘅 case。

## 座標 convention：全部用 `screen.visibleFrame`

每個涉及 layout 嘅函數都用 `visibleFrame`——即係排除 menu bar 同 Dock 之後嘅 rect。Filter、plan、apply、animate、drag-swap 全部用同一個 rect，所以窗口永遠唔會被排到可用區域以外。**唔好**用 `screen.frame` 做 layout 計算；佢包晒 menu bar / Dock。

## Module-name 同 type-name collision

兩個 collision 要知（兩個都用 `import` 限定 workaround 咗）：

1. **`SceneCore` enum vs `SceneCore` module name**：`Sources/SceneCore/SceneCore.swift` 宣告 `public enum SceneCore`，喺 member lookup shadow 咗 module name。`SceneCore.Cancellable` resolve 去 enum 而唔係 module，會 error。Workaround：`import class SceneCore.Cancellable` 將呢個 class import 去 top-level scope，shadow 走 `Combine.Cancellable`。
2. **`WindowRef` ambiguity**：AppKit 經 `ApplicationServices` import 入個 QuickDraw `WindowRef` typedef。SceneApp 入面要用 `import protocol SceneCore.WindowRef` + `typealias SceneWindowRef = WindowRef` 拆解 ambiguity。

## 點解用 Carbon 做 hotkey

`RegisterEventHotKey` 雖然 deprecated 但係**唯一**可以令 menu bar app 做 global hotkey 嘅 API。`NSEvent.addGlobalMonitorForEvents` 唔可以 consume event，所以 keystroke 仲係會傳去 frontmost app。全部 window manager（Rectangle、Magnet、EpycZones 等）都用 Carbon 因為同一原因。

## Concurrency

- `SceneCore` 大部分 sync、冇 actor isolation（保持任何 host 都用得）。
- `AnimationRunner` 係 class，**唔係** `@MainActor`——SceneApp 嘅 bridge 負責保證 `tick()` 喺 main 行。
- `DragSwapController` 係 `@MainActor`，因為 instantiate `NSWindow` 做 preview overlay。
- `Coordinator` 同 `WindowAnimator` 係 `@MainActor`。
- `AppDelegate.coordinator` 同 `AppDelegate.settingsWindow` 係 lazy property——第一次 access 喺 main thread init。
- 宣告 `@Published` / `ObservableObject` 嘅檔如果冇 `import SwiftUI`，**一定**要 explicit `import Combine`。
