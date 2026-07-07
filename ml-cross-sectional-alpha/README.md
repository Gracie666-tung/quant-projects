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

<!-- TODO: after first real-data run, embed the naive-vs-purged IC comparison bar -->

## Headline result

<!-- TODO: fill after first real-data run: OOS monthly rank-IC (mean / IR / t-stat),
     decile monotonicity, net long-short Sharpe after 20 bps, DSR at your true N_TRIALS -->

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
