# Contributing to eval-action

Thanks for considering it. This is the shortest path from clone to merged PR.

## Dev setup

```bash
git clone https://github.com/multivon-ai/eval-action
cd eval-action
python3 -m venv .venv && source .venv/bin/activate
pip install pytest "PyYAML>=6.0,<7.0" "multivon-eval>=0.10.0,<1.0"
```

The multivon-eval and PyYAML ranges are the ones the `Dockerfile` installs. CI
(`.github/workflows/ci.yml`) still installs `multivon-eval>=0.9.0,<0.10`.
CI runs on Python 3.10, 3.11 and 3.12, so 3.10 is the floor.

## Running tests

```bash
python3 -m pytest tests -q
```

- Invoke via `python3 -m pytest`, not bare `pytest`, so the interpreter you
  installed into is the one collecting tests.
- Tests must not call paid model APIs. Use the stubs and fixtures already in
  `tests/`.

## Layout

- `action.yml`: inputs, outputs and how the container is called.
- `Dockerfile`, `entrypoint.sh`: the image the action runs in.
- `src/runner.py`: entry point; runs the suite on the PR and the baseline.
- `src/compare.py`: diffs two reports.
- `src/gate.py`: turns the diff into PASS, FIX_THEN_MERGE or NEEDS_REWORK.
- `src/comment.py`: builds the PR comment.
- `tests/`: `test_comment.py`, `test_compare.py`, `test_gate.py`,
  `test_integration.py`, and `test_runner_baseline.py` and
  `test_runner_staleness.py` for the runner.

## PR expectations

- A test for every behaviour change. A bug fix comes with the test that
  would have caught it.
- A new or changed input goes in both `action.yml` and the README inputs
  table.
- Add an entry under `[Unreleased]` in `CHANGELOG.md`.
- Changes to `action.yml`, the `Dockerfile` or the workflow files need the
  maintainer's approval before merge.
- Keep files under 500 lines. Comments explain non-obvious why, not what.
- Small, focused PRs review faster than large ones.

## Honesty rules

This project's brand is measurement you can trust, so the repo holds itself
to the same standard:

- No claim in code, docs or the PR comment text without a test or data behind
  it.
- Every reported measurement carries its n and a confidence interval.
- Prefer saying "unknown" over a confident wrong answer.
- If a measurement catches a mistake of ours, we publish the correction,
  not just the fix.

## Questions

Open an issue, or email <hello@multivon.ai>.
