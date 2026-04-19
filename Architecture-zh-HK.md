# 架構（Architecture）

> 🌐 English version: [Architecture](Architecture)

## 雙層分法

```
SceneCore (Swift Package)      純邏輯，唔使 Xcode 就 unit test 得
└── Sources/SceneCore/
    ├── AX/                    Accessibility API wrappers
    ├── Display/               NSScreen helpers
    ├── Interaction/           Carbon hotkey + AX drag-swap
    └── Layout/                Slot, Layout, LayoutEngine, Plan, Geometry

SceneApp (Xcode target)        薄 SwiftUI/AppKit shell
└── SceneApp/SceneApp/
    ├── SceneAppApp.swift      @main + MenuBarExtra
    ├── AppDelegate.swift
    ├── Coordinator.swift      orchestration 層
    ├── MenuBarContentView.swift
    ├── OnboardingView.swift + OnboardingWindowController.swift
    └── NotificationHelper.swift
```

**Rule of thumb：** 想寫 unit test 嘅嘢就入 `SceneCore`。用到 `NSApp`、`MenuBarExtra`、`NSWindow` lifecycle 嘅就入 `SceneApp`。

點解要分：
- `SceneCore` 夠純，`swift test` 跑 26 個 unit test 唔使 signed bundle——冇 Apple Developer account 嘅 contributor 都可以驗 logic。
- 令 Xcode project 細。得 7 個檔喺 shell，`project.pbxproj` 改動最少。
- V0.2 工作（drag-swap wiring、animation）直接入返現有邊界，唔使 restructure。

## 核心 flow

`Coordinator.applyLayout(_:)` 係**唯一**嘅 orchestration 入口。所有路徑（menu click、global hotkey、drag-swap）最終都去呢度。

```
applyLayout(id)
  ↓
AXPermission.check()               ← permission gate 喺 orchestration 層，唔喺 LayoutEngine 入面
  ├─ denied → OnboardingWindowController.show()；STOP
  └─ granted ↓
ScreenResolver.activeScreen()      ← 滑鼠所在 screen（V0.1）
  ↓
AXWindowEnumerator.listVisibleWindows(on:)
  ↓ filter：當前 Space、layer==0、唔 minimized、唔 fullscreen、center 喺呢個 screen
windows: [AXWindow]  （z-order，frontmost 行頭）
  ↓
LayoutEngine.plan(windows, visibleFrame, layout)   ← 純函數
  ├─ windows.count == slots.count → 全部 placed
  ├─ windows.count  > slots.count → 前 N 個 placed，其餘 → toMinimize
  └─ windows.count  < slots.count → N 個 placed，leftEmptySlotCount > 0
  ↓
LayoutEngine.apply(plan, on: windows, electronTolerancePx: 5)
  ├─ Plan.isEmpty → Outcome.noWindows → NotificationHelper.notifyNoWindows()
  └─ 其他 → setFrame 每個 placement，±5px retry，minimize 多出嘅
```

## 關鍵設計決定

### 座標 convention：全部用 `screen.visibleFrame`

每個涉及 layout 嘅函數都用 `visibleFrame`——即係排除 menu bar 同 Dock 之後嘅 rect。Filter、plan、apply、drag-swap 全部用同一個 rect，所以窗口永遠唔會被排到可用區域以外。

**唔好**用 `screen.frame` 做 layout 計算。佢包晒 menu bar / Dock，會令窗口滑入去佢哋下面。

### Percentage-based slots

`Slot.rect` 嘅值係 unit rect（`0 ≤ x,y,width,height ≤ 1`）。Call `slot.absoluteRect(in: visibleFrame)` 出 pixel。咁樣 7 個 preset 喺任何解像度都 work。

### Permission 邊界

`LayoutEngine` 永遠唔會見到 `.noPermission`。Permission 失敗由 `AXWindowEnumerator.listVisibleWindows` 抛 `EnumerationError.permissionDenied`，`Coordinator` catch 之後重開 onboarding window。`LayoutEngine` 對 permission 冇認識，令純函數好易 test。

### Frontmost window → slot 1

Caller（`AXWindowEnumerator`）負責將窗口按 z-order 傳入。`LayoutEngine.plan` 信個 order，直接 map `windows[i] → slots[i]`。咁樣你最後 click 個窗口永遠入 slot 1（Quads 嘅左上、Halves 嘅左半），符合用家預期。

### 多過 slot → minimize（唔係 ignore）

windows.count > slots.count 嗰陣，多出嘅 minimize 入 Dock。Alternative「唔理佢」會令背景窗口蓋住個 grid，破壞「一 click 整齊」嘅效果。V0.1 明確決定。

### 少過 slot → 留空（唔係縮 layout）

windows.count < slots.count 嗰陣，多出嘅 slot 留空，唔自動縮細 layout。例：2 個窗口 + Quads → 左上右上佔，下面一排空。之前考慮過自動退回 Halves，但會令用家奇怪：「我按 Quads，應該俾我 Quads」。

### Electron tolerance：一次 retry

Electron app（Cursor、VS Code、Slack）通常 setFrame 後差 ±3–5px。我哋做**一次** retry 加 compensating offset。多次 retry 會 oscillate 唔收斂；一次就夠處理大部分情況。

### Multi-display：V0.1 只做 active screen

揀滑鼠所在嘅 screen。其他 display 嘅窗口唔郁。V0.2 擴展去 per-display layouts。

## 點解用 Carbon 做 hotkey

`RegisterEventHotKey` 雖然 deprecated 但係**唯一**可以令 menu bar app 做 global hotkey 嘅 API。`NSEvent.addGlobalMonitorForEvents` 唔可以 consume event，所以 keystroke 仲係會傳去 frontmost app。全部 window manager（Rectangle、Magnet 等）都用 Carbon 因為同一原因。

## AX API gotchas

- `CGWindowListCopyWindowInfo` 用 top-left origin；`NSScreen` 用 bottom-left。`AXWindowEnumerator.flip(_:screen:)` 搞掂呢個轉換。
- AX 同 CGWindowList 偶爾對同一個窗口報唔同 frame。Enumerator match `CGWindowID` 去 `AXUIElement` 嗰陣容忍 ±2px。
- Apple **System Settings** 有 hard minimum 尺寸，AX setSize 低過 minimum 會被 silent ignore。Position 照 snap。唔係 Scene bug；當 known quirk documented。

## Concurrency

- `SceneCore` 大部分 sync、冇 actor isolation。
- `DragSwapController` 係 `@MainActor` 因為 instantiate `NSWindow` 做 preview overlay。
- `Coordinator` 係 `@MainActor` 因為要 touch `NSApp`、`NSScreen`、UI state。
- `AppDelegate.coordinator` 係 lazy property——第一次 access 先 init，嗰陣係 `applicationDidFinishLaunching` 喺 main thread 行，所以 main-actor boundary 過得清潔。
- 宣告 `@Published` / `ObservableObject` 嘅檔如果冇 `import SwiftUI`，**一定**要 explicit `import Combine`（例如 `Coordinator.swift`、`AppDelegate.swift`）。
