# Scene Wiki

Scene is a macOS 14+ menu bar app that arranges every visible window into one of seven preset layouts with a single click or global hotkey.

This wiki covers how to develop, ship, and extend Scene. End-user installation lives in the [main repo README](https://github.com/ChiFungHillmanChan/macbook-resizer#readme) and [`docs/INSTALL.md`](https://github.com/ChiFungHillmanChan/macbook-resizer/blob/main/docs/INSTALL.md).

> 🌐 繁體中文版本： [首頁](Home-zh-HK)

## Pages

- **[Architecture](Architecture)** — why `SceneCore` + `SceneApp` are split, where each concept lives, what the coordinate convention is.
- **[Development Setup](Development-Setup)** — get a working checkout: Xcode, `swift test`, running under debugger.
- **[Contributing](Contributing)** — branching model, TDD workflow, commit style, PR expectations.
- **[Release Process](Release-Process)** — cut a new version: tag, DMG, GitHub Release, smoke test.
- **[Roadmap](Roadmap)** — what V0.2 brings and why each item is deferred.
- **[Troubleshooting](Troubleshooting)** — common build/runtime issues + fixes.
- **[FAQ](FAQ)** — design choices, macOS quirks, licensing notes.

## Quick links

- **Latest release:** [v0.1.0](https://github.com/ChiFungHillmanChan/macbook-resizer/releases/tag/v0.1.0)
- **Issue tracker:** [Issues](https://github.com/ChiFungHillmanChan/macbook-resizer/issues)
- **Core library tests:** `swift test` — 26 tests, no Xcode required
