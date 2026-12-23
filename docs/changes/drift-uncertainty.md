# Persistent uncertainty in the slow-drift forecast

**REVIEW ONLY. Not submitted.** Official comparison base: `aafda5b4c6c7b2895965ceee9ff869ad481bce4e`. The public paired acceptance test did not pass. Shizi reviews and makes any submission decision; recheck the official head first. No private/hidden data or score.

**Hypothesis.** Process volatility alone understates the risk of holding an uncertain mean forecast over many hours. An error in a persistent drift does not average out like independent hourly shocks.

**One change.** Read the diagonal second moments from the existing posterior and mix them across the existing drift strengths, including the point mass at no drift. Propagate the JITOSOL/SOL covariance through the existing pair blend. Add H times each estimated drift variance to the process-risk penalty, using the existing holding horizon H. The alpha forecast, reference penalty, gross cap, and execution costs are unchanged. No new fitted constants.

**Public test.** Unmodified official `node tools/backtest.mjs --candidate <candidate-strategy-dir> --head <pinned-head-strategy-dir> --json`; all 32 published paths, 10,752 scored hours. For reproduction, make two disposable official checkouts at the base above and overlay only `strategy/drift-phases.js`, `strategy/joint-book.js` onto the candidate. Keep the head untouched. The work branch is an overlay, not a complete strategy by itself.

| Public metric | Head | Candidate |
|---|---:|---:|
| Pooled Sharpe | 6.700119 | 6.768915 |
| Average gross | 0.546611 | 0.532778 |
| Invested share | 99.4234% | 99.4234% |
| Turnover/hour | 0.002970371 | 0.002824216 |
| Cost/path | 0.006382792 | 0.006037593 |
| Path Sharpe p10 / median / p90 | -4.0353 / 5.6342 / 14.3374 | -3.7098 / 5.8073 / 14.6571 |

Paired gain: **+0.068796** (cluster SE 0.041426); gain at doubled costs **+0.083092**. Turnover ratio 0.950796x (-4.920%); return correlation 0.999167. Margin required: **+0.335006**, margin-adjusted t=-6.4261 vs public critical 4.2155. Deterministic on both passes; exposure floors pass; static quality gate passes. These are public in-sample diagnostics, not evidence of a private pass.

**Limitation.** This is a diagonal predictive-risk approximation; cross-asset errors in portfolio drift and uncertainty in the separate pair reversion overlay are not fully represented. The holding horizon is the head model's cost-amortization horizon, not realized holding time.

<details><summary>Unmodified official backtest / static gate outputs</summary>

```json
{"in_sample":true,"samples":32,"candidate":{"hours":10752,"sharpe":6.768915362878388,"mean_gross":0.5327784173177061,"invested_share":0.9942336309523809,"turnover":0.0028242158668154785,"cost_per_path":0.006037593373041056,"path_sharpe":{"p10":-3.7097560741498286,"median":5.8073296340558525,"p90":14.65706682985499},"deterministic":true},"floors":{"mean_gross":0.5327784173177061,"invested_share":0.9942336309523809,"pass":true},"head":{"hours":10752,"sharpe":6.700119219682265,"mean_gross":0.5466105517113062,"invested_share":0.9942336309523809,"turnover":0.002970371093750003,"cost_per_path":0.006382791527162349,"path_sharpe":{"p10":-4.035264272448107,"median":5.634189783788337,"p90":14.337414383146129},"deterministic":true},"test":{"paths":32,"hours":10752,"df":31,"alpha":0.0001,"critical":4.215502580843804,"far":false,"sharpe_candidate":6.768915362878376,"sharpe_head":6.700119219682234,"rho":0.999167141401215,"delta":0.06879614319614191,"se":0.04142625458149198,"margin":0.33500596098411173,"t":-6.426113595770361,"accept":false,"issue":null},"costs":{"delta_stress":0.08309208428022608,"turnover_ratio":0.9507956338377883,"retest":false,"pass":true},"peek":{"ic_hour":0.00678502542515507,"ic_day":0.025726847419969636,"hit_rate":0.5192522321428571,"hit_hours":10752},"shrunk":0.0669576108658828,"class":null,"check_critical":4.25}
```

```json
{"ok":true,"failures":[],"eslint":{"files":2,"errors":0,"warnings":0},"silencers":0,"bans":0,"depcruise":{"modules":17,"violations":0},"duplication":{"new_lines":27,"duplicated_new_lines":0,"ratio":0,"applied":true,"clones":0,"ok":true}}
```

</details>
