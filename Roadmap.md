# Roadmap

V0.1 shipped a minimal slice (7 hardcoded layouts, hotkeys, AX permission, DMG). V0.2 + V0.3 + V0.4 bundle together as the first public release (`v0.4.0`, April 2026): customization, smooth animation, drag-to-swap, Workspaces, thumbnails, vertical seeds, multilingual UI. V0.4.1, V0.4.2, V0.4.3 are patch releases on top. V0.5.0 shipped Apple notarization, V0.5.1 continuous update detection, V0.5.2 the first-launch welcome window, V0.5.3 smoother animation + universal binary (Intel support), V0.5.4 first-launch reliability + Accessibility upgrade recovery, V0.5.5 quit-relaunch update detection + Workspaces delete button, V0.5.6 in-app update installer, V0.5.7 user-authored custom layouts + companion resize on drag + dirty-state save, V0.6.0 privacy-first diagnostics + persistent workspaces with assigned Desktops + enforcement modes, V0.6.1 Free Mode toggle that pauses all of Scene's automatic behavior without quitting.

## Shipped in v0.6.1

- **Free Mode toggle.** A new `@Published var freeMode: Bool` lives on `Coordinator` (SceneApp). When set, `Coordinator.applyLayout(_:)` and `Coordinator.applyWorkspace(id:)` early-return at the top — gating both menu clicks and Carbon-hotkey paths from a single check (the hotkey handlers route through these two entry points already, so a single guard covers ⌘⌃1-9,0 and ⌘⌥1-4 simultaneously). `TriggerSupervisor` gains a parallel `var paused: Bool = false`, checked at the head of `handleDirectActivation(workspaceID:kind:source:)` so all three auto-trigger watchers (monitor / time / calendar) short-circuit without updating their cooldown timestamps. Drag-swap and seam-resize gates live inside the AX `onMove` / `onResize` observer closures in `Coordinator.rebuildDragSwapObservers` (`guard let self, !self.freeMode else { return }`) — the observer itself stays installed so toggling Free Mode off resumes instantly with no re-arm.
- **Menu UI.** New "Free Mode" row in `MenuBarContentView` between the Layouts section and the Settings divider. The row carries a leading `Image(systemName: "checkmark")` when active and a 14pt `Spacer` when inactive (matches the existing Workspaces section's checkmark slot, so width stays stable). Layout and Workspace `Button` rows gain `.disabled(coordinator.freeMode)`, dimming both lists while paused. A new private `MenuBarLabel` view in `SceneAppApp.swift` `@ObservedObject`s the coordinator and switches the `MenuBarExtra` icon between `rectangle.3.group` (active) and `pause.rectangle` (paused) — the label closure of `MenuBarExtra` doesn't auto-subscribe to environment objects, hence the explicit `@ObservedObject`.
- **State lifecycle.** `freeMode` is in-memory only — never written to `settings.json`, no schema migration. Every Scene launch starts with `freeMode = false`, regardless of whether the previous session was paused. `Coordinator.freeMode.didSet` mirrors the value into `triggerSupervisor?.paused` for the auto-trigger gate; the optional chain handles the brief pre-`configure(triggerSupervisor:)` window during launch (impossible UX-wise to toggle that early, but defensively correct).
- **Localization.** New `menu.free_mode` key in `Localizable.xcstrings`: `Free Mode` (en), `閒置模式` (zh-HK 粵語; using 閒置 rather than 自由 since Cantonese 自由 reads as "leisure"), `自由模式` (zh-TW 書面語).
- **No SceneCore changes; tests still 317/317.** Pure SceneApp glue. SceneApp has no `swift test` coverage today — manual smoke checklist appended to `docs/TESTING.md` is the verification gate (10 steps: cold launch is OFF, hotkey/drag-swap/auto-trigger silent when ON, dimmed rows + ✓ + paused icon, toggle-off recovery, no persistence across relaunch).

## Shipped in v0.6.0

- **Diagnostics subsystem.** New `Diagnostics/` directory in SceneCore: `DiagnosticEvent` (10 cases — layout fired / instant + animated outcome / 7-step workspace step / trigger fired / suppressed / screen diff / AX permission / app launch timeout / app quit survivors), `EnvironmentSnapshot` with integer-field `ScreenRecord` (resolution, visible frame, scale100, main flag — deterministic SHA prefix signature), `EventLog` 200-entry ring buffer (`@unchecked Sendable` lock-protected), `DiagnosticWriter` actor wrapping a single `AsyncStream` + sole consumer task (race-safe `drain()`: no detached `Task {}` per call site, so disable cannot race a queued write), `DiagnosticBudget` (newline-aware truncation, oldest-rotated eviction at 2 MB cap, 7-day age cleanup), `GzipWriter` (Apple Compression framework + manual gzip header/CRC32/ISIZE — round-trip verified via system `gunzip`), `SaltStore` mode 0600 with regeneration on disable→enable for forward secrecy, `DiagnosticHasher` salted SHA256 prefix=8 → 11-char base64url, `Sanitized*` DTOs (Layout / Workspace / FocusMode / Trigger / Hotkey) and `ExportSanitizer` pure transformation. SceneApp adds `DiagnosticController` composition root, `EnvironmentCapture` (`NSScreen` → `ScreenRecord`), `ProcessRunner` protocol, and `DiagnosticExporter` orchestrating the zip via `/usr/bin/ditto`.
- **Hooks across orchestration.** `Coordinator.performApplyLayout` logs `layoutFired` (with snapshot) + `layoutOutcomeInstant`; `WorkspaceActivator.activate` emits a `workspaceStep` per stage (quit / launch / settle / applyLayout / focusOn / setActive / banner) with timing + appCount + survivorCount; `TriggerSupervisor` logs `triggerFired` and `triggerSuppressed` (with reason: cooldown / alreadyActive / inFlight); `MonitorTriggerWatcher` logs `screenDiff` on every `didChangeScreenParameters` (not just connect/disconnect by name); `WindowAnimator` instruments `setFrameFailures` per run and emits `layoutOutcomeAnimated` on completion — including the interruption case where a previous in-flight run's summary fires BEFORE replacement tracks. All injection via constructor default `diagnostics: DiagnosticSink = .noop` so test code keeps working.
- **Export bundle + GitHub issue handoff.** "Export Diagnostics for Bug Report" (About tab) packages `events-*.jsonl` (active + gzipped past days), sanitized `layouts.json` / `workspaces.json` / `settings.json`, a recent-events tail from the in-memory ring buffer, `system-info.txt` (Scene + macOS version, AX granted, screen count, `hashID = SHA256(salt)[0:8]` — never the salt itself), and a `README.txt` explaining the privacy contract. Saves via `NSSavePanel`, then `NSWorkspace.activateFileViewerSelecting` reveals the zip + `NSWorkspace.open` fires a pre-filled GitHub issue URL with title `Bug report (Scene v<version>)`, environment body, matching `hashID`, and labels `bug,diagnostics`.
- **Persistent Workspaces (V0.7 features shipped together).** `Workspace` gains `assignedDesktop: Int?` (1-9), `pinnedApps: [String]`, and `enforcementMode: WorkspaceEnforcementMode` (`.off` / `.arrangeOnly` / `.hideWhenInactive` / `.quitWhenInactive`). All decoded via `decodeIfPresent` so V0.4-style `workspaces.json` migrates cleanly. `DesktopSwitcher` posts a synthetic `Ctrl+N` `CGEvent` for Mission Control's "Switch to Desktop N" shortcut. `WorkspaceAppPolicyEnforcer` subscribes to `NSWorkspace.didLaunchApplicationNotification` + `didActivateApplicationNotification` + `workspaceStore.onChange` and continuously enforces — disallowed = (other workspaces' pinned − active's pinned − Scene's own bundle), then `.hide()` or `.terminate()` per mode. Activation flow updated to: quit → switchToDesktop → launch (deduped pinned ∪ appsToLaunch) → settle (skipped when nothing launched) → applyLayout → focusOn → setActive → banner.
- **Workspace editor Save UX.** `WorkspaceEditorView` carries a `savedBaseline: Workspace` snapshot. `isDirty = draft != savedBaseline` drives `.disabled(!isDirty)` on the Save button; successful `update` promotes `savedBaseline = draft` so Save disables again. `justSaved` flag flips for 2 seconds after commit, drives a green `checkmark.circle.fill` "Saved ✓" Label; if user edits while it's still up, the badge clears (no false sense of saved state). Adds `workspace.editor.saved` + `workspace.editor.unsaved` localizations across en, zh-HK (粵語), zh-TW (書面語).
- **Settings v2 → v3 migration.** `SettingsStore` gains `diagnosticsEnabled: Bool` (default true), with the existing `decodeWithMigration` extended to handle v2 input by defaulting the new field. Re-persists on first read. `SettingsStoreViewModel` exposes `setDiagnosticsEnabled` plus an `onDiagnosticsToggle: ((Bool) async -> Void)?` callback that AppDelegate wires into `DiagnosticController.enable()` / `disable()` — the toggle-off path drains the writer + deletes all artifacts + regenerates the salt for next-enable forward secrecy.
- **Tests 244 → 317.** New `Diagnostics/` test directory with 9 files: `DiagnosticEventTests` (Codable round-trip per case + flat `{ts, t, p}` JSON shape + per-event byte caps + privacy contract no-plaintext-leak), `EnvironmentSnapshotTests` (signature determinism + sensitivity to resolution / Sidecar reconnect at different scale / main-display change / active-display change), `HashingTests` (salt determinism + output charset + length 11), `ExportSanitizerTests` (PII drop across layouts + workspaces + triggers, within-bundle correlation, cross-salt non-correlation, Codable round-trip on sanitized DTOs), `EventLogTests` (200-cap FIFO eviction + observer fire + 1000-thread concurrent appends), `DiagnosticBudgetTests` (filename day parsing, newline-aware truncate, retention by embedded day, total-budget eviction preserving active jsonl, gzip compress + system `gunzip` round-trip), `DiagnosticWriterTests` (race test enqueue 100 → drain → all on disk, day-boundary rotation, `deleteAllArtifacts`, written lines are valid `DiagnosticEntry` JSON, active-file truncates at cap), `GzipWriterTests` (round-trip via `/usr/bin/gunzip`, RFC 1952 CRC32 vector, repetitive-input compression), `SaltStoreTests` (file mode 0600, regenerate produces different bytes, corrupted file triggers regeneration, idempotent delete). `SettingsStoreTests` adds v2 → v3 migration round-trip + persistence test. Total 73 new cases.

