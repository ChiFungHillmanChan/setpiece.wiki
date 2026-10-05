# Troubleshooting（除錯）

> English version: [Troubleshooting](Troubleshooting)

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

### 第二部 mon 下面有條窿（v0.7.4+）

正常，唔係 bug。Setpiece 而家喺*每一部* mon 都留返 Dock 嘅厚度，令 layout 嘅目標位置唔再取決於 Dock 當下喺邊部 mon — 唔係嘅話，將 Dock 喺兩部 mon 之間移嚟移去，再撳同一個 layout 就會令全部 window 郁位。

想攞返嗰條位嘅話，去 **System Settings → Desktop & Dock → Automatically hide and show the Dock** 開自動收埋。開咗之後 macOS 喺所有 mon 都唔會留位，layout 會去到螢幕邊，而「再撳都唔會郁」嘅保證照樣有效。

淨係得一部 mon 嘅話完全冇影響 — 留返嘅位同 `visibleFrame` 一模一樣。


### 設定一開就凍結，跟住「意外結束」（macOS 27 上嘅 v0.8.0）

**v0.8.1** 已修正。喺 macOS 27 用 v0.8.0，一開設定個窗就凍結（乜都撳唔到），幾秒後個 app 就閃退，次次都係咁。喺 menu bar 更新就得：**Update available** 喺 menu bar 面板度，唔喺設定入面，所以就算設定一開就死都照樣用到。Crash report 會見到 `NSGenericException`，內容係 *"more Update Constraints in Window passes than there are views in the window"*。原因同修正見 [Roadmap → v0.8.1 已出](Roadmap-zh-HK)。

### Menu bar icon 冇出

- 睇 System Settings → Control Center——menu bar 太多 item 會俾 clock 擋咗。試下 Bartender 或者藏其他 icon。
- 確認你 launch 咗 build 出嚟嘅 app，唔係 mount 緊嘅 DMG。喺 DMG launch 嘅話 macOS 可能 sandbox 咗佢。
- Force-quit：`pkill -x SceneApp` 再 relaunch。

### 第一次 launch crash / 冇反應

睇 Xcode Console（Debug Area）嘅 stack trace。常見原因：

- AX API 喺授權前 call 咗。Setpiece 應該 gracefully 彈 onboarding window，唔係 crash——fail 嘅話開 issue 貼 trace。
- `CGWindowListCopyWindowInfo` 返 `nil`（極罕見）。當 `EnumerationError.cgWindowListFailed` 處理。

### Update / rebuild 後 hotkey 突然唔 work

V0.4 之後最常見原因係 **TCC cdhash trap**：ad-hoc signed app，Accessibility 授權綁住 binary 嘅 code-directory hash，每次 rebuild 出新 cdhash，授權即時 invalidate，但 System Settings 嘅 toggle **仲睇落 ON**。Setpiece 嘅 2 秒 AX poll 即時 trip，hotkey unregister。

兩個 fix：

1. **System Settings → Privacy & Security → Accessibility** 入面將 Setpiece entry OFF 完再 ON。重新綁授權落當前 cdhash。
2. **Reset TCC**：`tccutil reset Accessibility com.hillman.SceneApp` — force 下次 AX call 重新 prompt。

Fix 完之後 2 秒 poll 會自動 pick up 授權，hotkey 返返。

其他可能（兩個 TCC fix 都試咗都唔 work）：

- **授權授咗錯 path**：macOS 每個 bundle path 獨立追蹤。跑 `ps -ax | grep SceneApp`——如果個 path 同 System Settings 入面 `/Applications/Scene.app` entry 唔同，要為當前 path 重授。
- **Setpiece menu bar dropdown 顯示「Grant Accessibility Access…」** 而唔係 layout preset——app detect 到冇 permission。Settings 重 grant，2 秒 rehydrate。

### 「SceneApp can't be opened because the developer cannot be verified」

第一次 launch 預期——DMG ad-hoc signed，冇 notarize。做其中一樣：

- Right-click `Scene.app` → **Open** 一次（macOS 記住 exception）。
- 或：`xattr -cr /Applications/Scene.app` strip quarantine flag。

### System Settings 唔 resize 正確

Apple System Settings.app 有 hard minimum 尺寸。AX `setSize` 低過 minimum 會 silent ignore。Setpiece 照 set position；size 縮唔細。

**唔係 bug。** 若成常問，user-facing copy 講明。Finder Get Info、Calculator、舊 Preferences 類 app 都一樣。

**V0.7.3 連帶影響。** Sticky 再 apply 係靠比較 window frame 同 slot rect（10 pt 內）嚟認出已入位嘅 window。縮唔到 slot 尺寸嘅 window 永遠 match 唔到，所以再撳 layout 佢仲會被重新排位，而其他正常嘅 window 就唔會動。預期行為，同一個成因。

