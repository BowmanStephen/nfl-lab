# Security and threat model

What NFL Lab protects, who could realistically harm it, and what is deliberately out of scope. Written so an agent makes the same calls the owner would, instead of assuming the worst and adding protections this project does not need.

`AGENTS.md` and `PRODUCT.md` are the rules. This file explains the security reasoning behind them and adds nothing that overrides them.

## What this project is

A public repository and a public static site. The site is the files in `public/`, served by Vercel. There are no accounts, no sign-in, no forms, no database and no server code that handles a request. Every input is public data: nflverse files and the keyless ESPN scoreboard.

## What is worth protecting

| Asset | Why it matters | Where it lives |
|---|---|---|
| The pick record | The whole claim of the project is that picks and pick-time lines were saved before kickoff and never changed. One edited pick makes the record worthless. | `output/live/`, Git history |
| The spent holdout | 48.8% ATS and 51.0% totals are a fixed baseline. Regrading it turns a test into a tuning set. | `output/backtest/` |
| The locked rule and coefficients | Changing them after seeing 2026 results is the same failure as editing a pick. | `output/backtest/preregistration.json`, `output/backtest/locked_model.json` |
| The nightly job's write access | The `nightly` workflow can commit to `main` and write issues. It is the only credential in the project. | `.github/workflows/nightly.yml` |
| Honest labels | A line from a different book called CLV is a false claim, not a bug. | Site JSON in `public/api/` |

## Who could cause harm

1. **An agent or the owner, by accident.** The likeliest case by far: a change that rewrites a committed card, regrades the holdout, or swallows a missing line and carries on. The tests and the rules in `AGENTS.md` exist for this.
2. **Bad upstream data.** ESPN and nflverse can be late, wrong or changed without notice. Treat every response as untrusted data: parse it, check it is fresh, fail loudly. Never execute it and never let it choose a file path.
3. **A changed dependency or GitHub Action.** The workflows use actions by version tag, not by commit. A compromised tag could run with the nightly job's write access. This is an accepted risk for now, noted under open items.
4. **A pull request from a stranger.** The repository is public. A fork's pull request must not get write access or run the nightly job.

## What is out of scope

Do not add protection for these. Each would be cost with no benefit here.

- **User data and privacy.** The project holds none.
- **Authentication, sessions, rate limits, CSRF.** There is nothing to sign in to and no endpoint that changes state.
- **Secrets management.** No secret exists. The workflows use only the built-in GitHub token. Keep it that way: `AGENTS.md` forbids adding a paid odds key.
- **Hiding the model or the data.** Everything is public on purpose.
- **Denial of service.** A static site on a CDN. The host's defaults are enough.

## Rules that follow

- Never edit a committed pick or pick-time line. Filling `pre_kickoff` and final scores on an existing card is allowed.
- Never regrade or edit the holdout, and never change the thresholds or coefficients after seeing 2026 results.
- A missing line fails the job. Do not catch it and continue.
- Label a fallback line for what it is (`espn_summary`, `nflverse_close`). Never present a cross-book pair as CLV.
- Add no secret, key, token or paid service. If a change seems to need one, stop and ask the owner.
- Keep workflow permissions as narrow as the job needs. A new workflow starts with `contents: read`.
- Nothing private goes in this repository: no personal bets, no pick cards from other contests, no employer material. It is public and so is its history.

## Open items

- Workflow actions are referenced by tag (`@v4`, `@v5`). Pinning them to commit hashes would close the dependency risk above. Not done yet.

## Reporting a problem

Open an issue on the repository. For anything that should not be public, contact the owner directly instead.
