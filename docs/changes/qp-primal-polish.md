# One feasible primal coordinate sweep after gross-price solve

**REVIEW ONLY — public paired gain below the required margin.** For Shizi to inspect; no desk submission is represented by this branch.

Campaign base: `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`. One code change: `strategy/joint-book.js`. This branch overlays changed files on the official baseline; the framework itself is not a standalone strategy checkout.

## Hypothesis and mechanism

The negative gross price in the existing joint solver rewards absolute exposure and makes the objective nonconvex. Individual sign choices can jump as the auxiliary market or gross charge is bisected. A feasible coordinate sweep can improve the actual modeled objective without changing forecasts, risk aversion, gross reward or fees.

Visit the eight assets once in fixed universe order, holding the other seven positions fixed. Compute the exact remaining gross budget and the marginal market/pair contribution. Compute the optimum on the nonnegative and nonpositive halves including linear transaction cost, clamp both to the feasible interval, and take the lower modeled loss. In exact arithmetic the old value is feasible, so each move is non-worsening on the objective only; there is no global optimum or realized-Sharpe guarantee.

## Public in-sample check

Unmodified official `tools/backtest.mjs`, all 32 published paths, 10752 scored hourly observations pooled, fresh strategy per path, each arm repeated twice. No threshold/parameter grid search for this candidate.

| Metric | Official head | Candidate |
|---|---:|---:|
| Annualized Sharpe | 6.700119 | 6.724661 |
| Turnover / scored hour | 0.002970371 | 0.002974670 |
| Mean gross exposure | 0.546611 | 0.545764 |
| Invested share | 0.994234 | 0.994234 |
| Cost per path | 0.00638279 | 0.00638994 |

Paired gain +0.024541; clustered SE 0.032586; required public margin 0.335006; t = -9.527660 (public critical 4.215503); paired return correlation 0.999714. Turnover change +0.145%; doubled-cost Sharpe gain +0.023308. Gross/invested floors pass, both arms deterministic. Official static gate passed: 0 errors and 0 warnings; no policy refusals. **Official public paired decision: not accepted.**

A single sweep depends on asset order and can leave joint moves unresolved. Public median Sharpe was virtually unchanged (5.63419), while the per-path 10th percentile changed from -4.035 to -3.693. This is not evidence of a reproducible Sharpe gain. No hidden paths were used. Several independent mechanisms were investigated; these public results are exploratory, not held-out.

## Reproduce

In an official checkout at the above SHA, use an unmodified baseline directory and a second copy with ONLY this branch's joint-book.js overlaid. Run:

`node tools/backtest.mjs --head <baseline>/strategy --candidate <candidate>/strategy --json`

Recheck the official campaign HEAD before comparing to any later strategy.
