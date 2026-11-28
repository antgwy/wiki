Review of the 5-layer trend framework

I’m not a financial advisor. Every threshold below is a starting hypothesis drawn from conventional ranges, not an optimized value. They should be frozen before any test is run.

Verdict up front

What repeats your failures. Layers 1 and 2 are the 200-day regime classifier and the dual-timeframe trend system, re-labeled. You already have evidence that they don’t beat buy-and-hold on return. Nothing in this draft gives them a reason to behave differently. Stacking five AND-gated layers on top also makes the central problem worse: less time in the market and later entries.

What could be different.

Layer 0 as a veto layer. It subtracts risk instead of trying to capture trend, uses few parameters, and targets the left tail.
Separating trend from entry. This is a testable hypothesis, not a given.
Short-side asymmetry. The risk rules for shorts are the most defensible part of the draft.

The success definition is probably wrong. If “beat buy-and-hold on return” is the pass criterion, a capital-preservation system will fail it almost by construction, since SPY/QQQ had a strong drift in most of 2010–2025. The right question is whether this delivers SPY-like Sharpe with materially less drawdown, net of costs and taxes. Likewise, “13% median trend capture” is measured against hindsight (zigzag) trends. Any lagging confirmation system will score low on that, so it is a poor primary metric. Use up/down capture ratios and drawdown instead (see Q7).

1. Critique

Structural problems

The goal conflicts with the shorting machinery. Capital preservation is achieved by cash, not by short books. Single-name shorts add squeeze, borrow, and gap risk, while equity drift works against you (~8–10%/yr plus dividends you pay, plus borrow). Bear markets are a minority of days (roughly 15–25% depending on definition), so even a perfect short book is active a small fraction of the time. Test whether shorts earn their place before building rules around them.
Layers 1 and 2 are double-counting. A stock’s trend state is largely a function of beta × index trend plus idiosyncratic drift, so they are highly correlated. The 3-way matrix looks like 5×3×3 = 45 cells, but the effective information is closer to 1.5 factors. You get false precision with few independent bits.
The AND-chain problem. If four gates are each satisfied 70% of the time and were independent, joint time-in-market would be 0.7⁴ ≈ 24%. Positive correlation raises that to maybe 35–45%, still far below the exposure needed to earn equity drift. This is the most probable cause of a repeat failure.
Layer 0 has hindsight and survivorship baked in. “AAPL-type secular leader” is identified ex post. In real time, Cisco (2000), Intel (2000), GE (2008), and Citigroup (2007) all had long earnings growth, mega-cap status, and index weight. More recently, Meta (~−75%, 2021–22), Nvidia (~−66%, 2021–22), Tesla (~−70%), Amazon (~−55%), and Netflix (~−75%) all fell by multiples of a typical correction. A permanent “never short leaders” label would have blocked the most profitable bear-market shorts exactly when they paid. The ban should attach to trend condition, not identity (details in Q2).
Effective sample size is tiny. Over 25 years there are about 5–6 bear/correction episodes and perhaps 10–15 independent trend regimes in the index. Single-stock trades cluster in those same regimes, so 1,000 trades is not 1,000 independent observations.

Vague or dangerous items

“Shorting forbidden except under extreme conditions (to be defined)”: undefined escape hatches become discretionary overrides, which is where discipline leaks.
“Shorts on exhaustion” for Type C: exhaustion is not objectively definable, and meme shorts have unbounded loss. GME went from roughly $20 to $483 intraday in January 2021.
“Extra confirmation” and “wider stops” for Type D: undefined, and double-penalizes with ATR-based sizing.
“Breadth”: which measure, which threshold, what lag?
“Earnings blackout?”: handle with sizing, not a binary rule (Q5/Q6).

Redundant components (false precision)

RSI, consecutive up/down days, and distance from MA in ATR units are all functions of recent price change, with pairwise correlations typically 0.6–0.8. Three inputs ≈ one.
ADX measures trend strength, not direction, and is lagging and noisy below ~20. It adds little beyond MA slope.
HH/HL structure is subjective unless you fix a pivot definition, and its results are sensitive to that choice.

Missing

Exit rules. The draft has an invalidation level and a time stop but no trailing or trend-end logic. Exits drive capture more than entries.
Portfolio-level risk. Eight high-beta tech longs is one position. There are no correlation, sector, or portfolio-beta caps.
Costs and taxes. Weeks-to-months turnover means mostly short-term gains vs. long-term for buy-and-hold. That is a hurdle of roughly 20–35% of gains for a US taxable account.
A cash-yield assumption. Flat time earns T-bill rates, not zero.
An ablation plan. There is currently no way to tell which layers add value.
2. Objective Layer 0

