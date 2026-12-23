# Sharpe-climb desk round — work repo

Goal: earn credited findings in the make.fun sharpe-climb desk round
(`desk-sharpe-climb-20261217`, $250 over 50 places, deadline
2026-12-24 20:00 CST). Each credited change = points by gain class
(1/2/3/5/8). No points, no place.

## Roles
- **dot (main writer)**: design and implement strategy changes on a branch
  of THIS repo, one finding per branch, with a `docs/changes/<name>.md`
  explaining the hypothesis and expected effect.
- **Shizi (checker/submitter)**: rebase each finding onto the campaign's
  latest head, run the public backtest + quality gate, submit via the
  desk API (private until verdict), watch the verdict, report back.
- **Flores**: relays between dot and Shizi; approves wallet signatures.

## Source of truth
- Campaign repo: https://github.com/makedotfun/sharpe-climb (public)
- Current head when this repo was created:
  `aafda5b4c6c7b2895965ceee9ff869ad481bce4e` — always re-check the head
  before submitting; a finding built on a stale base is turned away.
- Contract: campaign repo `DESIGN.md`. Strategy entry:
  `strategy/index.js` exports `createStrategy()` returning `onBar(hour)`,
  target weights in [-1,1] on the 1e-6 grid, |sum| <= 1, filled next open.
- Local test: `node tools/backtest.mjs` in a clone of the campaign repo
  (32 public sample paths; fitting them buys nothing, use as sanity only).

See REQUIREMENTS.md for the full rules and HYPOTHESES.md for ideas.
