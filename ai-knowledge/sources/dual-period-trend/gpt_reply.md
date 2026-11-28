# Dual-Timeframe Trend-Following System — Round 1 Design Review

Verdict: Conditionally feasible, but the original system is not production-ready.

The investor has identified two sound principles: align entries with a larger trend and limit losses while preserving the possibility of unusually large winners. However, the central assertion—that quickly moving the stop to breakeven makes a trade safe—is mathematically incorrect.

My recommended design is a weekly trend filter + daily pullback entry + volatility-adjusted initial stop + delayed breakeven protection + weekly trailing stop, with explicit limits on re-entry, gap exposure, and cumulative losses.

The most important questions for the eventual backtest are:

- Does breakeven protection improve portfolio-level expectancy, or merely increase the percentage of trades that appear safe?
- Does daily entry confirmation improve entry efficiency enough to compensate for missed trends?
- Can the strategy survive sideways markets without depending on one exceptional winner to rescue years of transaction costs?

All parameters below are proposed, frozen hypotheses, not empirically optimized values. No backtest results are claimed.

## Q1. Feasibility and the core claim

### 1.1 Controlling losses is necessary, not sufficient

The system is a recognizable form of dual-timeframe trend following with an asymmetric payoff structure. Its components are not inherently novel:

| Component                           | Assessment                                  |
| ----------------------------------- | ------------------------------------------- |
| Higher-timeframe directional filter | Sound trend-following principle             |
| Lower-timeframe confirmed entry     | Plausible, but added value unproven         |
| Initial structural stop             | Sound if correctly sized                    |
| Rapid breakeven ratchet             | Weakest theoretical component               |
| Higher-timeframe trailing exit      | Sound principle, significant give-back risk |
| Unlimited stop-out/re-entry cycle   | Fundamentally unsafe without a budget       |

Its positive expectancy must come from a favorable distribution of future price movements, not merely from restricting the loss on individual trades.

### 1.2 Expectancy arithmetic

Let:

- \\(p_w\\): proportion of winning trades
- \\(p_l\\): proportion of losing trades
- \\(p_s\\): proportion of breakeven scratches
- \\(W\\): average gross winner in initial-risk units
- \\(L\\): average gross loser in initial-risk units
- \\(c\\): average round-trip cost in the same units

Then:

\\[ p_w+p_l+p_s=1 \\]

\\[ \boxed{\mathbb E[R]=p_wW-p_lL-c} \\]

Here, \\(1R\\) is the entry-to-initial-stop dollar risk, before costs.

With no scratches, \\(L=1\\), and an average cost of \\(0.08R\\), the minimum winning proportion is:

\\[ p_w^{\min}=\frac{1.08}{W+1} \\]

| Average winner | Minimum win rate to break even |
| -------------- | ------------------------------ |
| 2R             | 36.0%                          |
| 3R             | 27.0%                          |
| 4R             | 21.6%                          |
| 5R             | 18.0%                          |
| 8R             | 12.0%                          |

These thresholds assume that average realized losses remain exactly 1R. Gaps producing 2R–4R losses raise the required win rate.

Now consider the investor's preferred distribution: 40% scratches, 50% losses, 10% winners averaging 4R.

\\[ \mathbb E[R]=0.10(4)-0.50(1)-0.08 =\boxed{-0.18R} \\]

Despite 40% of trades appearing to break even, the strategy loses money.

With 40% scratches and 4R winners, break-even requires winners to represent at least 13.6% of all trades, assuming the remaining non-scratches lose 1R and costs average 0.08R.

Importantly, this is not evidence that 13.6% is achievable. It is simply the required threshold.

### 1.3 What the research actually supports

The evidence supports trend following as a broad phenomenon, but not this specific stop-management recipe.

Moskowitz, Ooi and Pedersen (2012) document time-series momentum across 58 liquid futures markets. Their principal finding concerns return persistence over approximately 1–12 months, followed by partial reversals over longer horizons.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://doi.org\&sz=32)

DOI



Hurst, Ooi and Pedersen (2017) extend diversified trend-following evidence across a much longer historical sample. However, those results involve multiple markets and long/short exposure—not a concentrated, long-only portfolio of U.S. stocks and ETFs using tight daily stops.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.aqr.com\&sz=32)

AQR Capital Management



There is also research documenting intraday momentum, but it concerns specific intraday patterns rather than universal profitability from every short-timeframe trend signal. Some intraday predictability reverses over subsequent days.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://ideas.repec.org\&sz=32)

IDEAS/RePEc+1



Therefore there is no universal timeframe at which trend following suddenly stops working. The strongest directly applicable evidence is for intermediate-term persistence. At shorter horizons, signal strength, noise, market microstructure, costs, and the precise trading rule become increasingly important.

### 1.4 The hidden assumptions

The investor implicitly requires:

1. Sufficiently persistent directional movements after entry—not simply the existence of historical trends.
2. A favorable distribution of maximum favorable excursion (MFE) relative to maximum adverse excursion (MAE).
3. Stop fills reasonably close to their intended levels.
4. Enough remaining capital and psychological stamina after repeated stop-outs.
5. A sufficiently large share of major trends remaining accessible after the breakeven ratchet is activated.

The historical success of diversified trend following does not establish any of these conditions for this particular implementation.

