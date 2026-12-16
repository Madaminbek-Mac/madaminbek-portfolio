# Project workflow

## Branches

- `main`: approved, deployed website snapshots and release documentation.
- `develop`: reviewed development work that is not yet approved for publication on `main`.
- `feature/<name>`: temporary branch for an enhancement.
- `fix/<name>`: temporary branch for a bug fix.

Use a separate branch only when it helps; avoid empty placeholder branches. All branches of this public repository are public. Never put confidential or unapproved-to-disclose code here, even on development branches.

## Versions

Use `MAJOR.MINOR.PATCH` for website snapshots: patch for bug fixes, minor for backward-compatible features, major for incompatible changes or a major redesign. Documentation-only commits do not require a new website version. The first snapshot is 1.0.0; a changelog entry is not a Git tag or GitHub Release.

## Publication gate

1. Obtain the latest export and any custom source files. Confirm the actual version and deployment status.
2. Review secrets, personal data, third-party asset rights and file contents. Keep private materials out of the repository and its entire history.
3. Validate on a staging site: navigation, layouts, forms, custom code and contact actions. Preserve an independent complete backup.
4. Obtain the owner's explicit approval and confirmation of production deployment.
5. Update the snapshot, README and CHANGELOG. Use a pull request from `develop` to `main` when applicable; record the version and commit SHA. Tag the approved commit when tooling allows.
6. Verify repository contents and the live website independently. Sync `develop` with `main` before the next change.

Never force-push, overwrite production, publish client data or deploy automatically without explicit authorization. ZIP snapshots are binary: Git cannot show meaningful per-line differences. Prefer separately tracked reviewed JSON templates and custom HTML/CSS/JS for future revisions where permitted.

## Commit convention

`feat: ...`, `fix: ...`, `docs: ...`, `chore: ...`, `test: ...`, `release: ...`.

## Status

This is an agreed workflow, not an enforced branch protection rule or a CI/CD deployment. Beget deployment remains manual until a safe integration is configured and tested.
