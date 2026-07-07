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

<!-- TODO: after first real-data run, embed the bootstrap weight-instability boxplot -->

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

## Headline result

<!-- TODO: fill after first real-data run: net Sharpe / Calmar / turnover table,
     and whether the HRP–Markowitz Sharpe difference is distinguishable from noise -->

## Known limitations

- Weights are held fixed within each quarter (no intra-period drift) → turnover
  slightly understated.
- BL views are static demo values; market weights are approximate.
- Linear cost model; common-sample start truncates pre-2006 history; RF = 0.

## Roadmap

CVaR optimization + Michaud resampling → regime-conditional allocation (HMM) →
full sensitivity cube (lookback × cost × cap × linkage) with a decision table.
