# Roadmap（路線圖）

> English version: [Roadmap](Roadmap)

V0.1 出咗一個最小、可 ship 嘅 slice（7 個 hardcoded layout、hotkey、AX permission、DMG）。V0.2 + V0.3 + V0.4 bundle 埋一齊做第一個公開 release（`v0.4.0`，2026 年 4 月）：自訂、smooth animation、drag-to-swap、Workspaces、thumbnail、縱向 seed、多語 UI。

## V0.4.0 已出

### V0.4 — Workspaces + layout thumbnail + 縱向 seed + 多語 UI

- **Workspaces（頭條）**— bundle layout + 要開 app + 要閂 app + Focus mode + auto-trigger。4 個 seed（Coding / Meeting / Reading / Streaming）綁 ⌘⌥1–4。撳一下就 activate 成個 context。
- **5 種 trigger** — `.manual`（hotkey / menu）、`.monitorConnect(displayName)`、`.monitorDisconnect(displayName)`、`.timeOfDay(weekdayMask, hour, minute)`、`.calendarEvent(keywordContains)`。First-match-wins 排序、每個 Workspace 30 秒 cooldown（auto-trigger 用；manual 跳過）。
- **7 步 activation** — previous Focus Off → quit（gentle + 5 秒 grace + notify-on-fail；**唔 force-terminate**）→ launch parallel → settle 1.5 秒 → applyLayout → Focus On → setActive + banner。
- **Layout thumbnail** — menu bar 同設定度每個 layout reference 都即時 render slot 比例 preview。3 個尺寸 reuse：24×16（menu）、32×22（Layouts tab）、40×26（Workspace editor）。
- **3 個縱向 preset seed** — Main + Side Vertical（⌘⌃8）、Halves Vertical（⌘⌃9）、Thirds Vertical（⌘⌃0）。透過 V0.2 嘅 `applyFutureSeeds` 機制 migrate 落現有 install（呢個機制嘅第一次實戰）。
- **Default hotkey 重新編排** — 10 個 layout seed 全部由 ⌘⇧1-7 改做 ⌘⌃1-9,0，避開 macOS ⌘⇧3/4/5 截圖。用戶自設嘅 hotkey upgrade 時保留。
- **多語 UI** — `Localizable.xcstrings` 入面 133 條 key。Ship 時 English + 繁體中文（港）full parity；部分支援 繁體中文（台）+ 日本語（冇嘅 key fall back en）。
- **跨 store hotkey 衝突** — Workspaces 同 Layouts 共用一個 chord namespace；兩個 store 嘅兩階段 `setHotkeyConflictProbe` setter 令 block-save 嘅 error message 顯示係邊個 resource 佔住個 chord。
- **41 個新 SceneCore unit test**（總 157，V0.3 係 116）— Workspace / WorkspaceTrigger / FocusModeReference Codable、WorkspaceSeeds、WorkspaceStore CRUD + 衝突 + seed migration、WeekdayMask OptionSet。

### V0.3 — Drag-to-swap

- **拖任何 placed window** 落另一個位就 swap。Source snap，被換走嗰個行 V0.2 動畫引擎（250ms easeOut，跟 Animation tab 設定）。
- **Interaction tab** — 開 / 閂 drag-to-swap；drag 距離 threshold 可調（10–100pt）。
- **逃生口** — 揸住 ⌥ 拖 free-move（唔 swap）；drag 中途撳 Esc cancel，snap 返原位。
- App 層 `AXObserver` bridge（`AXMoveObserverGroup`、`AXWindowLookup`、`DragSwapAnimationSink`）將 SceneCore 嘅 `DragSwapController`（V0.1 已經寫好）wire 入實際窗口。
- 加咗 24 個 SceneCore test（92 → 116）。

### V0.2 — 自訂 + smooth animation

