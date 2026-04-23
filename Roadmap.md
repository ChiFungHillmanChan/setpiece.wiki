# Roadmap

V0.1 shipped a minimal slice (7 hardcoded layouts, hotkeys, AX permission, DMG). V0.2 + V0.3 + V0.4 bundle together as the first public release (`v0.4.0`, April 2026): customization, smooth animation, drag-to-swap, Workspaces, thumbnails, vertical seeds, multilingual UI. V0.4.1, V0.4.2, V0.4.3 are patch releases on top. V0.5.0 shipped Apple notarization, V0.5.1 continuous update detection, V0.5.2 the first-launch welcome window, V0.5.3 smoother animation + universal binary (Intel support), V0.5.4 first-launch reliability + Accessibility upgrade recovery, V0.5.5 quit-relaunch update detection + Workspaces delete button, V0.5.6 in-app update installer.

## Shipped in v0.5.6

- **In-app update installer.** The "Update available" menu item now opens a confirmation alert with three actions: **Install and Restart** (default), **Release Notes** (opens the GitHub release page in the browser, the pre-V0.5.6 behavior), and **Later** (dismiss). On Install, `UpdateInstaller` downloads the new DMG to `~/Library/Caches/Scene/`, verifies the signature with `codesign -dv` and confirms `TeamIdentifier=22K6G3HH9G`, writes a detached helper bash script to `/tmp/`, launches it via `nohup`, and quits Scene. The helper waits for Scene's PID to exit, mounts the DMG, replaces the installed bundle (taken from `Bundle.main.bundleURL` so non-`/Applications` installs are also handled) via `ditto --noqtn`, strips the destination `com.apple.quarantine` xattr, refreshes LaunchServices, unmounts, deletes the cached DMG, and `open`s the new Scene.
- **Accessibility permission survives across updates.** TCC binds the grant to the binary's Designated Requirement (`anchor apple generic and identifier "com.hillman.SceneApp" and certificate ... and certificate leaf[subject.OU] = "22K6G3HH9G"`), which is stable across any release signed with the same Developer ID. `ditto` preserves the `com.apple.macl` xattr — TCC's per-file pointer that anchors the grant to the bundle on disk. The new install launches with `AXIsProcessTrusted` already true: no re-grant, no `tccutil reset`, no toggling System Settings.
- **Rollback on install failure.** Helper backs up the old app to `/tmp/Scene.app.bak-$$` before `ditto`. If `ditto` fails, the backup is restored and the DMG is unmounted. Logs go to `/tmp/scene-update-<pid>.log` for post-mortems.
- **Bootstrap caveat.** V0.5.5 ships the old release-page-opening menu item, so the V0.5.5 → V0.5.6 hop still needs a manual install. Subsequent V0.5.6 → V0.5.7+ updates run through the in-app installer.
- **No SceneCore changes; tests still 177/177.** New file `SceneApp/SceneApp/UpdateInstaller.swift` (~150 LOC) plus a few lines in `UpdateChecker` to surface the DMG asset URL from the GitHub release `assets[]`.

## Shipped in v0.5.5

- **Quit-and-relaunch refreshes the update check** — `UpdateChecker.startPeriodicChecks()` now bypasses the 24-hour `lastCheckedAt` debounce on launch via the new `forceCheck()` helper. The previous behavior cached the check across relaunches, which silently swallowed update notifications when a new release was published inside the same 24-hour window as a prior cached check (the exact case where a user who had Scene running before the new release would never see it until tomorrow). The hourly background timer and the wake-from-sleep trigger keep the 24-hour debounce — those fire automatically without explicit user intent, and the GitHub rate-limit guard belongs there, not on user-driven relaunches.
- **Delete button in Workspaces tab toolbar** — `WorkspacesTab` now has a trash button next to "+ New" and "Duplicate", matching `LayoutsTab`. The previous `List.onDelete` swipe affordance is preserved as a secondary entry point but is barely discoverable on macOS NavigationSplitView — multiple users believed the four seeded workspaces (Coding / Meeting / Reading / Streaming) couldn't be removed.
- **No SceneCore changes; tests still 177/177** — pure SceneApp UI / lifecycle fix.

## Shipped in v0.5.4

