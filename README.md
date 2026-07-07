# Quant Finance Projects

Research notebooks in quantitative finance — built to be **reproducible in Google Colab
with free data only** (Yahoo Finance, FRED, SEC EDGAR). Every backtest reports
out-of-sample results, states its cost assumptions explicitly, and lists its known
limitations. No cherry-picked Sharpe ratios.

| Project | One-line pitch | Key methods |
|---|---|---|
| [EDGAR Red-Flag Screener](edgar-redflag-screener/) | Accounting warning signals for Dow 30, computed from raw SEC XBRL filings | Altman Z, Beneish M, Piotroski F, event study |
| [Allocation Engine](allocation-engine/) | Five portfolio construction methods in a fair walk-forward horse race | Markowitz + Ledoit-Wolf, Black-Litterman, HRP, risk parity, block bootstrap |
| [ML Cross-Sectional Alpha](ml-cross-sectional-alpha/) | Gradient-boosted stock ranking with leakage-proof validation | Purged & embargoed CV, rank IC, Deflated Sharpe Ratio |

**How the pieces fit together:** the screener's XBRL pipeline produces fundamental
features → the ML project turns features into a ranking signal → the allocation
engine turns signals into portfolios. Data layer, signal layer, portfolio layer.

## Running

Each folder contains one self-contained notebook. Open it in Colab
(badge in each project README) and *Runtime → Run all*. First run of the EDGAR
project takes ~3–5 min (rate-limited SEC API calls, cached afterwards).

```
pip install -r requirements.txt   # for local runs; Colab needs only the per-notebook %pip cell
```

## Methodology commitments

- Out-of-sample only: every headline number comes from walk-forward or held-out data.
- Transaction costs are always included and stated.
- Data limitations (survivorship bias, current-constituent universes) are disclosed
  in each README rather than hidden.
- Multiple-testing awareness: the ML project reports a Deflated Sharpe Ratio with an
  honest trial count.

*All results are research output, not investment advice.*
