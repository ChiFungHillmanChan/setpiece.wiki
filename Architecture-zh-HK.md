# 架構（Architecture）

> English version: [Architecture](Architecture)

## 分層（V0.4 現狀）

```
SceneCore (Swift Package)      純邏輯，唔使 Xcode 就 unit test 得
└── Sources/SceneCore/
    ├── AX/                    Accessibility API wrappers
    ├── Animation/             Clock, FrameInterpolator, AnimationRunner（V0.2）
    ├── Display/               NSScreen helpers
    ├── Interaction/           Carbon hotkey + AX drag-swap（V0.3）
    ├── Layout/                Slot, Layout, LayoutEngine, Plan, Geometry,
    │                            LayoutTemplate, CustomLayout, PresetSeeds, LayoutStore（V0.2）
    ├── Settings/              AnimationConfig, HotkeyBinding, DragSwapConfig,
    │                            SettingsStore, Cancellable
    └── Workspace/             Workspace, WorkspaceTrigger, WorkspaceSeeds,
                                 WorkspaceStore, FocusModeReference（V0.4）

SceneApp (Xcode target)        薄 SwiftUI/AppKit shell + 設定視窗
└── SceneApp/SceneApp/
    ├── Animation/             WindowAnimator（CVDisplayLink + AX bridge）（V0.2）
    ├── Interaction/           AXMoveObserverGroup, AXWindowLookup,
    │                            DragSwapAnimationSink（V0.3）
    ├── Settings/              SettingsWindowController + SettingsRoot + 5 個 tab
    │                            （Workspaces / Layouts / Hotkeys / Interaction / About）+
    │                            LayoutEditorView + HotkeyCaptureView +
    │                            WorkspacesTab + WorkspaceEditorView +
    │                            WorkspaceTriggerEditor + AppPickerView +
    │                            LayoutPickerView + LayoutThumbnail（V0.4）
    ├── Stores/                LayoutStoreViewModel, SettingsStoreViewModel,
    │                            WorkspaceStoreViewModel（V0.4）
    ├── Workspace/             WorkspaceActivator, AppLauncher, FocusController
    │   └── Triggers/          MonitorTriggerWatcher, TimeTriggerScheduler,
    │                            CalendarTriggerWatcher, TriggerSupervisor（V0.4）
    ├── Resources/             Localizable.xcstrings（133 條 key × 4 locale）,
    │                            InfoPlist.xcstrings（V0.4）
    ├── SceneAppApp.swift      @main + MenuBarExtra
    ├── AppDelegate.swift
    ├── Coordinator.swift      orchestration 層
    ├── MenuBarContentView.swift
    ├── OnboardingView.swift + OnboardingWindowController.swift
    └── NotificationHelper.swift
```

**Rule of thumb：** 想寫 unit test 嘅嘢就入 `SceneCore`。用到 `NSApp`、`MenuBarExtra`、`NSWindow`、`CVDisplayLink`、`NSWorkspace`、EventKit、SwiftUI binding 嘅就入 `SceneApp`。

點解要分：
- `SceneCore` 夠純，`swift test` 跑 157 個 unit test 都唔使 signed bundle——冇 Apple Developer account 嘅 contributor 都 verify 到 logic（V0.2 animation 狀態機、V0.3 drag-swap 幾何、V0.4 Workspace trigger 編碼 / store CRUD 全部 cover 到）。
- Xcode project 細。`project.pbxproj` 改動最少，因為 `PBXFileSystemSynchronizedRootGroup` 自動 include `SceneApp/SceneApp/` 下面新加嘅 Swift 檔。
- V0.5 工作（per-display layout、pattern learning、AI / NL input）直接入返現有邊界，唔使 restructure。

## Framework neutrality（V0.2 invariant，繼續執行）

`Sources/SceneCore/` **冇 `import Combine`、冇 `import SwiftUI`、冇 `ObservableObject`**。Store 用 closure-based observation API：

```swift
// SceneCore 入面
public func onChange(_ handler: @escaping () -> Void) -> Cancellable
```

`Cancellable` 係 SceneCore 自己嘅輕量級 token（closure-based，deinit 自動 cancel）。SwiftUI binding 住喺 `SceneApp/SceneApp/Stores/*ViewModel.swift` adapter——`LayoutStoreViewModel`、`SettingsStoreViewModel`、同 V0.4 新嘅 `WorkspaceStoreViewModel` 全部跟同一 pattern：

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
- 用 `MockClock` + `RecordingSink` unit test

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
                runner.tick(now: CACurrentMediaTime())
                  ↓ 對每個 track：FrameInterpolator → sink.write（AX position + size）
              t >= 1：snap 去確切 target → invalidate display link
