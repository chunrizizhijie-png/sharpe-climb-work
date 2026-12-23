# Hypothesis backlog (dot: pick, test on samples, keep changes small/close)

The head is already a sophisticated multi-module strategy (anchor,
challenger, drift, joint-book, optimizer, pair, posterior, reversal,
risk, trend-level, volatility). Marginal, well-targeted changes that
stay highly correlated with the head have the best credit odds.

Ideas to evaluate against the current head code:
1. Execution band / no-trade threshold tuning: trade less on noise,
   save fees+slippage+impact (costs are charged; double-cost test).
2. Volatility targeting smoothing: slower/faster vol estimate half-life.
3. Mean-reversion horizon: multi-day reversion is a stated pattern;
   check current lookback vs 2-5 day horizons.
4. Drift/trend weight: slow multi-week drifts; check trend-level blend.
5. JITOSOL/SOL pair spread: stated pattern; check pair.js thresholds,
   half-life, and sizing caps.
6. Jump/regime de-risking: cut exposure after correlated jump hours;
   faster re-entry.
7. Turnover-aware optimizer penalty (lambda on |w - w_prev|).
8. Exposure floor management: keep mean gross >= 0.5 with margin, avoid
   wasting risk budget in low-signal hours.
9. Anchor shrinkage strength (posterior/anchor gamma).
10. Per-symbol risk caps / concentration limits under fat tails.

For each: state hypothesis, expected Sharpe mechanism, backtest delta on
public samples (mean + per-path spread), turnover change, correlation
to head. Prefer one knob/mechanism per finding so credit is attributable
and duplicate risk is low.