Expected reviewer disagreement #1: Another reviewer may defend early breakeven as psychologically valuable. That is reasonable as a behavioral argument, but the appropriate test is whether its improvement in realized adherence outweighs its reduction in mechanical expectancy. A higher scratch rate is not itself evidence of better risk control.

## Q2. Defect hunt — ranked by severity

The following ranking prioritizes catastrophic capital loss first, then defects that destroy long-run expectancy.

| Rank | Failure mode and mechanism                                                                                                              | Most damaging conditions             | Required diagnostic                                                  |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ | -------------------------------------------------------------------- |
| 1    | No position sizing. A small stop distance can create an oversized position; a gap then destroys many normal trades' profits.            | Earnings, volatility shocks          | Worst loss as % of equity; worst realized R; gap loss/expected risk  |
| 2    | Early breakeven. Normal pullbacks remove positions that subsequently become large winners.                                              | Volatile but persistent uptrends     | MFE after scratch; counterfactual +3R survival rate                  |
| 3    | MA(5) whipsaw. Short trend-state duration generates repeated entries and exits.                                                         | Sideways markets                     | Weekly state flips/year; losses per episode; turnover                |
| 4    | Unbounded re-entry. Many individually affordable losses accumulate into a large episode-level loss.                                     | False breakouts and prolonged ranges | Trades/episode; cumulative episode R; fees/episode                   |
| 5    | Double confirmation lag. Higher-timeframe confirmation followed by lower-timeframe confirmation consumes much of the move.              | Fast breakouts, V-shaped recoveries  | Entry delay; captured trend return; initial risk/remaining excursion |
| 6    | Stops cannot guarantee execution prices. Overnight opening gaps bypass planned stop levels.                                             | Single-stock earnings, market crises | Gap-through-stop frequency; stop shortfall; conditional tail loss    |
| 7    | Wide weekly trailing stop. Large unrealized gains can disappear before a weekly stop triggers.                                          | NVDA-like volatile stocks            | MFE-to-realized give-back ratio; peak-to-exit drawdown               |
| 8    | Repeated trend-boundary crossings. A trend rule with no hysteresis alternates rapidly between flat and long.                            | Flattening moving averages           | Transition rate; average episode duration                            |
| 9    | Small trades consumed by costs. Scratches are negative after commissions and slippage.                                                  | Low capital, frequent re-entry       | Cost in R/trade; cost as % gross profits                             |
| 10   | Concentration and discretionary exceptions. Correlated names generate simultaneous losses; manual averaging down violates the strategy. | Broad equity selloffs                | Aggregate open risk; correlation clusters; rule violations           |

Transaction costs are especially important here: research on optimal trend following explicitly treats the interaction between trend signals and trading costs as a nontrivial optimization problem.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sciencedirect.com\&sz=32)

ScienceDirect



### 2.1 Quantifying the breakeven paradox

Consider a deliberately simple benchmark: a driftless, continuous Brownian price process starting at 0R, with an initial stop at −1R and a hypothetical winning milestone at +3R.

Without a breakeven rule:

\\[ P(+3R\text{ before }-1R)=\frac{1}{4}=25\\% \\]

If the stop is moved to 0R immediately after the price reaches +1R:

\\[ P(+1R\text{ before }-1R)=\frac12 \\]

\\[ P(+3R\text{ before }0R\mid+1R)=\frac13 \\]

Therefore:

\\[ \boxed{P(\text{trade survives to }+3R)=\frac16=16.7\\%} \\]

The survival probability falls from 25% to 16.7%: one-third fewer trades reach the +3R milestone while still open.

The underlying price's probability of eventually reaching +3R has not changed. Only the stop rule has changed which trades remain alive to capture it.

This is a mathematical illustration under zero drift, not a measured probability for SPY, QQQ, or NVDA. Real distributions have drift, clustered volatility, jumps, and more complicated trailing-stop behavior.

The empirical question is whether losses avoided by breakeven outweigh the winners prematurely closed.

### 2.2 Two important conceptual corrections

"Never take profit" does not conflict with a higher-timeframe trend-change exit, provided the intended rule is never use a fixed profit target. A trailing stop or reversal exit is still a deliberate exit rule; it simply is not a predetermined take-profit target.

The claim that markets range 70% of the time is also not a usable statistic without a definition of a range and a sampling horizon. For example, an efficiency-ratio threshold, ADX threshold, or absence of a 20-week breakout can produce materially different range percentages. No universal 70% constant should enter the code.

## Q3. Large-timeframe trend definition

### 3.1 Why weekly MA(5) is a serious problem

The investor's actual implementation uses one 5-period moving average to determine the higher-timeframe direction.

With weekly bars, a 5-week SMA is approximately a one-month reference price. It is a very short, reactive trend indicator for a strategy intended to hold positions for weeks or months.

There is a useful theoretical way to quantify the problem.

Under an illustrative model of independent, identically distributed, zero-mean Gaussian weekly returns, define:

\\[ D_t=C_t-SMA_5(C)\_t \\]

Then:

\\[ D_t=\frac{4r_t+3r\_{t-1}+2r\_{t-2}+r\_{t-3}}5 \\]

The correlation between consecutive \\(D_t\\) values is \\(2/3\\). Consequently, the probability of a sign flip is:

