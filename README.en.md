**[中文](README.md) · [English](README.en.md)**

# Action Bias vs. Utility Theory in Stock Exchange Market
### A Measure of "Degree"

**Author:** Quan Zhong
**Supervisor:** Dr Dunli Li
**Degree:** BSc in Economics, Department of Economics, University College London
**Date:** April 2025
**Word count:** 7,824

📄 **[Read the dissertation (PDF)](./QuanZhong_ActionBias_BScDissertation_UCL_2025.pdf)**

---

## Abstract

Classical expected utility theory assumes individuals maximise expected returns. Extensive
empirical evidence shows that actual investor behaviour deviates from that assumption.
Behavioural economics offers an alternative account, with cognitive biases and decision-making
heuristics doing the explanatory work. Among these, **action bias** — the tendency to act even
absent a clear rational incentive — has drawn increasing attention.

This dissertation asks whether investor decisions in the Chinese stock market are better
explained by behavioural models than by classical utility-based frameworks, and it quantifies
the size of the divergence.

**Method.** Daily trading data from the Shanghai Stock Exchange Composite Index (SSEC),
29 December 2014 to 27 December 2024. A **probit** model is estimated for the probability of
investor action. The behavioural variables are a bright-line indicator (BL), investor experience
(exp) and lagged action (lag_action); lagged profit (lag_profit) serves as the proxy for marginal
return under utility theory. Control variables include lagged price levels and trading volume.
Pre-processing covers log-transformation, centring and lag generation, followed by robustness
checks for multicollinearity and residual autocorrelation.

**Conclusion.** Behavioural indicators carry substantially more explanatory power than marginal
profit. The psychological threshold moves action probability; experience dampens it; inertia
dominates. The traditional utility framework does not adequately describe observed decisions.

**Keywords:** Behavioural Economics, Probit Regression, Stock Market Decision-Making

---

## Contents

| Chapter | Title | Page |
| --- | --- | --- |
| 1 | Abstract | 6 |
| 2 | Introduction | 7 |
| 3 | Literature Review | 9 |
| 3.1 | Historical path | 9 |
| 3.2 | Action bias, model, relations and determinants | 10 |
| 3.3 | Why action bias in the stock market | 14 |
| 3.4 | Research gap | 15 |
| 3.5 | Conclusion | 16 |
| 4 | Theoretical model construction | 17 |
| 4.1 | Traditional Utility model (TU) | 17 |
| 4.2 | Action Bias model (AB) | 17 |
| 5 | Regression | 19 |
| 5.1 | Data | 19 |
| 5.2 | Regression design | 22 |
| 5.3 | Regression result | 24 |
| 6 | Real-world application | 31 |
| 7 | Conclusion | 33 |
| — | References | 36 |
| — | Appendix | 39 |

## Headline results

Two utility specifications are compared on the same sample. The behavioural one writes
utility as a weighted sum of the three drivers; the classical one takes expected return and
its variance.

**The psychological threshold moves action.** The bright-line coefficient is positive and
significant, between 0.162 and 0.213 (p < 0.05): the closer the price sits to a psychologically
salient boundary, the more likely the investor acts. Marginal effect **+7.43%** (p = 0.020).

**Experience restrains.** The experience coefficient is negative throughout, between −0.0515
and −0.115 (p < 0.01). Marginal effect **−2.67%** (p = 0.000): more experienced investors
trade less impulsively.

**Inertia dominates everything.** Lagged action enters at about 0.70 (p < 0.01) and its
marginal effect is **+24.3 percentage points** (p = 0.000). Alone it explains more than the
other two combined.

**Marginal profit explains almost nothing.** Used alone, lagged profit is positive and
marginally significant (0.00424, p < 0.05). Once a loss indicator is controlled for, the
coefficient collapses to 0.00243 and loses significance — the earlier result was partly picking
up loss aversion. Marginal effect **0.05%, p = 0.418**, indistinguishable from the zero line.

Taken together, the three behavioural variables dominate a framework in which agents
maximise marginal profit. The dissertation supplies a quantitative measure of that gap rather
than only a qualitative claim.

## Repository contents

```
.
├── QuanZhong_ActionBias_BScDissertation_UCL_2025.pdf   # full dissertation
├── README.md                                           # this file
└── LICENSE
```

## Citing

```bibtex
@bachelorthesis{zhong2025actionbias,
  author  = {Zhong, Quan},
  title   = {Action Bias vs. Utility Theory in Stock Exchange Market:
             A Measure of "Degree"},
  school  = {University College London},
  type    = {BSc dissertation},
  year    = {2025},
  note    = {Supervisor: Dunli Li}
}
```

## Related work

Later MSc dissertation by the same author, which formalises the bright line as a cost
discontinuity and extends it to a population and to a market:
[ucl-msc-dissertation-2026](https://github.com/SketchySaturn92-Tyq/ucl-msc-dissertation-2026).

The myopic case analysed there (h = 1) is the same mechanism this dissertation measures
empirically.

## Licence

Copyright © 2025 Quan Zhong. All rights reserved. See [LICENSE](./LICENSE).
