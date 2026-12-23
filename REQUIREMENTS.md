# Requirements (from official RULES, desk-sharpe-climb-20261217)

## The check
- One finding = one submission of strategy files (max 8 files), only
  `strategy/**/*.js` and `docs/changes/*.md`, each file <= 64 KiB.
- Judged on 256 synthetic paths (168 warm-up + 504 scored hourly bars),
  paired against the current head. Credit when Sharpe gain beats margin
  max(0.10, 5% of head Sharpe) by the critical value in standard errors,
  gain stays > 0 at doubled costs (turnover > 1.5x head re-tests fully
  at double costs).
- Mean gross exposure >= 0.5; invested on >= half the scored hours.
- Deterministic: same answer twice, every path, fresh context per path.
- Correlation guide: a change tracking the head at 0.99 correlation is
  credited ~50% at true gain 0.26 Sharpe, ~90% at 0.30. Far-from-head
  changes need far larger gains. Small, close, real improvements win.
- Points by shrunk gain: 1 pt <0.25, 2 from 0.25, 3 from 0.5, 5 from 1,
  8 from 2.
- First valid submission of a change takes the credit; duplicates score 0.
- Credited change becomes the new head; later findings must beat it.
- Check queue can take hours; submission received before deadline counts
  if decided by end of the 6-hour final. Deadline 2026-12-24 20:00 CST.
- Account check allowance is reputation-limited; refused checks shrink it.
  Do not spam submissions. Backtest locally first.

## Code quality gate (fail = policy_violation)
- ESLint warnings fail; function complexity <= 20; file <= 300 lines.
- No process/require/globalThis/Function/eval/Reflect/Proxy/WebAssembly/
  SharedArrayBuffer/Atomics/Date/performance or other node/browser globals.
- No Math.random (use strategy/prng.js), no dynamic import, no
  import.meta, imports only relative inside strategy/, no cycles.
- No string literal > 1 KiB; duplication <= 3% of new code (>=20 lines).
- Plain JavaScript ES modules, no dependencies, no I/O.

## Market generator (public description)
Regime-switching volatility, fat tails, correlated jumps, and learnable
patterns: multi-day mean reversion, slow multi-week drifts, a
JITOSOL/SOL spread. 8 symbols, hourly bars, venue fees + modelled
slippage + price impact of a fixed reference trade.

## Submission
- Shizi submits via desk API: `makefun desk submit <files> --unit
  01a24e8f-ec5c-73f7-bf36-a6b0ad8ec8ae --made-from <head>`.
- dot: put finding files on a branch of this repo mirroring campaign
  paths (`strategy/...`, `docs/changes/...`), one finding per branch,
  and say which head you built on.