All data must be point-in-time (as-of-date fundamentals with reporting lag, historical index membership). Beta and short-interest data are noisy, so use rules that tolerate that.

Type A: “Secular leader” (shorting restricted)

Require ALL:

Float-adjusted market-cap rank ≤ 30 in the US universe, or ≥ 0.5% weight in SPY.
Positive operating income in ≥ 10 of the last 12 quarters, and positive TTM free cash flow.
5-year EPS CAGR ≥ 8% and 3-year revenue CAGR ≥ 6%.
5-year annualized excess return vs SPY ≥ +3 pp, and close above the 200-day MA on ≥ 70% of days over the last 3 years.
Type C: “Meme / squeeze-prone” (excluded both sides)

Flag if it meets (1 or 2) AND (3 or 4), checked daily over the last 20 days:

Short interest ≥ 15% of float, or days-to-cover ≥ 5 (FINRA data is bi-monthly with a ~1–2 week lag, so treat it as a stale input).
Float < 50M shares, or float-adjusted cap < $3B.
20-day annualized realized vol > 100%, or 20-day return > +100%.
5-day avg dollar volume > 5× the 60-day average.

Requiring (1 or 2) is deliberate. A pure “parabolic” test misclassifies large-cap momentum winners (e.g., 2023–24 AI names, crypto proxies). Parabolic + large float + low short interest = Type D, not C.

Hysteresis: clear the flag only after 60 trading days with no triggers. Memes recur (GME and AMC revived multiple times).

Cheaper alternative: a universe filter (price ≥ $10, ADV ≥ $100M, cap ≥ $5B, short interest < 15% of float, 60-day ATR% < 5%) removes most memes without a “type” at all.

Type D: High-beta

Flag if either holds:

Blume-adjusted beta (0.67 × raw 252-day daily beta vs SPY + 0.33) ≥ 1.4.
60-day ATR14/close ≥ 3.0% (SPY is typically ~1%).

Don’t use raw beta alone. Estimation error is ±0.2–0.3, and it is unstable across regimes.

Update frequency and migration
Fundamentals: re-evaluate the A/B split monthly, and on each earnings release (+1 day).
Meme flag: daily.
Beta/ATR: monthly.
Asymmetric hysteresis: downgrades are immediate, upgrades slow (2 consecutive monthly passes, ≥ 12 months after a downgrade).

A → B downgrade (“broken leader”) if (i) AND any of (ii)–(iv):

(i) Close < 200-day MA and the 200-day slope is negative over 40 days.
(ii) Drawdown ≥ 30% from the 252-day high.
(iii) 6-month return vs SPY ≤ −20 pp.
(iv) Two consecutive quarters of YoY revenue decline, or TTM FCF turns negative.

This resolves your open “extreme conditions” question without a discretionary override. A leader can be shorted only after it has demonstrably stopped being one.

Better framing: the A label matters only for the short veto. You can approximate it without fundamentals: no shorts on any stock within 20% of its 52-week high, or with 12–1 momentum above the median. That is simpler, has no hindsight problem, and tests the same intuition directly.

3. Layers 1–2 quantified
Layer 1: Regime (SPY primary, QQQ as confirmation for tech-heavy books)

Score 0–4 on weekly closes:

SPY close vs 200-day SMA, with a ±2% band: flips “above” only at > 1.02× SMA, flips “below” only at < 0.98× SMA (+1 if above).
200-day SMA today > its value 20 days ago (+1).
Breadth: % of S&P 500 above the 200-day MA > 55%, exit below 45% (+1).
VIX < 22 AND VIX/VIX3M < 1.0, i.e., no backwardation (+1).

States:

Risk-on: score ≥ 3
Risk-off: score ≤ 1 AND SPY < 0.98 × 200-day SMA
Neutral: everything else

Persistence: a new state must hold 10 trading days before it takes effect. The only exception is a fast risk-off override (SPY ≥ 10% below its 252-day high AND below its 200-day SMA).

Graded exposure, not binary: Risk-on = 100% of risk budget, Neutral = 50%, Risk-off = 0% new longs. Binary exits were the likely failure mode in your 200-day rotation test.

Whipsaw targets (diagnostic, not optimized):

