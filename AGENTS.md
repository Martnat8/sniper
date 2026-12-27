# Packaging

Skip rebuilding `Sniper.zip` for routine changes. Rebuild it only when requested or when preparing a release.

# Changelog and versioning

- Every commit, including docs, tests, tooling, and releases, must update `CHANGELOG.md`. Add a concise bullet under `[Unreleased]` and stage the changelog with the changes. Preserve published history. CI checks each commit, and the optional `.githooks/pre-commit` hook checks the staged changelog.
- `VERSION` is the source of truth. Bump `MAJOR.MINOR.PATCH`: patch for fixes, minor for backward-compatible features, major for breaking changes; reset lower components. Pre-releases append `bN` (e.g. `0.1.1b0`); start at `b0` for each new production target and increase monotonically. Never reuse, overwrite, move, or delete published versions, tags, or assets.
- Leave `VERSION`, `Sniper/Sniper.toc`, and the `**Version:**` line in `README.md` unchanged in PRs. Only the repository owner cuts releases after contributions are merged.
- The release helper is `node scripts/release.mjs <prod|dev> [patch|minor|major]`, defaulting to `patch`. From production, bump the requested component and append `b0` for `dev` only. From a pre-release, `dev` increments `N` and `prod` removes the suffix; a valid bump argument is then ignored.
- The helper requires a clean `main` tree and index, reachable `origin`, matching metadata, release-note bullets, and an unused version/tag. It syncs version metadata, moves `[Unreleased]` notes into a dated version section, then creates commit `[release] VERSION` and annotated tag `vVERSION` locally without pushing.

# Release authorization

- Do not commit, tag, push, or publish without explicit authorization from the upstream repository owner (`gh api user --jq .login`).
- Confirm the release type, next version, and upstream remote before running the helper. Publish with `git push --atomic origin main vVERSION`; never force-push a release tag.
- A newly created owner-pushed tag on `main` triggers GitHub Actions validation, packaging (`Sniper-vVERSION.zip`), and publishing a GitHub release using `CHANGELOG.md` as release notes (marking `bN` tags as pre-releases).
