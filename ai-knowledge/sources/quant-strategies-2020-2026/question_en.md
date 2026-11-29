Research task: find non-high-frequency quantitative strategies for the U.S. stock market that have actually worked in RECENT years (focus 2020-2026, including the 2022 bear market, the 2023-2025 AI-led bull market, and rate-shock periods) — not just strategies that worked decades ago.

Investor profile (design everything around this):
- Small capital (roughly USD 10k-25k), one person, trades through a normal retail broker (IBKR), long-only is fine, no HFT: daily/weekly/monthly rebalancing only.
- Risk tolerance: moderate drawdown is acceptable (roughly -20% to -30% max), but a -50% drawdown is not.
- Strategies must be implementable with U.S.-listed stocks and/or ETFs, low turnover preferred, realistic about commissions/slippage/spread costs at small size.

For each candidate strategy, give:
1. Precise rules (universe, signal, rebalancing, position sizing) — precise enough to code and backtest.
2. Evidence it worked in recent years: approximate CAGR / Sharpe / max drawdown ranges for 2020-2026 if known, and the QUALITY of that evidence (peer-reviewed, replicated by practitioners, live ETF track record I can check — name the ticker — vs. a single blog backtest). Flag data-mining/overfitting risk honestly.
3. Why it worked in this regime, and the regime in which it fails.
4. Small-account practicality: is there an ETF-based version? Minimum sensible capital? Cost/turnover burden?

Critically evaluate at least these families (add others if the recent evidence is stronger):
- Cross-sectional stock momentum (12-1 month) — note: my own 2005-2026 backtest of Top-30 12-1 momentum on S&P 500 stocks UNDERPERFORMED SPY (CAGR ~10.5% vs 11.0%), failed a random-portfolio placebo test, and only a trend filter cut drawdown to ~-38%. Explain why plain stock momentum disappoints in this era and whether any variant (residual momentum, momentum + quality, sector momentum, momentum crash filters) fixes it.
- Dual momentum / absolute trend following on a small ETF universe (Antonacci-style GEM, 200-day moving average timing, TAA portfolios).
- Factor tilts via ETFs or stock screens: quality, value, low volatility, and multi-factor — did they actually add anything over SPY/QQQ in 2020-2026?
- Short-horizon mean reversion on index ETFs (e.g. RSI(2)-type oversold systems on SPY/QQQ).
- Leveraged-ETF trend strategies (e.g. HFEA-type) — judge honestly whether they suit a moderate-drawdown small account.
- Anything newer with genuine recent evidence (e.g. trend + carry style equity portfolios, managed-futures-inspired ETF timing applied to equities).

Deliverables:
- A ranked TOP 3 for this specific profile, with a concrete suggested allocation or rotation rule for each.
- A short "avoid" list: popular strategies whose recent (2020-2026) evidence is poor or whose risks are understated.
- For the #1 pick: the exact first backtest you would run to validate it (data, period, cost assumptions, and the pass/fail criteria), so I can reproduce it in Python before risking real money.

Be skeptical and specific. If the honest answer is that most quant strategies merely matched buy-and-hold with lower drawdown, say so plainly and quantify it.