```

## V0.4 Workspace 資料模型

Workspace 一嚿 bundle：layout + appsToLaunch + appsToQuit + Focus mode reference + hotkey + triggers。

```swift
public struct Workspace: Codable, Equatable, Identifiable, Sendable {
    public let id: UUID
    public var name: String
    public var layoutID: UUID                       // 指向 CustomLayout.id
    public var appsToLaunch: [String]               // bundle ID
    public var appsToQuit: [String]
    public var focusMode: FocusModeReference?       // Shortcuts name pair（on / off）
    public var hotkey: HotkeyBinding?
    public var triggers: [WorkspaceTrigger]
    public var isPresetSeed: Bool
    public var isModified: Bool
}

public enum WorkspaceTrigger: Codable, Equatable, Sendable {
    case manual
    case monitorConnect(displayName: String)
    case monitorDisconnect(displayName: String)
    case timeOfDay(weekdayMask: WeekdayMask, hour: Int, minute: Int)
    case calendarEvent(keywordContains: String)
}
```

- **用 bundle ID，唔用 path。** App 搬咗都 work；`NSWorkspace.urlForApplication(withBundleIdentifier:)` 即時 resolve。
- **Focus mode 用 Shortcuts URL scheme**（`shortcuts://run-shortcut?name=…`）。macOS Focus API 係 private，Shortcuts URL 先係 Apple 文件化嘅 automation 入口。用戶喺 Shortcuts.app 整「Setpiece Coding Focus On/Off」shortcut，Workspace 用 name 引用。
- **`WorkspaceSeeds.all`** ship 4 個 seed：Coding / Meeting / Reading / Streaming。Hotkey ⌘⌥1–4。`appsToLaunch` / `appsToQuit` 預設空（每個用戶唔同），Focus reference 都預設 unset。
- **`WorkspaceStore`** persist 入 `~/Library/Application Support/Scene/workspaces.json`，同 `LayoutStore` 一樣：atomic write、closure observation、`knownSeedUUIDs` migration、block-save hotkey 衝突。

## V0.4 跨 store hotkey 衝突

Workspaces 同 Layouts 共用一個 chord namespace（撳 ⌘⌥1 唔可以同時代表兩嘢）。執行靠兩個 store 嘅**兩階段 `setHotkeyConflictProbe` setter pattern**：

1. Update 成立之前，正編輯嘅 store 問對家：「你嗰邊有冇人佔住呢個 chord？」
2. 對家返一個 owner descriptor（name + kind＝workspace 或 layout），或者 `nil`。
3. 有 owner 就抛 `.hotkeyConflict(existingResource:)`，UI 顯示係邊個 resource 佔住。

結果：用戶永遠唔會 end up with ambiguous binding，error message 永遠講清楚係邊個 layout / workspace 佔咗個 chord。

## V0.4 Workspace 啟動流程（7 步）

`WorkspaceActivator.activate(workspace:)` orchestrate 成個切換：

```
1. 如果之前有 active Workspace：FocusController.run(previous.focusMode.shortcutNameOff)
2. AppLauncher.quit(bundleIDs: workspace.appsToQuit) — gentle terminate
     5 秒 grace；仲活住嘅就出「唔關得 X — 有冇未儲存？」通知
     唔 force-terminate — 特登咁設計，保護未儲存嘅 work
3. AppLauncher.launch(bundleIDs: workspace.appsToLaunch) — parallel
4. Settle 1.5 秒（等新窗口出先，layout 數學至 work）
5. Coordinator.applyLayout(id: workspace.layoutID) — reuse V0.2 pipeline
6. FocusController.run(workspace.focusMode.shortcutNameOn)（如果有）
7. WorkspaceStore.setActive(workspace.id)  +  通知 banner
```

Workspace A 被 B 取代嗰陣**唔會再跑 A 嘅 `appsToQuit`**——quit 只喺 activation 做一次。想確保閂走某個 app，就擺入 B 嘅 `appsToQuit` 度。

## V0.4 Trigger 架構

