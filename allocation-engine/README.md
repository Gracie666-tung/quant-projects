# Allocation Engine — Markowitz vs Black-Litterman vs HRP

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gracie666-tung/quant-projects/blob/main/allocation-engine/allocation_engine.ipynb)

A fair, walk-forward horse race between five portfolio construction methods on a
12-ETF multi-asset universe (equities / bonds / real assets):

Equal Weight · Markowitz max-Sharpe (Ledoit-Wolf shrinkage) · Black-Litterman ·
Risk Parity (ERC) · Hierarchical Risk Parity — all implemented from scratch
(SLSQP optimizers, BL posterior algebra, HRP's cluster → quasi-diagonalize →
recursive bisection), 36-month lookback, quarterly rebalancing, 10 bps costs.

**The thesis in one experiment:** bootstrap-resample the same history 200 times and
re-run max-Sharpe each time — the "optimal" weights swing wildly. Estimation error,
amplified by the optimizer, is the real enemy; shrinkage (LW), Bayesian priors (BL)
and inversion-free allocation (HRP) are three different answers to it.

![Bootstrap weight instability of max-Sharpe portfolios](assets/headline.png)

## What's inside

- Estimation toolbox with covariance condition-number diagnostics.
- Black-Litterman with equilibrium returns reverse-optimized from market weights,
  and explicit view matrices (P, Q, Ω).
- HRP dendrogram + before/after quasi-diagonal correlation heatmaps.
- Walk-forward engine where **every method sees exactly the same data**.
- Weight-stability analysis (stacked-area evolution + per-rebalance turnover) —
  the metric practitioners care about and backtests usually omit.
- Circular block bootstrap on the Sharpe *difference* — if the CI crosses zero,
  the notebook says so.

## Headline result (real data 2007–2026, net of 10 bps, run 2026-07-11)

| Method | CAGR | Vol | Sharpe | MaxDD | Turnover p.a. |
|---|---|---|---|---|---|
| Equal Weight | 6.8% | 9.4% | 0.72 | −19.7% | 0.00 |
| Markowitz (LW) | 7.1% | 7.8% | **0.90** | −17.8% | 0.51 |
| Black-Litterman | **7.9%** | 9.4% | 0.84 | −20.3% | 0.11 |
| Risk Parity | 5.8% | 7.2% | 0.80 | −18.9% | 0.15 |
| HRP | 4.1% | **5.3%** | 0.77 | **−16.2%** | 0.37 |

Two honest takeaways: (1) with LW shrinkage + weight caps + quarterly rebalancing,
Markowitz held up better than its reputation suggests — the "Markowitz always loses"
story is about *naive* implementations; (2) the HRP−Markowitz Sharpe difference is
−0.135 with a block-bootstrap 95% CI of **[−0.41, +0.17] — crossing zero**, so 19 years
of data cannot statistically separate these methods. The bootstrap weight chart above
shows why the choice still matters: stability, not headline Sharpe.

## Known limitations

- Weights are held fixed within each quarter (no intra-period drift) → turnover
  slightly understated.
- BL views are static demo values; market weights are approximate.
- Linear cost model; common-sample start truncates pre-2006 history; RF = 0.

## Roadmap

CVaR optimization + Michaud resampling → regime-conditional allocation (HMM) →
full sensitivity cube (lookback × cost × cap × linkage) with a decision table.