\\[ P(\operatorname{sign}D_t\ne\operatorname{sign}D\_{t-1}) =\frac{\arccos(2/3)}{\pi}\approx26.8\\% \\]

That is approximately 14 sign flips per 52 weeks under this simplified sideways, driftless model.

This is not an empirical estimate of how often the actual ETFs flip. It demonstrates that weekly MA(5) is intrinsically capable of producing high turnover even when returns contain no directional information.

It is therefore poorly matched to the author's claim that higher-timeframe exits inherently prevent frequent trading.

### 3.2 V1 primary trend rule: weekly EMA(20) with ATR hysteresis

Use only fully completed exchange weeks.

Define:

\\[ M_w=EMA\_{20}(C_w) \\]

\\[ A_w=ATR\_{14,\mathrm{Wilder}}(H_w,L_w,C_w) \\]

\\[ U_w=M_w+0.5A_w,\qquad D_w=M_w-0.5A_w \\]

All calculations use completed weekly bars. EMA(20) is initialized using an SMA of the first 20 weekly closes.

UP episode begins after two consecutive completed weeks satisfying both:

\\[ C_w>U_w \\]

\\[ M_w>M\_{w-4} \\]

The state changes to `UP` after the second qualifying weekly close. Trading may begin at the next daily session's open.

UP episode ends after two consecutive completed weeks satisfying:

\\[ C_w\<D_w \\]

The position exits at the next session's open if it has not already been stopped.

During an active episode, one nonqualifying or weak week does not automatically end the trend. The upper and lower boundaries are intentionally different.

The price hysteresis band has total width:

\\[ U_w-D_w=1.0A_w \\]

Thus the boundary is volatility-scaled. The EMA slope and confirmation count are not.

A new episode requires a fresh qualifying start after the previous episode has ended. The state is otherwise `FLAT` or `UP`; no separate short-selling state is needed.

Long-only interpretation: A downtrend means hold cash, not short the security. No inverse ETF or defensive asset rotation is included in V1. Adding such a rotation would introduce a separate asset-allocation strategy that needs its own test.

### 3.3 Robustness alternative: weekly Donchian breakout

Test separately, not as an extra filter applied to V1:

\\[ \text{Enter UP if }C_w>\max(H\_{w-26},\ldots,H\_{w-1}) \\]

\\[ \text{End UP if }C_w<\min(L\_{w-13},\ldots,L\_{w-1}) \\]

Use the same next-session execution convention, with no additional confirmation. This 26/13-week breakout system provides an independent trend definition based on observed extremes rather than a moving-average slope.

It is not explicitly ATR-scaled; its lookback channels adapt indirectly to realized price ranges.

Expected reviewer disagreement #2: Another expert may prefer MA(5) or EMA(10) for faster recognition. I prefer EMA(20) with hysteresis for the specified holding horizon. Faster is not necessarily better when the investor's principal failure mode has already been excessive whipsaw.

## Q4. Small-timeframe entry — exact right-side rules

### 4.1 Primary entry: ATR pullback followed by a 3-day high reclaim

Use daily bars inside an active weekly `UP` episode.

Define:

\\[ A_d=ATR\_{14,\mathrm{Wilder}}(H_d,L_d,C_d) \\]

\\[ E_d=EMA\_{10}(C_d) \\]

The daily EMA is initialized from the first 10 closes.

The entry engine has three states: `SEEK_PULLBACK`, `PULLBACK_ACTIVE`, and `ENTRY_PENDING`.

Stage A — Identify a meaningful pullback

After a new weekly UP episode begins, initialize a running peak \\(P\\) using the first eligible day's high. Update it using subsequent daily highs.

Activate a pullback at daily close \\(d\\) when:

\\[ C_d\le P-A_d \\]

Record the activation date, the reference peak \\(P\\), and the pullback low \\(L\_{\min}=L_d\\).

No entry is allowed until at least one subsequent daily bar completes.

Stage B — Wait for confirmation

During the next 10 trading sessions, update \\(L\_{\min}\\) with each day's low.

A confirmed right-side signal occurs when:

\\[ C_d>\max(H\_{d-1},H\_{d-2},H\_{d-3}) \\]

and:

\\[ C_d>E_d \\]

Both conditions must hold at the same daily close.

This rejects weak rebounds that fail to reclaim a minor three-day resistance level.

Stage C — Execute

Place a market order for the next trading session's regular-session open.

Cancel rather than chase if:

\\[ |O\_{d+1}-C_d|>0.75A_d \\]

The initial-stop distance and portfolio constraints must also pass Q5–Q6 before the order is accepted.

Setup invalidation and expiration

A pullback setup is invalidated when its weekly UP episode ends, or a daily close falls below \\(P-3A_d\\). The latter starts a five-session cooldown before a fresh setup can form.

An untriggered setup expires after 10 sessions. On expiration, reset to `SEEK_PULLBACK` and initialize a new reference peak using the expiration day's high.

After any entry attempt, successful or skipped, the old pullback setup is discarded. Following a stop-out, the Q6 cooldown applies, and the next eligible daily close starts a fresh search.

### 4.2 Worked example: the price of confirmation

Assume:

Reference high

## $100.00

Daily ATR(14)

## $2.00

Pullback low

## $96.50

Suppose the confirmation bar closes at $98.50 and the next open is $98.80.

With the initial-stop formula defined in Q5:

