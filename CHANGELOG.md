# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.0.27] - 2026-12-22

### Fixed

- `kubectl up` applies the build's own Namespace for the applyset first when that namespace does not exist yet, so an app whose manifests make its namespace, like an operator's, deploys on the first try. A build that does not declare it fails as before.
- `kubectl up` stops when the build fails, instead of applying what the build printed.
- `kubectl down` reads the namespace from `metadata.namespace` when `namespace` is unset, as `up` and `plan` do.

## [0.0.26] - 2026-11-24

## [0.0.25] - 2026-10-09

### Changed

- Every image sets `KUBECTL_APPLYSET=true` in its environment instead of only in the codeserver login shell, so `kubectl up` can use `--applyset` from any process, not just an interactive shell.

## [0.0.24] - 2026-10-09

## [0.0.23] - 2026-10-09

## [0.0.22] - 2026-10-06

## [0.0.21] - 2026-10-06

### Fixed

- `kubectl plan` no longer shows every object losing its `applyset.kubernetes.io/part-of` label, so an app that is in sync plans clean.
- `kubectl plan` previews prunes with `up`'s own apply as a server dry-run, so it lists what `up` would delete, including cluster-scoped members it used to skip.
- `kubectl plan` works on multi-namespace apps with `apply-set: "false"`; like `up`, it passes `--namespace` only with an applyset.

## [0.0.20] - 2026-09-12

## [0.0.19] - 2026-09-02

## [0.0.18] - 2026-07-14

## [0.0.17] - 2026-07-14

### Fixed

- `kubectl plan` is now executable, so `kubectl plan` resolves as a plugin instead of failing with `unknown command "plan"`.

### Changed

- `kubectl plan` now exits 0 on a clean run even when it finds changes (drift is a successful plan, not a failure), so CI plan jobs no longer show red on drift. The terraform-style detailed code (`0` no changes, `1` changes, `2` error) is now opt-in via `--detailed-exitcode`.

## [0.0.16] - 2026-07-14

### Changed

- Dependabot PRs carry a `no changelog` label so they skip the changelog gate.

## [0.0.15] - 2026-07-14

### Added

- `kubectl plan` — read-only counterpart to `up`: renders with `build` and server-side-diffs against live (exit 0/1/>1), plus a membership-based applyset prune preview (`--no-prune` to skip); honors `KUBECTL_EXTERNAL_DIFF` (e.g. dyff).

### Removed

- `kubectl up --plan` — superseded by the first-class `kubectl plan` command.

## [0.0.14] - 2026-06-09

## [0.0.13] - 2026-06-09

## [0.0.12] - 2026-05-16

## [0.0.11] - 2026-01-31

## [0.0.10] - 2026-01-07

## [0.0.9] - 2025-11-11

- update versions of vscode and codeserver
- better bump and release
