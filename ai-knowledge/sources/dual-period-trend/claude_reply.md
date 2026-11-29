# Dual-Timeframe Trend System: Design Review, Round 1

*This is an engineering and statistical review, not personalised investment advice. Figures marked "≈" are approximations from my memory of the literature or from simple models, and round 2 should replace them with measured numbers. **[DISAGREE?]** marks where I expect the other reviewer to differ.*

---

## Q1. Feasibility and the core claim

**Verdict:** "We controlled the loss, so the big trend pays for everything" is **not a theorem**. It is a conditional claim that holds only if trends are persistent enough. Capping the loss per trade fixes the left tail of a single trade. It says nothing about expectancy, which depends on how often and how far winners run.

**Expectancy arithmetic.** Let p = win rate, W = average win in R, L = average loss (1R plus slippage), c = round-trip cost in R.

E = p·W − (1−p)·L − c, so break-even requires **W\* = ((1−p)·L + c) / p**.

With L = 1 and c = 0.05R:

| Win rate p | Required avg W |
|---|---|
| 20% | 4.25R |
| 25% | 3.20R |
| 30% | 2.50R |
| 35% | 2.00R |
| 40% | 1.63R |

At his 30% expectation, winners must average about 2.5R just to break even. To earn +0.2R per trade they must average about 3.2R.

Cost in R scales inversely with stop width: **c = round-trip bps ÷ stop distance in bps**. This is the hidden penalty of his "cheap small-timeframe stop":
- A daily-bar system with a 2.5% stop and 10 bps round trip costs 0.04R.
- An intraday system with a 0.3% stop and 5 bps costs 0.17R per trade, which is 0.17R × 70% of trades ≈ 0.12R of drag per trade before any edge.

**Three-outcome version with a breakeven (BE) stage.** The outcomes are winners, scratches (BE exits) and full losers:

E = p_w·W − p_l·(1+s) − p_s·s, where s is slippage and cost in R.

Take a driftless martingale with a −1R stop, BE at +1R and a 3R "big winner" threshold. The probabilities are:
- Full loser: 50%
- Scratch: 33%
- Winner: 17%

Break-even then needs W ≈ 3.15R. Pure noise gives E ≈ −cost. The system earns money only if **drift (trend persistence) lifts the winners' average above about 3R and/or the probability of reaching 3R above 17%**. That is the whole bet.

**Hidden assumptions:**
1. **Positive serial dependence** at the holding horizon, i.e. a fat right tail of trend lengths.
2. **Fills near the stop.** Single stocks gap, so an ETF −10% or stock −25% gap through a 2R stop costs 4–12R, not 1R.
3. **Unlimited stamina and capital.** At a 30% win rate with L = 1, the expected longest losing streak in 100 trades is ≈ ln(100)/ln(1/0.7) ≈ 13 trades. At 0.75% risk that is about −9% from one streak, before compounding and costs.
4. **Re-entry after every scratch is cheap.** Each scratch costs about 0.05–0.1R plus a possibly missed move.
5. **The next big trend arrives before capital or discipline runs out.** He says it may come once a year or less. At that frequency the budget needed to wait for it must be explicit (Q6).

**Evidence base.** Time-series momentum and trend following are among the better-documented anomalies:
- Moskowitz-Ooi-Pedersen (2012) found TSMOM across about 58 futures at 1–12 month lookbacks.
- Hurst-Ooi-Pedersen (AQR, 2017) reported positive trend-following returns over 1880–2016 with a gross Sharpe of ≈ 0.7.
- Faber-style 10-month SMA timing on equity indices mainly reduced drawdowns in 2000–02 and 2008, rather than raising CAGR over buy-and-hold.
- The 2010s were weak for CTAs, and 2022 was strong.

**Where it stops working:**
- Roughly 1 week to 1 month in individual equities, where short-term reversal dominates.
- Beyond about 12 months, where reversal begins.
- Intraday, where some futures show momentum but costs and microstructure dominate.

I cannot verify his crude-oil/EUR results; none are provided. His weekly/daily translation sits at the left edge of the documented range. A weekly SMA20 is about 4.6 months, which is well inside it.

**Is it anything but classic?** No. It is Elder-style dual-timeframe trend following (a triple-screen relative) with a breakeven ratchet.
- **Known-good:** a higher-timeframe filter; fixed-fraction risk; a trailing exit that never takes profit; letting winners run.
- **Known-weak joints:** (1) the MA5 trend state, (2) the breakeven stage as a source of edge, (3) no sizing, (4) the confusion of a 70/30 anecdote with a test.

