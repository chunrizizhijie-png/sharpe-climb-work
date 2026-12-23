# Review candidate: two-week memory for drift observations

**Do not submit on this evidence.** Reference campaign head: `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`. One mechanism, one constant in `strategy/drift-phases.js` (plus its introductory comment). Copy the file over the matching upstream path for evaluation. This review branch is not a campaign submission.

## Hypothesis

The head discounts old slow-drift observations by exp(-0.0005 * age), a half-life of 57.8 days. DESIGN describes slow drifts as persisting for weeks. A fixed 14-day half-life is a deliberately coarse, prespecified interpretation of that timescale, not a value fitted to public path IDs. At age 14 days an observation now has 50% weight rather than 85%. Both its score and information are discounted as before; there is less evidence to support a fading drift, especially late in a prefix. No change to exposure floors, costs, pair, fills, rebalance schedule or optimizer.

## Public test

On a clean official checkout at the head above and an unmodified copy of its baseline strategy, overlay this branch's strategy file into the candidate tree, then run:

```sh
node tools/backtest.mjs --candidate strategy --head ../unchanged-head/strategy --json
```

32 public sample paths; 168 warm-up + **336 scored** hours per path (10,752 scored hours total). The private check has different seeds, a different prior, 256 paths and 504 scored hours/path.

| Metric | Head | Candidate |
|---|---:|---:|
| Pooled annualized net Sharpe | 6.700119 | 6.848664 |
| Turnover (weight fraction/hour) | 0.00297037 | 0.00279592 |
| Mean gross | 0.546611 | 0.521154 |
| Invested share | 99.4234% | 99.4234% |
| Mean costs/path | 0.00638279 | 0.00597769 |

- Paired pooled delta +0.148545; correlation 0.998256; turnover -5.87%; double-cost pooled delta +0.160010; both arms deterministic.
- 20/32 path Sharpes improved; mean paired path delta +0.2372, median +0.0735, p10/p90 -0.1362/+0.3936, range -0.3946 to +4.8316. The positive outlier makes the per-path mean flattering; pooled delta is the scoring quantity. First/last 16 path pooled deltas +0.1134/+0.1864, not independent holdouts.
- **Fails the public gain test**: required margin 0.335006, cluster SE 0.046355, t=-4.0224, class none. Both exposure floors pass but mean gross has only 0.0212 room; recheck after rebasing. Shorter memory also changes posterior shrinkage: the test does not identify a physical market half-life.
- An independent repeat matched the candidate Sharpe; official code-quality gate on the one-line functional change: pass, 0 warnings/errors. This is an exploratory paired result, not confirmation on the private prior or live markets.

This mechanism was compared alongside other distinct drift hypotheses, not selected via a half-life grid. Do not use a scarce desk check solely on this result.