\\[ S_0=\min(96.50-0.50,\ 98.80-2.50)=96.00 \\]

\\[ R\_{\text{price}}=98.80-96.00=2.80 \\]

The entry stop distance is 1.4 daily ATRs.

Illustrative price levels, not a forecast

A subsequent move to $110 generates:

\\[ \frac{110-98.80}{2.80}=4R \\]

But if confirmation arrives at $102 with the same structural low near $96, initial risk rises to approximately $6, or 3 ATRs. The setup should be skipped rather than accepted solely because it has finally confirmed.

This illustrates the fundamental trade-off: confirmation may improve the probability of a successful reversal, but reduces the remaining reward relative to the stop distance.

Expected reviewer disagreement #3: Some reviewers will prefer a buy-stop above the previous three-day high to reduce confirmation lag. That is a reasonable live-trading alternative. However, close-confirmed signals executed at the next open are easier to reproduce from daily OHLCV without unknowable intraday sequencing.

## Q5. Initial stop, breakeven, trailing stop and gaps

### 5.1 Initial stop: structure, with a volatility floor

Use the lowest observed daily low from pullback activation through confirmation.

Let \\(P_0\\) be the actual next-session opening entry price, \\(A\\) the ATR known on the confirmation date, and \\(L\_{\min}\\) the pullback low.

\\[ \boxed{S_0=\min(L\_{\min}-0.25A,\ P_0-1.25A)} \\]

\\[ d_0=P_0-S_0 \\]

Trade only when:

\\[ \boxed{0\<d_0\le2.5A} \\]

The minimum distance of 1.25 ATRs discourages stops placed inside ordinary daily price noise. The maximum of 2.5 ATRs prevents late, excessively expensive entries.

Once established, the initial stop never moves downward. Position size is calculated using the actual \\(d_0\\).

### 5.2 Breakeven stage: recommend +1.5R, not +0.5R

The table extends the Brownian milestone illustration from Q2.

| Breakeven trigger | Probability trade survives to +3R | Probability of a BE scratch before +3R |
| ----------------- | --------------------------------- | -------------------------------------- |
| +0.5R             | 11.1%                             | 55.6%                                  |
| +1.0R             | 16.7%                             | 33.3%                                  |
| +1.5R             | 20.0%                             | 20.0%                                  |
| Never             | 25.0%                             | 0%                                     |

Model-derived values for a zero-drift Brownian process with an initial −1R stop and hypothetical +3R target. These are not historical trading results; they illustrate the mechanical impact of each breakeven threshold.

The early ratchet has the most severe effect on the paths the investor wants to capture.

The example daily ATR percentages supplied in the brief—roughly 1.5% for SPY, 2.4% for QQQ, and 5% for NVDA—also show why fixed percentage breakeven thresholds are unsuitable across these assets. These are illustrative volatility assumptions, not verified constant or current ATR values.

For a 1.5-ATR initial risk, +0.5R corresponds to only a 0.75-ATR favorable movement. A pullback of that magnitude is not particularly unusual, especially for volatile equities.

V1 rule:

Move the stop to the gross entry price only after a completed daily close satisfies:

\\[ \boxed{C_d\ge P_0+1.5d_0} \\]

Then:

\\[ S\_{\mathrm{BE}}=P_0 \\]

The new stop becomes effective at the next regular-session open. A high touching +1.5R intraday is insufficient.

This is gross breakeven, not guaranteed net breakeven: commissions, slippage, and gaps can still produce losses.

The choice of +1.5R is provisional. The V1-versus-V2 ablation must decide whether this stage deserves to exist at all.

### 5.3 Higher-timeframe trailing: weekly Chandelier(3 ATR)

Use a 3-weekly-ATR Chandelier-style ratchet.

At the end of each completed week \\(w\\), define:

\\[ H_w^\*=\max\\{H_d:\text{entry date}\le d\le\text{end of week }w\\} \\]

The trailing-stop candidate is:

\\[ S_w^{\mathrm{candidate}}=H_w^\*-3A_w \\]

Update the active stop:

\\[ \boxed{S_w=\max(S\_{w-1},S_w^{\mathrm{candidate}},S\_{\mathrm{BE}}\text{ if activated})} \\]

The initial \\(S\_{w-1}\\) is \\(S_0\\). Daily high observations before entry do not contribute to \\(H_w^\*\\).

The trailing calculation updates after each completed weekly close, and the new stop is effective from the next trading session. The existing stop remains active during the week.

The Chandelier calculation runs even if breakeven has not activated. Otherwise, V2 without breakeven could never enter its trailing stage.

### 5.4 How much profit can the Chandelier return?

At a weekly update, the nominal distance from the highest observed post-entry price is:

\\[ G\_{\mathrm{nominal}}=3A_w \\]

For an illustrative volatile stock:

- Entry: $120
- Subsequent high: $150
- Weekly ATR: $12
- Candidate stop: $150 − 3 × $12 = $114

The price has risen 25% from entry to peak, yet a newly calculated stop at $114 is below the original entry.

The actual protected stop might be higher because previous ratchets never loosen, but this example demonstrates that the Chandelier candidate alone does not guarantee preservation of a large gain.

There is no defensible numerical expected give-back without a return-path distribution. The formula specifies nominal stop distance, not expected realized profit.

Overnight gaps and the delay between weekly updates can also produce realized give-back greater than 3 ATRs.

