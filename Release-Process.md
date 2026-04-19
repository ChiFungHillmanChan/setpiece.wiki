# Release Process

Every release produces an updated DMG attached to a tagged GitHub Release. No Apple Developer account required — the DMG is ad-hoc signed and users bypass Gatekeeper once.

## Before cutting a release

- All tests pass: `swift test`
- App builds: `xcodebuild … CODE_SIGNING_REQUIRED=NO build`
- Smoke test (at least P1, P2, P4 from [Testing](Testing)) passes on real hardware.
- CHANGELOG / release notes drafted.
- `README.md` updated if user-visible behavior changed.

## Version numbering

Scene follows semver-lite:

- `MAJOR` bumps when behavior is meaningfully different (e.g., a preset works differently).
- `MINOR` bumps for new features (drag-swap, animation, per-display layouts).
- `PATCH` bumps for bug fixes only.

V0.2 adds new features → `v0.2.0`. A crash fix on top of 0.2.0 → `v0.2.1`.

Bump `MARKETING_VERSION` in the `SceneApp` target's build settings (Xcode → SceneApp target → General → Version). The `CURRENT_PROJECT_VERSION` (build number) can stay at `1`.

## Step-by-step

```bash
# 1. Ensure clean main
git checkout main
git pull
git status   # must be clean

# 2. Bump version in Xcode
#    SceneApp target → General → Version: 0.2.0
#    Commit: "chore: bump version to 0.2.0"

# 3. Regenerate the DMG
./scripts/build-dmg.sh 0.2.0
#    Produces dist/Scene-0.2.0.dmg

# 4. Verify the DMG
hdiutil verify dist/Scene-0.2.0.dmg

# 5. Tag + push
git tag -a v0.2.0 -m "Scene V0.2.0 — <summary>"
git push origin main
git push origin v0.2.0

# 6. Create GitHub Release with DMG attached
gh release create v0.2.0 dist/Scene-0.2.0.dmg \
    --title "Scene V0.2.0" \
    --notes-file RELEASE_NOTES.md
```

If you don't have a `RELEASE_NOTES.md` handy, use `--notes "..."` inline or open the release in the GitHub UI and edit the notes field.

## Release-note template

```markdown
Scene V<x.y.z> — <one-sentence summary>.

## Install

Download `Scene-<x.y.z>.dmg`, drag `Scene.app` to `/Applications`. First launch: right-click the app → **Open** to bypass Gatekeeper. Full walkthrough in [docs/INSTALL.md](https://github.com/ChiFungHillmanChan/macbook-resizer/blob/main/docs/INSTALL.md).

## Requirements

- macOS 14 (Sonoma) or later
- Apple Silicon or Intel (universal binary)

## What's new

- <bullet>
- <bullet>

## Fixes

- <bullet>

## Known limitations

- <bullet>
```

## Post-release

- Verify the release page: https://github.com/ChiFungHillmanChan/macbook-resizer/releases
- Download the DMG from the release page on a second machine (clean-room) and run the smoke test end-to-end.
- If broken: `gh release delete <tag> --yes`, `git tag -d <tag>`, `git push origin :refs/tags/<tag>`. Fix + re-release.

## If you ever get an Apple Developer account

Switch from ad-hoc to real Developer ID + notarization:

1. Update `build-dmg.sh` to use `CODE_SIGN_IDENTITY="Developer ID Application: Your Name (TEAMID)"`.
2. Add a notarize step:
   ```bash
   xcrun notarytool submit dist/Scene-<v>.dmg --apple-id … --team-id … --password … --wait
   xcrun stapler staple dist/Scene-<v>.dmg
   ```
3. Users will no longer need the Gatekeeper right-click step. Update `docs/INSTALL.md` accordingly.
