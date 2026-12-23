# REVIEW ONLY: robust common shocks in the drift fit

For Shizi's review; this is not an official submission. Compared with official head `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`. Copy only `strategy/drift-phases.js` onto that head. The branch does not include the separate `dot/trend` change.

## Hypothesis and edit

Simulated market shocks have fat tails and some jumps hit many symbols together. The head already uses Student weights for each asset's residual, but its common-factor estimate retains a constant Gaussian precision. In an unusually broad move, this can shrink the common shock too far toward zero and assign too much of the move to individual drifts.

Use the existing Student law (8 degrees of freedom) for the common shock in the same three iterations: after estimating the common factor `f`, use precision multiplier `(nu+1)/(nu+f²/mv)` for the next iteration. The robust estimate leaves less of a large broad shock in the asset residuals. This is an approximate mode estimate, not exact integration of the latent factor. The baseline Fisher information approximation, window, phases, priors, pair, portfolio risk and trading logic are unchanged. No added tuning constant.

## Official public replay

32 public paths, 168 warm-up hours then 336 scored hours each (10,752 scored observations). The candidate was run through the unmodified official entry point against the exact official head, then rerun from a clean copy with the same numbers.

| Metric | Head | Candidate |
|---|---:|---:|
| Pooled annualized Sharpe | 6.700119 | 6.737008 |
| Mean hourly turnover | 0.002970371 | 0.002974222 |
| Mean gross | 0.546611 | 0.546305 |
| Invested share | 99.4234% | 99.4234% |
| Mean cost per path | 0.00638279 | 0.00638758 |

- Net Sharpe gain: **+0.036889** at normal costs; **+0.035997** at 2×. Turnover ratio 1.001297 (+0.13%).
- Return correlation with head: 0.999743. Path-cluster SE 0.032035; margin 0.335006; t = −9.306 (public critical 4.2155, desk calibrated critical 4.25). **Did not pass the public gain test.** Exposure and cost checks passed; both arms deterministic in repeat runs.
- 18/32 individual paths improved. Individual path Sharpe deltas: median +0.00488, p10 −0.19147, p90 +0.29021 (ordered observations 4 and 29), min −1.31368, max +4.11408. First/last 16 paths gave pooled gains −0.01048/+0.09096. The public halves are diagnostics, not independent holdouts.
- Official `tools/gate/gate.mjs` submitted-file check on the overlaid official tree: pass; one changed JS file, zero warnings/errors or dependency violations, 17 modules, 5 new lines as counted by the gate, 0 duplicated new lines.
- This candidate is one of several public-sample research hypotheses. A small positive result on both cost settings does not establish a hidden-path gain. No hidden sample accessed and no desk check requested.

## Reproduce

From the clean official repository at the pinned SHA, keep an untouched copy of its `strategy/` directory at `../head/strategy`, overlay the single strategy file above, and run:

```sh
node tools/backtest.mjs --candidate strategy --head ../head/strategy --json
```

