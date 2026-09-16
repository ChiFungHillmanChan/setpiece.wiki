# FAQ

## Is Setpiece only for MacBooks?

No. Setpiece runs on any Mac supported by macOS 14 (Sonoma): MacBook Air / Pro 2018+, iMac 2019+, Mac mini 2018+, iMac Pro, Mac Studio, Mac Pro 2019+. The repo name is historical — the code uses no MacBook-specific APIs.

## Does it work on Intel Macs?

The V0.4 DMG is Apple Silicon (arm64) only. macOS 14+ machines are overwhelmingly Apple Silicon; to build a universal binary locally, add `ARCHS="arm64 x86_64"` back to `scripts/build-dmg.sh` and rebuild.

## Why did my hotkeys change from ⌘⇧N to ⌘⌃N in V0.4?

macOS already owns ⌘⇧3 / ⌘⇧4 / ⌘⇧5 for screenshots, so V0.1–V0.3's ⌘⇧1–7 defaults stepped on system shortcuts. V0.4 moves all 10 layout presets off Shift onto Control:

| Layout | Old (V0.1-V0.3) | New (V0.4) |
|---|---|---|
| Full | ⌘⇧1 | ⌘⌃1 |
| Halves | ⌘⇧2 | ⌘⌃2 |
| Thirds | ⌘⇧3 | ⌘⌃3 |
| Quads | ⌘⇧4 | ⌘⌃4 |
| Main + Side | ⌘⇧5 | ⌘⌃5 |
| LeftSplit + Right | ⌘⇧6 | ⌘⌃6 |
| Left + RightSplit | ⌘⇧7 | ⌘⌃7 |
| Main + Side Vertical | — | ⌘⌃8 |
| Halves Vertical | — | ⌘⌃9 |
| Thirds Vertical | — | ⌘⌃0 |