### 5.5 Large-timeframe reversal before stop activation

If the Q3 weekly UP state ends before the active stop is hit, exit at the next regular-session open.

Do not wait for the stop.

The directional premise has been invalidated, and this rule keeps the trend filter operationally meaningful. It is a trend-reversal exit, not a fixed profit target.

No scaling out, fixed take-profit, or averaging down is permitted in V1.

### 5.6 Overnight gap constraint

A stop order is not a guaranteed-price exit. The system therefore needs two separate risk budgets:

- Planned initial-stop risk: 0.50% of account equity per trade.
- Stress-gap loss budget: 1.50% of account equity per trade.

Let \\(V\\) be account equity, \\(q\\) the number of shares, and \\(g\\) the assumed additional gap severity.

Use:

\\[ g= \begin{cases} 0.10,& SPY,\ QQQ,\ GLD\\\ 0.25,& NVDA \end{cases} \\]

Conservatively assume the stock is already near its initial stop when the additional gap occurs.

Require:

\\[ \boxed{q(d_0+gP_0)+C\_{\mathrm{roundtrip}}(q)\le0.015V} \\]

These are specified stress scenarios, not asserted historical maximum gaps.

For example, on a $20,000 account, an NVDA entry at $200 with a $16 initial stop distance has a modeled stressed per-share loss of:

\\[ 16+0.25(200)=\\$66 \\]

The $300 stress budget allows at most four whole shares before cost adjustments, or $800 notional. This is intentionally restrictive.

No stop or sizing formula guarantees losses cannot exceed the stress budget. Gaps can exceed the assumed scenario, markets can halt, and fills can deteriorate. The appropriate interpretation is scenario-constrained risk, not guaranteed safety.

## Q6. Position sizing, re-entry limits and costs

### 6.1 Risk budgets

Use the following fixed risk policy for V1:

| Parameter                           | Frozen value            |
| ----------------------------------- | ----------------------- |
| Planned initial-stop risk per entry | 0.50% equity            |
| Stress-gap budget per entry         | 1.50% equity            |
| Maximum concurrent positions        | 3                       |
| SPY/QQQ/NVDA combined planned risk  | 1.00% equity            |
| Total portfolio planned stop risk   | 1.50% equity            |
| Total portfolio stress-gap exposure | 3.00% equity            |
| Maximum entries per asset/episode   | 2                       |
| Cooldown after stop-out             | 5 full trading sessions |
| Cumulative loss cutoff per episode  | 2.0R                    |

The episode loss budget applies to the sum of realized losing trades measured in their own initial-risk units. Winning trades do not replenish it. Gaps may breach the budget; the cutoff determines whether future entries are permitted, not the maximum physically possible loss.

### 6.2 Position-size formula

Let \\(V\\) be portfolio equity and \\(C\_{\mathrm{RT}}(q)\\) the projected round-trip cost for \\(q\\) shares.

The candidate position must satisfy:

\\[ qd_0+C\_{\mathrm{RT}}(q)\le0.005V \\]

\\[ q(d_0+gP_0)+C\_{\mathrm{RT}}(q)\le0.015V \\]

\\[ qP_0\le \begin{cases} 0.20V,&\text{ETF}\\\ 0.08V,&\text{NVDA} \end{cases} \\]

It must also fit settled cash, portfolio risk limits, and the correlation restrictions.

For implementation, begin with the largest whole-share quantity allowed by the approximate constraints, then decrement until all exact constraints, including minimum commissions, pass. No fractional shares or leverage.

Execution correction, binding for the backtest: A next-open market order cannot be canceled based on observing that same opening price while still claiming an opening-price fill. Therefore, the proposed opening-gap cancellation in Q4 must be replaced by an executable convention:

- On the signal close, validate the planned stop distance using the signal close as the reference price.
- Pre-size using a conservative assumed entry price of \\(C\_{\mathrm{signal}}+0.75ATR_d\\), including this price in the planned and stress-risk calculations.
- Submit an unconditional market-on-open order for the next session. Calculate the final stop from the actual fill using Q5.
- Record opening gaps that make the realized stop distance exceed 2.5 ATR as execution-risk exceptions, rather than retroactively deleting those trades.

Thus, the 2.5-ATR rejection rule applies to the planned setup; an unexpected opening gap can breach it. This preserves causal execution and prevents look-ahead bias.

### 6.3 Correlated positions

Treat SPY, QQQ, and NVDA as one equity-risk cluster for conservative sizing.

At most two of these may be held simultaneously. Their combined initial planned risk may not exceed 1.00% of equity, and combined stress-gap exposure may not exceed 2.50%.

GLD may coexist with them subject to the global three-position and risk limits. This is a fixed conservative grouping, not a claim that all three stocks have constant correlations or that GLD is always uncorrelated.

When capital constraints prevent all simultaneous orders from being filled, prioritize eligible candidates by descending normalized weekly EMA slope:

\\[ \text{strength}\_i=\frac{M\_{i,w}-M\_{i,w-4}}{A\_{i,w}} \\]

Break ties alphabetically by ticker. Allocate in that order using equity and cash known before execution.

### 6.4 Re-entry discipline

An episode allows one initial entry and at most one additional entry.

After a stop-out:

