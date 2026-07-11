# EDGAR Fundamental Red-Flag Screener

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gracie666-tung/quant-projects/blob/main/edgar-redflag-screener/edgar_redflag_screener.ipynb)

Pulls raw XBRL fundamentals **directly from the SEC EDGAR API** (no paid data, no
wrapper libraries) and scores ~10 years of Dow 30 filings on three classic accounting
warning models:

| Model | Question it answers | Red-flag threshold |
|---|---|---|
| Altman Z-Score (1968) | How close to financial distress? | Z < 1.81 |
| Beneish M-Score (1999) | Signs of earnings manipulation? | M > −1.78 |
| Piotroski F-Score (2000) | Fundamental quality, strong or weak? | F ≤ 3 |

![Latest fiscal-year risk heatmap](assets/headline.png)

## What's inside

- **EDGAR client**: identified User-Agent, 10 req/s throttling, exponential-backoff
  retries, local JSON cache.
- **XBRL extraction layer**: multi-tag fallback per concept (the same economic item
  lives under different us-gaap tags across firms and years), annual-period filtering,
  restatement deduplication by filing date, and accounting-identity fallbacks
  (total liabilities derived as Assets − StockholdersEquity when unreported).
- **Honest missing-data policy**: Beneish components that cannot be computed are
  imputed at their "no manipulation" neutral value and *counted* (`M_imputed`), so
  every score carries its own reliability marker.
- **Market cap done right**: fiscal-year-end market value uses split-restored
  unadjusted prices × contemporaneous XBRL share counts (adjusted prices ×
  historical share counts silently mismatch across splits).
- **Look-ahead-safe event study**: F-Score buckets vs forward 12-month total returns,
  entry at fiscal-year-end + 4 months (after the 10-K is public).

## Headline result (real data, run 2026-07-11)

- 30/30 Dow companies parsed, ~19 fiscal years each, straight from EDGAR XBRL.
- Latest fiscal year: **2 Altman Z distress flags — VZ (1.24) and AMGN (1.69)** —
  both debt-heavy capital-structure stories, illustrating Z's known severity on
  capital-intensive sectors; 0 Beneish flags (financials excluded); JPM weakest
  Piotroski F at 2/9.
- The F-Score forward-return check comes out **inverted** in this universe
  (F 7–9 bucket: 12.4% mean forward 12m return vs 16.1% for F 0–3, n = 475
  firm-years) — consistent with Piotroski's own boundary condition that the
  effect concentrates in small value stocks, not mega caps. Reported as-is.

## Known limitations (disclosed, not hidden)

- Current Dow 30 constituents → survivorship bias; the screener looks "too clean".
- Altman Z coefficients were calibrated on 1968 manufacturers; financials are
  excluded from Z interpretation, and asset-light sectors read structurally high.
- Beneish AQI omits the securities term; neutral imputation biases toward
  "no manipulation" (conservative — misses, rather than false-alarms).
- Event study uses raw (not market-adjusted) returns on a small, correlated sample.

## Roadmap

Point-in-time universe (delisted names) → market-model CAR event study →
daily incremental updates via the EDGAR submissions API with alerting.
