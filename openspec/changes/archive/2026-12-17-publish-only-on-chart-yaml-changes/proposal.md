# Publish Charts Only on `Chart.yaml` Changes and Adopt `helm-ci` v1.5.0

## Why

### Current Solution

`.github/workflows/publish.yaml` triggers on pushes to `master` touching any path under `charts/**` or `libs/**`, and its `prepare-targets` job invokes `modules/git` `get-changed-components` across all files inside `charts/*` and `libs/*`. Because any chore, documentation, or test edit inside a chart directory enters the publication matrix without a `Chart.yaml` version bump, the workflow currently relies on `scenarios/helm-ci@v1.4.0` silently returning `skipped: release tag already exists` even when the existing tag points to an older commit.

### Business Problems

- `scenarios/helm-ci@v1.5.0` (proposed in `riftonix/daggerverse#171`) aligns `publish-chart` with `scenarios/go-ci`: an existing release tag pointing to an older commit now fails with a conflict error instead of silently skipping.
- Under the current `publish.yaml`, any non-version chore commit under `charts/*` or `libs/*` (or a mixed commit bumping `charts/a/Chart.yaml` while editing `libs/b/README.md`) will fail publication once `scenarios/helm-ci@v1.5.0` is adopted—and because `renovate.json` enables `automerge: true`, Renovate would automatically merge `1.4.0 -> 1.5.0` as soon as it is released.
- Publishing workflows should only attempt to release charts whose `Chart.yaml` actually changed.

## What Changes

### Goals

- Trigger and scope `.github/workflows/publish.yaml` strictly to charts whose `Chart.yaml` changed so chore/docs/test edits never enter the publication matrix.
- Adopt `modules/git@modules/git/v1.1.0` (`--component-files='Chart.yaml'`) and `scenarios/helm-ci@scenarios/helm-ci/v1.5.0` in `.github/workflows/ci.yaml` and `.github/workflows/publish.yaml`.
- Preserve full-directory change detection in `.github/workflows/ci.yaml` so PR verification continues to validate every chart touched by any file change.

### Scope

- Narrow `on.push.paths` in `.github/workflows/publish.yaml` from `charts/**`, `libs/**` to `charts/*/Chart.yaml`, `libs/*/Chart.yaml`.
- Update `prepare-targets` in `.github/workflows/publish.yaml` to pass `--component-files='Chart.yaml'` to `modules/git` `get-changed-components` (filtering out neighbor charts touched only by non-`Chart.yaml` edits in the same commit).
- Update `GIT_MODULE` to `modules/git/v1.1.0` and `HELM_CI_SCENARIO` to `scenarios/helm-ci/v1.5.0` in `.github/workflows/ci.yaml` and `.github/workflows/publish.yaml` (preserving `# renovate:` annotations).
- Coordinate rollout so `publish.yaml` narrowing is in place before or alongside the `scenarios/helm-ci/v1.5.0` release.

### Non-Goals

- Changing `.github/workflows/ci.yaml` diff filters (`prepare-targets` in PR CI MUST continue to check all files under `charts/*`, `libs/*`, and `.github`).
- Changing OCI destination paths (`ghcr.io/<owner>/<repo>/{charts,libs}`) or chart-scoped Git tag prefixes (`charts/<name>`, `libs/<name>`).
- Modifying `.github/workflows/updatecli.yaml` or `updatecli/` chart sync configuration.

## Capabilities

### New Capabilities

- `helm-chart-publication`: Publication workflow trigger and target discovery scoped to `Chart.yaml` changes, using `modules/git/v1.1.0` and `scenarios/helm-ci/v1.5.0`.

### Modified Capabilities

None.

## Impact

### Users and Business Processes

- Chore, documentation, and test edits inside `charts/*` or `libs/*` no longer trigger unnecessary publish runs or fail under strict tag-commit validation.
- Mixed commits that bump `Chart.yaml` in one component while editing non-manifest files in another component publish only the bumped component.
- Genuine mistakes (editing `Chart.yaml` without bumping `version`) surface immediately as explicit publication errors instead of silently skipping.

### Systems and Components

- `.github/workflows/publish.yaml` and `.github/workflows/ci.yaml`.
- Depends on `riftonix/daggerverse#171` releasing `modules/git/v1.1.0` and `scenarios/helm-ci/v1.5.0`.
