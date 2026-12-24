# Reviewing an NFL Lab pull request

NFL Lab is a public record of one model against the line. A review fails a change that damages that record, mislabels a number or weakens a check. `AGENTS.md` and `PRODUCT.md` are the rules; `docs/SECURITY.md` says what the project protects.

## Flag these

- P0: any edit to a committed pick or pick-time line in `output/live/`. Filling `pre_kickoff` and final scores on an existing card is fine.
- P0: any edit under `output/backtest/`, or a change to the 2 / 3 thresholds, the locked coefficients or the QB coefficient.
- P0: a secret, key or paid service added, or private material committed (personal bets, other contests' cards, employer content).
- P1: a line from one book compared with a close from another and called CLV, or a fallback line without its `espn_summary` or `nflverse_close` label.
- P1: code that catches a missing line or stale source and continues instead of failing.
- P1: a test deleted, skipped or loosened so the change passes.
- P1: a number on the site that does not match the JSON it is drawn from.
- P1: a workflow given more permission than it needs, or one that runs with write access on a fork's pull request.

## Skip these

CI runs `uv run pytest`, which covers published numbers, display labels and contrast. Do not repeat what it reports.

The tests do **not** prove that frozen files are unchanged. Always read the diff by hand for anything under `output/backtest/` and for committed cards in `output/live/`.

## How to report

Give each finding the file and line, and quote the text or number that is wrong. No evidence, no finding. Wording and formatting nits: five at most, marked as nits.