```
TriggerSupervisor  （Coordinator 擁有，住喺 SceneApp/Workspace/Triggers/）
  ├→ MonitorTriggerWatcher
  │     NSScreen.didChangeNotification → diff 新舊 screen list
  │     出 .monitorConnect(displayName) / .monitorDisconnect(displayName)
  │
  ├→ TimeTriggerScheduler
  │     每 30 秒一次 Timer → DateComponents match（weekdayMask + hour + minute）
  │     last-fire-minute debounce
  │
  └→ CalendarTriggerWatcher
        EKEventStore 每 60 秒 poll 下一個 5 分鐘內開始嘅 event
        event title 做 case-insensitive substring match
        permission 係 lazy——用戶第一次加 .calendarEvent trigger 先 request

TriggerSupervisor.evaluate(event)：
  ├→ 揾 match 嘅 Workspace — first match wins（Workspaces 順序 list）
  ├→ 如果 match 到嘅 Workspace.id == activeWorkspaceID 就 skip（防 thrash）
  ├→ 每個 Workspace 做 auto-trigger 要撞完 30 秒 cooldown；manual 跳過
  └→ Coordinator.applyWorkspace(id: matched.id)
```

**First-match-wins** 即係話用戶揸 Workspaces tab 入面嘅排序就揸 priority。**30 秒 cooldown** 防 monitor 突然接斷 / 時鐘微跳令個 Workspace 重覆 fire；用戶手動撳 hotkey / menu 就 bypass。

## V0.4 多語 UI

- **工具**：Xcode 15+ String Catalog。單一 `Localizable.xcstrings`（133 條 key）+ `InfoPlist.xcstrings`。
- **Locale**：English（en）+ 繁體中文（港）（zh-HK）ship 時 full parity。繁體中文（台）（zh-TW）+ 日本語（ja）係部分——冇嘅 key fall back en。
- **Key 命名慣例**：
  - `settings.tab.<name>` — tab label
  - `settings.action.<verb>` — 掣
  - `settings.field.<name>` — field label
  - `menu.<section>.<item>` — menu bar 項
  - `onboarding.<section>` — onboarding 文案
  - `error.<context>` — error alert
  - `workspace.<concept>` — Workspace UI
- **冇 in-app 語言 picker**。SwiftUI 跟系統 locale，launch 嗰陣睇一次。In-app switcher 留俾 V0.5+。
- **粵語 house style**：粵語唔用書面語。跟 README.zh-HK.md。

## 核心 flow（V0.4 冇變）

`Coordinator.applyLayout(_ custom: CustomLayout)` 係**唯一**嘅 orchestration 入口。所有路徑（menu click、任何 layout bind 嘅 hotkey、drag-swap、Workspace activation）最終都去呢度。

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
  ↓
LayoutEngine.plan(windows, visibleFrame, custom.toLayout())   ← 純函數
  ↓
shouldAnimate = settings.animation.enabled && windows.count <= 6
  ├─ yes → WindowAnimator.animate(...) + 同步 minimize overflow
  └─ no  → LayoutEngine.apply(plan, on: windows) 全部即時