Regime changes ≤ 2/yr on average.
Median state duration ≥ 8 weeks.
Fewer than 20% of changes reversing within 20 trading days.

Also measure how much time is actually spent in Neutral. The “70% range-bound” figure is a common assertion that depends heavily on definition.

Layer 2: Trend Score (weekly bars, 0–100, long version; mirror for shorts)
Close > 40-week SMA and the 40-week SMA 10 weeks ago < today: 25
10-week SMA > 40-week SMA: 15
Swing structure over 26 weeks using fixed 3-week pivots (higher swing high and higher swing low): 20
Within 15% of the 52-week high: 10
26-week return vs SPY > 0: 15
12–1 momentum above the universe median: 10
Weekly ADX(14) > 20: 5 (a gate only; low weight)

State rules:

Up: score ≥ 70 for 2 consecutive weekly closes. Exit the state at < 55.
Down: score ≤ 30 for 2 consecutive weekly closes. Exit at > 45.
Between: Range.

The 15-point hysteresis band is the whipsaw control. Expect roughly 1–3 state changes per stock per year, and verify.

Weekly vs daily conflict

Weekly wins on direction. Daily can only veto or delay (move to Flat, or hold existing positions with stops). It can never flip direction. Specifically:

Weekly Up + daily down: no new longs (a pullback is happening). Existing positions are governed by the stop.
Weekly Down + daily up: no new shorts, because a bear-market rally is the squeeze setup.
No short is ever initiated on daily signals alone.

The cost is later entry. Measure it directly, since late entry is why prior capture was ~13%.

4. Direction Permission Matrix

Sizes are multiples of base risk R (suggested R = 0.5% of equity at the stop). F = flat/no new trade.

Type	Regime	Stock Up	Stock Range	Stock Down
A	On	L 1.0	F	F (no short)
A	Neutral	L 0.5	F	F
A	Off	L 0.5 (only if 26w RS vs SPY > 0)	F	F, until reclassified as B (see Q2)
B	On	L 1.0	F	F
B	Neutral	L 0.5	F	F
B	Off	L 0.5 (RS leaders only)	F	S 0.5
C	any	F	F	F (excluded)
D	as B	as B	as B	S 0.25, preferably via defined-risk puts/spreads
E (SPY/QQQ)	On	L 1.0	n/a	n/a
E	Neutral	L 0.5	n/a	n/a
E	Off	Cash; no outright short (optional hedge ≤ 25% of equity)		

For Type E the regime is the signal, so the trend columns collapse. A principle runs through the table: shorts require double confirmation (Regime Off AND stock weekly Down).

Hard cases
(a) Strong leader in a genuine bear/breakdown. While labeled A, the answer is F, never short. Once the broken-leader test fires, it migrates to B and falls under Off + Down = S 0.5. Expect the migration to lag (often after a ~25–30% drawdown), so you will miss the first leg. That is the price of avoiding a squeeze on an intact leader.
(b) Meme stock in a strong uptrend. F. You will miss spectacular runs. Accepting that is consistent with capital preservation.
(c) High-beta stock aligned with the index trend. On + Up gives L at ATR-based size (smaller automatically). This is where most of the expected return comes from, so cap portfolio beta-adjusted exposure (≤ 1.0–1.2× equity) and sector concentration (≤ 30%).
(d) Index uptrend, stock downtrend: F both ways. Don’t buy a falling stock, and don’t short against a bull tape (losers can rip violently in rebounds). Index downtrend, stock uptrend: L 0.5 only with positive 26-week RS vs SPY, otherwise F.
5. Entry Score vs Trend Score

The Trend Score (Q3) answers whether a direction is permitted. The Entry Score answers whether now is a good price to act. Both must pass independently. Never multiply or average them.

Entry Score (long, 0–100)
E1. Extension (30): (close − EMA20) / ATR14 ≤ 0.5 → 30; 0.5–1.5 → 20; 1.5–2.5 → 8; > 2.5 → 0.
E2. Trigger (30):
Pullback: held a rising 20/50-day MA or prior swing low, then closed above the previous day’s high → 30.
Breakout: close above the prior 55-day high → 25 (+5 if it holds above that level on a subsequent close).
E3. Volume (20): pullback setup with 20-day up-volume/down-volume > 1.2, or breakout day volume ≥ 1.5× the 50-day average → 20; partial credit for 1.0–1.2×/1.2–1.5×.
E4. Event/vol (20): earnings ≥ 10 trading days away (10); ATR10/ATR60 < 0.9 (5); no gap > 2 ATR in the last 5 days (5).