Workspaces use ⌘⌥1–4 (a third namespace that doesn't collide with either Layouts or macOS screenshots).

If you were on V0.1–V0.3 and your existing custom hotkeys still use ⌘⇧, Setpiece does **not** rewrite them on upgrade — your own bindings are preserved. The change only affects seed defaults.

## I updated Setpiece and it keeps asking for Accessibility permission

This is the **TCC cdhash quirk**. Ad-hoc signed apps (no Apple Developer ID) have their Accessibility grant tied to the binary's code-directory hash. Every rebuild produces a new cdhash, so:

1. The System Settings → Privacy & Security → Accessibility toggle still **looks ON** for Setpiece.
2. But `AXIsProcessTrusted()` returns false — because the grant is for the *previous* binary, not the one now running.
3. Hotkeys silently stop working.

Two fixes (pick one):

- **Toggle OFF then ON again** in System Settings → Privacy & Security → Accessibility for the Setpiece entry. This re-associates the grant with the current cdhash.
- **Reset TCC for Setpiece**: `tccutil reset Accessibility com.hillman.SceneApp` — forces macOS to prompt fresh on the next AX call.

Setpiece can't fix this from inside the app; it's a macOS design choice to make ad-hoc signing untrustworthy across rebuilds. A Developer ID signature + notarization would eliminate the quirk (V0.5 deferred).

## Why isn't it on the Mac App Store?

Setpiece needs to control other apps' windows, which requires **Accessibility permission** and an **App Sandbox disabled** entitlement. The Mac App Store forbids that combination. All serious macOS window managers (Rectangle, Magnet, Amethyst, yabai) distribute outside the Store for the same reason.

## Why do I have to right-click → Open the first time?

The DMG is **ad-hoc signed**, meaning no Apple Developer account was used to sign or notarize it. macOS Gatekeeper flags unsigned apps as untrusted until the user explicitly allows one. Right-clicking → Open is a one-time trust grant; subsequent launches don't prompt.

If Setpiece ever gets a Developer ID signature + notarization (V0.5 deferred), this step disappears.

## Why is System Settings not resizing correctly?

Apple's System Settings.app enforces a minimum window size and ignores AX `setSize` requests below it. Setpiece sets the position correctly, so the window moves to the right quadrant, but its size won't shrink. This is a macOS limitation, not a Setpiece bug. Finder's Get Info windows and Calculator behave the same way.

## Why not use HotKey package / KeyboardShortcuts package?

Zero external dependencies is a hard rule. Carbon's `RegisterEventHotKey` is ~50 lines of direct code and has no runtime cost. V0.2's hotkey-capture UI was built from scratch (`HotkeyCaptureView`) because packaging a dep for it wasn't justified. V0.4 extends the same capture UI to Workspaces.

## Why do windows minimize (instead of staying) when there are more windows than slots?

Design decision recorded in the V0.1 spec. "Leave them alone" produces a messy screen where background windows float over the grid, defeating the point of "one click, clean layout." Users can recover with ⌘Tab or Dock restore; ambient overlay is worse for the primary use case.

## Why frontmost → slot 1 instead of letting users pick?

Picking is friction. The most recently-focused window is almost always the one the user wants front and center. Menu and hotkey triggers match this: whichever window you just interacted with ends up in the primary slot. Drag-to-swap (V0.3) is the escape hatch when the auto-assignment is wrong.

## Can I customize which layouts show up?

Yes, since V0.2. Open Settings → Layouts to rename, re-proportion, re-bind, or delete any of the 10 seed layouts, and add your own via the Layout Editor (11 grid templates: columns / rows / 2×2 / 3×2 / 4 L-shape variants). Deleted seeds **stay deleted** across Setpiece upgrades.

## Can I customize Workspaces?

Yes — Workspaces are the headline V0.4 feature. Settings → Workspaces lets you edit the 4 seeds (Coding / Meeting / Reading / Streaming), add new ones, or delete any. Each Workspace holds a layout reference, lists of apps to launch and quit, an optional Focus mode pair (Shortcuts-backed), an optional hotkey, and 0+ auto-triggers (manual / monitor connect / monitor disconnect / time-of-day / calendar event).

## Can Setpiece work across multiple displays at once?

Not yet. Setpiece still only arranges the screen under the mouse. Per-display independent layouts are V0.5 deferred.

## How do Workspaces handle quitting apps with unsaved work?

Gently. `appsToQuit` uses `NSRunningApplication.terminate()` (the Cmd-Q equivalent), gives 5 seconds of grace, then surfaces a "could not quit Cursor, Pages — possibly unsaved work?" notification for any app that's still running. **Setpiece never force-terminates**. This is a deliberate design decision: one force-kill that destroys unsaved work permanently breaks user trust in `appsToQuit`.

## Is my Calendar data sent anywhere?

No. The calendar trigger watcher reads event titles locally via EventKit, does a substring match, and fires the Workspace — there is no network call, no cloud service, no analytics. Setpiece requests Calendar permission lazily, only when you add the first `.calendarEvent` trigger.

## What license will Setpiece use?

TBD. Existing code is authored by the repo owner. Until a LICENSE file is added, default copyright applies (all rights reserved), so fork-and-redistribute isn't formally permitted. Likely target: MIT or Apache-2.0.

## Does Setpiece send any data anywhere?

No. It makes zero network calls. `os.Logger` writes to the local Console only. No analytics, no crash reporting, no update check.

## How do I contribute?

Read [Contributing](Contributing). TL;DR: fork → feature branch → PR. Tests must pass (`swift test` = 157 tests), commit style is Conventional Commits, no new external dependencies without discussion. AI-assisted commits get a `Co-Authored-By: Claude <noreply@anthropic.com>` trailer when AI materially contributed.

## Where are the design docs / specs?

V0.4's design spec (`docs/superpowers/specs/2026-04-19-scene-v0.4-workspaces-and-i18n-design.md`) lives in a gitignored folder locally — it's not published. The decisions are captured in [Architecture](Architecture) and this wiki. For new proposals, open a GitHub Discussion or issue.
