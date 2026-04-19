# FAQ

## Is Scene only for MacBooks?

No. Scene runs on any Mac supported by macOS 14 (Sonoma): MacBook Air / Pro 2018+, iMac 2019+, Mac mini 2018+, iMac Pro, Mac Studio, Mac Pro 2019+. The repo name is historical — the code uses no MacBook-specific APIs.

## Does it work on Intel Macs?

Yes. The distributed DMG is a universal binary (arm64 + x86_64). A 2018 Intel MacBook Pro running macOS 14 works fine.

## Why isn't it on the Mac App Store?

Scene needs to control other apps' windows, which requires **Accessibility permission** and an **App Sandbox disabled** entitlement. The Mac App Store forbids that combination. All serious macOS window managers (Rectangle, Magnet, Amethyst, yabai) distribute outside the Store for the same reason.

## Why do I have to right-click → Open the first time?

The DMG is **ad-hoc signed**, meaning no Apple Developer account was used to sign or notarize it. macOS Gatekeeper flags unsigned apps as untrusted until the user explicitly allows one. Right-clicking → Open is a one-time trust grant; subsequent launches don't prompt.

If Scene ever gets a Developer ID signature + notarization, this step disappears.

## Why is System Settings not resizing correctly?

Apple's System Settings.app enforces a minimum window size and ignores AX `setSize` requests below it. Scene sets the position correctly, so the window moves to the right quadrant, but its size won't shrink. This is a macOS limitation, not a Scene bug. Finder's Get Info windows and Calculator behave the same way.

## Why not use HotKey package / KeyboardShortcuts package?

The V0.1 constraint was zero external dependencies. Carbon's `RegisterEventHotKey` is ~50 lines of direct code and has no runtime cost. If we add hotkey customization in V0.4, we'll reconsider — packaging a key-capture UI from scratch is more work than reusing an existing library.

## Why do windows always minimize (instead of staying) when there are more than slot count?

Design decision recorded in the V0.1 spec. "Leave them alone" produces a messy screen where background windows float over the grid, defeating the point of "one click, clean layout." Users can undo with ⌘Tab + restore from Dock; ambient overlay is worse for the primary use case.

## Why frontmost → slot 1 instead of letting users pick?

Picking is friction. The most recently-focused window is almost always the one the user wants front and center. Menu and hotkey triggers match this: whichever window you just interacted with ends up in the primary slot.

## Can I customize which layouts show up?

Not in V0.1. The 7 presets are hard-coded. V0.4 is planned to add per-preset enable/disable and custom hotkey binding.

## Can Scene work across multiple displays at once?

V0.1: only the display under the mouse. V0.3 plans per-display layouts (apply different presets to different monitors simultaneously).

## Why isn't drag-to-swap working?

It's deferred to V0.2. The underlying `DragSwapController` is already implemented in `SceneCore`, but the `AXObserver` bridge in the app layer isn't wired up yet. See [Roadmap](Roadmap).

## What license will Scene use?

TBD at this stage. Existing code is authored by the repo owner. Until a LICENSE file is added, the default copyright applies (all rights reserved), so fork-and-redistribute isn't formally permitted. Likely target: MIT or Apache-2.0.

## Does Scene send any data anywhere?

No. It makes zero network calls. `os.Logger` writes to the local Console only. No analytics, no crash reporting, no update check.

## How do I contribute?

Read the [Contributing](Contributing) page. TL;DR: fork → feature branch → PR. Tests must pass, commit style is conventional (`feat`, `fix`, `chore`, etc.), no new external dependencies without discussion.

## Where are the design docs / specs?

The V0.1 design discussion lived in the repo's private `docs/superpowers/` during development and was removed before open-sourcing (the decisions are captured in [Architecture](Architecture) and this wiki instead). For new proposals, open a GitHub Discussion or issue.
