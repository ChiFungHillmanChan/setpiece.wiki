# Development Setup

## Prerequisites

- macOS 14 (Sonoma) or later
- Xcode 16+ (free on the Mac App Store) — installs the Swift 5.9 toolchain and Command Line Tools
- Git 2.30+
- Optional: `gh` CLI for creating releases

No Apple Developer account needed. Ad-hoc signing works for local builds and the distributable DMG.

## Clone and build

```bash
git clone https://github.com/ChiFungHillmanChan/macbook-resizer.git
cd macbook-resizer
```

### Run the core test suite (no Xcode required)

```bash
swift test
```

You should see `Executed 92 tests, with 0 failures`. V0.1's 26 cover `Slot`, `Layout`, `LayoutEngine.plan/apply`, `Geometry.rectsApproxEqual`, `nearestSlot`, `Plan`, `WindowRef` via `MockWindow`, and `AXPermission` smoke checks. V0.2 adds 66 more for `LayoutTemplate` (slot math + sanitization), `CustomLayout`/`PresetSeeds`/`LayoutStore` (Codable + persistence + seed semantics + block-save hotkey conflicts), `HotkeyBinding` (Carbon bridge + display string), `AnimationConfig`/`SettingsStore` (defaults + clamping + observation), `FrameInterpolator` (curves + endpoint exactness), and `AnimationRunner` (mock-clock interruption / cancellation / rapid retrigger).

### Open the app in Xcode

```bash
open SceneApp/SceneApp.xcodeproj
```

Select the `SceneApp` scheme and press ⌘R. The app runs as a menu bar extra (no Dock icon).

### Command-line app build

```bash
xcodebuild -project SceneApp/SceneApp.xcodeproj \
           -scheme SceneApp \
           -configuration Debug \
           CODE_SIGNING_REQUIRED=NO \
           build
```

`CODE_SIGNING_REQUIRED=NO` dodges a local keychain quirk that sometimes throws `errSecInternalComponent`. Does not affect behavior.

### Build a distributable DMG

```bash
./scripts/build-dmg.sh                    # dist/Scene-0.1.0.dmg
./scripts/build-dmg.sh 0.2.0              # dist/Scene-0.2.0.dmg
```

Produces a universal (arm64 + x86_64), ad-hoc signed app packaged with an `/Applications` drop shortcut. See [Release Process](Release-Process) for the full version-bump workflow.

## Accessibility permission during development

Scene needs Accessibility access to move other apps' windows. macOS ties that permission to the app's **code signature and path**:

- When you run under Xcode, the app is rebuilt into `~/Library/Developer/Xcode/DerivedData/...` each time. macOS sees this as the same identity between runs, so you grant permission once and it persists.
- When you switch between Debug / Release builds, macOS may treat them as different apps and re-prompt.
- If Scene stops seeing permission after a rebuild, open **System Settings → Privacy & Security → Accessibility**, remove all SceneApp entries, grant fresh.

## Repository layout

```
Package.swift                 SceneCore library manifest
Sources/SceneCore/            pure library (V0.2: ~21 Swift files across AX/Animation/Display/Interaction/Layout/Settings)
Tests/SceneCoreTests/         XCTest, 92 cases
SceneApp/SceneApp.xcodeproj   Xcode project
SceneApp/SceneApp/            app-shell code (V0.2: ~17 Swift files incl. Settings/, Stores/, Animation/)
scripts/build-dmg.sh          DMG packager
docs/                         INSTALL.md, TESTING.md
.gitignore                    covers build/, dist/, xcuserdata, AI tool files
```

`.gitignore` excludes local AI-session files (`CLAUDE.md`, `.claude/`, etc.) so they never leak into commits.

## Common dev commands

| Task | Command |
|---|---|
| Run core tests | `swift test` |
| Run one test | `swift test --filter LayoutEnginePlanTests` |
| Compile without running | `swift build` |
| Xcode debug build | `xcodebuild … CODE_SIGNING_REQUIRED=NO build` |
| Universal DMG | `./scripts/build-dmg.sh <version>` |
| Clean everything | `rm -rf .build build dist SceneApp/build` |
