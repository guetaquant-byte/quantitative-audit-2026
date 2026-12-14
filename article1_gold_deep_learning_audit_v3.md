# Why a Single Volatility Feature Outperformed a Six-Network Deep Ensemble: A Pre-Registered Audit of Hourly Gold

**Author:** [Zahra Moradi (@Zahraaa88)](https://github.com/Zahraaa88)
**Date:** December 2026
**Status:** Research audit. No live capital was deployed. Educational only. Not financial advice.

---

## Summary

We tested whether a deep sequence ensemble, combined with economic-calendar events and FinBERT headline sentiment, could predict 24-hour symmetric triple-barrier outcomes on hourly XAUUSD. A first single-split run on 2025–2026 looked promising (+21.16% return, Sharpe 2.22, N=64, p=0.0106). A stricter audit followed, with a five-year nested walk-forward, a 96-bar embargo, a virgin out-of-sample period, and adversarial baselines.

The run cleared none of the three gates. The news and sentiment gates were evaluated using a partial calendar. The most important finding is that a single raw feature, `xau_atr14_pct`, with no trained parameters, outperformed the six-network ensemble on volatility prediction. The early headline was exploratory. Thirteen pre-walk-forward configurations remain in saved reports, and the total number tried is unknown.

## Scope

This article covers one study: a gold (XAUUSD 1H) deep learning pipeline, audited by Zahra Moradi. It is not the same as Gueta Research #001 or #002, which test different strategies on different markets with a different harness. See *Related work* below.

## Why this matters

Hourly gold is a common target for deep learning. Promising results are easy to produce by iterating on architecture and feature sets while looking at the same test data. Pre-registration, a locked virgin period, and simple baselines are the controls that stop that from becoming a live strategy.

## Data and protocol

- **Price data:** 46,305 hourly bars (2019–2026). MT5 XAUUSD with five cross-asset companions (XAGUSD, EURUSD, USDJPY, USDX, SPX), aligned to UTC with DST handling.
- **Macro data:** FRED real and nominal yields, plus Yahoo ^TNX and ^VIX, each shifted forward by two days to avoid release-time leakage.
- **Events:** The earlier development snapshot held 79,793 events and 35,277 FinBERT-inferred headlines. Before the walk-forward rebuild, 88 of 96 monthly downloads failed. The run log indicates that the news variants used 6,679 events and 2,998 inferred headlines. The market-only models and ATR baseline excluded these inputs. The later archive contains 80,347 events and 35,521 inferred headlines.
- **Targets:** `y_dir` (direction) and `y_move` (breakout magnitude), using a ±2.0 × ATR(14) triple barrier over a 24-hour horizon.
- **Models:** Three seeds of a multimodal network (variable selection, causal TCN, GRU, attention pooling), blended with three seeds of a PatchTST and iTransformer hybrid.
- **Validation:** Five-year nested expanding-window walk-forward (2022–2026). A 96-bar purge sits between every train, validation, and test boundary. Scalers, weights, thresholds, and filters were fit inside training and validation data only.
- **Virgin period:** 2022–2024, untouched during model iteration.
- **Sizing:** Fixed 1% risk per trade in every variant, so sizing does not confound the comparison.

## Results

**Directional AUC (ensemble), per year:**

| Year | Regime | Dir AUC |
|---|---|---|
| 2022 | Virgin | 0.4763 |
| 2023 | Virgin | 0.4849 |
| 2024 | Virgin | 0.4824 |
| 2025 | Post-iteration | 0.5318 |
| 2026 | Post-iteration | 0.5483 |

Directional AUC stayed below 0.50 in all three virgin years.

**Volatility (`y_move`) AUC, five-year mean:**

| Model | Mean AUC |
|---|---|
| Single raw feature (`xau_atr14_pct`) | 0.6370 |
| Linear regression, 18 volatility and session features | 0.6399 |
| Linear regression, all 96 features | 0.6200 |
| Six-network deep ensemble | 0.6210 |

The raw feature beat the deep ensemble in four of five years. Adding the remaining features degraded even linear performance, which suggests the signal is volatility clustering rather than learnable structure.

**Five-year stitched walk-forward, fixed 1% risk:**
- Unfiltered ensemble: expectancy −0.0187 R, Sharpe −0.155, max drawdown −39.9%.
- Pure higher-|z| selection (frequency-matched): expectancy −0.0206 R, Sharpe −0.163.
- Full meta-filter with FinBERT: expectancy −0.0285 R, Sharpe −0.228.

## Interpretation

**Gate 1 (directional alpha): failed.** Virgin-period evidence does not support directional alpha. The 64-trade development result used an exploratory two-sided one-sample t-test on trade R-multiples (p = 0.01056, from grand_ensemble_meta_news_trades_2026.csv).

**Gate 2 (news meta-filter): failed.** The meta-filter did not beat simply raising the signal threshold. On the virgin period the partial-calendar estimate was lower (−0.0204 R difference, week-paired 95% CI [−0.044, −0.0006]). In three of five folds the filter backed off to `meta_min_prob = 0.0`.

**Gate 3 (FinBERT contribution): failed, with a caveat.** Variants C and D produced identical equity curves, and their expectancy difference was exactly 0.0000 R across 647 trades. The measured increment is specific to the partial-calendar run. A complete-calendar contribution remains untested.

## Related work

- **Gueta Research #001 and #002** are separate studies by Gueta Quant. They test simple trading strategies on EURUSD (#001) and five markets (#002), using a pre-registered funnel. Neither involves this deep learning pipeline. Repository: https://github.com/guetaquant-byte/guetaquant-research
- Both Gueta studies also report zero survivors. The shared outcome is a coincidence of design, not a shared dataset.

## Limitations

- Single instrument and single data feed. Results do not transfer to other gold sources without testing.
- Walk-forward folds overlap in time, so the five yearly results are not fully independent.
- Individual-year confidence intervals are wide. Only 2024 reached a raw p-value of 0.030.
- The FinBERT check described above remains open.

## Takeaways

1. **Walk-forward validation challenged the development result.** Without the virgin period and embargo, this pipeline would have looked deployable on its 2026 headline.
2. **Complexity has to beat a trivial baseline.** A single volatility feature with no training matched or beat a six-network ensemble. Future models should clear that bar out of sample before anything else is considered.
3. **Volatility looks more tractable than direction here.** The next test is whether volatility forecasts can scale position size, rather than forcing a direction classifier.

## Reproducibility

This article reports results traced to saved study outputs. The original run archive remains private.

---

*Research audit only. Educational only. Not financial advice. No live capital was risked.*