The synthesis claim (range-trade win rate plus trend payoff) is partly illusory. The BE stage converts some losers into scratches, but it also converts some future winners into scratches. In a martingale these cancel exactly, so BE is a variance shaper, not an edge source (see Q2a).

---

## Q2. Defect hunt, ranked worst first

**1. (e) Boundary flip-flop from MA5, the worst because everything rests on it.**
- *Mechanism:* price minus SMA5 is a weighted sum of the last four increments, with weights 0.8/0.6/0.4/0.2. For a random walk its lag-1 autocorrelation is ρ = (0.48+0.24+0.08)/1.2 = 0.667, so the sign-flip probability per bar is arccos(ρ)/π ≈ **27%**.
- *Implication:* in noise the state flips about every 3.7 bars. On weekly bars that is about 14 flips per year. His crude-oil range with 10 flips in about 25 daily bars (≈ 40% per bar) is consistent with this noise rate: MA5 flips constantly in a range.
- *Bites:* any sideways or choppy market.
- *Diagnostics:* flips per year in range versus trend regimes; median episode length in bars; share of episodes shorter than 5 bars.

**2. (a) Breakeven too early truncates winners.**
- *Mechanism, driftless model:* P(reach +3R) = P(hit +b before −1) × P(hit +3 from +b with stop at 0) = b/(3(1+b)).

| BE trigger | P(reach +3R) | Scratch rate | Full-loss rate |
|---|---|---|---|
| never | 25% | 0% | 75% |
| +0.5R | 11.1% | 55.6% | 33.3% |
| +1R | 16.7% | 33.3% | 50.0% |
| +1.5R | 20.0% | 20.0% | 60.0% |

- So BE at +1R cuts P(+3R) by one third (25% → 16.7%). Conditional on reaching +1R, it falls from 50% to 33%.
- *Drift raises all of these but widens the absolute cost of truncation.* In a trending market the cost is larger because more paths would have run.
- *Bites:* normal pullbacks of 1–1.5 ATR in strong trends. These are routine in trends and are exactly the paths that become the big winners.
- *Diagnostics:* scratch rate; MFE distribution of scratched trades; "regret R", which is the R the trade would have earned under the V2 exit; V1-minus-V2 expectancy.

**3. (c) Death by a thousand cuts, and 4. (g) uncapped re-entry loop.**
- *Mechanism:* the weekly state stays "up" while price chops. Each re-entry risks 1R plus about 0.1R in costs.
- *Bites:* five-to-ten-week ranges where the weekly state flickers.
- *Diagnostics:* per-episode total R and trade count; share of episodes hitting the budget; cost in bps per false episode (the distribution that tests his A4 claim).

**5. (h) No sizing in the original.**
- *Mechanism:* with a fixed number of shares, a 5% ATR name carries more than three times the dollar risk of a 1.5% ATR name per R.
- *Diagnostics:* per-asset contribution to variance and to drawdown.

**6. (b) Double lag.**
- *Mechanism:* the weekly flip comes late and the daily confirmation adds more lag. The tight initial stop sits where noise lives.
- *Bites:* short sharp trends (V-shaped recoveries).
- *Diagnostics:* trend-capture ratio; entry lag in ATR from the episode-start close to the fill; capture ratio by episode length.

**7. (d) Trailing give-back.**
- *Mechanism:* give-back is k·ATR. With k = 3 on weekly ATR it is about 10% of price for SPY, 16% for QQQ and 33% for NVDA.
- *As a share of open profit:* give-back ≈ k·a·(1+G)/G, where a is weekly ATR% and G is the fractional gain. For NVDA with G = 100%, k = 3 and a = 11% this is about 67% of profit.
- *Diagnostics:* give-back % on winners, defined as (peak − exit)/(peak − entry); median and 90th percentile.

**8. (f) Gaps through stops.**
- *Bites:* earnings gaps in single stocks, macro gaps in ETFs.
- *Diagnostics:* the distribution of realised exit R versus planned R; the worst single loss in R; the count of losses worse than −1.5R.

**9. (i) "Never take profit" versus the trend-flip exit.**
- *Resolution:* there is no real contradiction. "Never take profit" excludes targets and discretionary profit-taking. A state flip is a thesis-invalidation stop, not a profit exit. But there are two exits (state flip and trailing stop), so the rule for which wins must be explicit (Q5-iv).
- *Diagnostic:* exit-reason mix, with the share of exits by state flip, trail, BE and initial stop.