Minimum to enter: Entry Score ≥ 65, AND Trend state = Up, AND E1 ≥ 20 (a hard stop on chasing). If the score is 50–64 with the trend intact, allow up to 10 trading days of waiting, then skip. Don’t chase later.

Set the weights by judgment, then test an equal-weight version as a robustness check. Do not optimize them. Delete RSI and “consecutive days”; they are redundant with E1.

Breakout vs pullback, by type

This is an empirical question. The literature has no robust verdict, so test it (Q7).

Situation	Preferred entry	Rationale
Strong trend (Trend Score ≥ 85, weekly ADX > 25), Type A, Type E	Breakout, or shallow pullback to 10/20-day EMA; optionally scale 50/50	Strong trends rarely retrace to the 50-day MA. Waiting for a deep pullback is a direct cause of low capture.
Moderate trend (70–85), Type B cyclicals	Pullback to the 50-day MA or prior breakout level	False-breakout rates are higher in cyclicals and range-prone names. Require volume and regime On for breakouts.
Type D (high-beta)	Pullback only, or breakout after ≥ 4 weeks of consolidation with ATR contraction	A failed breakout costs about 2× in ATR terms.
Shorts	Failed rally under a falling 20/50-day MA (lower high); avoid fresh breakdown lows	Panic lows are where squeezes start.
6. Long/short asymmetry
Dimension	Long	Short
Regime requirement	On, or Neutral at half size	Off only, held ≥ 10 days
Trend confirmation	Trend ≥ 70 for 2 weekly closes	Trend ≤ 30 for 2 weekly closes, AND below falling 50- and 200-day MA, AND 26w RS vs SPY ≤ −10 pp
Entry speed	Normal	Slower to enter, faster to exit
Base risk	0.5% of equity	0.25–0.5% (half)
Notional cap per name	8% of equity	3% of equity; size to the smaller of risk-based and gap-based (a +25% overnight gap costs ≤ ~1% of equity)
Gross cap	n/a	25% of equity
Initial stop	2.5–3× ATR14 below entry, or below the last weekly swing low (not tighter than 2 ATR)	2× ATR14 above entry, or above the last lower high
Trailing exit	Chandelier, 3× ATR(22) from highest close	2.5× ATR(22) from lowest close; cover half at +2R
Time stop	20 days with < +0.5R open profit; otherwise no hard max	30 days if not > +1R; max 60 days, then must requalify
Earnings	Reduce size if earnings are inside the horizon	No new shorts within 5 trading days of earnings; cover or hedge before the print

Squeeze and crowding filters (shorts only):

Short interest < 15% of float and days-to-cover < 5.
Borrow fee < 5%/yr, and not on a hard-to-borrow list.
Price ≥ $10 and ADV ≥ $100M.
Not up > 15% in the last 5 days (a bounce that hasn’t yet failed).
SPY not up ≥ 8% from its 20-day low (a bear-rally guard).

Instrument: for capital preservation, prefer defined-risk shorts (put spreads) over short stock. Theta is the price of a capped loss.

Shorts also have to cover borrow, dividends, and drift, so the hurdle is higher than the mirror-image long.

7. Pre-registered backtest

Universe: point-in-time S&P 500 constituents (including delisted names) plus SPY and QQQ, from a database with proper delisting returns.

Period: trade from January 2000 to the latest full year (indicators need data from ~1996). That covers 2000–02 (about −49%), 2007–09 (about −57%), the 2020 crash (about −34%), and 2022 (about −25%). Design and freeze using 2000–2012, run the full test on 2013–latest exactly once, and then keep a forward paper-trading window as the final gate. Note that you’ve already seen how prior systems did on much of this data, so some contamination is unavoidable. Say so in the pre-registration.

Parameters: exactly one frozen set. Report a sensitivity grid (±20% on each threshold) but do not select from it.

Costs:

Large caps: 5 bps per side, plus 0.1 ATR slippage on stop orders.
Stress at 2× and 3×.
Short borrow: 0.5% base, stress at 3% and 5%, and pay dividends.
Cash earns the T-bill rate when flat.
Report turnover, the short-term gain share, and an after-tax estimate.

Benchmarks:

SPY buy-and-hold (total return).
Volatility-matched SPY/T-bill blend.
Simple 10-month SMA timing on SPY.
Baseline Layers 1+2 only (long-only), as the ablation base.
Random-entry null: same exposure and holding-time distribution, 1,000 Monte Carlo runs, to test whether entry timing adds anything.
Optionally, long-only top-decile 12–1 momentum.

