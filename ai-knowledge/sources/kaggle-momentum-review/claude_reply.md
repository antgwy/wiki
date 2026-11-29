[Source note: Claude (Sonnet 5.5 Medium, Free plan, account antgwy) reply in chat https://claude.ai/chat/92644cc1-fdda-4411-9b10-2cf204fab992 , asked 2026-11-10 with the exact text of query_en.txt. The reply's copy button did not write to the system clipboard in this Xvnc session (verified repeatedly), so the text below was extracted via in-page Select-All + Copy and trimmed of page UI lines; it is the page's own text, not a screenshot transcription.]

Testing the signal for look-ahead leaks and out-of-sample stability
Critical review: “12-1 momentum + low-vol filter + market timing”
I did no live research on 2025-26 factor performance. Everything below is methodology critique, not a statement about how this strategy has recently performed. Treat “most effective strategies of recent months” as a red flag in the question itself: a few months of factor returns is mostly noise, and picking last quarter’s winner is data-mining.

1. Flaws
A. Formula and design defects
Wrong momentum formula in one draft. \\(P_t / P_{t-21} - 1\\) is a 1-month return, which is the short-term reversal signal, the opposite of what you want. The correct 12-1 signal on adjusted closes is \\(P_{t-21} / P_{t-252} - 1\\). Nothing in the draft ensures the code matches the prose.
Unstandardized composite. Momentum - 0.5 × Vol subtracts two quantities with different cross-sectional dispersion. The effective weight on volatility is therefore unknown and changes through time. In a crisis, vol dispersion explodes and the score quietly turns into a “lowest-vol stocks” ranking. This is the main design bug.
20-day vol against 12-month momentum. A 20-day standard deviation has roughly 16% relative sampling error even under normal returns (about 1/√(2n)), and more with fat tails. It reshuffles ranks month to month, which adds turnover without adding information. It also overlaps the skipped month, so it penalizes recent spikes, including upside ones. The low-vol literature typically uses 6-36 month windows or beta, not 1 month.
The 0.5 weight and “tunable 0.3-0.7”. This is an empirical guess, and tuning it on the same history you evaluate on is overfitting. With 20 names and a few hundred monthly observations, small parameter changes produce large, mostly random performance differences.
Top 20 of ~500, no sector or concentration control. Momentum leaders cluster in one or two sectors or themes. With 20 names, you are making large implicit sector and factor bets that the draft never mentions, and tracking error versus SPY will be large.
Irrelevant filters. For S&P 500 members, the $5M ADV filter does nothing, since every constituent trades far more. “Exclude IPOs under 6 months” is redundant when you need 252+ days of price history anyway. “Halted stocks” isn’t observable in Yahoo data. These make the spec look rigorous without adding rigor.
Timing and execution ambiguity. “Rebalance on the first trading day” doesn’t say whether the signal uses that day’s close and trades at that same close, which is optimistic and mildly look-ahead.
B. Backtest validity
Survivorship and point-in-time bias. Using today’s S&P 500 list means every stock in the test was a future index member, which means it had already survived and often had already run up. This inflates a momentum strategy in particular. The direction of the bias is certain, but its size depends on the period and is not known here.
Yahoo-specific data issues. Delisted and acquired tickers are mostly missing, so even a reconstructed membership list leaves holes. Adjusted prices change retroactively as new dividends and splits arrive. Ticker reuse and corporate-action errors occur.
No benchmark or evaluation criteria. The draft has no comparison to SPY, equal-weight, or an existing momentum ETF, and no acceptance gates. Without those, “backtest looks good” means nothing.
C. Risk and behavior
Momentum crash risk is unaddressed. Momentum has well-documented sharp reversals after bear markets, when losers rebound violently (Daniel & Moskowitz, 2016, e.g. 2009). Most of that evidence is for long-short portfolios. A long-only top-20 is less exposed but not immune, and it tends to carry non-trivial beta.
Market filter whipsaw. “SPY 3-month return < 0” flips on tiny moves around zero. It will exit near lows and re-enter after the rebound, which is exactly the momentum-crash window. Three months of returns is also a very noisy trend estimate. Trend filters do tend to reduce drawdowns historically, but evidence that they raise returns is weak, and whipsaw costs are real in choppy markets.
Contradictory stop rules. One draft has no stop, with an optional -20% monthly exit. The other has a -15% hard stop plus a 200-DMA rule that cuts exposure 50% and keeps the top 10. That is also a second market filter that conflicts with the 3-month rule. Several things are undefined: intraday versus close-based stops, what price you actually fill at on a gap, whether a stopped stock can be re-bought next month, and what happens when both market filters fire. A backtest of an ambiguous rule isn’t reproducible. Evidence on stop-losses for momentum is mixed (Han, Zhou & Zhu 2016 report benefits, but those results are easy to overfit).
D. Costs, taxes, implementation
Turnover is never estimated. Monthly top-20 reselection with a noisy vol term could turn over a lot. I won’t guess a figure for this strategy; the point is that the draft never measures it.
0.05% single-side friction is a single number for all conditions. It is plausible for liquid large caps in calm markets. It is too low for the less liquid names, for trading at the open, and for stress periods when spreads can widen several-fold. It also ignores the market-timing exits, which concentrate trading on volatile days.
Taxes (US taxable accounts). Monthly rebalancing means most gains are short-term and taxed as ordinary income. Sell-at-a-loss then re-buy within 30 days triggers wash-sale treatment, which stop rules make more likely. In a small account, 5% positions need fractional shares or cause rounding drift. Ideally run this in a tax-advantaged account, or model after-tax returns.
E. Unsupported or wrong claims
“Max drawdown controllable within 15-20%” is unsupported. A long-only US equity strategy that is invested most of the time has no reason to stay within that range in a broad bear market (SPY fell about 55% peak-to-trough in 2007-09). Only a timing rule that works in real time could do that, and that is unproven here.
“>40% annualized with <10% MDD implies look-ahead or overfitting” is a reasonable alarm heuristic, not a rule. The corollary is the real trap: results that fall below that threshold can still be heavily biased.
“Paper trade 1-3 months, then go live with 10-20%.” One to three monthly rebalances is 1-3 observations. Monthly tracking error versus SPY for a 20-stock portfolio is likely a few percent, so paper trading cannot validate performance. It can only validate operations. The 10-20% sizing is arbitrary.
“Cost assumptions: 0.05%” and “adjusted prices” are listed as workflow steps with no test attached to confirm they’re correct.
2\. Optimizations
Fixes mapped to flaws
#	Fix
1, 7	mom = Padj(t-21)/Padj(t-252) − 1, where t = last close before the rebalance. Signal at close of day t, fill at next day’s open. Add unit tests on a few known tickers and a +1-day-lag sanity test.
2, 3, 4	Standardize: Score = z(mom) − w·z(vol126), winsorize z at ±3, cross-sectionally within the eligible universe. Use a 126-day daily-return vol (or 252-day). Fix w = 0.5 a priori; report w ∈ {0, 0.25, 0.5, 1} as sensitivity, never select the max. Alternative: risk-adjusted momentum mom / σ252.
2 (alt.)	Residual momentum (Blitz, Huij & Martens 2011), beginner version: regress each stock’s last 36 monthly excess returns on SPY excess returns, r_i = a + b·r_m + e. Take residuals for months t-12…t-2, RM = sum(e) / std(e over 36m). This strips market beta, which reduces crash exposure and the correlation with the market filter. Using Fama-French factors (free from Ken French’s site) is the fuller version.
5	Sector cap: max 6-8 names per GICS sector (Yahoo gives only current sectors, a minor bias worth noting). Consider N=30 instead of 20.
6	Replace the ADV filter with a meaningful one: 60-day median dollar volume ≥ $20M and price ≥ $5.
8, 9	See survivorship approximation in Section 3.
11	Crash guard: if SPY’s trailing 24-month return < 0 and SPY 21-day realized vol is above its 1-year median, run the strategy at 50% (rest in BIL). Evidence for this is mainly long-short; for long-only it is plausible but unproven, so test it as a variant.
12	One market rule, month-end only, with hysteresis: go to 50% exposure if SPY month-end close < 0.98 × SMA200; return to 100% only if close > 1.02 × SMA200. Replace the 3-month-return rule. Test with and without.
13	One rule set: no per-stock stop in the MVP. Rely on the 5%/position cap and monthly review. Optionally add a rank buffer: buy only if rank ≤ N, but hold until rank > 1.5N.
14, 15	Turnover control via the rank buffer. Tiered costs by 60-day median dollar volume: >$500M ≈ 3 bps/side, $100-500M ≈ 6, $20-100M ≈ 12. These are my assumptions, not measured; calibrate against paper fills. Run 2x and 3x stress. Apply an additional ×2-3 multiplier in months when VIX > 30 or SPY 21-day vol > 30% annualized.
16	Prefer an IRA/tax-advantaged account, or model short-term gains at your marginal rate as a sensitivity. Use fractional shares or accept ±1% weight drift.
17-19	Drop the drawdown claim. Replace the validation plan with the acceptance gates in Section 3.
Optional extensions, beyond the MVP:

52-week-high proximity (George & Hwang 2004): require P_t ≥ 0.85 × max(P over 252d), or add it to the score.
Inverse-vol weights: w_i ∝ 1/σ60_i, capped at 8% and floored at 2%.
Volatility scaling (Barroso & Santa-Clara 2015): scale exposure by target vol ÷ trailing realized vol of the strategy, capped at 1.
Staggered rebalancing: four weekly sub-portfolios to reduce calendar-timing luck.
The 5 changes that matter most for a beginner
Correct signal and timing (fix the formula, use adjusted closes, signal at close, fill next open) with unit tests. A wrong formula invalidates everything downstream.
Point-in-time universe approximation with a coverage report. This removes the largest systematic upward bias.
Cut the degrees of freedom: standardized z-scores, 126-day vol, fixed w, fixed N. Fewer knobs means less overfitting.
One coherent risk overlay: a single hysteresis-based month-end trend rule, no contradictory stops, sector and position caps.
Realistic costs plus honest validation: tiered costs, 2x stress, rank buffer for turnover, and the benchmark, placebo, and walk-forward tests below.
3. Beginner implementation spec (paper only)
Data. yfinance daily, auto_adjust=True, 2007-present so 2008 is in the sample. Snapshot raw data to disk on each run, since adjustments change retroactively. Spot-check about 20 tickers against a second source. yfinance is unofficial and can break or return errors, so cache everything.

Universe, survivorship-aware approximation. Build point-in-time S&P 500 membership from Wikipedia’s current constituents table plus its “Selected changes” table, walking backward to reconstruct membership by date. Log every date-member pair with no Yahoo price data (acquired or bankrupt names). Report coverage per year. If coverage falls below roughly 90% in a year, start the backtest after that year. This is my judgment call. Even with this, residual survivorship bias remains, so also run a haircut test: subtract an assumed 1-2%/yr drag and check whether the edge survives. That drag is a heuristic, not a measurement. Paid point-in-time data (Norgate, Sharadar, CRSP through a university) is the real fix if you take this beyond paper.

Eligibility on each rebalance date. Index member as of that date, ≥273 trading days of history, price ≥ $5, 60-day median dollar volume ≥ $20M.

Signal and portfolio.

Score = z(mom_12-1) − 0.5·z(vol126), winsorized at ±3.
Top 30, equal weight. Buy if rank ≤ 30, hold until rank > 45. Max 8 per sector.
Monthly rebalance. Signal at last trading day’s close, fill at next open with tiered costs.
Risk overlay. Month-end SPY vs SMA200 with ±2% hysteresis: 100% or 50% invested, remainder in BIL (use total-return BIL or FRED 3-month T-bill). No per-stock stops. Pre-register this choice. Report the 0%-in-cash version as a variant, not as a re-tuned replacement.

Paper account. Use a broker paper account (e.g., Alpaca). Log signals and target weights before the rebalance, then compare paper fills to modeled costs. Run forward at least 6 months as an operational test only, with no performance inference. Credible performance evidence needs years, not months.

Benchmarks. SPY total return, RSP (equal-weight S&P 500, the fair comparison for an equal-weighted 30-stock book), and a momentum ETF such as MTUM or SPMO. If your strategy can’t beat or meaningfully differ from the ETF after costs, buying the ETF is the more sensible implementation.

Evaluation metrics and acceptance gates
These thresholds are my judgment, not industry standards. Set them before looking at results.

Metric	Gate
Sample	≥15 years, including 2008, 2020, 2022. Report sub-period results.
Net CAGR vs SPY	Positive excess at base costs and at 2x costs. A very large excess (net CAGR > ~25-30%) triggers a leakage investigation, not celebration.
Rolling 3-year excess vs SPY	Positive in a clear majority of windows (I’d say ≥60%). Momentum has long underperformance stretches, so expect failures.
Max drawdown	≤ SPY’s over the same period (hard fail if >1.1×). Also report drawdown duration. Do not require the LLM’s 15-20%.
Sharpe (monthly, excess over T-bills)	≥ SPY’s Sharpe + 0.1. Net Sharpe > ~1.5 for long-only US equity warrants a leakage check.
Alpha and factor loadings	Regress monthly excess returns on market, size, value, and momentum factors (Ken French data). Report alpha and its t-stat; a positive momentum loading confirms the signal does what it claims. With ~15 years, t>2 is a demanding bar, so low t-stats are inconclusive, not disqualifying. If alpha t < 1, the strategy is mostly beta.
Turnover and cost drag	One-way turnover ≤ 300%/yr and modeled cost drag ≤ 1%/yr at base costs (≤ 2% at 2x). These are gates, not predictions.
Cost sensitivity	Run at 1x, 2x, 3x. Net excess return must remain > 0 at 2x.
Parameter robustness	Grid: N ∈ {20, 30, 50}, w ∈ {0, 0.25, 0.5, 1}, lookback ∈ {9-1, 12-1}. The best cell’s Sharpe should not exceed the grid median by more than ~0.2, and most cells should beat SPY net.
Walk-forward	Select configuration on 2007-2016 only, then evaluate 2017-present once. Out-of-sample Sharpe ≥ ~50% of in-sample.
Multiple-testing	Count every configuration tried, including informal ones. Compute the Deflated Sharpe Ratio (Bailey & López de Prado 2014); require ≥ 0.9.
Placebo	1,000 random 30-stock portfolios from the same eligible universe with the same rebalance and cost rules. Strategy net CAGR should sit above roughly the 90th percentile.
Leakage tests	Shift signals by +1 day and +1 month; performance should degrade gently, not collapse. Confirm that no future membership data is used.
Honest uncertainties
Long-only large-cap momentum has weaker and less stable evidence than long-short or small-cap momentum, and the premium has been debated since publication.
Whether trend filters or crash guards improve risk-adjusted returns out of sample is contested. Test them as variants, not defaults.
Even if every gate passes, a survivorship-patched Yahoo backtest is evidence of plausibility, not proof.
If you want, I can search for current factor-performance data and momentum ETF behavior over 2025-26 to give the “recent months” question a proper grounding.
