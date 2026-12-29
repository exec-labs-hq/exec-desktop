# Releasing Exec

Releases are automated with `release-please` and Conventional Commits.
There is no Apple Developer ID yet, so builds are not notarized.
Trust comes from the Ed25519 update signing key built into the app.

## How a release happens

1. Merge pull requests to `main` using Conventional Commit PR titles (enforced by `.github/workflows/pr-title.yml`):
   - `fix:` bumps the patch version
   - `feat:` bumps the patch version pre-1.0 (`bump-patch-for-minor-pre-major: true`)
   - `feat!:` or `BREAKING CHANGE:` bumps the minor version pre-1.0 (`bump-minor-pre-major: true`)
   - Add a `Release-As: X.Y.Z` commit footer to request an explicit version.
2. On every push to `main`, `.github/workflows/release-please.yml` opens or updates a single Release PR (`chore(main): release X.Y.Z`) that bumps `.release-please-manifest.json`, `CHANGELOG.md`, `apps/desktop/package.json`, and `apps/desktop/src-tauri/tauri.conf.json`.
3. Review and merge the Release PR.
   - Note: if `RELEASE_PLEASE_TOKEN` is not configured, GitHub does not automatically trigger `pull_request` workflows on PRs opened by `GITHUB_TOKEN`. Close and reopen the Release PR once to run required CI checks, or add a PAT/GitHub App token as the `RELEASE_PLEASE_TOKEN` repository secret.
4. Merging the Release PR causes `release-please.yml` to create tag `vX.Y.Z` and a **draft** GitHub Release with generated notes, then immediately invoke `.github/workflows/desktop-release.yml` via `workflow_call`:
   - Builds Apple Silicon (`arm64`) and Intel (`x86_64`) DMGs, update archives, and dSYMs in the `Release` GitHub Environment.
   - Smoke-tests each DMG and verifies every Ed25519 signature.
   - Merges `latest.json`, attaches all assets and install notes to the draft release, verifies the exact asset count, promotes the release to `latest`, and verifies `/releases/latest/download/*` byte-for-byte.

Because `release-please` creates a draft release first, `/releases/latest` continues serving the previous release until every asset is built, verified, and uploaded.

## Rehearse without publishing

Open **Actions > desktop-release > Run workflow** on any branch with `publish` left unticked (`false`).
It builds Apple Silicon and Intel using the version in `.release-please-manifest.json` (or an explicit `version` override), signs with a throwaway key, merges the manifest, and uploads the result as an artifact.
Nothing is published and the real keys are never read.
Do this after any change to the build, Dependabot bumps, or the workflow itself.

## What a release contains

| Asset | Purpose |
|---|---|
| `Exec-macOS-arm64.dmg`, `Exec-macOS-x86_64.dmg` | Stable names for the landing page |
| `Exec_<version>_<arch>.dmg` | Versioned installers |
| `Exec_<version>_<arch>.app.zip` | What the in-app updater downloads |
| `latest.json` | Signed update manifest for both architectures |
| `Exec_<version>_<arch>.dsyms.zip` | Symbols for crash reports |

The landing page links to `https://github.com/exec-labs-hq/exec/releases/latest/download/Exec-macOS-arm64.dmg` and `.../Exec-macOS-x86_64.dmg`.
The app reads `https://github.com/exec-labs-hq/exec/releases/latest/download/latest.json`.
Both follow whichever release is marked latest.

## Secrets

| Secret | Scope | Created with |
|---|---|---|
| `EXEC_UPDATE_SIGNING_KEY` | Environment `Release` | `make release-keypair`, store `privateKeyBase64` |
| `MOTION3D_SIGNING_SEED_HEX` | Environment `Release` | Seed matching the verifier key pinned in `packages/editor` |
| `RELEASE_PLEASE_TOKEN` | Repository (optional) | Fine-grained PAT / GitHub App token so Release PRs trigger CI automatically |

Never rotate `EXEC_UPDATE_SIGNING_KEY` casually.
The public half is built into every installed app, so installed apps stop accepting updates signed with a new key.
A rotation needs a release signed with the old key that carries the new public key.

## Pulling a bad release

Mark the previous release as latest, or delete the bad one.
`latest.json` and the stable DMG names follow immediately.
Installed apps only update to a version higher than their own, so a rollback ships as a new, higher version.

## First launch without notarization

macOS asks the user to confirm the first launch once.
The release notes explain it.
In-app updates are downloaded by Exec itself, so they open without that step.
