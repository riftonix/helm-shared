## 1. Narrow Publish Workflow to `Chart.yaml`

- [x] 1.1 Update `.github/workflows/publish.yaml` `on.push.paths` from `charts/**`, `libs/**` to `charts/*/Chart.yaml`, `libs/*/Chart.yaml`.
- [x] 1.2 Update `GIT_MODULE` in `.github/workflows/ci.yaml` and `.github/workflows/publish.yaml` to `github.com/riftonix/daggerverse/modules/git@modules/git/v1.1.0` (after `modules/git/v1.1.0` is released from `riftonix/daggerverse#171`).
- [x] 1.3 Add `--component-files='Chart.yaml'` to the `get-changed-components` call in `.github/workflows/publish.yaml` `prepare-targets`, leaving `.github/workflows/ci.yaml` `prepare-targets` unfiltered.

## 2. Adopt `scenarios/helm-ci/v1.5.0`

- [x] 2.1 Update `HELM_CI_SCENARIO` in `.github/workflows/ci.yaml` and `.github/workflows/publish.yaml` to `github.com/riftonix/daggerverse/scenarios/helm-ci@scenarios/helm-ci/v1.5.0` (after `scenarios/helm-ci/v1.5.0` is released).
- [x] 2.2 Verify Renovate comments remain intact so `renovate.json` continues tracking `GIT_MODULE` and `HELM_CI_SCENARIO`.

## 3. Verification and Archive

- [x] 3.1 Validate workflow YAML syntax and test `prepare-targets` locally against a mixed-change diff to confirm only components with changed `Chart.yaml` are selected.
- [x] 3.2 Archive this OpenSpec change into `openspec/specs/helm-chart-publication/spec.md`.
