---
name: verify
description: Prove an NFL Lab change works before reporting it done. Use after any change to the site, the CLI, the model code or the tests.
---

# Verify NFL Lab

The full procedure lives in one place so Cursor, Codex and Claude follow the same steps:

**Read and follow `.cursor/skills/verify-nfl-lab/SKILL.md`.** Its helpers are in `.cursor/skills/verify-nfl-lab/helpers/` and its journeys in `.cursor/skills/verify-nfl-lab/features/`.

This file only says when to use it and what must hold. Do not copy the procedure here. Two copies drift.

## When

- Before opening a pull request or saying a change is done.
- After a change to `public/`, `src/nfl_lab/`, `pipeline/` or `tests/`.
- A change to Markdown alone needs no site run. Read the rendered file instead.

## What counts as passing

1. `doctor.sh` passes, including `nfl-lab backtest` still printing **48.8%** and **51.0%**.
2. The journey for the changed feature is driven on the real page or the real CLI verb, and its evidence is saved under the run folder.
3. `uv run pytest` passes with no test skipped, weakened or deleted to get there.

## What verification must never do

- Run `refresh`, `pick-card`, `line-snapshot`, `report-card`, `calibrate` or `refit-totals-signfix`. They write cards, site JSON or coefficients.
- Edit anything under `output/live/` or `output/backtest/` to make a check pass.
- Drive a server it did not start, or stop a process it did not start.

`AGENTS.md` and `PRODUCT.md` are the rules. `docs/SECURITY.md` says what this project protects and what it does not.
