# Risk budget from agreement of two return views

**REVIEW ONLY — public paired gain below the required margin.** For Shizi to inspect; no desk submission is represented by this branch.

Campaign base: `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`. One code change: `strategy/joint-book.js`. This branch overlays changed files on the official baseline; the framework itself is not a standalone strategy checkout.

## Hypothesis and mechanism

The joint model predicts returns directly, whereas the reference book implies returns via its covariance. Their directional agreement can be an imperfect confidence indicator. This changes only the model-risk aversion in the existing joint solver; forecasts, fees, reference aversion and constraints are unchanged.

Compute the cosine of the two return vectors after scaling each component by its marginal forecast standard deviation. Shrink the cosine halfway toward zero, then multiply core risk aversion by one minus that quantity. Both vectors are inferred from the same past bars: agreement is not independent confirmation. The half-weight is an assumption, not a statistically fitted confidence level.

## Public in-sample check

Unmodified official `tools/backtest.mjs`, all 32 published paths, 10752 scored hourly observations pooled, fresh strategy per path, each arm repeated twice. No threshold/parameter grid search for this candidate.

| Metric | Official head | Candidate |
|---|---:|---:|
| Annualized Sharpe | 6.700119 | 6.743187 |
| Turnover / scored hour | 0.002970371 | 0.003251327 |
| Mean gross exposure | 0.546611 | 0.596941 |
| Invested share | 0.994234 | 0.994234 |
| Cost per path | 0.00638279 | 0.00695920 |

Paired gain +0.043068; clustered SE 0.081640; required public margin 0.335006; t = -3.575902 (public critical 4.215503); paired return correlation 0.996439. Turnover change +9.459%; doubled-cost Sharpe gain +0.088992. Gross/invested floors pass, both arms deterministic. Official static gate passed: 0 errors and 0 warnings; no policy refusals. **Official public paired decision: not accepted.**

Turnover grew 9.46% and the individually computed 10th percentile of per-path Sharpe worsened from -4.035 to -4.555. This is an exploratory directional mechanism, not demonstrated out-of-sample improvement. No hidden paths were used. Several independent mechanisms were investigated; these public results are exploratory, not held-out.

## Reproduce

In an official checkout at the above SHA, use an unmodified baseline directory and a second copy with ONLY this branch's joint-book.js overlaid. Run:

`node tools/backtest.mjs --head <baseline>/strategy --candidate <candidate>/strategy --json`

Recheck the official campaign HEAD before comparing to any later strategy.
