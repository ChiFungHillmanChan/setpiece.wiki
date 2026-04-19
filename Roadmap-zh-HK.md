# Roadmap（路線圖）

> English version: [Roadmap](Roadmap)

V0.1 出咗一個最小、可 ship 嘅 slice（7 個 hardcoded layout、hotkey、AX permission、DMG）。V0.2（2026 年 4 月）加咗自訂同 smooth animation。下面每項都係將來 `MINOR` release 嘅候選。

## 已出

### V0.2 — 自訂 + smooth animation（2026 年 4 月）

- **11 種 grid template** — `single`、`2-col`/`3-col`、`2-row`/`3-row`、`2×2`/`3×2` grid、加 4 種 L-shape variant。每種都用 slider 編比例。
- **自訂 layout** — save / rename / delete；persist 成 JSON 入 `~/Library/Application Support/Scene/layouts.json`。V0.1 嘅 7 個 preset 變成可編輯 seed，UUID 穩定。
- **每個 layout 自訂 hotkey**，**block-save** 衝突政策（一個 chord 只屬於一個 layout；同 macOS System Settings 慣例一致）。
- **Smooth animation** — position+size 同步 interpolate。可調：enable toggle、duration 100-500ms、easing（Linear / Ease Out / Spring）。7+ 個 window 自動 fall back instant（性能保護）。
- **設定視窗** — SwiftUI sidebar nav，4 個 tab：Layouts / Hotkeys / Animation / About。`NSApp.activationPolicy` 開 settings 切去 `.regular`（Dock icon 出現），閂咗切返 `.accessory`，所以淨係開 settings 嗰陣先有 Dock icon。
- **AX permission fix** — `forceRecheck()` 用 `AXIsProcessTrustedWithOptions(prompt: false)` 解 running-process trust cache 個 trap。
- **66 個新 SceneCore unit test**（總共 92，V0.1 係 26）——包括用 mock clock 測試 animation interrupt / cancel / rapid retrigger。

## 押後到 V0.3+

### V0.3 — Drag-to-swap + per-display layouts

#### Drag-to-swap app wiring

`SceneCore.DragSwapController` 已經寫好（preview overlay、用 `nearestSlot` 嘅 mouseUp-driven swap）——V0.1 已經有。欠缺嘅係 app-level 嘅 `AXObserver` bridge：

1. 每次成功 `applyLayout`、有至少一個窗口入 slot 之後，iterate `placements`，按 unique `pidAccessor` 開 `AXObserver`。
2. Subscribe `kAXMovedNotification` 去每個被 placed 嘅 `AXUIElement`。
3. Callback 入面用 AX 讀當前 frame，call `DragSwapController.handleWindowMoved(windowID:currentFrame:)`。
4. 用戶 apply 新 layout 或 permission 改變嗰陣，unsubscribe + 關 observer。

實作 note：

- `AXObserverCreate` 要 C callback。用 `Unmanaged.passUnretained(self).toOpaque()` → `takeUnretainedValue()` bridge。
- Observer 要加入當前 `CFRunLoop`（`CFRunLoopAddSource`）。
- Observer 建立放 `Task { @MainActor ... }` 因為 callback post 去 run loop。

#### Per-display layouts

擴展 `ScreenResolver` 由 active screen 去 all screens：

- 加 `ScreenResolver.allScreens() -> [NSScreen]`。
- 改 `Coordinator.applyLayout(_:)`，每個 screen 獨立跑 plan/apply。
- UI：per-screen preset override（例如：external = Halves，internal = Thirds）。可以喺 Layouts tab 加一 column，或者開新 "Displays" tab。

## V0.4 — AI / pattern-aware layout

呢個係同 EpycZones / Rectangle 嘅真正分別。分兩 phase：

### Phase 1：Pattern learning

- Background logger 觀察用戶手動 `setFrame`（手動拖 resize）。
- 每週一次 LLM 分析，surface pattern：「我見你平日下午通常 Cursor 70% + Chrome 30%，要唔要 save 做 preset？」
- Local-first：ship 嗰陣俾 BYOK option（Anthropic API key），冇 API access 嘅用戶仲有手動 save 嘅 fallback。

### Phase 2：自然語言 input

- 新 hotkey（default ⌘⇧Space）開個細 input box。
- 用戶打：「cursor 大左邊, chrome 同 claude 疊喺右」
- LLM parse → layout JSON → 透過同一條 `Coordinator.applyLayout(custom:)` path apply
- Killer demo：粵語 / Chinglish / 任何語言都 work

## V0.5+ — Nice-to-have

- **Per-app rule** — 例如「Slack 永遠入 slot 4」，唔理 user 撳邊個 preset。
- **Launch at Login** UI toggle（而家冇 UI，用戶可以手動加入 Login Items）。
- **Stage Manager awareness** — detect + 尊重 Stage Manager group。
- **Free-form canvas drag** layout editor — EpycZones 嗰種。V0.2 特登揀「grid template + slider」呢個 constrained mechanic，因為 animation path 乾淨啲、Settings UI 細啲。
- **Notarize DMG**（如果有 Developer ID）— 用戶就唔使 bypass Gatekeeper。
- **Homebrew Cask** submission（notarize 之後）。
- **i18n / l10n**（而家 UI 得英文；中文 string 會係好自然嘅第一個 port，因為 README 已經雙語）。

## Non-goal

- Mac App Store 分發。要開 App Sandbox，禁止控制其他 app 窗口。Rectangle、Magnet、EpycZones 等喺 Store 以外嘅原因都一樣。
- iOS / iPadOS port。冇對應 API。
- 跨平台 port。全部 code 靠 macOS 特有 API。