- Wait five complete trading sessions; the sixth subsequent session is the earliest potential execution date.
- Require an entirely fresh Q4 pullback-and-confirmation setup.
- Do not add to a losing position or average down.
- Stop entering for the episode after two filled entries or cumulative realized negative trade R reaches 2.0, whichever occurs first.

A net scratch still consumes an entry attempt and triggers the cooldown.

A profitable exit caused by the weekly trend ending naturally terminates the episode.

### 6.5 Transaction-cost assumption

Use a common synthetic cost model for every variant:

\\[ C\_{\mathrm{commission,side}} =\max(\\$1,\ 0.0001N) \\]

\\[ C\_{\mathrm{slippage,side}}=0.0007N \\]

where \\(N\\) is executed notional.

That represents 7 basis points of adverse slippage plus a modeled commission of 1 basis point, subject to a $1 minimum per order.

For sufficiently large orders, the combined cost is 8 bps per side. For a $1,000 order, it becomes 17 bps per side because of the minimum commission.

These are stress-conscious backtest assumptions, not a claim about the investor's exact IBKR fee schedule.

Apply slippage adversely to every fill, including stop fills. Overnight gaps are modeled separately and must not be replaced with an artificial fill at the stop price.

Expected reviewer disagreement #4: The sizing may be considered too conservative, especially for NVDA. I consider that acceptable in v1 because the investor's stated objective is moderate drawdown with no margin. The resulting cash drag must be reported explicitly. A system that works only after ignoring realistic single-name gap exposure does not meet this risk profile.

## Q7. Handling range-bound markets

### Recommendation: no additional chop classifier in V1

I would not add an ADX or efficiency-ratio entry gate in the primary version.

The system already has three protections against chop:

1. Weekly trend confirmation and ATR hysteresis.
2. A volatility-scaled pullback followed by a right-side daily confirmation.
3. A strict two-entry, 2R per-episode loss budget.

The third protection is the most important. It converts an unbounded re-entry process into a finite experiment.

Adding an ADX threshold such as ADX(14) above 20 might reject some false trends, but ADX often strengthens only after a significant move is underway. A second trend-confirmation layer can intensify the very double-lag problem being corrected.

For diagnostics, calculate the 20-day efficiency ratio:

\\[ ER\_{20,d}= \frac{|C_d-C\_{d-20}|} {\sum\_{j=d-19}^{d}|C_j-C\_{j-1}|} \\]

Define it as zero when the denominator is zero.

Report results separately when the entry-day \\(ER\_{20}\\) is below 0.25 and when it is at least 0.25. Do not use this label to decide entries.

This gives the engineer a measurable chop diagnostic without contaminating V1 with another adjustable hyperparameter.

The cost of this choice is intentional: V1 will still lose money on some false trends. The objective is not to eliminate whipsaws, which is impossible, but to cap their accumulated effect so that the strategy remains solvent and available for subsequent trends.

Expected reviewer disagreement #5: A reviewer may favor ADX gating to increase win rate. I would require that filter to improve net expectancy and MAR in an independently frozen experiment before adopting it. An attractive improvement in win rate alone would be insufficient.

## Q8. Fully reproducible backtest specification

### 8.1 Research design

Large timeframe

Completed weekly OHLCV

Small timeframe

Daily OHLCV

Evaluation period

Jan. 2006–Nov. 13, 2026

Universe

SPY, QQQ, NVDA, GLD

Use November 13, 2026 as the last evaluation session, assuming the data extract includes that completed session. No live or historical returns have been downloaded or tested for this review.

This weekly/daily translation preserves the essential structure: slow directional filtering, faster entries, and slower exits.

It does not preserve the original intraday system's trade frequency, signal responsiveness, stop distances, or market-microstructure behavior. It is a test of the strategy architecture, not an exact historical reconstruction of an intraday strategy.

The common start date allows at least 52 weekly bars of warmup after GLD's 2004 launch. Use all available earlier observations for indicator initialization, and do not include warmup-period returns in reported performance.

### 8.2 Frozen ablation variants

| Variant        | Higher-timeframe trend        | Entry                                 | Breakeven | Trailing exit                            | Re-entry                        |
| -------------- | ----------------------------- | ------------------------------------- | --------- | ---------------------------------------- | ------------------------------- |
| V0 Original    | Weekly SMA5                   | Simple daily pullback/reclaim         | +0.5R     | Weekly SMA5 ratchet                      | Uncapped                        |
| V1 Improved    | Weekly EMA20 + ATR hysteresis | Q4 setup                              | +1.5R     | Chandelier 3×weekly ATR                  | Max 2                           |
| V2 No-BE       | Same as V1                    | Same as V1                            | None      | Same as V1                               | Same as V1                      |
| V3 No-small-TF | Same as V1                    | Immediate entry at episode start      | +1.5R     | Same as V1                               | Max 2, no daily re-entry signal |
| Benchmark A    | None                          | Buy-and-hold                          | None      | None                                     | None                            |
| Benchmark B    | Weekly SMA20                  | Enter when weekly close exceeds SMA20 | None      | Exit when weekly close falls below SMA20 | On subsequent signal            |

All variants use the same input prices, assumed execution costs, risk-sizing engine, portfolio constraints, and cash-account rules. V0 deliberately omits episode-entry limits, since unlimited repetition is part of the original proposition. Benchmarks use their conventional capital allocations rather than stop-based sizing.

