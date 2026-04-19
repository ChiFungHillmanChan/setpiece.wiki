# Scene Wiki（繁體中文・香港）

Scene 係一個 macOS 14+ menu bar app，click 一下就將所有可見窗口排成 preset 或者你自己整嘅 layout，撳 hotkey 或者開設定視窗都得。**V0.4 加咗 Workspaces（情境）** — 一嚿 bundle 包住 layout、要開 / 要閂嘅 app、Focus 模式同自動觸發（monitor 接駁、時間、日曆 event），撳一下就切換成個工作情境。

呢個 wiki 講點樣開發、出 release、擴展 Scene。End-user 嘅安裝指引喺 [main repo README](https://github.com/ChiFungHillmanChan/macbook-resizer/blob/main/README.zh-HK.md) 同 [`docs/INSTALL.md`](https://github.com/ChiFungHillmanChan/macbook-resizer/blob/main/docs/INSTALL.md)。

> English version: [Home](Home)

## V0.4 有咩

- **Workspaces（情境）**（頭條）— bundle layout + app + Focus 模式 + 自動觸發。4 個 seed（Coding / Meeting / Reading / Streaming），綁 ⌘⌥1–4。5 種 trigger：manual / monitor connect / monitor disconnect / 時間 / 日曆 event。
- **10 個 layout preset** — 原本嗰 7 個（Full / Halves / Thirds / Quads / Main + Side / LeftSplit + Right / Left + RightSplit）加 V0.4 新嘅 3 個縱向 seed（Main + Side Vertical / Halves Vertical / Thirds Vertical），綁 ⌘⌃8 / ⌘⌃9 / ⌘⌃0。Default hotkey 由 ⌘⇧ 改去 ⌘⌃，避開 macOS 截圖嘅 ⌘⇧3/4/5。
- **Layout thumbnail** — menu bar 同設定度每個 layout 都即時 render 出 slot 比例嘅細圖。
- **多語 UI** — 完整支援 English + 繁體中文（香港）；部分支援 繁體中文（台灣）+ 日本語。`Localizable.xcstrings` 入面 133 條 key。
- **Drag-to-swap**（由 V0.3）— 揸住任何 placed window 拖落另一個就 swap；揸住 ⌥ free-move，drag 途中撳 Esc cancel。
- **Smooth animation**（由 V0.2）— position+size interpolate，duration 100–500ms、easing 可調。
- **自訂 layout + hotkey**（由 V0.2）— 11 種 grid template、block-save hotkey 衝突覆蓋 Layouts 同 Workspaces。

## 頁面

- **[Architecture（架構）](Architecture-zh-HK)** — 點解 `SceneCore` 同 `SceneApp` 分層、各個概念住喺邊（V0.2 Animation / Settings、V0.3 Interaction、V0.4 Workspace + Triggers）、座標 convention。
- **[Development Setup（開發環境）](Development-Setup-zh-HK)** — Xcode、`swift test`（157 個 test）、debug。
- **[Contributing（貢獻）](Contributing-zh-HK)** — branch model、TDD workflow、Conventional Commits + Co-Authored-By trailer、PR 要求。
- **[Release Process（出 release）](Release-Process-zh-HK)** — 點出新 version：tag、DMG（`./scripts/build-dmg.sh 0.4.0`）、GitHub Release、smoke test。
- **[Roadmap（路線圖）](Roadmap-zh-HK)** — V0.2 / V0.3 / V0.4 shipped + V0.5 candidate。
- **[Troubleshooting（除錯）](Troubleshooting-zh-HK)** — 常見 build / runtime 問題同 fix（包括 AX permission running-process cache、rebuild 後嘅 TCC cdhash trap）。
- **[FAQ（常見問題）](FAQ-zh-HK)** — 設計決定、macOS quirks、hotkey 改動原因、license。

## Quick links

- **最新 release：** [v0.4.0](https://github.com/ChiFungHillmanChan/macbook-resizer/releases/tag/v0.4.0) — Workspaces、thumbnail、縱向 seed、多語 UI（bundle 埋 V0.2 + V0.3 + V0.4）
- **Issue tracker：** [Issues](https://github.com/ChiFungHillmanChan/macbook-resizer/issues)
- **Core library tests：** `swift test` — 157 個 test，唔使 Xcode