**10. (j) Other issues I found:**
- **BE has no market meaning.** Price does not know where you entered. The entry price is an arbitrary level, whereas a swing low is where the trend would actually be violated.
- **Long-only drift contamination.** Equities rose over most of the sample, so any long-only trend filter looks good partly through the equity premium. Benchmark against exposure-matched buy-and-hold.
- **Asset-selection bias.** Choosing NVDA ex post is hindsight.
- **US tax and wash-sale rules.** Re-entering the same ticker within 30 days of a realised loss defers the loss in a taxable account. Scratches and repeated re-entries multiply the short-term gains and wash-sale complexity.
- **No add-on rule.** Given his history of averaging down, V1 forbids adds to losing positions (no pyramiding at all in v1).

---

## Q3. Large-timeframe trend (weekly bars, long-only)

**Judging his MA5 head-on.** SMA5 on the large timeframe flips about 27% of bars in pure noise. His own claim ("exit only on large-timeframe signals to avoid overtrading") fails at n = 5: the large timeframe itself flickers about every 3.7 bars. With SMA40, ρ₁ ≈ 1 − 1.5/n ≈ 0.96, giving about 9% flips per bar in noise, which is better but still not quiet. His reliance on BE to make flips cheap is therefore structural. It is compensating for a noisy state, not fixing it.

**Primary v1 definition (frozen).** All values are computed on completed weekly bars (last trading day of each week).
- S = SMA(weekly close, 20)
- A = ATR(10) on weekly bars
- **Episode start (UP):** weekly close \\(> S + 0.5\cdot A\\) **and** \\(S_t > S_{t-4}\\) (4-week slope positive).
- **Episode end:** weekly close < S − 0.5·A. No slope condition is needed to end.
- **Hysteresis:** the entry band is +0.5A and the exit band is −0.5A, so a 1.0A dead zone exists around the SMA. The thresholds are volatility-scaled (the buffer is in ATR units); the lookbacks are fixed.
- **Effectiveness:** signal at Friday close, actionable from the next trading day's open. Daily bars may use only the **last completed weekly bar**.
- **Episode:** the interval from a start signal to an end signal. A second start is only possible after an end.

**Robustness alternative.** A Donchian breakout with a different failure signature:
- UP starts when the weekly close > the highest weekly high of the prior 26 weeks.
- UP ends when the weekly close < the lowest weekly low of the prior 13 weeks.
- No MA is involved, so a failure that occurs only with the SMA rule would show up in the comparison.

**Long-only translation.** In a "down" state the system is **flat in cash** (0% interest assumed in the backtest, a conservative convention; report a T-bill variant as an aside). There is no defensive asset in v1, because adding one introduces a second strategy. GLD appears in the universe as an independent diversifier, not as a defensive switch. **[DISAGREE?]** The other reviewer may prefer SMA200-style daily states or a defensive sleeve.

---

## Q4. Small-timeframe entry (daily bars)

**Primary: buy-stop reclaim after a pullback inside an UP episode.** All variables are computed at the daily close.

1. **Reference high:** HH = max High over the last 20 days.
2. **Pullback low:** PL = min Low since the HH bar (the HH bar must be earlier than PL).
3. **Pullback valid ("armed"):** HH − PL ≥ 1.0·ATR14 **and** HH − PL ≤ 3.0·ATR14. The upper bound means a pullback deeper than 3 ATR is treated as a possible trend break, so the setup is skipped until a new HH forms.
4. **Trigger:** a buy-stop at T = the highest High of the last 3 completed bars, placed for the next day. It is cancelled and re-placed daily at the new T.
5. **Fill:** Open ≥ T fills at the open; otherwise High ≥ T fills at T. Add 5 bps slippage.
6. **Validity window:** 10 trading days after arming. After expiry, wait for a new pullback cycle.
7. **Invalidations before entry:**
   - weekly episode ends
   - a daily close below PL − 0.5·ATR14
   - pullback depth exceeds 3.0·ATR14
   - the initial stop distance exceeds the cap (Q5i)
   - the episode loss budget is exhausted (Q6)

