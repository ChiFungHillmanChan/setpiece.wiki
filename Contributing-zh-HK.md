# 貢獻（Contributing）

> English version: [Contributing](Contributing)

## Branch 策略

- `main` 永遠係綠燈：`swift test` pass、`xcodebuild` succeed。
- Feature 喺 `feat/<short-name>` branch 做。
- Bug fix 用 `fix/<issue-number>-<short-name>`。
- Docs 用 `docs/<short-name>`。
- 開 PR 對住 `main`。細改動 squash-and-merge，大 feature 可以 merge-commit。

## Test-driven development

每個 feature 同 bug fix 都跟 TDD：

1. 先寫 failing test。
2. 跑 `swift test`（或 filter）確認 fail 嘅原因啱。
3. 寫最少 code 令佢 pass。
4. 有需要就 refactor。
5. Commit。

Code 唔 unit-test 到嘅部分（AX API、Carbon hotkey、`NSWindow` lifecycle、EventKit trigger watcher、`NSWorkspace` app 啟動、Shortcuts URL scheme），手動跟 `docs/TESTING.md`（V0.1 / V0.2 / V0.3 / V0.4 smoke section）核對，PR 入面寫低你睇到咩。V0.4 test suite 有 157 個純 logic test——加新 SceneCore type 就要加 test。V0.4 cycle 大量用 TDD：Workspace / WorkspaceStore / WorkspaceTrigger 全部係先寫 Codable round-trip test，pass 咗再 move on。

## Commit style

用 [Conventional Commits](https://www.conventionalcommits.org/)：

- `feat(core): <what>` — `SceneCore` 新行為
- `feat(app): <what>` — `SceneApp` 新行為
- `fix(core|app): <what>` — bug fix
- `chore: <what>` — tooling、scaffolding、build 改動
- `docs: <what>` — README、wiki、install docs
- `test: <what>` — 純新 test（冇 production code 改動）

Commit message 要解釋**點解**，唔係**做咗咩**——diff 已經話你知做咗咩。

**Co-Authored-By trailer**：V0.4 cycle 大部分 implementation 用 Claude Code 做。AI 實際有貢獻嘅 commit，最底加：

```
Co-Authored-By: Claude <noreply@anthropic.com>
```

有做過先加，唔好當 blanket policy 噉每個 commit 都加。用 HEREDOC pass message，確保 trailer 冇散：

```bash
git commit -m "$(cat <<'EOF'
feat(core): LayoutEngine.apply retries Electron windows

Cursor / VS Code / Slack 第一次 setFrame 後 settle 喺 ±3–5 px
off target。做一次 retry 加 compensating offset 令窗口落返
tolerance 內。實戰一次夠；多咗會 oscillate 唔收斂。

Co-Authored-By: Claude <noreply@anthropic.com>
EOF
)"
```

## PR checklist

開 PR 之前：

- [ ] `swift test` local pass。
- [ ] `SceneApp` scheme `xcodebuild` 成功。
- [ ] 改動影響 runtime 行為嘅話，跑過 [Troubleshooting-zh-HK](Troubleshooting-zh-HK) 同 `docs/TESTING.md` 嘅相關項。
- [ ] 冇加新 external dep 落 `Package.swift`（除非有 discuss 過）。
- [ ] 冇 `docs/superpowers/`、`.claude/`、`CLAUDE.md`、其他 AI-session artifact 混入（應該繼續 gitignored）。
- [ ] `README.md` + wiki page 已更新（如果 user-visible 行為改咗）。

## 邊樣放邊度

加新 code 嗰陣，跟呢個分層：

- **純 logic，冇 system call？** → `Sources/SceneCore/Layout/` 或 `Sources/SceneCore/Interaction/` 或 `Sources/SceneCore/Workspace/`。寫 unit test。
- **包 AX / CoreGraphics / Carbon API？** → `Sources/SceneCore/AX/` 或 `Sources/SceneCore/Interaction/`。只 compile-check（AX API 唔 mock 得乾淨）。
- **Touch `NSWindow`、`NSEvent`、`MenuBarExtra`、`AppDelegate`、`NSWorkspace`、EventKit、Shortcuts URL scheme？** → `SceneApp/SceneApp/`。Smoke test verify。
- **Touch user-visible copy / onboarding？** → 落 key 入 `SceneApp/SceneApp/Resources/Localizable.xcstrings`（V0.4 已經全轉 String Catalog）。SwiftUI 用 `LocalizedStringKey`（`Text("settings.tab.workspaces")`）。最少要寫 en + zh-HK；zh-TW + ja 冇嘅話 fall back en。

跨 `SceneCore` / `SceneApp` 邊界嘅改動，分兩個 commit——第一個只改 `SceneCore`，第二個先 wire up `SceneApp`。

## Concurrency 規則

Swift 6 strict concurrency 開住。常見 pattern：

- 涉及 UI 嘅 type（`Coordinator`、`DragSwapController`、`OnboardingWindowController`）係 `@MainActor`。
- 宣告 `@Published` 或 `ObservableObject` 但冇 import SwiftUI 嘅檔，要 explicit `import Combine`。
- 喺非 main-actor closure 入面延後嘅工作（例如 `UNUserNotificationCenter.getNotificationSettings`），update `NSStatusItem` 之前要 hop `DispatchQueue.main.async`。
- `NSEvent` global monitor、Carbon event handler、Timer 入面用 `Task { @MainActor in … }`。

## 冇 external dependency

`Package.swift` 嘅 dependency 保持空。現時 tech stack（Foundation、AppKit、SwiftUI、Carbon、ApplicationServices、UserNotifications、EventKit、os.Logger）已經夠由 V0.1 行到 V0.4。加 dep 要有具體 rationale + reviewer sign-off。

## Code style

- Swift 5.9、4-space indent、120-col soft limit。
- `public` 只係真係要 re-export 嘅 API；預設用 `internal`。
- 唔好用 comment 解釋**做咗咩**——靠清晰嘅 name。Comment 只留俾**點解**（非顯然嘅 invariant、workaround 特定 macOS 行為）。
- Error type 住喺 throw 佢嘅 module。Case 細同具體。