#### Exact V0 interpretation

The original description is partly discretionary. Freeze the following as the best faithful codification, rather than claiming these are parameters the author explicitly specified:

- Weekly trend is UP when \\(C_w>SMA_5(C)\_w\\), otherwise FLAT.
- A pullback begins with one daily down-close, \\(C_d\<C\_{d-1}\\).
- Within the following five sessions, a daily close above the previous day's high creates a signal; enter at the next open.
- The initial stop is the minimum low of the pullback through the signal day, minus 0.25 daily ATR.
- Activate gross breakeven after a daily close at or above +0.5R, effective next session.
- After each completed week, raise the active stop to \\(\max(S\_{\mathrm{previous}},SMA\_{5,w})\\). Never lower it.
- Exit on stop activation or weekly trend becoming FLAT, executed at the next available opening where appropriate.
- Permit unlimited fresh entries while the same weekly UP episode remains active, subject only to the common portfolio safety constraints.

V0 has no 1.25-ATR noise floor, no 2.5-ATR maximum planned structural stop, no cooldown, and no episode loss limit.

This preserves the substantive weaknesses we need to test.

#### Exact V2 interpretation

Identical to V1 except the breakeven condition and the associated stop floor are disabled.

Weekly trailing still begins from the first completed weekly update after entry.

This is the cleanest comparison for determining whether the breakeven ratchet adds value.

#### Exact V3 interpretation

On the first trading session after a new weekly UP episode starts, enter at the regular-session opening, without requiring a daily pullback or confirmation.

Set:

\\[ S_0=P_0-1.75ATR\_{14,d} \\]

using the daily ATR known at the preceding close.

Keep the +1.5R breakeven rule, weekly trailing stop, position-sizing rules, cooldown, and two-entry limit from V1.

Following a stop-out, the second entry occurs at the first eligible opening after the five-session cooldown, provided the weekly UP state remains active. There is no daily entry trigger.

V3 necessarily uses a standardized ATR initial stop because removing the daily setup also removes the setup's structural low. This difference must be disclosed when interpreting V1 versus V3.

### 8.3 Data and accounting conventions

Use a single frozen, date-stamped OHLCV data extract for all variants, storing its SHA-256 hash and vendor metadata.

For an OHLCV-only experiment, use consistently back-adjusted open, high, low, and close prices, with dividends and splits reflected in the adjustment. This produces a consistent research price series, but adjusted-price stop fills are an approximation to historical tradable stop execution. An exact corporate-action-aware execution backtest would additionally require raw prices, split events, and dividend records.

All prices and calculations are in USD.

Use:

- Daily Wilder ATR(14), daily EMA(10), weekly Wilder ATR(14), and weekly EMA(20), plus the explicitly defined SMA indicators.
- An exchange trading calendar; complete a weekly bar on that week's final actual U.S. equity trading session.
- Zero interest on idle cash, zero borrowing, no leverage, no fractional shares.
- Daily marking of portfolio equity after trades, fees, and closing prices.

For cash-account reproducibility, prohibit new purchases using unsettled proceeds. Model settlement as T+3 before September 5, 2017; T+2 from that date through May 27, 2024; and T+1 beginning May 28, 2024. These transitions are documented by the SEC.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sec.gov\&sz=32)

SEC+1



The starting equity should be $20,000 for the combined portfolio test. Also run separate single-asset tests with $20,000 each, to distinguish stock-specific behavior from capital-allocation effects.

### 8.4 Daily event ordering — essential to avoid look-ahead

For each trading session:

1. Release cash whose settlement date has arrived. Obtain the prior close's portfolio equity and all signals known before the opening.
2. Execute previously scheduled trend-reversal exits and opening-gap stop exits. Do not use their unsettled proceeds for new purchases.
3. Execute pending opening entries, subject to precomputed size and cash constraints. Recalculate the actual initial stop after the entry fill.
4. For every position still open, apply the stop that was active before the session. Stop hits execute during the session according to the OHLC convention below.
5. At the daily close, evaluate new entry signals and breakeven triggers for surviving positions. Changes apply no earlier than the next session.
6. On the last trading day of the week, finalize the weekly OHLC bar, update weekly trend states and Chandelier candidates, and schedule any changes for the following session.

Conservative stop-fill convention

For an active long stop \\(S\\):

\\[ P\_{\mathrm{exit,base}}= \begin{cases} O_d,&O_d\le S\\\ S,&O_d>S\text{ and }L_d\le S\\\ \text{no exit},&L_d>S \end{cases} \\]

Then subtract adverse 7-bp selling slippage and the modeled commission.

For an opening entry, the opening price occurs before the day's subsequent path; if the day's low subsequently crosses the newly established stop, assume the stop is hit.

No stop movement is allowed based on that day's high before assessing that day's low.

For V0 and V1/V3 breakeven, activation occurs only after the close; therefore a +1.5R high and an initial-stop low on the same bar cannot be used to claim that breakeven protected the position.

The daily high and low still cannot reveal the complete intraday path. For MFE reporting on an exit day, use at most the opening price rather than assuming the day's high happened before a stop-out.

Do not retrospectively skip entries because their next opening was unfavorable. Such selection would introduce look-ahead bias.

### 8.5 Required metrics

Calculate returns net of all modeled trading costs.

