# Troubleshooting

## Build-time issues

### `swift test` fails with "cannot find 'Slot' in scope"

You're running an old tests-first TDD checkpoint. Make sure all files in `Sources/SceneCore/Layout/` are present:

```bash
ls Sources/SceneCore/Layout/
# Should contain: Slot.swift, Layout.swift, LayoutEngine.swift, Plan.swift, Geometry.swift
```

If missing, you've likely lost a commit. `git log --oneline` and rebase to `main`.

### `xcodebuild` fails with `errSecInternalComponent`

macOS keychain can't access a signing identity. Work around by disabling signing for the local build:

```bash
xcodebuild … CODE_SIGNING_REQUIRED=NO build
```

Not needed for `scripts/build-dmg.sh` (already sets it).

### `errSecInternalComponent` even with `CODE_SIGNING_REQUIRED=NO`

Unlock your login keychain:

```bash
security unlock-keychain ~/Library/Keychains/login.keychain-db
```

Then retry.

### Xcode says "ObservableObject requires Combine" or "cannot find '@Published'"

A Swift source file declares `@Published` / `ObservableObject` without also importing SwiftUI. Add `import Combine` at the top. Files currently requiring this: `SceneApp/SceneApp/AppDelegate.swift`, `SceneApp/SceneApp/Coordinator.swift`.

### `project.pbxproj` conflict after merging

The project uses Xcode 16+ Synchronized Groups (`PBXFileSystemSynchronizedRootGroup`). Swift files under `SceneApp/SceneApp/` auto-add to the target — you shouldn't need to touch `project.pbxproj` when adding a new `.swift` file. If you hit a conflict anyway, rebuild in Xcode (⌘B) once — it'll regenerate the synchronized group.

## Runtime issues

### Menu bar icon doesn't appear

- Check System Settings → Control Center — if "Menu Bar Only" section has too many items, some get hidden behind the clock. Try Bartender or drop an item.
- Confirm you launched the built app, not from the mounted DMG. If you ran it from the DMG, macOS may have sandboxed it differently.
- Force-quit with `pkill -x SceneApp` and relaunch.

### First launch crashes / nothing happens

Check Xcode Console (Debug Area) for stack trace. Common causes:

- Accessibility API called before the app got permission. Scene should gracefully open the onboarding window, not crash — file an issue with the stack trace.
- `CGWindowListCopyWindowInfo` returned `nil` (extremely rare). Treated as `EnumerationError.cgWindowListFailed`.

### Hotkeys stop working

macOS sometimes revokes Accessibility permission after a rebuild or a system update. Check:

1. **System Settings → Privacy & Security → Accessibility** — is Scene still toggled on?
2. Scene's menu bar dropdown — does it show 7 presets or "Grant Accessibility Access…"?

If revoked, Scene should detect within 2 s (polling timer) and switch to the onboarding state. Re-grant in Settings and it rehydrates.

### "SceneApp can't be opened because the developer cannot be verified"

Expected on first launch — the DMG is ad-hoc signed, not notarized. Either:

- Right-click `Scene.app` → **Open** once (macOS remembers the exception).
- Or: `xattr -cr /Applications/Scene.app` to strip the quarantine flag.

### System Settings doesn't resize properly

Apple's System Settings.app has a hard minimum window size. AX `setSize` calls below that minimum are silently ignored. Scene still sets the position correctly; the window just doesn't shrink.

**Not a bug.** Document in the user-facing copy if this becomes a common support question. The same limitation affects Finder Get Info windows, Calculator, and some older Preferences-style apps.

### Electron windows come out off-alignment

Cursor / VS Code / Slack etc. are expected to settle within ±5 px. If you see larger drift:

- Confirm the app version. Older Electron builds had worse AX compliance.
- Check Scene logs in Console.app (`subsystem:com.scene.core category:layout-engine`) — look for `setFrame failed` lines.
- The tolerance retry fires once. Multiple retries tend to oscillate — we intentionally don't do more.

## Permission-related

### Accessibility toggle keeps turning itself off

This happens when macOS sees the app's bundle hash change (rebuild under Xcode, DMG reinstall, etc.). For development, always run via Xcode so the path stays stable. For users, reinstalling from DMG will require re-granting.

### Granted permission but Scene still says it's denied

This is the classic AX trust trap — `AXIsProcessTrusted()` can return a stale `false` for the lifetime of the process when permission is granted while the app is running, even though Apple documents it as non-caching.

**V0.2 (>= 0.2.0) handles this automatically** by using `AXIsProcessTrustedWithOptions(prompt: false)` (called `forceRecheck()` internally) for the 2-second poll loop and the onboarding "Check again" button. The grant should be detected within 2 seconds of toggling on in System Settings.

If V0.2 still fails to detect after multiple "Check again" clicks (rare — usually means macOS itself didn't refresh the trust DB), the onboarding view shows a "Quit Scene" button after the second failed attempt. Quitting and relaunching always works because the process restart re-reads the trust state from scratch.

For diagnosis:

```bash
# Confirm the running process bundle path matches the granted entry in System Settings
ps -ax | grep SceneApp
# If the path is different (e.g., /tmp/SceneBuild/... vs /Applications/SceneApp.app),
# you need to grant permission for the new path — System Settings tracks each path separately.
```

For V0.1 (pre-fix), there's no in-app workaround other than killing and relaunching:

```bash
pkill -x SceneApp
open /Applications/Scene.app
```

## Packaging

### `build-dmg.sh` produces arm64-only

Check the script passes `ARCHS="arm64 x86_64"` and `ONLY_ACTIVE_ARCH=NO`. Then verify:

```bash
file dist/dmg-contents/Scene.app/Contents/MacOS/SceneApp
# Should say: Mach-O universal binary with 2 architectures
```

### `hdiutil create` says the volume name is too long

`hdiutil` volume names cap at 27 characters. Use `Scene <version>` (e.g., `Scene 0.2.0`) — stays under.