**Worked example (SPY-like).** ATR14 = 7.5 (1.5% of price 500).
- Weekly episode started at a weekly close of 505. HH = 520, PL = 508, so the pullback is 12 = 1.6 ATR, which is valid.
- T = 513 (the rebound's highest 3-bar high).
- Initial stop = PL − 0.5·ATR = 504.25, so **R = 8.75**, which is 1.17 ATR.
- Suppose the trend runs and the trail exits at 560.
  - Entry at 513 captures 47/55 = **85%** of the 505→560 move and earns 47/8.75 = **5.4R**.
  - Immediate entry at 505 with a stop of 2.5 ATR (≈19) earns 55/19 = **2.9R**.
- So the pullback filter costs **15% of the capture but improves reward-to-risk by about 1.9×**, because the stop is tighter.
- **Break-even logic:** the lag cost fraction is lag/M. At 1 ATR lag, M = 8 ATR loses 12.5% of the capture, while M = 3 ATR loses 33%. The filter pays only if trends are long relative to ATR.

The cost I accept is missing trends that never pull back 1 ATR. V3 tests whether this layer earns its keep. **[DISAGREE?]** The other reviewer may add a breakout entry for runaway trends.

---

## Q5. Stops

**(i) Initial stop.** Structure with ATR bounds. Stop₀ = PL − 0.5·ATR14, and D₀ = Entry − Stop₀. Floor: if D₀ < 1.0·ATR14, set Stop₀ = Entry − 1.0·ATR14. **Maximum D₀ = 2.5·ATR14, otherwise skip.**

**(ii) Breakeven stage.** R = D₀. Probabilities come from the driftless table in Q2a; with real trend drift all P(+3R) values are higher.

| BE trigger | Scratch rate | Winner truncation (P(+3R) lost vs never) |
|---|---|---|
| +0.5R | 55.6% | −56% |
| +1R | 33.3% | −33% |
| +1.5R | 20.0% | −20% |
| never | 0% | 0% |

**Recommendation:** trigger on a daily **close ≥ Entry + 1.5R**. The stop moves to **Entry + 0.1R**, effective the next day. Reasoning:
- Close-based triggers avoid intraday spikes.
- 1.5R is about 2.25 ATR (for D₀ ≈ 1.5 ATR). That is beyond a typical single pullback, though not beyond a deep one.
- +0.1R covers costs, so the "breakeven" is genuinely about breakeven net.
- Because R is ATR-scaled, the scratch statistics are instrument-invariant in R units. What differs by instrument is cost per R and gap per R:
  - SPY (R ≈ 2.25%): 10 bps round trip ≈ 0.04R.
  - NVDA (R ≈ 7.5%): ≈ 0.013R.
  - A −10% gap through an SPY stop is ≈ 4.4R. A −25% NVDA gap is ≈ 3.3R.

His +1R trigger (A3) is evaluated as V0. His swing-low alternative (stop under the new swing low once the next pullback resumes) has a better rationale than pure BE, since it is placed where the trend would be violated. It is in effect an earlier version of the trail, so I treat it as a sensitivity run, not a frozen variant.

**(iii) Hand-over to the large timeframe.** Chandelier, updated weekly:
- At each weekly close, Peak = highest daily High since entry (including that day), ATR = ATR14 on daily bars at that date.
- **Trail = Peak − 4.0·ATR14**, effective the next trading day.
- Stop = max(previous stop, Trail). It never moves down.
- Updates happen once per week, so the stop follows the large timeframe.
- **Give-back from peak ≈ 4·ATR%** of price: SPY ≈ 6%, QQQ ≈ 9.6%, NVDA ≈ 20% (plus gap risk).
- As a share of open profit: ≈ 4·a·(1+G)/G, where a is daily ATR% and G is the fractional gain.
- With D₀ ≈ 1.5 ATR, the trail gap of 4 ATR equals about 2.7R. The BE stop therefore governs until the peak exceeds about Entry + 4·ATR + 0.15·ATR.

This is a trade-off, not a free lunch. A tighter multiple cuts give-back but raises premature exits and re-entries. **[DISAGREE?]** The other reviewer may prefer a Donchian exit (lowest weekly close of 10 weeks).

**(iv) Trend flip before the trail is hit:** **exit at the next open after the weekly close that confirms the flip.** The flip is the large-timeframe decision (his step 8), and waiting for a lower stop ignores the system's own signal. Whichever comes first, the trail or the flip, ends the trade. In slow trends the flip fires first; in fast, high-ATR trends the trail fires first.

**(v) Gap rule:** shares = min( r·E/D₀, g·E/(G·Entry) ), with r = 0.75% and g = 2.5% of equity. G = 10% (ETF) and 25% (single name).
- SPY, QQQ, GLD: gap cap = 25% of equity, and risk-based size (≈ 33%) is capped to 25%.
- NVDA: gap cap = 10% of equity, and risk-based size is ≈ 10%.
- Worst-case gap loss is then ≤ 2.5% of equity per position.

---

## Q6. Sizing, re-entry and costs

- **Risk per trade:** **0.75% of equity** at the initial stop (moderate attitude; with 13 consecutive losers ≈ −9%).
- **Position size (shares):** floor( min( 0.0075·E / D₀ , 0.025·E / (G·Entry) ) ). Positions never exceed available cash (no margin).
- **Concurrency and correlation:**
  - Treat SPY, QQQ and NVDA as **one equity cluster** with total open risk ≤ 2.0% of equity (counted to the current stop; positions with stop ≥ entry count as 0).
  - GLD is separate at ≤ 0.75%.
  - Total ≤ 2.5%.
- **Re-entry:** a maximum of **3 entries per episode** (initial plus 2).
- **Cool-down:** 3 trading days after any stop-out, plus a requirement to re-arm (a fresh pullback cycle).
- **Per-episode loss budget:** realised cumulative −3.0R net of costs, after which the system stands aside until the next episode.
- **No adding to losers.** No pyramiding in v1.
- **Backtest costs:** **5 bps per side** (spread, slippage and commission for liquid ETFs and mega-caps). Add **5 bps extra on stop-order fills**, so stops cost 10 bps per side. Stress at 3× (15 bps per side).

---

## Q7. Range regime

**Position: no regime filter in v1.** Three reasons:
- The weekly hysteresis state is already a crude regime gate.
- The Q6 episode budget is the explicit insurance premium.
- A filter is an extra degree of freedom with an ex-ante cost.

**Answering his hindsight objection.** His hand argument is correct about labelling. A trend label is unknowable ex ante, and my own state would also be "late-labelled". But it does not prove that conditional probabilities cannot differ. A rule using only data up to t and conditioning on a state variable (such as volatility or efficiency ratio) is not hindsight. It is a bet that the next-period trend probability varies with that variable. That is an empirical question, not something settled by hand-covering. His six months of failures show his discretionary tools failed, not that no state variable has predictive content. Conversely, a trend system never needs labels. It needs only that returns are, in aggregate, positively autocorrelated.

**Testing an optional filter without hindsight.** Add an ER (efficiency ratio) gate as a pre-registered add-on:
- ER = |\\(P_t - P_{t-n}\\)| / Σ|ΔP| on weekly closes, n = 10.
- Allow entries only when ER ≥ 0.35 (a mere 1/√n = 0.32 would be noise level for n = 10, so the threshold barely exceeds noise).
- Frozen parameters, evaluated walk-forward.
- **Real-time cost:** ER needs about 10 weeks of directional movement, so every trend loses its first few weeks.

**On his 70%.** The figure is not testable as stated because "range-bound" has no definition. A testable version: the share of days with weekly ER(10) < 0.35 or ADX < 20 (thresholds are arbitrary), or the share of episodes that are false. The backtest reports the latter.

**His A6 expectations.** A 30% win rate is plausible for this payoff profile (p_w ≈ 17–30%). "One step forward, three back" corresponds to roughly one win per three scratches-or-losses. I judge it against those expectations, not against a high-win-rate standard.

---

## Q8. Backtest design (daily OHLCV, exactly reproducible)

**The weekly/daily translation.**
- *Preserves:* a hierarchical filter and entry structure; the ordering of signals; a 5:1 bar ratio (his daily/1h is about 6–24:1, so "not too far apart" holds).
- *Distorts:*
  - The horizon becomes months. Trade counts drop to perhaps 150–250 across four assets over 20 years. The standard error of mean R is ≈ σ/√n ≈ 1.5/√250 ≈ 0.095R, so only expectancy above about 0.2R is detectable.
  - Weekly SMA5 is 25 trading days, not 5.
  - Daily bars hide intraday paths.
  - Stops cost far less relative to R than intraday stops, so the "cheap small-timeframe stop" argument almost vanishes.

**Porting FX/futures to long-only stocks.**
- Gaps exist, and they are unprotected by stops.
- Half the signal is dropped.
- Positive equity drift flatters any long-only filter.
- Earnings gaps are single-name events.

**Data and conventions (all variants).**
- Adjust O/H/L by adj_close/close and use total-return-adjusted prices.
- Universe: SPY, QQQ, NVDA, GLD, each in a separate 100k sleeve with equity compounding. Report the sum as an equal-weight portfolio without rebalancing.
- Weekly bars: resample by the last trading day of each week; **never merge an in-progress week into daily bars** (the most common look-ahead bug).
- Signals evaluated at close are executed next open (or next day's intraday triggers).
- **Intrabar convention (conservative):** if both a stop and a target could hit in one bar, the stop hits. If an entry fills and the same bar's Low ≤ stop, the stop hits the same day (loss). Gaps fill at Open; otherwise stops fill at their level; both with the slippage above. BE and trail triggers become effective the next bar.

**Frozen variants.**
- **V0 (literal):**
  - Weekly UP if weekly close > SMA5(weekly).
  - Daily entry at the next open after a daily close crosses above SMA5(daily), with prior close ≤ SMA5.
  - Stop₀ = min Low of the last 5 daily bars. No skip cap.
  - BE when High ≥ Entry + 1R (effective next bar).
  - After BE, stop = max(stop, weekly SMA5 at each weekly close).
  - Exit also at the next open after a weekly close < SMA5.
  - Unlimited re-entries.
  - Sizing and costs are the same formula as the other variants.
- **V1:** the full spec in Q3–Q6.
- **V2:** V1 with no BE stage (stop = max(Stop₀, Chandelier)).
- **V3:** enter at the next open on the weekly UP start, with Stop₀ = Entry − 2.0·ATR14. The BE and trail rules and the Q6 caps are the same, with re-entry at the next open after the cool-down.
- **Benchmarks:** buy-and-hold; and a weekly close > SMA40 filter (≈ 200-day), fully invested when above and flat when below, with no stops.

**Metrics.**
- Return and CAGR, max drawdown, MAR and Sharpe, trade count, win rate, average win and loss, expectancy in R, % scratched at BE, give-back on winners ((peak − exit)/(peak − entry)), time in market, worst calendar year.
- Splits by asset and by era (pre/post 2015).
- Rolling monthly-start 12- and 24-month windows: median, worst, and the share of windows that lose.
- **Per-episode total R.** For each **false episode** (defined as an episode whose start-to-end close change is < 2·ATR(10 weekly) at start), report total R, bps of equity, and trade count. This distribution tests his A4 claim.
- **Trend-capture ratio** (A5): for each completed weekly episode, capture = Σ(exit − entry) per share over the episode's trades ÷ (highest High in the episode − start close). Report it for "trending" episodes (move ≥ 8·ATR14 at start), as median and quartiles. His bar is ≥ 50%.
- **Exposure-matched buy-and-hold:** B&H return scaled by time in market, to separate timing skill from drift.

**Pre-registered rejection criteria** (base costs, post-warm-up, with episode-clustered bootstrap CIs):

*Reject the system (V1) if any of:*
1. Pooled expectancy ≤ +0.15R net, or the lower 95% bootstrap bound < 0.
2. Median trend-capture ratio < 50% on trending episodes.
3. MAR no better than exposure-matched B&H on SPY and QQQ, or max drawdown less than 25% below B&H on SPY/QQQ.
4. Negative expectancy in either era, or positive on fewer than 3 of 4 assets.
5. Expectancy ≤ 0 at 3× costs.
6. The A4 test fails: median false-episode cost worse than −1.0R, or ≥ 20% of false episodes hit the −3R budget.

*Reject the BE stage if* V2's pooled expectancy ≥ V1's + 0.05R **and** V2's MAR ≥ V1's in ≥ 3 of 4 assets.

*Reject the small-timeframe layer if* V3's MAR ≥ V1's in ≥ 3 of 4 assets, or V1 fails to reduce max drawdown ≥ 10% relative to V3 at a CAGR cost ≤ 1 point.

*Also:* V1 should beat V0 on MAR in ≥ 3 of 4 assets, or my "improvements" are unproven.

**Overfitting traps and look-ahead checks.**
- All parameters (20, 0.5, 4.0, 1.5R, 3-bar trigger) are frozen before any run. Sensitivity runs at ±25% are reported but are not tuning.
- NVDA is an ex-post winner, so treat it as a gap and volatility stress test, not as evidence of edge.
- Ties and same-bar ordering follow the stop-first convention.
- The ATR used on day t includes day t only after t's close.
- Wash-sale and tax effects are not modelled; report the trade-count implications.

---

**Round 2 note:** the rules above are intended to be directly codable. If the other reviewer proposes parameter changes, I will treat them as pre-registered variants rather than adopting them silently.