| Metric           | Exact definition or reporting requirement                                                  |
| ---------------- | ------------------------------------------------------------------------------------------ |
| CAGR             | Geometric annualized portfolio return using calendar elapsed time                          |
| Maximum drawdown | Largest peak-to-trough loss on daily portfolio equity                                      |
| Sharpe           | Annualized mean daily return divided by daily-return standard deviation, 0% cash benchmark |
| MAR              | CAGR divided by absolute maximum drawdown                                                  |
| Win rate         | Fraction of completed trades with positive net P&L                                         |
| Average win/loss | Mean positive net trade R divided by absolute mean negative net trade R                    |
| Expectancy       | Mean net P&L divided by each trade's original dollar risk                                  |
| BE scratch rate  | Fraction exited at an activated BE stop with gross realized P&L within ±0.25R              |
| Winner give-back | \\((MFE-\text{gross realized profit})/MFE\\) on gross winning trades                       |
| Episode loss     | Sum of negative net R for all trades within a weekly trend episode                         |
| Time in market   | % of trading days invested, plus average gross exposure                                    |
| Worst year       | Worst full-calendar-year portfolio return; report 2026 separately as YTD                   |
| Trading costs    | Total dollars, basis points of turnover, and mean cost in R                                |

Also report the percentage of trades that reached +3R MFE but finished with zero or negative net P&L. This is especially important for diagnosing premature exits.

Split all results by SPY, QQQ, NVDA, GLD, by 2006–2014 versus 2015–2026, and by market-stress episodes such as 2008, 2020 and 2022.

For every calendar-month starting date with a complete forward window, compute 12-month and 24-month rolling returns and maximum drawdowns. Report the median, 10th percentile, fraction of positive-return windows, and worst window.

These windows overlap heavily, so do not treat them as independent statistical observations.

Because V1 may carry much more cash than buy-and-hold, report ordinary benchmarks alongside exposure-matched, cash-scaled benchmark results. The latter should be a separate sensitivity, not a replacement for the unscaled benchmark.

### 8.6 Pre-registered rejection criteria

These are decision rules specified before running the comparison.

| Decision                                  | Rejection condition                                                                                                                                                          |
| ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Reject V1 as a viable standalone system   | Net CAGR ≤ 0, portfolio max drawdown > 30%, or MAR < 0.40 over the common sample                                                                                             |
| Reject V1 as sufficiently robust          | Negative net CAGR in either major era, or fewer than 60% of rolling 24-month windows produce positive net returns                                                            |
| Reject V1's added complexity              | MAR fails to exceed the exposure-matched simple weekly MA benchmark by at least 0.10                                                                                         |
| Reject the breakeven stage                | V1 fails to improve portfolio MAR over V2 by at least 0.10, or reduces CAGR by more than 0.5 percentage points without a compensating ≥3-point reduction in maximum drawdown |
| Reject the daily entry layer              | V1 fails to improve MAR over V3 by at least 0.10, or sacrifices more than 1 percentage point of annualized return without meaningful drawdown improvement                    |
| Reject generalizability of an improvement | The improvement is confined to a single asset and does not retain the same direction across the two major eras                                                               |

The criteria are intentionally demanding because the investor is asking whether the additional machinery is worth adopting.

Do not optimize thresholds after seeing the results and then reapply these same criteria as though the test were independent.

### 8.7 Overfitting and reproducibility controls

The independent engineer should freeze parameters, costs, input data, initial capital, and execution rules before running any variants.

There must be no same-week weekly-bar look-ahead, no fills at a prior close after observing that close's signal, no execution-cost omission on scratches, no assumptions that a stop fills at its intended price after a gap, and no changing the universe based on later performance.

The four assets are a deliberately small, selected universe, not a statistically representative sample of stocks. NVDA in particular introduces substantial single-name selection and survivorship considerations. A strategy that succeeds mainly because a known historical mega-winner was included has not established broad generalizability.

Treat 2006–2014 and 2015–2026 as stability partitions rather than claiming the latter is truly untouched out-of-sample data: today's choice of rules may already reflect knowledge of both eras.

Any later parameter exploration should be explicitly labeled exploratory, with a genuinely untouched future period reserved for final validation.

## Final recommendation for the Codex implementation

Recommendation by component

Before empirical testing

| Higher-timeframe trend following     | Retain                   |
| ------------------------------------ | ------------------------ |
| Weekly MA(5) as the main trend state | Replace                  |
| Daily confirmed entry                | Test against V3          |
| Fast move to breakeven               | Do not assume beneficial |
| Weekly trailing exit                 | Retain provisionally     |
| Unlimited re-entry                   | Reject                   |
| Gap-aware sizing and risk budgets    | Required                 |
| Additional chop filter               | Exclude from V1          |

My preferred implementation order is V2 first, then V1, V3, and V0. V2 is the scientifically useful baseline: it retains the trend-following architecture without assuming that a breakeven ratchet creates an advantage.

If V2 outperforms V1, the investor should drop the breakeven stage, regardless of how reassuring its higher scratch rate looks. If V3 outperforms both, the small-timeframe entry layer may be adding complexity without improving results.

The central shift is from "make every individual trade safe as quickly as possible" to "control the loss distribution of the entire trend episode while preserving exposure to the rare large winners."

That is a more defensible foundation for this investor's capital, holding horizon, and drawdown tolerance.