## Shipped in v0.5.7

- **User-authored custom layouts.** A new `LayoutNode` `indirect enum` in SceneCore (`.leaf` / `.hSplit(ratio, top, bottom)` / `.vSplit(ratio, left, right)`) carries a binary split-tree alongside the fixed `LayoutTemplate` cases. `CustomLayout` gains an optional `customTree: LayoutNode?` field, decoded via `decodeIfPresent` for forward+backward compatibility with v0.5.6 `layouts.json`. `toLayout()` prefers the tree when present — slot flattening happens in a pure `LayoutNode.flatten() -> [Slot]` that recursively carves unit rects, so `LayoutEngine.plan` needs no changes. `SceneApp/SceneApp/Settings/CustomLayoutCanvasEditor.swift` is a new recursive SwiftUI view — leaf taps open a Menu (split horizontally / split vertically / delete this slot), and seams are draggable rectangles whose `.onChanged` handler updates the ratio Binding in place. `LayoutsTab` gains a "+ Custom" toolbar button that inserts a `CustomLayout` with `customTree = .leaf`; `LayoutDraftEditor` branches to the canvas editor when the tree is non-nil.
- **Companion resize on drag (seam reflow).** `kAXResizedNotification` is now observed alongside `kAXMovedNotification` in `AXMoveObserverGroup`. A new `SeamResizeController` (mirroring `DragSwapController`'s injected-probe pattern) reads the AX-reported new frame, runs `LayoutReflow.reflow(template:proportions:slotIdx:newWindowFrame:visibleFrame:)` — a pure function supporting `.twoCol` / `.twoRow` / `.threeCol` / `.threeRow` with middle-slot edge disambiguation — and applies the re-flowed rect to the non-initiating neighbour via `setFrame`. Self-fire guard uses a mouse-button probe + an `activeInitiatingID` latch so Scene's own `setFrame` echoes never re-enter. Gated on the existing `DragSwapConfig.enabled` toggle; custom-tree layouts don't reflow yet (follow-up for v0.6).
- **Dirty-state Save button + save-persist bug fix.** `LayoutDraftEditor` (introduced in this release as a local `@State draft` wrapper for `LayoutEditorView` + `CustomLayoutCanvasEditor`) carries a `lastSaved` snapshot. `canSave = draft != lastSaved` is threaded down to both sub-editors and binds to `.disabled(!canSave)` on the Save button; successful `store.update` updates `lastSaved` so Save darkens immediately. Cancel reverts to `lastSaved` (not the initial load), so save → edit → cancel returns to the last saved state. Separately, the editor now uses a proper `@State draft` with explicit commit — fixes the earlier silent no-op where `.onChange(of: draft.template)` would fire on sidebar-swap-induced binding changes and write template-default proportions back through the auto-binding, wiping user customisations on return.
- **Multi-display AX ↔ NS coordinate fix.** A new `Sources/SceneCore/Display/DisplayCoordinates.swift` centralizes AX (top-left global) ↔ NSScreen (bottom-left per-display) conversion. `AXWindow.frame` now exposes NS-flipped frames to callers; `AXMoveObserverGroup`'s observer callback applies the flip exactly once before invoking `onMove` / `onResize`; `AXWindowEnumerator`'s center-in-visibleFrame check routes through the shared helper. All downstream code (drag-swap, seam resize, plan/apply) operates on a single coordinate system. Secondary-display-below / -left setups now produce correct seam targets instead of landing windows off-screen.
- **Tests 177 → 244.** `LayoutReflowTests` (20) covers all four supported templates, middle-slot disambiguation, clamp-to-`[0.1, 0.9]`, offset `visibleFrame` (multi-display), unsupported templates returning nil, and degenerate inputs. `SeamResizeControllerTests` (12) covers core reflow, self-fire guards (mouse / option / disabled / echoed event), nil/unknown-window short-circuits, 3-way reflow smoke, and mouse-up state reset. `LayoutNodeTests` (17) covers slot-count, flatten across splits, a verbatim check of the canonical 5-slot example, 100%-coverage invariant across multiple trees, clamp for negative / >1 / NaN ratios, and Codable round-trip including a stable on-disk JSON shape assertion. `CustomLayoutTests` gains 5 new cases (customTree override, template fallback, round-trip, legacy JSON without the key, no-customTree encoding). `DisplayCoordinatesTests` covers the flip helpers.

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
