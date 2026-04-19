# Scene Wiki（繁體中文・香港）

Scene 係一個 macOS 14+ menu bar app，click 一下就將所有可見窗口排成 preset 或者你自己整嘅 layout，按 hotkey 或者開設定視窗都得。

呢個 wiki 講點樣開發、出 release、擴展 Scene。end-user 嘅安裝指引喺 [main repo README](https://github.com/ChiFungHillmanChan/macbook-resizer/blob/main/README.zh-HK.md) 同 [`docs/INSTALL.md`](https://github.com/ChiFungHillmanChan/macbook-resizer/blob/main/docs/INSTALL.md)。

> English version: [Home](Home)

## 頁面

- **[Architecture（架構）](Architecture-zh-HK)** — 點解 `SceneCore` 同 `SceneApp` 分層、各個概念住喺邊（V0.2 加咗 Animation / Settings / Stores）、座標 convention。
- **[Development Setup（開發環境）](Development-Setup-zh-HK)** — Xcode、`swift test`、debug。
- **[Contributing（貢獻）](Contributing-zh-HK)** — branch model、TDD workflow、commit style、PR 要求。
- **[Release Process（出 release）](Release-Process-zh-HK)** — 點出新 version：tag、DMG、GitHub Release、smoke test。
- **[Roadmap（路線圖）](Roadmap-zh-HK)** — V0.3 計劃同每項 defer 原因。
- **[Troubleshooting（除錯）](Troubleshooting-zh-HK)** — 常見 build / runtime 問題同 fix（包括 AX permission running-process cache 個 trap）。
- **[FAQ（常見問題）](FAQ-zh-HK)** — 設計決定、macOS quirks、license。

## Quick links

- **最新 release：** [v0.2.0](https://github.com/ChiFungHillmanChan/macbook-resizer/releases/tag/v0.2.0) — 自訂 + smooth animation
- **Issue tracker：** [Issues](https://github.com/ChiFungHillmanChan/macbook-resizer/issues)
- **Core library tests：** `swift test` — 92 個 test，唔使 Xcode
