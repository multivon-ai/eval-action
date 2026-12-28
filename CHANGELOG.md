# Changelog

This file was written on 2026-12-28 from the git tags and commits. Before
that the repo had no changelog. Each entry below names the commit it comes
from, so you can check it with `git show <hash>`. The moving tag `v1` points
at the same commit as `v1.3.0`.

Format follows [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

- README wording only, since v1.3.0 (cc6744e).

## [1.3.0] - 2026-06-13

### Added
- `save-report` input: path to write the current run's report JSON, so you
  can commit it as `baseline_report.json` and diff later runs against it
  (aeb5134).

## [1.2.0] - 2026-06-12

### Added
- `baseline` input also accepts a path to a committed `baseline_report.json`,
  not only a git ref (d3377ba).

### Changed
- `evaluator-concurrency` is documented as reserved: it is not wired to the
  engine, and setting it only logs a note (d3377ba).
- The Dockerfile installs `multivon-eval>=0.10.0,<1.0`, a floating range, so
  image rebuilds can pick up newer 0.x releases. The comments that claimed a
  pin to one minor version were corrected (d3377ba).

## [1.1.0] - 2026-06-12

### Added
- `staleness` input: appends `multivon-eval staleness` output to the job's
  step summary. Warn-only; it never changes the gate verdict (6070dd1).

### Fixed
- The staleness step summary no longer repeats its heading or prints a
  debug `_exit N_` line (4dea2d1).
- `gate-policy`: a malformed policy file (invalid YAML, top level not a
  mapping, `gates` not a list) now prints a warning and falls back to the
  default gate rules (625d2e7).
- A non-JSON report from the engine now fails with an error message and exit
  code 2 instead of a traceback (625d2e7).
- `PyYAML` is pinned below 7 in the Dockerfile (625d2e7).

## [1.0.1] - 2026-05-28

### Fixed
- CI checks the entrypoint at its real path, `/action/entrypoint.sh`
  (97658ce).

## [1.0.0] - 2026-05-23

First tagged release. The action runs an eval suite on the PR and on the
baseline ref, compares the two reports, posts a comment and sets a gate
verdict.

### Changed
- The Dockerfile requirement for `multivon-eval` moved from 0.6.x to
  `>=0.9.0,<1.0` (75df836).