### Electron 窗口 alignment 偏差大

Cursor / VS Code / Slack 等預期 ±5px 內。偏差大：

- Check app 版本。舊 Electron build AX compliance 差。
- Console.app 睇 Setpiece log（`subsystem:com.scene.core category:layout-engine`）——揾 `setFrame failed`。
- Tolerance retry 行一次。多次 retry 會 oscillate——我哋特登唔做。

## Permission 問題

### Accessibility toggle 自己熄咗（TCC cdhash trap）

Ad-hoc signed app 喺 macOS TCC database 入面嘅標準行為：Accessibility 授權綁住 binary 嘅 **code-directory hash（cdhash）**，每次 rebuild 出新 cdhash。System Settings → Privacy & Security → Accessibility 嘅 entry 仲 ON，但行緊嗰個 binary 嘅 cdhash 同當初授權嗰個 cdhash 唔再 match——所以 `AXIsProcessTrusted()` return `false`。

兩條出路：

- **System Settings 入面 OFF 完再 ON**（最快——2 秒搞掂）。
- **Reset TCC**：`tccutil reset Accessibility com.hillman.SceneApp`，relaunch Setpiece 接受 prompt。

開發時：盡量由同一個 path run（Xcode DerivedData，或者裝咗 DMG 之後嘅 `/Applications/Scene.app`）保 cdhash 穩定。Debug / Release switch、commit 後 rebuild 都會再 trigger 呢個 trap。

**永久解決方案要 Apple Developer ID signing**（V0.5 deferred）——真簽證有跨 rebuild 都唔變嘅 identity；ad-hoc 冇。

### 授咗但 Setpiece 仍話冇 permission

呢個係出名嘅 AX trust trap——app 行緊嗰陣俾人授 permission，`AXIsProcessTrusted()` 個 process 成個 lifetime 都會見到 stale `false`，雖然 Apple doc 寫話佢冇 cache。

**V0.2+ 自動處理咗** — 2 秒 poll loop 同 onboarding 嘅「Check again」掣都用 `AXIsProcessTrustedWithOptions(prompt: false)`（internal 叫 `forceRecheck()`）。喺 System Settings toggle on 之後 2 秒內就應該 detect 到。

撳「Check again」都仲係 detect 唔到（罕見——通常係 macOS 自己冇 refresh trust DB，或者上面講嘅 cdhash trap），onboarding view 會顯示 `tccutil reset Accessibility com.hillman.SceneApp` 救援指令（連埋一撳就複製嘅 **Copy** 掣）同「Quit Setpiece」掣。V0.5.4 之後呢個救援 block 一開 onboarding 窗口就見到，唔使先撳「Check again」。Quit 之後重開一定 work，因為 process 重啟會由零重讀 trust state。

Diagnose：

```bash
# 確認跑緊嘅 process bundle path 同 System Settings 入面授咗權嘅 entry 一致
ps -ax | grep SceneApp
# 如果 path 唔同（例如 /tmp/SceneBuild/... vs /Applications/SceneApp.app），
# 你要為新 path 重新授權——System Settings 每個 path 獨立追蹤。
```

V0.1（未 fix 嗰陣）冇 in-app workaround，只可以 kill + relaunch：

```bash
pkill -x SceneApp
open /Applications/Scene.app
```

## Packaging 問題

### `build-dmg.sh` 出 universal binary（V0.5.3+）

由 V0.5.3 開始，`build-dmg.sh` 預設出 universal binary（`ARCHS="arm64 x86_64"`），Intel Mac 用同一個 DMG 就裝到。Verify：

```bash
lipo -info dist/Scene-<version>.dmg-contents/Scene.app/Contents/MacOS/SceneApp
# Architectures in the fat file: ... x86_64 arm64
```

如果要純 arm64 build（DMG 細啲），將 `scripts/build-dmg.sh` 入面嘅 `ARCHS="arm64 x86_64"` 改返 `ARCHS="arm64"`。

### `SWIFT_OPTIMIZATION_LEVEL=-Onone`（V0.5.3+，Xcode 26 workaround）

Xcode 26.x 嘅 Swift Release optimizer（`-O` / `-Osize`）喺 deployment target 係 pre-macOS-26 嘅版本（包括我哋最低嘅 14.0）時會喺 SIL pipeline crash（internal compiler error）。`build-dmg.sh` 強制 `SWIFT_OPTIMIZATION_LEVEL=-Onone` 避開。Setpiece 主要係 I/O-bound（AX / AppKit），binary size 同 runtime 成本影響可以忽略。Apple 修復 Swift toolchain 之後就可以移除。

### `hdiutil create` 話 volume name 太長

`hdiutil` volume name cap 27 char。用 `Setpiece <version>`（例：`Setpiece 0.4.0`）——夠短。
