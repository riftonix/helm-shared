# helm-chart-publication Specification

## Purpose

Defines how Helm charts under `charts/*` and `libs/*` are discovered and published on pushes to `master` so publication runs strictly for components whose `Chart.yaml` changed, while PR verification continues validating all changed chart directories.

## Requirements

### Requirement: Publish workflow triggers only on Chart.yaml changes
The `.github/workflows/publish.yaml` workflow SHALL trigger on pushes to `master` only when at least one `charts/*/Chart.yaml` or `libs/*/Chart.yaml` file changes.

#### Scenario: Chore edit inside a chart without Chart.yaml change
- **WHEN** a commit pushed to `master` modifies `charts/appchart/README.md` or `libs/common/templates/_helpers.tpl` without modifying any `Chart.yaml`
- **THEN** `.github/workflows/publish.yaml` SHALL NOT run

#### Scenario: Chart version bump in Chart.yaml
- **WHEN** a commit pushed to `master` modifies `charts/appchart/Chart.yaml`
- **THEN** `.github/workflows/publish.yaml` SHALL run

### Requirement: Publish target discovery selects only components whose Chart.yaml changed
The `prepare-targets` job in `.github/workflows/publish.yaml` SHALL pass `--component-files='Chart.yaml'` to `modules/git` (`v1.1.0` or newer) `get-changed-components` so only components with a modified `Chart.yaml` enter the publication matrix.

#### Scenario: Mixed commit changes one Chart.yaml and another chart's non-manifest file
- **GIVEN** a commit pushed to `master` modifies `charts/appchart/Chart.yaml` and `libs/common/README.md`
- **WHEN** `prepare-targets` runs
- **THEN** the `charts` matrix output SHALL contain `["charts/appchart"]`
- **AND** it SHALL NOT contain `libs/common`

### Requirement: Publish and CI workflows pin updated Daggerverse components
The `.github/workflows/ci.yaml` and `.github/workflows/publish.yaml` workflows SHALL pin `GIT_MODULE` to `modules/git/v1.1.0` (or newer) and `HELM_CI_SCENARIO` to `scenarios/helm-ci/v1.6.0` (or newer) with Renovate annotations, using `--target-oci-url` in `.github/workflows/publish.yaml` and preserving full-directory changed-chart discovery in `.github/workflows/ci.yaml`.

#### Scenario: PR verification still checks non-Chart.yaml edits
- **WHEN** a pull request modifies any file under `charts/*`, `libs/*`, or `.github`
- **THEN** `.github/workflows/ci.yaml` SHALL still select and verify the affected charts without restricting to `Chart.yaml`
