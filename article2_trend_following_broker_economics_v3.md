# Donchian 55/20 Passed on ETFs and Failed on Broker Swaps: Execution Economics of Multi-Week Trend Following

**Author:** [Zahra Moradi (@Zahraaa88)](https://github.com/Zahraaa88)
**Date:** December 2026
**Status:** Research audit. No live capital was deployed. Educational only. Not financial advice.

---

## Summary

We tested a classic Turtle System 2 rule (Donchian 55/20 entry, 2.0 × ATR(20) stop, next-day open execution, 0.5% risk per trade) over 19.7 years of adjusted ETF data. On a pre-locked five-ETF basket, the strategy cleared the pre-registered gate by a narrow margin (Sharpe 0.302 against a 0.30 threshold, max drawdown −19.87%).

The gate pass did not survive the broker. Using live swap rates from a LiteFinance MT5 demo account, the shared-equity simulation using ETF price proxies returned −39.7% with a Sharpe of −0.286. Overnight financing on a 30-day average holding period consumed a large share of the account. A crypto extension showed a different failure: a Sharpe of 0.384 came with a −46.3% drawdown, far beyond the −15% gate.

The main lesson is that holding horizon has to match the economics of the instrument. The tested portfolio failed under the sampled demo financing schedule.

## Scope

This article covers one study: a Donchian 55/20 audit by Zahra Moradi, using ETF data, a broker swap audit, and an 11-coin crypto extension. It is not the same as Gueta Research #001 or #002. See *Related work* below.

## Why this matters

Trend following is often presented as a robust strategy class. Its backtests usually use adjusted index or futures prices with no financing cost. Retail accounts, however, typically trade CFDs, where overnight financing can be large. A signal that looks viable on a total-return ETF series can be unviable on the instrument a retail account actually holds.

## Phase 1: ETF backtest (2007–2026)

- **Window:** 2007-04-02 to 2026-12-04, 4,952 trading days.
- **Data:** Adjusted total-return ETFs, which avoid futures roll gaps.
- **Official basket:** GLD, DBC, DBA, SPY, EFA. Locked before testing because these are the instruments the broker lists. TLT and VNQ were kept as a diagnostic seven-ETF benchmark.
- **Costs:** 10 bps per side plus a 1% short-side assumption.

| Portfolio | Net return | Sharpe | Max DD | Trades |
|---|---|---|---|---|
| Official 5-ETF, combined L+S | +49.94% | 0.302 | −19.87% | 452 |
| Official 5-ETF, long-only | +73.06% | 0.487 | −10.55% | 259 |
| Official 5-ETF, short-only | −14.10% | −0.130 | −24.72% | 193 |
| Official 5-ETF, CFD stress (20 bps + 2.5% financing) | −0.59% | 0.035 | −29.27% | 457 |
| Diagnostic 7-ETF, combined L+S | +35.63% | 0.211 | −25.30% | 629 |

Three observations matter:

1. **The result depends on the regime.** More than half of the total gain came in the 2007–2009 GFC. The following decade was nearly flat.
2. **Long-only carried the return.** Short-only lost money, so the combined result behaves more like a long-only bet than a balanced trend system.
3. **The pass was marginal.** A Sharpe of 0.302 against a 0.30 gate, with a combined-portfolio p-value of 0.0665, is not a confident result.

## Phase 2: broker swap audit

We queried live contract specifications and re-ran the five-asset portfolio with the broker's overnight financing rates.

| Instrument | Swap long (per year) | Swap short (per year) | Exact CFD return | Exact Sharpe |
|---|---|---|---|---|
| Gold (XAUUSD) | −8.64% | +0.33% | +5.05% | +0.094 |
| Crude (USCRUDE) | +0.38% | −66.81% | −21.79% | −0.417 |
| Corn (CORN) | −3.79% | −3.43% | −8.44% | −0.189 |
| S&P 500 (SPX) | −9.80% | −0.52% | −15.35% | −0.359 |
| DAX (FDAX) | −2.88% | −4.31% | −3.95% | −0.062 |
| **Portfolio** | | | **−39.71%** | **−0.286** |

The five standalone simulations each started with $100,000 and paid $94,497.38 in swaps in total. The shared-equity portfolio started with $100,000 across all five assets and paid $88,022.35. These figures describe separate simulations.

At a 30-trading-day average holding period, a financing cost of −3% to −67% per year exceeds the strategy's gross annual return of roughly 2% to 5%.

The **Reduced-swap sensitivity** scenario gave a Sharpe of 0.151, still well below the gate.

The ETF prices are dividend-adjusted, so the CFD results are if anything optimistic. CFDs on these underlyings do not pay dividends on the same basis.

## Phase 3: crypto extension (2018–2026)

Crypto volatility is roughly four times that of gold, so a −25% annual swap is smaller in volatility-normalized terms than the gold swap. We tested the rule on 11 crypto CFDs selected mechanically (spread ≤ 30 bps, missing bars ≤ 5%).

| Portfolio | Net return | Sharpe | Max DD | Trades |
|---|---|---|---|---|
| Combined L+S, full costs | +56.53% | 0.384 | −46.32% | 528 |
| Long-only, full costs | +61.10% | 0.405 | −45.18% | 277 |
| Zero-swap counterfactual | +93.15% | 0.531 | −42.63% | 528 |

This is the most instructive result. Removing swap costs entirely still leaves a −42.6% drawdown. The zero-swap run still breached the drawdown gate. Its ending equity was about $36,618 above the full-cost run. Recorded swaps were $28,649.03. The remaining roughly $7,969 cannot be allocated trade by trade from the saved outputs.

- Average correlation to BTC was 0.618.
- Ranked by dollar net PnL, the five most profitable trades produced $55,323.69, or 97.9% of the $56,532.05 total.
- No individual symbol survived Holm-Bonferroni correction.
- The peak-to-trough drop ran from May 2021 to October 2024.

## Related work

- **Gueta Research #001 and #002** are separate studies by Gueta Quant. They test simple trading strategies (13 on EURUSD in #001; the same method on five markets in #002) through a pre-registered funnel, and both report zero survivors. Neither uses the ETF basket, the broker swap audit, or the crypto universe in this article. Repository: https://github.com/guetaquant-byte/guetaquant-research
- The shared "no survivors" outcome comes from separate designs and data, so it should not be read as one result confirmed twice.

## Limitations

- **Survivorship bias.** The crypto universe was built from the broker's current tradeable list. The filter excludes delisted coins. The effect on returns and drawdown was not estimated.
- **Instrument mismatch.** The ETF backtest used adjusted fund prices. The broker test used CFDs on different underlying contracts, so the two are not like-for-like.
- **Account size.** Backtests assume $100,000. On a $1,000–$5,000 account, minimum lot sizes (0.01 BTC is roughly $472) make volatility-normalized sizing across 11 coins impractical.
- **Drawdown attribution.** The crypto drawdown has not been decomposed by symbol, so the split between correlated positions and a multi-year grind is unknown.

## Takeaways

1. **Holding horizon has to match financing.** A strategy that holds for about a month needs an instrument whose carry does not dominate expected drift.
2. **A passing gate on a favorable instrument is not evidence of a tradeable strategy.** The ETF pass was real within its own assumptions, and it still did not survive the broker.
3. **Correlation and concentration can dominate even after costs are removed.** The crypto result stayed outside the drawdown gate in the zero-swap case.

## Next steps (not yet tested)

Any follow-up should be pre-registered on a fresh out-of-sample window. Candidate directions include filtering entries by expected swap drag, testing exchange-listed futures where financing is closer to the risk-free rate, and imposing portfolio-level correlation caps. None of these has been validated.

## Reproducibility

This article reports results traced to saved study outputs. The original run archive remains private.

---

*Research audit only. Educational only. Not financial advice. No live capital was risked.*
