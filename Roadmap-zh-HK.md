# Roadmap（路線圖）

> 🌐 English version: [Roadmap](Roadmap)

V0.1 特登出一個最小、可 ship 嘅 slice。下面每項都係將來 `MINOR` release 嘅候選。

## V0.2 — Drag-to-swap + 動畫

### Drag-to-swap app wiring

`SceneCore.DragSwapController` 已經寫好（preview overlay、用 `nearestSlot` 嘅 mouseUp-driven swap）。欠缺嘅係 app-level 嘅 `AXObserver` bridge：

1. 每次成功 `applyLayout`、有至少一個窗口入 slot 之後，iterate `placements`，按 unique `pidAccessor` 開 `AXObserver`。
2. Subscribe `kAXMovedNotification` 去每個被 placed 嘅 `AXUIElement`。
3. Callback 入面用 AX 讀當前 frame，call `DragSwapController.handleWindowMoved(windowID:currentFrame:)`。
4. 用戶 apply 新 layout 或 permission 改變嗰陣，unsubscribe + 關 observer。

實作 note：

- `AXObserverCreate` 要 C callback。用 `Unmanaged.passUnretained(self).toOpaque()` → `takeUnretainedValue()` bridge。
- Observer 要加入當前 `CFRunLoop`（`CFRunLoopAddSource`）。
- Observer 建立放 `Task { @MainActor ... }` 因為 callback post 去 run loop。

### 窗口移動動畫

AX API 冇原生動畫——`setFrame` 係即時 snap。選項：

- 手動 interpolate：用 `CADisplayLink` / `Timer` 喺 ~150–200ms 內 tween。
- Electron app 對細動畫會閃；cap 每 tick delta 避免 oscillate。

做 Settings toggle（opt-in）直到確定唔會 regress Electron tolerance。

## V0.3 — Per-display layouts

擴展 `ScreenResolver` 由 active screen 去 all screens：

- 加 `ScreenResolver.allScreens() -> [NSScreen]`。
- 改 `Coordinator.applyLayout(_:)`，每個 screen 獨立跑 plan/apply。
- UI：可選 per-screen preset override（例如：external = Halves，internal = Thirds）。

## V0.4 — Settings 視窗 + 自訂

- 獨立 Settings 視窗（唔係 sheet——menu-bar-only 特性唔變）。
- Toggle：Launch at Login、每個 preset enable/disable、動畫 on/off。
- 每個 preset 自訂 hotkey（取代 hard-coded `⌘⇧1–7`）。需要 key-capture 欄位，類似 [KeyboardShortcuts.swift](https://github.com/sindresorhus/KeyboardShortcuts) 或自己整。
- Per-app rule（例如「Slack 永遠放 slot 3」）。

## V0.5+ — Nice-to-haves

- **Custom preset** — 用戶喺 visual editor 自己畫 grid。
- **Stage Manager awareness** — detect + 尊重 Stage Manager group。
- **Notarize DMG**（如果有 Developer ID）用戶就唔使 bypass Gatekeeper。
- **Homebrew Cask** submission（notarize 之後）。
- **i18n / l10n**（而家得英文）。

## Non-goals

- Mac App Store 分發。要開 App Sandbox，禁止控制其他 app 窗口。Rectangle、Magnet 等喺 Store 以外嘅原因都一樣。
- iOS / iPadOS port。冇對應 API。
- 跨平台 port。全部 code 靠 macOS 特有 API。
