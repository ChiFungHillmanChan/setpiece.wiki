# 開發環境（Development Setup）

> English version: [Development-Setup](Development-Setup)

## 準備

- macOS 14 (Sonoma) 或以上
- Xcode 16+（Mac App Store 免費）——自帶 Swift 5.9 toolchain 同 Command Line Tools
- Git 2.30+
- 可選：`gh` CLI 用嚟出 release

**唔需要** Apple Developer account。Ad-hoc signing 足夠做 local build 同分發 DMG。

## Clone 同 build

```bash
git clone https://github.com/ChiFungHillmanChan/macbook-resizer.git
cd macbook-resizer
```

### 跑 core test suite（唔使 Xcode）

```bash
swift test
```

應該見到 `Executed 92 tests, with 0 failures`。V0.1 嗰 26 個 cover `Slot`、`Layout`、`LayoutEngine.plan/apply`、`Geometry.rectsApproxEqual`、`nearestSlot`、`Plan`、`WindowRef`（透過 `MockWindow`）、`AXPermission` smoke check。V0.2 加多 66 個：`LayoutTemplate`（slot math + sanitize）、`CustomLayout`/`PresetSeeds`/`LayoutStore`（Codable + persistence + seed semantics + block-save hotkey conflict）、`HotkeyBinding`（Carbon bridge + display string）、`AnimationConfig`/`SettingsStore`（default + clamp + observation）、`FrameInterpolator`（curve + endpoint 精確）、`AnimationRunner`（mock-clock interrupt / cancel / rapid retrigger）。

### 用 Xcode 開 app

```bash
open SceneApp/SceneApp.xcodeproj
```

揀 `SceneApp` scheme，⌘R。App 以 menu bar extra 身份行（冇 Dock icon）。

### Command-line build

```bash
xcodebuild -project SceneApp/SceneApp.xcodeproj \
           -scheme SceneApp \
           -configuration Debug \
           CODE_SIGNING_REQUIRED=NO \
           build
```

`CODE_SIGNING_REQUIRED=NO` 避開 local keychain 偶爾出 `errSecInternalComponent`。唔影響行為。

### Build 分發 DMG

```bash
./scripts/build-dmg.sh                    # dist/Scene-0.1.0.dmg
./scripts/build-dmg.sh 0.2.0              # dist/Scene-0.2.0.dmg
```

出 universal（arm64 + x86_64）、ad-hoc signed app，打包埋 `/Applications` drop shortcut。完整版本升級 workflow 見 [Release-Process-zh-HK](Release-Process-zh-HK)。

## 開發期間嘅 Accessibility permission

Scene 要 AX access 先郁到其他 app 嘅窗口。macOS 將呢個權限綁住 app 嘅 **code signature 同路徑**：

- 喺 Xcode 下跑嗰陣，app 每次 rebuild 都入 `~/Library/Developer/Xcode/DerivedData/...`。macOS 將佢哋當同一身份處理，所以授權一次就 persist。
- Debug / Release build 之間 switch 嗰陣，macOS 可能當佢哋係唔同 app，要再授權。
- rebuild 後 Scene 突然唔識 permission，開 **System Settings → Privacy & Security → Accessibility**，將所有 SceneApp entry 移除，再重新授權。

## Repo 結構

```
Package.swift                 SceneCore library manifest
Sources/SceneCore/            純 library（V0.2 大概 21 個 Swift 檔，分 AX/Animation/Display/Interaction/Layout/Settings）
Tests/SceneCoreTests/         XCTest，92 個 case
SceneApp/SceneApp.xcodeproj   Xcode project
SceneApp/SceneApp/            app-shell code（V0.2 大概 17 個 Swift 檔，包括 Settings/、Stores/、Animation/）
scripts/build-dmg.sh          DMG packager
docs/                         INSTALL.md、TESTING.md
.gitignore                    ignore 晒 build/、dist/、xcuserdata、AI tool 檔
```

`.gitignore` 排除 local AI-session 檔（`CLAUDE.md`、`.claude/` 等），唔會 commit 入 repo。

## 常用 dev command

| 任務 | Command |
|---|---|
| 跑 core test | `swift test` |
| 跑一個 test | `swift test --filter LayoutEnginePlanTests` |
| 淨 compile 唔 run | `swift build` |
| Xcode debug build | `xcodebuild … CODE_SIGNING_REQUIRED=NO build` |
| Universal DMG | `./scripts/build-dmg.sh <version>` |
| 清洗全部 | `rm -rf .build build dist SceneApp/build` |
