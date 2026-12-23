# Risk-scaled cube-root no-trade band

**REVIEW ONLY — below the economic acceptance margin; not a submission recommendation.**
Official strategy base: `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`. The only strategy change is `strategy/joint-book.js`. This branch is a standalone overlay; do not combine with other candidate branches.

## Mechanism
With proportional costs and diffusion in target risk weights, a small-cost no-trade width scales approximately with the cube root of cost in risk units. At each decision the candidate measures each leg's fee divided by its forecast volatility, computes their geometric mean, and scales its execution penalty by (mean / per-leg value)^(2/3). This retains the incumbent absolute fee scale at the centre, changing relative execution bands only. Signals, forecast covariance, gross limit and cadence are unchanged. Equal diffusion of target weights in risk units is a simplifying assumption, not a measured fact.

## Verified public backtest
32 public synthetic paths, 10,752 scored hourly returns; incumbent pooled Sharpe 6.700119, turnover 0.002970371/hour, costs/path 0.00638279, mean gross 0.546611, invested 99.4234%. Improvements below are paired to that head, not standalone double-cost Sharpes.

|Candidate Sharpe|Delta|Delta, double costs|Turnover/hour vs head|Costs/path|Mean gross|Invested|Hourly return correlation|Paired SE|Margin-adjusted t|
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
|6.796577 | +0.096458 | +0.064131 | 0.002942802 (-0.93%) | 0.00661332 | 0.562007 | 99.0885% | 0.996088 | 0.081292 | -2.93447|

Public practical margin = +0.335006, critical paired t = 4.21550 (official check: 4.25). The candidate does **not** clear either threshold. Both arms deterministic across the official repeat. Exposure floors and double-cost test passed. Official code-quality gate passed: 0 ESLint errors/warnings, no banned globals or dependency violations, zero duplicated new lines.

19/32 path-level Sharpe deltas were positive; mean -0.07348, median +0.03800, range [-6.7833, +3.3341]. Turnover fell slightly, but realized fees rose, as trading shifted across instruments. The pooled gain does not establish consistent outperformance.

Reproduce in an isolated checkout of the official base by overlaying only this strategy file, retaining another unmodified checkout of the same base for comparison. Run `node tools/backtest.mjs --head <unmodified-checkout>/strategy --json`. In-sample evidence only; the desk's private check has not been run. Release/submit decisions belong to Shizi.
