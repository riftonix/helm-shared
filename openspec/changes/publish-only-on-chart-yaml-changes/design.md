# Design: Publish Charts Only on `Chart.yaml` Changes

## Context

`helm-shared` is a Helm chart monorepo with components under `charts/*` and `libs/*`. Each component is versioned in its `Chart.yaml` and published with a chart-scoped Git tag (`<component>/v<version>`).

Currently `.github/workflows/publish.yaml`:
- Triggers on `push` to `master` matching `charts/**` or `libs/**`.
- Runs `modules/git` `get-changed-components --component-roots='charts/*' --component-roots='libs/*' --single-component=false`.
- Runs `scenarios/helm-ci` `publish-chart` for every component returned in the matrix.

With `riftonix/daggerverse#171`:
- `modules/git/v1.1.0` adds `--component-files` to `get-changed-components`.
- `scenarios/helm-ci/v1.5.0` aligns `publish-chart` with `scenarios/go-ci`: an existing release tag pointing to a commit other than `HEAD` fails instead of silently skipping.

## Goals / Non-Goals

### Goals

- Ensure `.github/workflows/publish.yaml` only runs and only selects components whose `Chart.yaml` changed in the pushed commit range.
- Avoid custom shell/`jq` filtering in the workflow by using `modules/git` `get-changed-components --component-files='Chart.yaml'`.
- Keep PR verification in `.github/workflows/ci.yaml` unchanged in scope (still verifying any change under `charts/*`, `libs/*`, or `.github`).

### Non-Goals

- Changing chart publication destinations, registry authentication, or chart-scoped Git tag prefixes (`charts/<name>`, `libs/<name>`).
- Changing `updatecli.yaml` or Renovate automerge settings.

## Decisions

### Decision 1: Narrow both `on.push.paths` and `prepare-targets`

Narrowing only `on.push.paths` is insufficient: a single push or merge commit can touch both `charts/appchart/Chart.yaml` and `libs/common/README.md`. In that case, `on.push.paths` triggers the workflow, and an unfiltered `get-changed-components` call would still return `["charts/appchart", "libs/common"]`, causing `publish-chart` on `libs/common` to fail on its existing release tag.

Therefore, `.github/workflows/publish.yaml` applies `Chart.yaml` filtering at both layers:

1. Workflow trigger:
   ```yaml
   on:
     push:
       branches:
         - master
       paths:
         - charts/*/Chart.yaml
         - libs/*/Chart.yaml
   ```
2. Target discovery in `prepare-targets`:
   ```bash
   dagger -m "${GIT_MODULE}" \
     call --silent --json \
     --source=. \
     get-changed-components \
     --base-ref='${{ github.event.before }}' \
     --head-ref='${{ github.sha }}' \
     --component-roots='charts/*' \
     --component-roots='libs/*' \
     --component-files='Chart.yaml' \
     --single-component=false
   ```

### Decision 2: Keep `publish-chart` flags compatible and chart-scoped

`helm-shared` remains a monorepo where each chart owns its own chart-scoped release tag (`--git-tag-prefix='${{ matrix.chart }}'`, `skip_git_tag` left at default `false`). The `publish` job keeps its single `dagger -m "${HELM_CI_SCENARIO}" call --source=. publish-chart ...` invocation unchanged except for upgrading `HELM_CI_SCENARIO` to `scenarios/helm-ci/v1.5.0`.

### Decision 3: Safe rollout sequence with Renovate automerge

Because `renovate.json` sets `"automerge": true`:
1. `daggerverse` releases `modules/git/v1.1.0` first.
2. `helm-shared` adopts `modules/git/v1.1.0` and narrows `.github/workflows/publish.yaml` to `Chart.yaml` (still compatible with `scenarios/helm-ci/v1.4.0`).
3. `daggerverse` releases `scenarios/helm-ci/v1.5.0`.
4. `helm-shared` updates `HELM_CI_SCENARIO` to `scenarios/helm-ci/v1.5.0` (either manually in this change or cleanly via Renovate).

## Risks / Trade-offs

- **Editing `Chart.yaml` metadata (e.g., `description` or `home`) without bumping `version`:**
  - *Behavior:* `publish.yaml` triggers and `helm-ci/v1.5.0` fails because the release tag already points to an older commit.
  - *Rationale:* This is desired—modifying `Chart.yaml` without bumping `version` leaves an unpublished chart manifest in `master`; failing loudly prompts the expected version bump.
- **Dependency bump in `Chart.yaml`:** Any change to `Chart.yaml` (including `dependencies` or `version`) triggers publication as expected, requiring a matching version bump.
