# Robust common-factor witness

**REVIEW ONLY. Not submitted.** Official comparison base: `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`. The public paired acceptance test did not pass. Shizi reviews and makes any submission decision; recheck the official head first. No private/hidden data or score.

**Hypothesis.** A single asset with a fat-tailed idiosyncratic shock can contaminate the precision-weighted market estimate used by GARCH. Reduce the influence of that asset in the factor update without dampening coherent moves shared across many assets.

**One change.** Begin with the existing linear market estimate. Make one Student-t reweighting pass on each asset residual with standardized weight 9 / (8 + e^2 / v), using the existing eight-degree-of-freedom modelling convention from the drift sleeve. Recompute the conditional common-factor moments and leave the GARCH recursions, alpha and optimizer unchanged. No half-life search or cost-parameter tuning.

**Public test.** Unmodified official `node tools/backtest.mjs --candidate <candidate-strategy-dir> --head <pinned-head-strategy-dir> --json`; all 32 published paths, 10,752 scored hours. For reproduction, make two disposable official checkouts at the base above and overlay only `strategy/volatility.js` onto the candidate. Keep the head untouched. The work branch is an overlay, not a complete strategy by itself.

| Public metric | Head | Candidate |
|---|---:|---:|
| Pooled Sharpe | 6.700119 | 6.766147 |
| Average gross | 0.546611 | 0.545752 |
| Invested share | 99.4234% | 99.4234% |
| Turnover/hour | 0.002970371 | 0.002976198 |
| Cost/path | 0.006382792 | 0.006391437 |
| Path Sharpe p10 / median / p90 | -4.0353 / 5.6342 / 14.3374 | -3.6540 / 5.5651 / 14.3752 |

Paired gain: **+0.066028** (cluster SE 0.028964); gain at doubled costs **+0.065262**. Turnover ratio 1.001962x (+0.196%); return correlation 0.999620. Margin required: **+0.335006**, margin-adjusted t=-9.2868 vs public critical 4.2155. Deterministic on both passes; exposure floors pass; static quality gate passes. These are public in-sample diagnostics, not evidence of a private pass.

**Limitation.** The preliminary factor fit can partially absorb a single dominant outlier before downweighting. This is one robust reweighting pass, not an exact Student filter.

<details><summary>Unmodified official backtest / static gate outputs</summary>

```json
{"in_sample":true,"samples":32,"candidate":{"hours":10752,"sharpe":6.76614738332637,"mean_gross":0.5457518741629512,"invested_share":0.9942336309523809,"turnover":0.002976198288690475,"cost_per_path":0.006391436772302875,"path_sharpe":{"p10":-3.654043046417333,"median":5.565090982743531,"p90":14.375165815031787},"deterministic":true},"floors":{"mean_gross":0.5457518741629512,"invested_share":0.9942336309523809,"pass":true},"head":{"hours":10752,"sharpe":6.700119219682265,"mean_gross":0.5466105517113062,"invested_share":0.9942336309523809,"turnover":0.002970371093750003,"cost_per_path":0.006382791527162349,"path_sharpe":{"p10":-4.035264272448107,"median":5.634189783788337,"p90":14.337414383146129},"deterministic":true},"test":{"paths":32,"hours":10752,"df":31,"alpha":0.0001,"critical":4.215502580843804,"far":false,"sharpe_candidate":6.76614738332637,"sharpe_head":6.700119219682234,"rho":0.9996203433097041,"delta":0.06602816364413577,"se":0.02896355900161484,"margin":0.33500596098411173,"t":-9.286766081646917,"accept":false,"issue":null},"costs":{"delta_stress":0.06526153623021802,"turnover_ratio":1.0019617733800108,"retest":false,"pass":true},"peek":{"ic_hour":0.005523303472017962,"ic_day":0.006779068727794215,"hit_rate":0.5044642857142857,"hit_hours":10752},"shrunk":0.06515365795566687,"class":null,"check_critical":4.25}
```

```json
{"ok":true,"failures":[],"eslint":{"files":1,"errors":0,"warnings":0},"silencers":0,"bans":0,"depcruise":{"modules":17,"violations":0},"duplication":{"new_lines":11,"duplicated_new_lines":0,"ratio":0,"applied":false,"clones":0,"ok":true}}
```

</details>