- **Welcome window decoupled from Accessibility** — the one-time welcome no longer waits for `AXIsProcessTrusted` to return true before showing. Anyone stuck on the v0.4.x → v0.5.x cdhash mismatch (notarized signature invalidates the ad-hoc TCC grant — `AXIsProcessTrusted` keeps returning false even with the toggle ON) used to never see the welcome at all. New flow: welcome shows on first launch regardless of permission state, then `FirstLaunchWindowController.afterDismiss` chains into the AX onboarding window if permission is still missing.
- **AX recovery hint shown upfront** — `OnboardingView` no longer gates the `tccutil reset Accessibility com.hillman.SceneApp` block (with its Copy button + paste-into-Terminal instructions) behind a failed "Check again" click. Most users grant in System Settings and let the 2-second polling timer pick it up — they never click Check again, so they never discovered the rescue path. Always-visible now.
- **Returning users without AX get the prompt automatically** — `AppDelegate.applicationDidFinishLaunching` now calls `openOnboardingIfMissingAX()` when the welcome flag is already set, so users with broken TCC don't have to discover the hidden "Grant Accessibility" item in the menu bar to recover.
- **No SceneCore changes; tests still 177/177** — pure SceneApp UI / lifecycle fix.

## Shipped in v0.5.3

- **60Hz animation for native apps** — `WindowAnimator` now picks its AX-write throttle per-animation: 30Hz when any window belongs to a known Electron bundle ID (VS Code, Cursor, Chrome, Brave, Slack, Discord, Figma, Notion, Obsidian, Teams), 60Hz when all windows are native. Native-app animations get roughly twice the frame count inside the same animation window, which reads as noticeably smoother on ProMotion displays.
- **Distance-proportional duration** — the configured `durationMs` is now a reference for a ~600pt diagonal move. Short moves contract toward ~70% of base, long moves expand toward ~140%, clamped both ways. `AnimationConfig`'s own [100, 500]ms range is the final safety net.
- **Tighter write de-dup** — per-window AX write dedup tolerance dropped from 0.5pt → 0.2pt, reclaiming a few frames at the end of easeOut curves where tiny deltas were previously suppressed.
- **Universal binary (Intel support)** — `scripts/build-dmg.sh` now produces arm64 + x86_64 slices. One DMG for all Macs; no Rosetta on Apple Silicon. macOS Tahoe (26) is the last Intel-supporting macOS release, so this is a last-call window for Intel reach.
- **Deployment target** — `MACOSX_DEPLOYMENT_TARGET` restored to 14.0 (Xcode had silently bumped it to 26.4 matching the build machine's OS).
- **Xcode 26 workaround** — `build-dmg.sh` forces `SWIFT_OPTIMIZATION_LEVEL=-Onone` because Xcode 26's Release optimizer crashes in the SIL pipeline at pre-26 deployment targets. Negligible impact on a menu bar app; will be removed once Apple ships a fixed toolchain.
- **177 SceneCore unit tests unchanged** — all three smoothness tweaks live in `WindowAnimator` (the SceneApp-side bridge).

## Shipped in v0.5.2

- **First-launch welcome window** — new users see a short welcome on first launch after Accessibility is granted, with a SwiftUI-drawn menu bar mock and an "Open Settings" shortcut. Gated by `UserDefaults.hasShownFirstLaunchWelcomeV1`, set at show-time so `⌘Q` mid-welcome doesn't cause a re-show. Re-openable from **Settings → About → "Show welcome screen again"**.
- **Dynamic version string** — About tab now reads `CFBundleShortVersionString` directly from the bundle instead of a stale localized constant, so future version bumps no longer require a String Catalog edit.

## Shipped in v0.5.1

- **Continuous update detection** — `UpdateChecker` now polls GitHub every hour (still rate-limited to one network call per 24h per device) and on wake-from-sleep, so long-running Macs see new releases within an hour instead of only at next launch.

## Shipped in v0.5.0

- **Developer ID signing + Apple notarization** — Scene is now Apple-notarized. Gatekeeper accepts the install without the "cannot be verified" prompt. Homebrew cask's quarantine strip still runs but is now redundant.
- **TCC Accessibility grant survives updates** — notarization stabilizes the signing identity across rebuilds, so the TCC `cdhash` binding no longer invalidates on every new DMG. Users stay granted across V0.5.x → V0.5.y upgrades.

## Shipped in v0.4.3

- **Passive update nudge** — new `UpdateChecker` polls GitHub's `releases/latest` endpoint at most once per 24h (per-device debounce in `UserDefaults`) and shows a tinted "Update available: v%@ — click to download" item at the top of the granted menu when the remote tag is newer than `CFBundleShortVersionString`. The item opens the release page; the user still installs the DMG manually.
- **Deliberately NOT Sparkle.** Scene is ad-hoc signed, so every new build has a different `cdhash`. A silent auto-install would invalidate the Accessibility grant on every update, breaking the core feature. Keeping the DMG path intact also preserves the Homebrew tap's postflight (quarantine strip).
- **`isVersionTag(_:newerThan:)` moved into SceneCore** as a public free function (`Sources/SceneCore/Settings/VersionCompare.swift`). `UpdateChecker` keeps only I/O and state; the semver math is testable without Bundle / URLSession / Xcode.
- **+19 unit tests** covering patch / minor / major bumps, `v` prefix on either side, zero-padding equivalence (`1.2` == `1.2.0`), trailing zeros, pre-release suffix fail-safe, empty and garbage input — all malformed cases return `false` so no spurious nudge.
- **Icon re-compression** — the 9 AppIcon PNGs were reintroduced uncompressed in the working tree; re-ran `pngquant` to restore the v0.4.1 size win (~672 KB → 156 KB total).
- **Total SceneCore tests: 158 → 177.**

## Shipped in v0.4.2

- **Animation lag on ProMotion (120Hz) displays** — `WindowAnimator` now throttles AX writes to 30Hz and dedupes per-window writes within 0.5pt. A 250ms swap between two Electron-family apps (Cursor, Chrome, VS Code) no longer stalls to a second-plus of back-pressured IPC.
- **Workspace "preselected on launch"** — `activeWorkspaceID` is now session-only state. Removed from the `WorkspaceStore` disk model so a prior session's activation no longer presents a checkmark against a workspace the user did not pick. Legacy on-disk `activeWorkspaceID` keys are ignored by the default `JSONDecoder` unknown-key policy and stripped on the next write.
- **Instant workspace click** — `AppLauncher.quit` returns immediately on an empty `bundleIDs` list instead of waiting out the 5s gentle-quit grace; `WorkspaceActivator` skips the 1.5s settle when `appsToLaunch` is empty. Default seeded workspaces fire within ~50ms instead of ~6.5s.
- **Layout re-fire catches newly-opened windows** — `Coordinator.applyLayout` records the last applied layout ID and timestamp. A re-fire of the same layout within 5s defers enumeration by 200ms, giving `CGWindowListCopyWindowInfo` time to register a window opened right before the hotkey. First fire of any layout remains instant.
- **158 SceneCore unit tests** — `testSetActivePersists` renamed to `testActiveWorkspaceIsSessionOnly` with inverted assertion; otherwise no count change.

## Shipped in v0.4.1

- **DMG size 2.8MB → 1.4MB** — `-Osize` Swift flag, LZFSE DMG compression, and `pngquant` app icon pass. Styled installer window with custom background, directional arrow, pinned icon positions, hidden toolbar/sidebar.
- **Workspace activation reliability** — `WorkspaceActivator` no longer posts a false-success banner when `applyLayout` fails; `TriggerSupervisor` single-flight guard prevents concurrent manual + auto activations from racing; empty Calendar keyword no longer matches every event.
- **Re-install onboarding copy** — when a rebuild invalidates the TCC cdhash binding, the onboarding window surfaces the exact `tccutil reset Accessibility com.hillman.SceneApp` command with a one-click Copy button, replacing the less reliable "toggle OFF/ON" advice.
- **`WorkspaceStore.insert` duplicate-ID guard** — throws `.duplicateID(id:)` instead of silently overwriting.

## Shipped in v0.4.0

### V0.4 — Workspaces + layout thumbnails + vertical seeds + multilingual UI

- **Workspaces (headline)** — bundle a layout + apps to launch + apps to quit + Focus mode + auto-triggers. 4 seeds (Coding / Meeting / Reading / Streaming) bound to ⌘⌥1–4. One click activates the whole context.
- **5 trigger types** — `.manual` (hotkey / menu), `.monitorConnect(displayName)`, `.monitorDisconnect(displayName)`, `.timeOfDay(weekdayMask, hour, minute)`, `.calendarEvent(keywordContains)`. First-match-wins ordering, 30s cooldown per Workspace for auto-triggers (manual bypasses).
- **7-step activation** — previous Focus Off → quit (gentle + 5s grace + notify-on-fail; **no force-terminate**) → launch parallel → settle 1.5s → applyLayout → Focus On → setActive + banner.
- **Layout thumbnails** — every layout reference in the menu bar and Settings renders a live preview of its actual slot proportions. Reused at 24×16 (menu), 32×22 (Layouts tab), 40×26 (Workspace editor).
- **3 vertical preset seeds** — Main + Side Vertical (⌘⌃8), Halves Vertical (⌘⌃9), Thirds Vertical (⌘⌃0). Migrated into existing V0.2 installs via the `applyFutureSeeds` mechanism (its first real use).
- **Default hotkey reshuffle** — all 10 layout seeds moved from ⌘⇧1-7 to ⌘⌃1-9,0 to dodge macOS ⌘⇧3/4/5 screenshot shortcuts. User-set hotkeys are preserved on upgrade.
- **Multilingual UI** — `Localizable.xcstrings` with 133 keys. Full English + 繁體中文(港) at ship; partial 繁體中文(台) + 日本語 (fall back to en on missing keys).
- **Cross-store hotkey conflict** — Workspaces and Layouts share a single chord namespace; two-phase `setHotkeyConflictProbe` setter on both stores surfaces the conflicting resource's name on block-save.
- **41 new SceneCore unit tests** (total 157, was 116 at V0.3) — Workspace / WorkspaceTrigger / FocusModeReference Codable, WorkspaceSeeds, WorkspaceStore CRUD + conflict + seed migration, WeekdayMask OptionSet.

### V0.3 — Drag-to-swap

- **Drag any placed window** onto another to swap them. Source snaps; the displaced window animates via the V0.2 engine (250ms easeOut, respects the Animation tab toggle).
- **Interaction tab** — enable / disable drag-to-swap; tune drag-distance threshold (10–100pt).
- **Escape hatches** — hold ⌥ while dragging to free-move without swap; press Esc mid-drag to cancel and snap back to origin.
- App-side `AXObserver` bridge (`AXMoveObserverGroup`, `AXWindowLookup`, `DragSwapAnimationSink`) wires the SceneCore `DragSwapController` (pre-existing since V0.1) to real windows.
- 24 new SceneCore tests (92 → 116).

### V0.2 — Customization & smooth animation

- **11 grid templates** — `single`, `2-col`/`3-col`, `2-row`/`3-row`, `2×2`/`3×2` grid, plus 4 L-shape variants. Each editable via proportion sliders.
- **Custom layouts** — save / rename / delete; persisted as JSON in `~/Library/Application Support/Scene/layouts.json`. The 7 V0.1 presets become editable seeds with stable UUIDs.
- **Per-layout custom hotkeys** with **block-save** conflict policy (single owner per chord).
- **Smooth animation** — position+size simultaneous interpolation. User-tunable: enable toggle, duration 100-500ms, easing (Linear / Ease Out / Spring). Falls back to instant when 7+ windows are visible.
- **Settings window** — SwiftUI sidebar nav. V0.4 tab order: Workspaces / Layouts / Hotkeys / Interaction / About.
- **AX permission fix** — `forceRecheck()` via `AXIsProcessTrustedWithOptions(prompt: false)` for the running-process trust cache trap.
- 66 new SceneCore unit tests (26 → 92).

## V0.5+ — Candidates

### High priority

- **Per-display independent layouts** — apply different presets to each monitor simultaneously. The current `ScreenResolver.activeScreen()` would extend to `allScreens()`, and `Coordinator.applyLayout` would iterate each screen's pipeline independently. Likely a new "Displays" tab or a per-screen column in Layouts.
- **Launch at Login** — currently no UI; users can add to Login Items manually. A toggle in the About or Workspaces tab would close the loop.

### Medium priority

- **Pattern learning** — observe manual window arrangements (user-driven `setFrame` over time) and surface suggestions: "I notice you usually split 70/30 Cursor + Chrome in the afternoon — save as a preset?" Local-first; optional LLM pass with BYOK API key.
- **AI / natural-language layout input** — new hotkey (proposed ⌘⇧Space) opens a small input. User types "cursor left, chrome right" or the Cantonese equivalent; LLM parses → layout JSON → applied via `Coordinator.applyLayout`.
- **Per-app rules** — "always put Slack in slot 4 regardless of which preset fired".
- **Aggressive quit toggle** — opt-in, per-Workspace flag to `forceTerminate` unclosed apps after the 5s grace window. Off by default to preserve V0.4's "never destroy unsaved work" policy.
- **In-app language switcher** — V0.4 uses system locale only. Letting users pick a language without changing macOS locale would be a small but useful addition.

### Lower priority / stretch

- **Free-form canvas-drag layout editor** — the EpycZones approach. V0.2 picked constrained "grid template + sliders" because it produces cleaner animation paths and a smaller Settings UI surface. Canvas drag could ship alongside without replacing it.
- **Stage Manager awareness** — detect and respect Stage Manager groups.
- **Additional Workspace triggers** — location / network SSID / audio device / Bluetooth. Each adds a permission prompt and a watcher, so they're gated on demand.
- **Homebrew Cask** submission (depends on notarization).
- **Cross-Mac iCloud sync** of Workspaces + Layouts.
- **Workspace marketplace** / community sharing.
- **Touch Bar / external display widgets** for quick Workspace activation.

## Non-goals

- Mac App Store distribution. Requires App Sandbox, which forbids controlling other apps' windows. Same reason Rectangle, Magnet, EpycZones, etc. distribute outside the Store.
- iOS / iPadOS port. No window management APIs apply.
- Cross-platform port. The entire codebase relies on macOS-specific APIs.
- Full automation / Shortcuts replacement. Workspaces have a focused trigger set (5 types). Richer automation belongs in Shortcuts.app.