Pass/fail (all required, fixed in advance):

Drawdown: max drawdown ≤ 0.6× SPY’s over the full sample, and ≤ 0.5× SPY’s in each of the four crisis windows.
Insurance cost: net CAGR ≥ SPY CAGR − 2.5 pp/yr.
Risk-adjusted: net Sharpe (excess over T-bill) ≥ SPY’s. Also up-capture ≥ 70% and down-capture ≤ 50%.
Cost robustness: net Sharpe stays ≥ SPY’s − 0.1 at 2× costs.
Ablation: each added layer (Layer 0 vetoes, Layer 4 entry gate, shorts) must improve Calmar vs the baseline without it. Any layer that fails is deleted.
Short book: standalone net P&L positive in ≥ 3 of 4 crisis windows after borrow and dividends. Otherwise delete shorts.
Layer 0 counterfactual: the vetoed trades (shorts on Type A, longs on Type C) must have lower mean R than permitted trades. If a vetoed class would have been profitable net of costs, the veto is costing money.
Entry score: beats the random-entry null at p < 0.10 on mean R, and the breakout-vs-pullback A/B comparison is reported.

Statistical power warning: the standard error of an annual Sharpe estimate over 25 years is roughly √((1 + 0.5·SR²)/25) ≈ 0.21 for SR ≈ 0.5. You cannot statistically detect Sharpe differences below about 0.3–0.4. That is why the pass criteria lean on drawdown (mechanically measurable) and ablation, not on a claimed Sharpe edge. Use block bootstrap by month or regime for confidence intervals, since trades cluster.

Single most likely failure: compounded conservatism. Regime confirmation, trend hysteresis, an entry-score gate, and the Layer 0 vetoes each reduce exposure and delay entry. Together they leave the system in cash or at half size through V-shaped recoveries (2009, 2020, late 2022–2023, April 2025), where a large share of the equity premium is earned. The result is a net CAGR shortfall well beyond 2.5 pp/yr with no Sharpe improvement, which is your earlier failure again with extra steps. Secondary risks: shorts losing money in bear-market rallies, and Layer 0 labels failing out of sample.

8. If only 5–7 rules survive
Graded regime exposure. SPY vs 200-day with ±2% band and 10-day persistence, scaling exposure 100/50/0. This is the main source of drawdown control. Prior tests suggest it won’t win on return, so judge it on drawdown.
One trend test for longs. Weekly close > 40-week SMA with a rising slope, and positive 26-week RS vs SPY. Drop ADX, HH/HL, and the other components.
Short veto, not a short engine. No single-name shorts unless Regime Off AND weekly Down AND below a falling 200-day MA, capped at 25% gross and 3% per name. This replaces Type A. If the ablation shows shorts don’t help, drop single-name shorts and use cash or a ≤ 25% index hedge.
Tradability and squeeze exclusion filter. Price ≥ $10, ADV ≥ $100M, cap ≥ $5B, short interest < 15% of float, 60-day ATR% < 5%. This replaces Type C.
One sizing formula. Risk 0.5% of equity ÷ (2.5 × ATR14), with caps: 8% notional per name, 30% per sector, portfolio beta-adjusted exposure ≤ 1.0–1.2×.
Anti-chase gate. No entry if close is > 2.5 ATR above the 20-day EMA, and reduce size or skip within 5 days of earnings. This replaces the 0–100 Entry Score.
One exit rule set, fixed before entry. 3× ATR(22) chandelier trailing stop, plus the 20-day no-follow-through time stop.

Delete outright:

Type D as a class. ATR-based sizing and the beta cap already handle it. A separate multiplier double-penalizes.
Type C shorts (“on exhaustion”).
The “extreme conditions” Type A short exception. The migration rule replaces it.
ADX, RSI, and consecutive-days components.
Subjective HH/HL structure unless pivots are mechanically defined.
The 45-cell matrix. It collapses to 2 gates plus 2 vetoes.
Daily-timeframe direction.
Continuous Entry Score weighting (keep only the 2 hard gates).
Breadth in Layer 1, unless the ablation shows it adds value over the 200-day band plus VIX.

Bottom line: the version of this framework most likely to be genuinely different from your failures is the lean one. It uses Layers 1–2 only as exposure control, uses Layer 0 only as vetoes, and treats shorts as a hypothesis to falsify. The ablation ladder is what tells you which parts earn their place.