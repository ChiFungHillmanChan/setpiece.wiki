# Troubleshooting（除錯）

> 🌐 English version: [Troubleshooting](Troubleshooting)

## Build 時問題

### `swift test` 爆「cannot find 'Slot' in scope」

你跑緊舊 tests-first TDD checkpoint。確保 `Sources/SceneCore/Layout/` 有齊晒 file：

```bash
ls Sources/SceneCore/Layout/
# 應該有：Slot.swift, Layout.swift, LayoutEngine.swift, Plan.swift, Geometry.swift
```

唔齊代表你 lost commit。`git log --oneline` 核對再 rebase 返 `main`。

### `xcodebuild` 爆 `errSecInternalComponent`

macOS keychain access 唔到 signing identity。Workaround：

```bash
xcodebuild … CODE_SIGNING_REQUIRED=NO build
```

`scripts/build-dmg.sh` 已經設好，唔使加。

### 加咗 `CODE_SIGNING_REQUIRED=NO` 都仲爆 `errSecInternalComponent`

Unlock login keychain：

```bash
security unlock-keychain ~/Library/Keychains/login.keychain-db
```

再試。

### Xcode 話「ObservableObject requires Combine」/ 揾唔到 `@Published`

一個 Swift file 宣告 `@Published` / `ObservableObject` 但冇 import SwiftUI。頂部加 `import Combine`。目前 需要嘅檔：`SceneApp/SceneApp/AppDelegate.swift`、`SceneApp/SceneApp/Coordinator.swift`。

### Merge 後 `project.pbxproj` conflict

Project 用 Xcode 16+ Synchronized Groups (`PBXFileSystemSynchronizedRootGroup`)。`SceneApp/SceneApp/` 下面嘅 Swift 檔自動加入 target——加新 `.swift` 檔唔使動 `project.pbxproj`。如果照撞 conflict，Xcode 入面 ⌘B rebuild 一次令佢 regenerate synchronized group。

## Runtime 問題

### Menu bar icon 冇出

- 睇 System Settings → Control Center——menu bar 太多 item 會俾 clock 擋咗。試下 Bartender 或者藏其他 icon。
- 確認你 launch 咗 build 出嚟嘅 app，唔係 mount 緊嘅 DMG。喺 DMG launch 嘅話 macOS 可能 sandbox 咗佢。
- Force-quit：`pkill -x SceneApp` 再 relaunch。

### 第一次 launch crash / 冇反應

睇 Xcode Console（Debug Area）嘅 stack trace。常見原因：

- AX API 喺授權前 call 咗。Scene 應該 gracefully 彈 onboarding window，唔係 crash——fail 嘅話開 issue 貼 trace。
- `CGWindowListCopyWindowInfo` 返 `nil`（極罕見）。當 `EnumerationError.cgWindowListFailed` 處理。

### Hotkey 唔 work

macOS 偶爾喺 rebuild 或 system update 之後 revoke AX permission。Check：

1. **System Settings → Privacy & Security → Accessibility** — Scene 仲 toggle 住？
2. Scene menu bar dropdown — 係 7 個 preset 定「Grant Accessibility Access…」？

Revoke 咗嘅話，Scene 應該 2 秒內（polling timer）detect 到，切去 onboarding state。Settings 重 grant 就 rehydrate。

### 「SceneApp can't be opened because the developer cannot be verified」

第一次 launch 預期——DMG ad-hoc signed，冇 notarize。做其中一樣：

- Right-click `Scene.app` → **Open** 一次（macOS 記住 exception）。
- 或：`xattr -cr /Applications/Scene.app` strip quarantine flag。

### System Settings 唔 resize 正確

Apple System Settings.app 有 hard minimum 尺寸。AX `setSize` 低過 minimum 會 silent ignore。Scene 照 set position；size 縮唔細。

**唔係 bug。** 若成常問，user-facing copy 講明。Finder Get Info、Calculator、舊 Preferences 類 app 都一樣。

### Electron 窗口 alignment 偏差大

Cursor / VS Code / Slack 等預期 ±5px 內。偏差大：

- Check app 版本。舊 Electron build AX compliance 差。
- Console.app 睇 Scene log（`subsystem:com.scene.core category:layout-engine`）——揾 `setFrame failed`。
- Tolerance retry 行一次。多次 retry 會 oscillate——我哋特登唔做。

## Permission 問題

### Accessibility toggle 自己熄咗

macOS 見 bundle hash 變（Xcode rebuild、DMG 重裝等）就會咁。開發時統一 Xcode run 路徑穩定。User 重裝 DMG 會要重新授權。

### 授咗但 Scene 仍話冇 permission

`AXIsProcessTrusted()` cache 結果。Kill + relaunch：

```bash
pkill -x SceneApp
open /Applications/Scene.app
```

或等 2 秒 polling timer 重 check。

## Packaging 問題

### `build-dmg.sh` 出 arm64-only

Check script 有傳 `ARCHS="arm64 x86_64"` + `ONLY_ACTIVE_ARCH=NO`。然後 verify：

```bash
file dist/dmg-contents/Scene.app/Contents/MacOS/SceneApp
# 應該講：Mach-O universal binary with 2 architectures
```

### `hdiutil create` 話 volume name 太長

`hdiutil` volume name cap 27 char。用 `Scene <version>`（例：`Scene 0.2.0`）——夠短。
