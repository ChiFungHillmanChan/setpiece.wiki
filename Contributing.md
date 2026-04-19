# Contributing

## Branching

- `main` is always green: `swift test` passes, `xcodebuild` succeeds.
- Feature work lives on `feat/<short-name>` branches.
- Bug fixes on `fix/<issue-number>-<short-name>`.
- Docs on `docs/<short-name>`.
- Open a PR against `main`. Squash-and-merge is fine for small changes; merge-commit is fine for multi-commit features.

## Test-driven development

Every feature and bug fix follows TDD:

1. Write the failing test first.
2. Run `swift test` (or the relevant filter) and confirm it fails for the right reason.
3. Write the minimum code to make it pass.
4. Refactor if needed.
5. Commit.

For code that can't be unit-tested (AX API, Carbon hotkeys, `NSWindow` lifecycle), manually verify with the [Testing](Testing) smoke checklist, and write a short note in the PR describing what you observed.

## Commit style

Use conventional commits:

- `feat(core): <what>` — new behavior in `SceneCore`
- `feat(app): <what>` — new behavior in `SceneApp`
- `fix(core|app): <what>` — bug fix
- `chore: <what>` — tooling, scaffolding, build changes
- `docs: <what>` — README, wiki, install docs
- `test: <what>` — new tests only (no production code change)

Commit messages should explain the **why**, not the **what**. The diff already shows the what.

Example:
```
feat(core): LayoutEngine.apply retries Electron windows

Cursor / VS Code / Slack settle ±3–5 px off the target rect on the
first setFrame. Retry once with a compensating offset so the window
lands within tolerance. One retry is enough in practice; more tend to
oscillate without converging.
```

## PR checklist

Before opening a PR:

- [ ] `swift test` passes locally.
- [ ] `xcodebuild` succeeds for the `SceneApp` scheme.
- [ ] You ran relevant items from [Testing](Testing) if the change touches runtime behavior.
- [ ] No new external dependencies added to `Package.swift` without discussion.
- [ ] No files under `docs/superpowers/`, `.claude/`, `CLAUDE.md`, or other AI-session artifacts sneaked in (they should stay gitignored).
- [ ] `README.md` + wiki pages updated if user-visible behavior changed.

## What goes where

When adding new code, follow the layering:

- **Pure logic, no system calls?** → `Sources/SceneCore/Layout/` or `Sources/SceneCore/Interaction/`. Write unit tests.
- **Wraps an AX / CoreGraphics / Carbon API?** → `Sources/SceneCore/AX/` or `Sources/SceneCore/Interaction/`. Compile-check only (AX API can't be mocked cleanly).
- **Touches `NSWindow`, `NSEvent`, `MenuBarExtra`, `AppDelegate`?** → `SceneApp/SceneApp/`. Verified via the smoke test.
- **Touches user-visible copy / onboarding?** → `OnboardingView.swift` or `MenuBarContentView.swift`. Keep strings direct (no i18n machinery in V0.1).

If a change crosses the `SceneCore` / `SceneApp` boundary, split into two commits — the first touches only `SceneCore`, the second wires it up in `SceneApp`.

## Concurrency rules

Swift 6 strict concurrency is on. A few patterns that come up often:

- UI-touching types (`Coordinator`, `DragSwapController`, `OnboardingWindowController`) are `@MainActor`.
- Files declaring `@Published` or `ObservableObject` without importing SwiftUI must `import Combine` explicitly.
- Delayed work started from a non-main actor closure (e.g., `UNUserNotificationCenter.getNotificationSettings`) must hop to `DispatchQueue.main.async` before updating `NSStatusItem`.
- Use `Task { @MainActor in … }` inside `NSEvent` global monitors, Carbon event handlers, and timers.

## No external dependencies

Keep `Package.swift` dependencies empty. The current tech stack (Foundation, AppKit, SwiftUI, Carbon, ApplicationServices, UserNotifications, os.Logger) is enough for V0.1 and V0.2. Adding a dep should require a concrete rationale and reviewer sign-off.

## Code style

- Swift 5.9, 4-space indent, 120-col soft limit.
- `public` only where the API truly needs to be re-exported; prefer `internal`.
- No comments explaining **what** the code does — rely on clear names. Comments are only for **why** (a non-obvious invariant, a workaround for a specific macOS behavior).
- Error types live in the module that throws them. Keep the cases small and specific.
