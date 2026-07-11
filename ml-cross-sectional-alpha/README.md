# ML Cross-Sectional Alpha with Purged CV

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Gracie666-tung/quant-projects/blob/main/ml-cross-sectional-alpha/ml_cross_sectional_alpha.ipynb)

Machine learning applied where it actually sits in quant finance: **cross-sectional
ranking**, not price prediction. Gradient boosting ranks ~100 US large caps monthly
from 14 price/volume features; the substance is the validation methodology
(López de Prado):

- **Purged & Embargoed K-Fold**, implemented from scratch, with a split-visualization
  chart (train / test / purged bands).
- **The money experiment**: same model, same data — naive shuffled CV vs purged CV.
  The gap between the two IC numbers is the leakage you would have shipped.
- **Walk-forward yearly retraining** for all final numbers (CV selects settings;
  walk-forward reports results).
- **Deflated Sharpe Ratio** with an honest trial count, plus a chart of how
  credibility decays as the number of attempted configurations grows.

![Same model, same data — only the validation scheme differs](assets/headline.png)

## Headline result (real data, run 2026-07-11): the framework said **no**

- Naive shuffled CV reports IC 0.019; purged CV reports 0.012 — a **1.5× leakage
  inflation** from the validation scheme alone.
- Walk-forward OOS (2018–2026): monthly rank-IC **0.006** (t-stat 0.44), long-short
  net of 20 bps costs **−1.4% p.a.**, Deflated Sharpe Ratio **3%**.
- Conclusion, reported as-is: **14 price/volume features carry no exploitable alpha
  in mega-cap monthly cross-sections** — and the pipeline's job is precisely to say
  so instead of manufacturing a Sharpe. Every guardrail (purging, walk-forward,
  costs, DSR) pushed the answer toward honesty. The roadmap below is where signal
  would realistically come from.

## Known limitations

- No factor neutralization yet — the long-short return may partly be implicit
  momentum/beta exposure rather than incremental alpha (top roadmap item).
- Current-constituent universe → survivorship bias (methodology comparisons are
  less affected than absolute numbers).
- Features are price/volume only; label horizon h=1 keeps purging mild by design
  (h=3 overlapping labels make the leakage demo far more dramatic).
- Linear 20 bps costs; no market-impact / capacity analysis.

## Roadmap

Prediction neutralization vs known factors → CPCV + seed-stability distribution →
risk-model-constrained portfolio construction and AUM capacity scan.