```

Workspace activation 由「applyLayout」嗰步開始同上面一樣——`WorkspaceActivator` 喺外面包埋 quit / launch / settle / Focus 嗰幾步。

## V0.2 customization model

- **`LayoutTemplate`**（enum，11 case）：`single, twoCol/threeCol, twoRow/threeRow, grid2x2/grid3x2, lShape{Left,Right,Top,Bottom}`。每個 case 定義 `expectedProportionsCount`、`slotCount`、`defaultProportions`，加一個純 `slots(proportions:) -> [Slot]`。
- **`CustomLayout`**（Codable）：`id: UUID, name, template, slotProportions, hotkey?, isPresetSeed, isModified`。`toLayout()` 整個 `Layout` value 俾 engine plan。
- **`PresetSeeds.all`**（V0.4：10 個 seed）：V0.1 嗰 7 個 layout（UUID `11111111-000N-0000-0000-000000000N`）+ V0.4 3 個縱向 seed（`-0008` / `-0009` / `-000a`）。Default hotkey 由 ⌘⇧ 改做 ⌘⌃1-9,0（避開 macOS ⌘⇧3/4/5 截圖）。Slot 等價由 `testSeedSlotsMatchV01Layouts` pin 住。
- **`LayoutStore`**：atomic JSON 寫入 `~/Library/Application Support/Scene/layouts.json`。`applyFutureSeeds(...)` 只加 UUID 唔喺 `knownSeedUUIDs` 嘅 seed——V0.4 縱向 seed 係呢個機制嘅第一次實戰，V0.2 舊機升級時會自動拎到，即使用戶之前刪過 V0.1 嘅 seed 都唔會被重複塞返。

## V0.2 / V0.4 settings model

- **`AnimationConfig`**（V0.2）：`enabled, durationMs（clamp 100-500）, easing`。Default = enabled / 250ms / easeOut。
- **`DragSwapConfig`**（V0.3）：`enabled, distanceThreshold（10–100pt）`。Default = enabled / 20pt。
- **`HotkeyBinding`**：`keyCode: UInt32, modifiers: Set<HotkeyModifier>`。有 `carbonModifiers: UInt32` bridge 俾 `RegisterEventHotKey`、`displayString`（⌘⌃A glyph）、`conflicts(with:)` 俾 store 強制執行。
- **`SettingsStore`**：persist 入 `~/Library/Application Support/Scene/settings.json`。

## 設定視窗 lifecycle

App default 係 menu-bar-only（`NSApp.activationPolicy = .accessory`）。開 Settings 切去 `.regular`（Dock icon 出現）；`windowWillClose` 切返 `.accessory`。`SettingsWindowController` 喺 `AppDelegate` lazy，跨次開 reuse 同一個 window（`window.isReleasedWhenClosed = false`）。

**V0.4 tab 次序**：Workspaces（新，第一）→ Layouts → Hotkeys → Interaction → About。

## Permission 邊界

`LayoutEngine` 永遠唔會見到 `.noPermission`。Permission 失敗由 `AXWindowEnumerator.listVisibleWindows` 抛 `EnumerationError.permissionDenied`，`Coordinator` catch 之後重開 onboarding window。

**V0.2 fix 繼續行：** `AXIsProcessTrusted()` 喺 process 行緊時俾人授 permission 會見 stale `false`。`AXPermission.forceRecheck()`（用 `AXIsProcessTrustedWithOptions(prompt: false)`）fix 咗 poll loop 同 onboarding「Check again」掣。

**V0.4 TCC cdhash 新問題（針對開發者）：** ad-hoc signed 嘅 app，AX 授權綁住個 binary 嘅 cdhash。每次 rebuild 都出一個新 cdhash，所以 System Settings → Privacy & Security → Accessibility 嘅 toggle **睇落係 on 嘅**，但 AX API 實際上係 denied。Fix：喺 System Settings OFF 完再 ON，或者跑 `tccutil reset Accessibility com.hillman.SceneApp`。詳情見 [Troubleshooting-zh-HK](Troubleshooting-zh-HK)。

## EventKit 權限（V0.4）

Lazy。Setpiece launch 時**唔會**問 Calendar 權限。`CalendarTriggerWatcher` 只喺用戶喺 Workspace editor 加第一個 `.calendarEvent` trigger 時先 call `EKEventStore.requestAccess(to: .event)`。Editor 同時 surface 權限狀態（granted / denied / not determined），用戶唔使離開 Setpiece 都可以重授權。

## 座標 convention：全部用 `screen.visibleFrame`

每個涉及 layout 嘅函數都用 `visibleFrame`——即係排除 menu bar 同 Dock 之後嘅 rect。Filter、plan、apply、animate、drag-swap 全部用同一個 rect，所以窗口永遠唔會被排到可用區域以外。**唔好**用 `screen.frame` 做 layout 計算。

## Module-name 同 type-name collision

1. **`SceneCore` enum vs `SceneCore` module name**：`Sources/SceneCore/SceneCore.swift` 宣告 `public enum SceneCore`，喺 member lookup shadow 咗 module name。`SceneCore.Cancellable` resolve 去 enum 而唔係 module，會 error。Workaround：`import class SceneCore.Cancellable`。
2. **`WindowRef` ambiguity**：AppKit 經 `ApplicationServices` import 入個 QuickDraw `WindowRef` typedef。SceneApp 入面要用 `import protocol SceneCore.WindowRef` + `typealias SceneWindowRef = WindowRef` 拆解 ambiguity。

## 點解用 Carbon 做 hotkey

`RegisterEventHotKey` 雖然 deprecated 但係**唯一**可以令 menu bar app 做 global hotkey 嘅 API。`NSEvent.addGlobalMonitorForEvents` 唔可以 consume event，所以 keystroke 仲係會傳去 frontmost app。全部 window manager（Rectangle、Magnet、EpycZones 等）都用 Carbon 因為同一原因。

## Concurrency

- `SceneCore` 大部分 sync、冇 actor isolation（保持任何 host 都用得）。
- `AnimationRunner` 係 class，**唔係** `@MainActor`——SceneApp 嘅 bridge 負責保證 `tick()` 喺 main 行。
- `DragSwapController` 係 `@MainActor`（instantiate `NSWindow` 做 preview overlay）。
- `Coordinator`、`WindowAnimator`、`WorkspaceActivator`、`AppLauncher`、`FocusController`、同 3 個 trigger watcher 全部 `@MainActor`。
- 宣告 `@Published` / `ObservableObject` 嘅檔如果冇 `import SwiftUI`，**一定**要 explicit `import Combine`。
