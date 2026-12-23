# Cross-regime continuation value of existing inventory

**REVIEW ONLY — below the economic acceptance margin; not a submission recommendation.**
Official strategy base: `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`. The only strategy change is `strategy/joint-book.js`. This branch is a standalone overlay; do not combine with other candidate branches.

## Mechanism
Current inventory may save an upcoming fee if it is already positioned near the target after a liquidity-regime switch. Estimate switch frequency from this path's already closed hourly transitions (one prior exit in HOLD hours); compare the marginal value of current holdings under current and alternate regimes. Bound each marginal by the one-way fee per hour, and add only the probability-weighted difference to current expected return. This is a local continuation-price approximation, not a blanket entry/liquidation penalty or a two-stage global optimum. Reference-weight changes, future diffusion and the future gross-constraint multiplier are not forecast.

## Verified public backtest
32 public synthetic paths, 10,752 scored hourly returns; incumbent pooled Sharpe 6.700119, turnover 0.002970371/hour, costs/path 0.00638279, mean gross 0.546611, invested 99.4234%. Improvements below are paired to that head, not standalone double-cost Sharpes.

|Candidate Sharpe|Delta|Delta, double costs|Turnover/hour vs head|Costs/path|Mean gross|Invested|Hourly return correlation|Paired SE|Margin-adjusted t|
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|6.762786 | +0.062667 | +0.127713 | 0.002697040 (-9.20%) | 0.00579914 | 0.527006 | 99.4234% | 0.998162 | 0.035805 | -7.60624|

Public practical margin = +0.335006, critical paired t = 4.21550 (official check: 4.25). The candidate does **not** clear either threshold. Both arms deterministic across the official repeat. Exposure floors and double-cost test passed. Official code-quality gate passed: 0 ESLint errors/warnings, no banned globals or dependency violations, zero duplicated new lines.

19/32 path-level Sharpe deltas were positive; mean -0.00275, median +0.04663, range [-1.75423, +0.48031]. Turnover and paid costs fell but gross exposure also fell; private improvement is unproven.

Reproduce in an isolated checkout of the official base by overlaying only this strategy file, retaining another unmodified checkout of the same base for comparison. Run `node tools/backtest.mjs --head <unmodified-checkout>/strategy --json`. In-sample evidence only; the desk's private check has not been run. Release/submit decisions belong to Shizi.