- **11 種 grid template** — `single`、`2-col`/`3-col`、`2-row`/`3-row`、`2×2`/`3×2` grid、加 4 種 L-shape。每種用 slider 編比例。
- **自訂 layout** — save / rename / delete；persist 做 JSON 入 `~/Library/Application Support/Scene/layouts.json`。V0.1 嘅 7 個 preset 變成可編輯 seed（UUID 穩定）。
- **每個 layout 自訂 hotkey** 加 **block-save** 衝突（一個 chord 只屬一個 layout）。
- **Smooth animation** — position+size 同步 interpolate。可調：enable toggle、duration 100-500ms、easing（Linear / Ease Out / Spring）。7+ window 自動 fall back instant。
- **設定視窗** — SwiftUI sidebar nav。V0.4 tab 次序：Workspaces / Layouts / Hotkeys / Interaction / About。
- **AX permission fix** — `forceRecheck()` 用 `AXIsProcessTrustedWithOptions(prompt: false)` 解 running-process trust cache trap。
- 加咗 66 個 SceneCore test（26 → 92）。

## V0.5+ — 候選

### 高優先

- **Per-display 獨立 layout** — 同時 apply 唔同 preset 喺唔同 monitor。`ScreenResolver.activeScreen()` 擴展做 `allScreens()`；`Coordinator.applyLayout` iterate 每個 screen 獨立跑 pipeline。UI 可能係新 "Displays" tab 或者 Layouts 入面加 per-screen column。
- **Notarization** — 要 Apple Developer ID。一次過解決 Gatekeeper right-click 同 TCC cdhash trap。剩低嘅 UX 改善入面最大果塊。
- **Launch at Login** — 而家冇 UI，用戶手動加入 Login Items。About 或 Workspaces tab 加個 toggle 就 close loop。

### 中優先

- **Pattern learning** — 觀察用戶手動 `setFrame` 嘅 pattern，surface 建議：「我見你下午通常 70/30 Cursor + Chrome，要唔要 save 做 preset？」Local-first；optional LLM pass，用戶 BYOK API key。
- **AI / 自然語言 layout input** — 新 hotkey（建議 ⌘⇧Space）開個細 input。打「cursor 左 chrome 右」或者粵語版，LLM parse → layout JSON → 透過 `Coordinator.applyLayout` apply。
- **Per-app rule** — 「Slack 永遠入 slot 4，唔理 user 撳邊個 preset」。
- **Aggressive quit toggle** — opt-in 嘅 per-Workspace flag，5 秒 grace 之後 `forceTerminate` 仲活住嘅 app。預設 off，保留 V0.4「永遠唔破壞未儲存 work」嘅政策。
- **In-app 語言 switcher** — V0.4 只靠系統 locale。畀用戶喺 app 入面揀 language，唔使改 macOS locale，係細但實用嘅加嘢。

### 低優先 / stretch

- **Free-form canvas drag layout editor** — EpycZones 嗰種。V0.2 特登揀「grid template + slider」呢個 constrained mechanic，animation path 乾淨啲、Settings UI 細啲。Canvas drag 可以同時 ship，唔需要取代。
- **Stage Manager awareness** — detect + 尊重 Stage Manager group。
- **多啲 Workspace trigger** — location / network SSID / audio device / Bluetooth。每個都加多個 permission prompt + watcher，有需求先加。
- **Homebrew Cask** submission（要 notarize 先）。
- **跨 Mac iCloud sync** Workspaces + Layouts。
- **Workspace marketplace** / 社群分享。
- **Touch Bar / external display widget** 快速 activate Workspace。

## Non-goal

- Mac App Store 分發。要開 App Sandbox，禁止控制其他 app 窗口。Rectangle、Magnet、EpycZones 等喺 Store 以外嘅原因都一樣。
- iOS / iPadOS port。冇對應 API。
- 跨平台 port。全部 code 靠 macOS 特有 API。
- 完整 automation / Shortcuts 取代。Workspaces trigger 集中 5 種；複雜 automation 去 Shortcuts.app。
