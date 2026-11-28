# GPT 回复原文（GPT Plus，2026-11-12）

> 路由说明：InstaBox 机内 Chromium 的 ChatGPT 网页版（账号 wt yang，Plus；对话 https://chatgpt.com/c/6af4d351-c29c-83ea-a9f7-01eb06fd6aff ），新建对话提问，问题文本与 Claude 完全相同（question_en.txt）。界面努力档显示为 "High"（Thinking，UI 未另行显示具体模型名）；生成耗时页面显示 "Worked for 20m 16s"。经韩国住宅 VPN 出口提问（VPN_ON，出口 IP 14.42.117.153，country=KR，g204=204）。提取方式：点击答复自带 Copy 按钮后回读远程剪贴板，全文 81,058 字符。

# Pyramid Position Building & Exit Strategy

Architecture and quantitative strategy review · November 11, 2026 · Long-only, cash account, IBKR · Investment horizon: 3–24 months

## Executive decision

My preferred architecture is a volatility-sized, risk-capped pyramid with two separate entry engines and one common position-risk manager. The strategy should not force every favourite stock into the same pyramid.

| Security type                          | Preferred approach                                  | Reason                                                                            |
| -------------------------------------- | --------------------------------------------------- | --------------------------------------------------------------------------------- |
| Broad index ETFs                       | Hybrid or systematic DCA                            | Long-run upside participation matters; deep pullbacks can be buying opportunities |
| Persistent-trend growth                | P-UP                                                | Commit more capital only after confirmation                                       |
| Cyclical semiconductors                | P-UP, gated P-DOWN only under additional conditions | A price decline can reflect genuine deterioration in the industry cycle           |
| High-beta, gap-prone stocks            | Small P-UP or no trade                              | Overnight gaps can defeat technical stops                                         |
| Stable defensive/value                 | Gated P-DOWN or lump sum                            | Mean reversion may be more useful than breakout chasing                           |
| Leveraged ETFs and binary-event stocks | Generally neither                                   | Daily-reset effects, discontinuous losses, or unreliable price signals            |

The crucial distinction is between capital allocation, stop-loss risk, and overnight stress loss. A $10,000 position budget does not mean $10,000 should necessarily be deployed.

I will use these starting assumptions throughout:

- Intended capital budget: \\(B=\\$10,000\\) per position, before volatility adjustments.
- Illustrative account equity: \\(E=\\$100,000\\).
- Planned risk per position: \\(R=0.50\\%E=\\$500\\).
- Normal maximum combined open-position stop risk: \\(4\\%E\\), before allowing for correlations.
- Cash-only execution; no borrowing or short selling.
- Daily signals, next-session execution, generally low turnover.

These are proposed risk policies, not empirically optimal constants. The backtest will test whether the entry rules justify their complexity.

## Q1. Theory — why pyramid instead of lump sum or DCA?

### 1.1 Three structurally different pyramids

P-UP — trend pyramid

Price rises: $100 → $103 → $106 → $109.

Buy sizes decrease: 40 → 30 → 20 → 10 shares.

You pay progressively higher prices but demand evidence of an emerging trend.

P-DOWN-A — decreasing-size scale-in

Price falls: $100 → $97 → $94 → $91.

Buy sizes decrease: 40 → 30 → 20 → 10 shares.

Most capital is committed early; lower entries reduce average cost modestly.

P-DOWN-B — increasing-size scale-in

Price falls: $100 → $97 → $94 → $91.

Buy sizes increase: 10 → 20 → 30 → 40 shares.

Achieves a lower average price if every rung fills, but concentrates purchases after adverse price information.

P-DOWN-B resembles a martingale when later position sizes grow geometrically (for example, 1/2/4/8 units) and the investor repeatedly extends the lower boundary. A finite, explicitly funded ladder is not mathematically an unbounded martingale, but it can share its most dangerous behaviour.

### 1.2 The arithmetic of average cost and breakeven

For fills \\(p_i\\), quantities \\(q_i\\), commissions \\(c_i\\):

\\[ Q=\sum_iq_i,\qquad C\_{\rm total}=\sum_i(q_ip_i+c_i) \\]

\\[ \boxed{\bar p=\frac{C\_{\rm total}}Q} \\]

Ignoring exit expenses, the position becomes profitable when:

\\[ \boxed{P\_{\rm exit}>\bar p} \\]

If weights \\(w_i\\) represent dollars invested rather than share quantities, average cost instead follows a harmonic formula:

\\[ \bar p=\frac{1}{\sum_i w_i/p_i}, \quad \sum_i w_i=1 \\]

This distinction matters: a 40/30/20/10 share pyramid and a 40/30/20/10 dollar pyramid do not produce identical results.

Worked example: 100 total shares, excluding costs

| Scheme          | Fill quantities at successive prices   | Average cost | Breakeven vs initial $100 |
| --------------- | -------------------------------------- | ------------ | ------------------------- |
| Lump sum        | 100 at $100                            | $100.00      | 0%                        |
| P-UP            | 40/30/20/10 at $100/$103/$106/$109     | $103.00      | +3.0%                     |
| P-DOWN-A        | 40/30/20/10 at $100/$97/$94/$91        | $97.00       | −3.0%                     |
| P-DOWN-B        | 10/20/30/40 at the same falling prices | $94.00       | −6.0%                     |
| Equal-share DCA | 25/25/25/25 at the same falling prices | $95.50       | −4.5%                     |

The breakeven percentages in the table are relative to the first entry price, assuming all fills occur.

Notice what the table does not prove: a lower average cost is not evidence of a better strategy. It says nothing about the probability of reaching the lower prices, the probability of an eventual recovery, or the amount lost if the fundamental thesis fails.

For example, if a P-UP position reaches $110 after filling all four tranches, its profit is \\(100(110-103)=\\$700\\). A 100-share lump sum purchased at $100 earns $1,000. The pyramid sacrifices $300 of upside in this path.

But if the stock falls immediately from $100 to $90, the initial 40-share P-UP starter loses $400 mark-to-market, versus $1,000 for an unprotected 100-share lump sum.

Pyramiding therefore exchanges early exposure for conditional later exposure. It is not free additional return.

### 1.3 Stop-loss arithmetic changes during construction

Define the estimated liquidation P&L at a common stop \\(S\\):

\\[ \Pi(S)=\sum_iq_i(S-p_i)-C\_{\rm costs} \\]

The planned net loss at that stop is:

\\[ \boxed{L\_{\rm stop}=\max(0,-\Pi(S))} \\]

For the P-UP example, assume ATR = $3 and a common stop ratcheting to 2.5 ATR below the most recent fill.

| Stage            | Shares held | Common stop | Loss if stopped |
| ---------------- | ----------- | ----------- | --------------- |
| First entry $100 | 40          | $92.50      | $300            |
| Add at $103      | 70          | $95.50      | $405            |
| Add at $106      | 90          | $98.50      | $345            |
| Add at $109      | 100         | $101.50     | $150            |

Even though each successive tranche is smaller, risk initially increases from $300 to $405. A pyramid does not automatically become safer with every add.

For P-DOWN-A, holding the common stop fixed at $87 produces this progression:

| Stage        | Shares held | Risk at $87 |
| ------------ | ----------- | ----------- |
| $100 starter | 40          | $520        |
| Add $97      | 70          | $820        |
| Add $94      | 90          | $960        |
| Add $91      | 100         | $1,000      |

P-DOWN-B would have only $700 of final loss at the same $87 stop and the same 100-share total, versus $1,000 for P-DOWN-A. That is a valid arithmetic advantage, not something to conceal.

Its weakness is conditional selection: it deliberately makes the largest investment only after the biggest price decline. If deterioration continues, the largest tranche is exposed at exactly the point where the assumed recovery may no longer be justified.

### 1.4 Expectancy: the real comparison

For any strategy \\(s\\):

\\[ \mathbb E[\Pi_s] =p_s^{\rm win}\mathbb E[G_s\mid win] -(1-p_s^{\rm win})\mathbb E[L_s\mid loss] -\mathbb E[\text{costs}\_s] \\]

The relevant comparison is not just profit per trade. For a cash investor, it is preferably:

\\[ \Delta CE = CE(W\_{\rm strategy})-CE(W\_{\rm benchmark}) \\]

where \\(CE\\) is certainty-equivalent wealth, accounting for risk aversion, total account wealth and the cash left unused while waiting for entries.

An illustrative result illustrates the trade-off:

| Scenario          | Probability | Lump-sum payoff | P-UP payoff |
| ----------------- | ----------- | --------------- | ----------- |
| Sustained advance | 50%         | +$2,000         | +$1,300     |
| Early reversal    | 50%         | −$1,000         | −$400       |
| Expected payoff   |             | +$500           | +$450       |

These hypothetical outcomes favour lump sum by $50 on expected profit but favour P-UP on downside severity. Change the probability, market path or risk aversion and the preference can reverse.

There is no universally optimal pyramid without assumptions about the return process.

### 1.5 What research actually supports

The Time Series Momentum study identifies return persistence over approximately 1–12 months across 58 liquid futures instruments.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sciencedirect.com\&sz=32)

ScienceDirect

&#x20;Hurst, Ooi and Pedersen subsequently document long-run evidence for diversified trend-following strategies.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.aqr.com\&sz=32)

AQR Capital Management



The original Turtle framework used half-ATR-like volatility units (\\(0.5N\\)) between additions, up to four units, and an approximately \\(2N\\) protective stop. However, its risk units were generally equal-sized, whereas the proposed P-UP uses decreasing tranches.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://studylib.net\&sz=32)

Studylib



Moreira and Muir's volatility-managed portfolio research supports reducing exposure as volatility increases, although it does not establish that four-stage pyramids outperform lump sum.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.nber.org\&sz=32)

National Bureau of Economic Research



The important limitation: these papers do not prove that a retail, long-only, decreasing-size pyramid beats buy-and-hold for SPY, QQQ, NVDA or SKHY over 6–24 months. That is the hypothesis Q8 must test.

A Bayesian interpretation is useful:

\\[ \frac{P(T\mid D)}{P(\neg T\mid D)} = \frac{P(T)}{P(\neg T)} \frac{P(D\mid T)}{P(D\mid\neg T)} \\]

Here \\(T\\) means that the investment thesis is intact and \\(D\\) is new information, such as a confirmed breakout. A breakout increases posterior confidence only if its likelihood ratio exceeds 1. Price strength is not automatically independent evidence of improving fundamentals.

Likewise, a large price decline does not automatically increase the probability of a recovery.

### 1.6 Where the strategy fails

P-UP is structurally disadvantaged in frequent false breakouts and strongly mean-reverting price paths. It repeatedly buys near local highs and exits lower. P-DOWN is disadvantaged in persistent negative-drift paths, deteriorating fundamentals, and discontinuous downward repricing.

Neither a price-only strategy nor an ordinary stop order can guarantee a loss limit through overnight gaps. The harm is conditional on the price process, rather than a theorem that one scheme always loses.

Potential disagreement with Claude — D1: Another reviewer may prioritize minimizing cost basis and favour increasing-size dip buying. I would reject it as the general-purpose default, even with a finite ladder. It is defensible only when the lower buying zone remains fundamentally valid, the total capital commitment is fixed in advance, and stress-loss checks are passed before every additional tranche.

## Q2. Tranche design — an implementable sizing algorithm

### 2.1 Derive the weights rather than selecting them arbitrarily

I propose a truncated geometric sequence:

\\[ \boxed{ w_j=\frac{\rho^{j-1}}{\sum\_{k=1}^{n}\rho^{k-1}}, \quad \rho=0.60 } \\]

The parameter \\(\rho\\) controls how aggressively successive purchases shrink.

Weight distribution by number of tranches

4 tranches

46% / 28% / 16% / 10%

3 tranches

51% / 31% / 18%

The geometric weights are a proposed risk-management prior, not an empirically demonstrated optimum. They deliberately front-load exposure while reducing the size of purchases made after additional price movement.

For P-UP and P-DOWN-A, use the same decreasing weights. For P-DOWN-B, reverse them, but treat that as an experimental comparator, not the default production rule.

Choose tranche count using the stock's volatility:

\\[ n(a)= \begin{cases} 4,&a\le 6\\%\\\ 3,&a>6\\% \end{cases} \quad a=\frac{ATR\_{14}}{C} \\]

The 6% threshold is an advance-set operational guardrail, not a calibrated optimum. It gives the most volatile names fewer decisions and smaller total exposure.

### 2.2 Three simultaneous constraints on position size

Let:

- \\(E\\): account equity.
- \\(B\\): originally planned capital budget.
- \\(R=rE\\): allowed position loss, with \\(r=0.005\\).
- \\(P\\): proposed purchase price.
- \\(a\_\\$=ATR\_{14}\\).
- \\(g\\): adverse overnight gap used for stress testing.
- \\(v\_{\rm ref}\\): reference volatility, initially SPY's ATR percentage.

First establish the volatility-adjusted capital ceiling:

\\[ \boxed{ B\_{\rm vol} =B\min\left(1,\frac{v\_{\rm ref}}{a}\right) } \\]

Then cap it by any portfolio concentration limit:

\\[ B\_{\rm eff}=\min(B\_{\rm vol},B\_{\rm concentration}) \\]

For an initial price stop \\(S_0\\), a first-order share limit is:

\\[ \boxed{ Q\_{\max}= \min\left( \left\lfloor\frac{B\_{\rm eff}}P\right\rfloor, \left\lfloor\frac R{P-S_0}\right\rfloor, \left\lfloor\frac R{gP}\right\rfloor \right) } \\]

This combines three genuinely different limitations:

| Constraint    | Controls                                         |
| ------------- | ------------------------------------------------ |
| Capital cap   | Maximum dollars committed                        |
| Stop-risk cap | Estimated loss at the planned protective stop    |
| Gap-risk cap  | Loss under an assumed discontinuous adverse move |

For a stock with an initial stop 3 ATR below entry:

\\[ Q\_{\rm stop}=\left\lfloor\frac R{3ATR\_{14}}\right\rfloor \\]

For example, with \\(R=\\$500\\), stock price $100 and ATR $4:

\\[ Q\_{\rm stop}=\left\lfloor\frac{500}{12}\right\rfloor=41 \\]

But if its gap stress is 25%:

\\[ Q\_{\rm gap}=\left\lfloor\frac{500}{25}\right\rfloor=20 \\]

So the actual permissible position is at most 20 shares, even though the normal stop would allow 41.

This is a fundamental design improvement over simply multiplying the intended capital by 40/30/20/10.

### 2.3 Every add must pass a fresh whole-position risk check

At a candidate new fill \\(p\\), quantity \\(q\\), and prospective common stop \\(S'\\), compute:

\\[ L\_{\rm stop}'= \max\left( 0,\sum\_{i=1}^{m}q_i(p_i-S') +q(p-S')+\text{costs} \right) \\]

Also recompute gap risk:

\\[ L\_{\rm gap}'= \max\left( 0,\sum\_{i=1}^{m}q_i(p_i-P\_{\rm shock}) +q(p-P\_{\rm shock})+\text{costs} \right) \\]

where:

\\[ P\_{\rm shock}=(1-g)C\_{\rm latest} \\]

Finally, evaluate the instantaneous mark-to-market shock:

\\[ DD\_{\rm gap}'=gC\_{\rm latest}(Q+q) \\]

An additional tranche is permitted only when all applicable constraints pass:

\\[ \boxed{ \begin{aligned} L\_{\rm stop}'&\le R\\\ L\_{\rm gap}'&\le R\\\ DD\_{\rm gap}'&\le R\\\ \text{market value after add}&\le B\_{\rm eff} \end{aligned} } \\]

The mark-to-market condition matters because an investor can lose substantial previously accumulated profits during a gap even when total P&L from original cost remains positive.

Implementation rule: search integer quantities downward from the proposed tranche size until every constraint passes. If the largest feasible quantity is zero, skip the add rather than widening the stop or increasing the risk budget.

### 2.4 A cap is more important than filling every rung

For an illustrative $100,000 account, I would initially enforce:

| Exposure                                            | Account concentration ceiling  |
| --------------------------------------------------- | ------------------------------ |
| Diversified broad-market ETF                        | 10% per allocation sleeve      |
| Concentrated technology ETF                         | 8%                             |
| Individual established growth stock                 | 5%                             |
| Highly volatile/cyclical single name                | 2%                             |
| Total semiconductor/AI-related overlapping exposure | Additional 15% capital ceiling |

The volatility formula can produce smaller limits than these hard ceilings. SPY and QQQ must not be treated as independent risk exposures simply because they have different tickers; the same applies to NVDA, SKHY and semiconductor ETFs.

For correlated holdings, the portfolio risk engine should also estimate:

\\[ \sigma_p=\sqrt{\mathbf w^\top\Sigma\mathbf w} \\]

and evaluate a joint adverse scenario. The standalone 0.5% position risk is not a guarantee that ten correlated positions collectively risk only 5%.

Potential disagreement with Claude — D2: A reviewer may argue for allocating a fixed 1–2% account risk to every trade, as in classical trading systems. I would start lower at 0.5% for this investor, because the intended holding period is long, multiple correlated growth names may be owned, and individual-stock gaps can exceed ordinary stops.

## Q3. Spacing, anchors, and the precise adding zone

### 3.1 ATR, fixed percentage, and structural levels

| Method           | Example                                         | Advantage                          | Weakness                                                         |
| ---------------- | ----------------------------------------------- | ---------------------------------- | ---------------------------------------------------------------- |
| Fixed percentage | Add every +5% or −5%                            | Simple                             | 5% means something very different for SPY and SKHY               |
| ATR-based        | Add every 1.25 ATR                              | Adapts to current volatility       | ATR rises during selloffs, potentially changing the spacing      |
| Structural       | Add after 20/55-day breakout or support reclaim | Incorporates price behaviour       | Can be subjective unless defined mechanically                    |
| Valuation bands  | Add at successively lower forward multiples     | Links sizing to fundamentals       | Requires point-in-time earnings estimates unavailable from OHLCV |
| Time-based       | Add every 20 sessions                           | Avoids requiring price predictions | Can buy regardless of price deterioration                        |

My recommendation is ATR spacing with structural confirmation, not pure ATR triggers.

Use Wilder's ATR(14):

\\[ TR_t=\max(H_t-L_t,\ |H_t-C\_{t-1}|,\ |L_t-C\_{t-1}|) \\]

\\[ ATR_t=\frac{13ATR\_{t-1}+TR_t}{14} \\]

Initialize the first ATR with a 14-observation simple average.

Freeze \\(ATR_0\\) when a new construction campaign starts. That prevents widening add levels simply because volatility spikes.

### 3.2 P-UP: define both boundaries

A new P-UP campaign may begin when all of the following are true at the close:

1. \\(C_t>HH\_{55,t-1}\\), the previous 55-session high.
2. \\(C_t>SMA\_{200,t}\\).
3. \\(SMA\_{50,t}>SMA\_{200,t}\\).
4. \\(SMA\_{200,t}>SMA\_{200,t-20}\\).
5. Adequate liquidity and no applicable event blackout.

Place the first entry at the next session's open.

For later tranches:

\\[ \boxed{ T_j=p\_{j-1}+1.25ATR_0 } \\]

An add requires a completed close above \\(T_j\\), a close above the previous 20-day high, and a close above SMA50. Execute no earlier than the next session.

Require at least three completed sessions between P-UP fills. Never allow multiple rungs to fill because a single daily candle crossed several thresholds.

For four tranches, the nominal construction zone is approximately:

\\[ Z\_{\rm up}= [P_1,\ P_1+3.75ATR_0] \\]

The upper end is a maximum planned add region, not a requirement to buy immediately if the price gaps there. The lower boundary is the active whole-position stop, initially approximately \\(P_1-2.5ATR_0\\), subject to structural validation.

Stop all P-UP additions when the trend regime fails, the stock hits its protective stop, the construction deadline expires, or the next proposed fill violates the risk budget.

An upward gap exceeding 1 ATR beyond the previous close-based signal price is treated as a missed entry, not chased.

### 3.3 P-DOWN: freeze the zone before buying

For a stock eligible for dip buying, define:

\\[ A=P\_{\rm initial} \\]

\\[ S\_{63}=\min(L\_{t-63},\ldots,L\_{t-1}) \\]

\\[ \boxed{ L=\max(S\_{63}-0.5ATR_0,\ A-3ATR_0) } \\]

Here \\(A\\) is the top of the buying zone and \\(L\\) is its non-negotiable bottom. The 63-day low is used as a mechanical support reference, not as proof that support will hold.

Define width \\(W=A-L\\). Skip P-DOWN if \\(W<0.65nATR_0\\): the prospective zone is too narrow for \\(n\\) meaningful tranches.

For rung \\(j=1,\ldots,n-1\\):

\\[ \boxed{ T_j=A-\frac{j}{n}W } \\]

For \\(W=3ATR_0\\) and four tranches, this yields:

| Entry       | Trigger           | Distance below anchor |
| ----------- | ----------------- | --------------------- |
| Starter     | \\(A\\)           | 0                     |
| Add 2       | \\(A-0.75ATR_0\\) | 0.75 ATR              |
| Add 3       | \\(A-1.50ATR_0\\) | 1.50 ATR              |
| Add 4       | \\(A-2.25ATR_0\\) | 2.25 ATR              |
| Zone bottom | \\(A-3.00ATR_0\\) | 3.00 ATR              |
| Price stop  | \\(L-0.75ATR_0\\) | 3.75 ATR below anchor |

This leaves room for the final purchase to stabilize above the invalidation boundary.

The zone, rung prices and stop are frozen for the campaign. Never shift the bottom downward to justify another purchase.

### 3.4 The gated-dip confirmation — the anti-falling-knife rule

A stock touching a lower rung does not qualify for an immediate purchase.

Define a deterministic state machine:

ARMED

Close below rung

BASE

5 sessions without a new low

CONFIRMED

Reversal and volatility gates

Next-open entry, only if risk checks pass

If the stock breaks the frozen zone bottom before confirmation, cancel pending buys and trigger the applicable exit logic.

The proposed gate requires all of these:

1. At least five consecutive completed sessions without a new intraday low relative to the most recent low recorded since the rung was armed. Any new low resets the five-session counter.
2. Latest close above SMA10 and above the previous day's high.
3. \\(ATR_5\le1.2ATR\_{14}\\), using Wilder calculations.
4. Price still lies inside the frozen zone, and no more than \\(1ATR_0\\) above its intended rung price.
5. The higher-timeframe regime remains valid: price above SMA200, SMA50 above SMA200, and non-declining SMA200 for ordinary-history names.
6. At least five sessions since the previous fill, and risk/event filters pass.

Execute at the next open. Cancel an armed rung after 15 sessions without confirmation; it can be armed again only by a new close below its trigger while the campaign remains active.

This gate will miss some sharp V-shaped rebounds. That is intentional. Its purpose is to avoid purchasing solely because the price has become cheaper.

For a fundamentally deteriorating stock, the gate is insufficient: an external thesis-failure flag must override it.

### 3.5 Example: a falling NVDA-like stock

Hypothetical price $200, ATR $8, four-tranche zone of 3 ATR.

\\[ A=200,\quad L=176 \\]

The proposed add thresholds are $194, $188 and $182.

Suppose the following closing-price sequence occurs:

Illustrative closeFrozen zone bottom

$171$180$189$198$207D0D1D2D3D4D5D6D7D8D9D10

Illustrative prices, not NVDA historical data

Blind limits would have bought around $194, $188 and $182 while the stock was still falling.

The gated strategy waits for a base. If the price recovers to $194 before five stable sessions, the cheap rung may be skipped. If a fresh low below $176 occurs, no new purchase is allowed.

Note that a trade at $179 can still eventually fail; the gate changes entry selection, not the underlying probability of a fundamental loss.

### 3.6 Time limits, events and hybrid logic

Use these initial operational limits:

| Rule                                | P-UP              | P-DOWN            |
| ----------------------------------- | ----------------- | ----------------- |
| Minimum time between fills          | 3 sessions        | 5 sessions        |
| Maximum construction duration       | 126 sessions      | 90 sessions       |
| Earnings blackout for single stocks | Day −5 through +2 | Day −5 through +2 |
| Major scheduled macro blackout      | Day −1 through +1 | Day −1 through +1 |
| Stop execution during blackout      | Still active      | Still active      |

The dates of earnings, FOMC decisions and CPI releases must come from a separate point-in-time calendar. They cannot be inferred reliably from daily OHLCV.

A hybrid is coherent, provided it is a state machine rather than two independent buying algorithms.

My proposed hybrid is:

- Enter a 46% starter only when the long-term regime passes.
- If a confirmed continuation occurs first, switch to P-UP.
- If a gated dip occurs first, switch to P-DOWN.
- Once one branch is selected, cancel the other branch's pending adds for that campaign.
- Never allow a P-UP and a P-DOWN rung to independently consume the same reserved capital.

This prevents the contradiction of simultaneously declaring that falling prices disprove the trend and justify ever-larger buying.

Potential disagreement with Claude — D3: I expect meaningful debate about requiring five sessions of basing. Three sessions may improve participation and reduce missed rebounds. However, optimizing this number on NVDA or SKHY's historical rebounds would introduce precisely the overfitting we are trying to avoid.

## Q4. Stops — one position, one risk decision

### 4.1 Whole-position stop versus per-tranche stops

I prefer a common whole-position stop with per-tranche accounting.

Separate stops based on individual purchase prices can unintentionally liquidate the best tranche while retaining later, more expensive purchases. A common stop represents invalidation of the overall construction campaign.

Per-tranche fields should still be retained for taxes, fill accounting, and checking whether a particular additional tranche consumes too much risk.

### 4.2 Initial stop placement

For P-UP:

\\[ S_0=\min\left( P_0-2.5ATR_0,\quad LL\_{20,t-1}-0.5ATR_0 \right) \\]

If the resulting stop is more than 4 ATR below entry, reject the trade: the structure requires too wide a stop for this construction framework.

For P-DOWN:

\\[ \boxed{S_0=L-0.75ATR_0} \\]

This stop never moves downward during the campaign.

Both formulas use pre-entry information; there is no retrospective selection of the most convenient support level.

### 4.3 Exactly what happens when tranche 2 fills?

For P-UP, after fill \\(j\\):

\\[ S_j= \max\left( S\_{j-1}, p_j-2.5ATR_0 \right) \\]

For example, with ATR $4:

- First fill at $100: initial stop $90.
- Second fill at $105: raise the common stop to $95.
- Third fill at $110: raise it to $100.
- Fourth fill at $115: raise it to $105.

Actual structure may require a wider first stop. After activation, the stop ratchets upward only.

Before accepting a tranche, recompute the entire position's projected loss at the new stop. The ratchet alone is not a substitute for this calculation.

For P-DOWN, do not lower the stop when adding. If the investor cannot afford the larger resulting downside exposure, the appropriate response is fewer shares.

### 4.4 Breakeven and trailing stops

Do not move a stop to breakeven merely because the second tranche fills.

Instead, let the price first make a material favorable excursion:

\\[ MFE_t=\frac{HH\_{\rm since\ entry}-\bar p}{ATR_0} \\]

When \\(MFE_t\ge2\\), permit:

\\[ S_t\leftarrow\max(S\_{t-1},\bar p+\text{estimated exit cost/share}) \\]

For a mature position, use a Chandelier-like trailing stop:

\\[ \boxed{ S_t=\max\left(S\_{t-1},HH\_{63,t}-3ATR\_{14,t}\right) } \\]

The highest high and current ATR are known only at the close; a newly calculated stop can become effective from the next trading session.

For a long-horizon ETF sleeve, also monitor the 200-day trend separately. A strategy with a 3–5% stop in SPY may experience substantial whipsaw; whether that is worth the reduced drawdown is an empirical Q8 question.

### 4.5 Three independent exit mechanisms

| Exit mechanism | Trigger                                                                                          | Action                                         |
| -------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------------------- |
| Price stop     | Trade reaches active stop; overnight open below it                                               | Full exit, subject to actual execution         |
| Thesis stop    | Predefined fundamental failure, such as sustained competitive loss or material earnings revision | Full exit at next executable opportunity       |
| Time stop      | P-DOWN remains underwater for 20 sessions after last fill without reclaiming the zone midpoint   | Reduce 50%; reassess after another 20 sessions |

For the time stop, if the remaining position has still not reclaimed the midpoint after the second 20-session period, exit entirely.

The thesis stop is an external input, not a signal that can honestly be backtested from Yahoo OHLCV alone.

### 4.6 A −25% overnight gap through the stop

Suppose NVDA is bought at $169.07 and the planned normal stop is approximately $147.64.

A 25% overnight decline means the next opening price is:

\\[ 169.07(1-0.25)=\\$126.80 \\]

A stop-market order would not be expected to fill at $147.64 if the market opens at $126.80. It would generally sell around the available opening price, possibly worse.

With a $500 risk budget:

\\[ Q\_{\rm gap}= \left\lfloor\frac{500}{169.07(0.25)}\right\rfloor =\boxed{11\text{ shares}} \\]

11-share exposure

## $1,859.77

Loss at planned $147.64 stop

## \~$236

Loss after −25% gap

## \~$465

Before commission and slippage. At 12 shares, the 25% stress loss is approximately $507, exceeding the proposed $500 budget.

This example illustrates why the normal technical stop cannot be the only sizing input.

A gap stress is a scenario limit, not an absolute maximum-loss guarantee. A 40%, 60% or near-total overnight loss remains possible in individual equities.

Before an earnings event, reduce the position whenever its refreshed gap scenario would exceed \\(R\\). Do not assume that an existing stop order provides protection against the opening gap.

Potential disagreement with Claude — D4: I favour explicitly sizing for a substantial overnight shock, even though this leaves much of the planned capital undeployed in volatile names. A more aggressive reviewer may treat the technical stop as the primary risk budget and the gap as an exceptional tail. For a cash investor with a moderate risk attitude, I consider the shock check a worthwhile constraint.

## Q5. Mirror image — holding, trimming, and full exit

The exit plan should not simply sell 40/30/20/10 whenever the price rises by a fixed percentage. That would turn a long-horizon trend strategy into a frequent profit-taking system and potentially eliminate the large winners it was designed to capture.

I recommend a reverse-order trim schedule with a retained core, plus a common trailing-stop and thesis-exit mechanism.

### 5.1 Reverse the build weights for P-UP

For the four-tranche 46/28/16/10 build:

Fully built position

100%

After first trim

90% remains

After second trim

74% remains

Long-term core

46% remains

Freeze the reference \\(P_f\\) and \\(ATR_f\\) when the final tranche fills. If fewer tranches filled before the construction window expired, apply the same rule to the tranches actually held.

For a completed four-tranche P-UP:

| Trigger, measured from final fill | Action                | Remaining shares vs full build |
| --------------------------------- | --------------------- | ------------------------------ |
| \\(P_f+2.5ATR_f\\)                | Trim 10%              | 90%                            |
| \\(P_f+5ATR_f\\)                  | Trim 16%              | 74%                            |
| \\(P_f+7.5ATR_f\\)                | Trim 28%              | 46%                            |
| Subsequent favorable trend        | Hold core             | 46%                            |
| Full-exit trigger                 | Sell remaining shares | 0%                             |

Each discretionary extension trim also requires the close to exceed SMA50 by at least 2 current ATRs. A price trigger alone does not force an early sale.

These trims are percentages of the originally built share count, not the remaining quantity.

For a three-tranche 51/31/18 construction, trim 18% and then 31%, preserving a 51% core.

Why reverse rather than sell the first 46%? The later purchases are explicitly conditional, higher-risk additions made to exploit continuation. Remove that incremental exposure first, while retaining the original core that carries the long-term thesis.

This is an exposure-management concept; it does not specify which tax lots IBKR should sell. Actual FIFO or lot-selection settings are a separate accounting decision.

### 5.2 Tightening the trailing stop

After the build:

\\[ S_t=\max(S\_{t-1},HH\_{63,t}-mATR_t) \\]

Choose \\(m\\) based on the stage of profit realization:

| State                 | Chandelier multiple                                                     |
| --------------------- | ----------------------------------------------------------------------- |
| Fully built, no trims | 3.0 ATR                                                                 |
| After first trim      | 2.75 ATR                                                                |
| After second trim     | 2.5 ATR                                                                 |
| Core retained         | 2.5 ATR, or a slower weekly trend-exit policy for a designated ETF core |

Never loosen an already active stop merely because the ATR rises.

For longer-term investing, the retained core should not automatically be sold at a fixed profit target. A sharp earnings upgrade can justify continued holding even when a historical valuation multiple looks stretched.

### 5.3 Valuation overlays

When point-in-time fundamental estimates are available, a separate trim trigger can be added:

\\[ V_t=\frac{ForwardMultiple_t}{MedianForwardMultiple\_{5y,t}} \\]

A candidate rule is:

- \\(V_t>1.40\\), with flat or falling forward earnings estimates: permit one scheduled trim.
- \\(V_t>1.75\\), with negative earnings revisions for two consecutive reporting periods: trigger a full thesis/valuation review, not an automatic price-only sale.

These are proposed policy thresholds, not backtested findings. They should remain disabled in the Yahoo-OHLCV-only backtest.

### 5.4 ETF holdings need rebalancing, not perpetual profit-taking

For SPY and QQQ, a quarterly allocation check is preferable to mechanically selling every 2.5 ATR advance.

If the target account weight is \\(w^\*\\), rebalance when:

\\[ \boxed{|w_t-w^\*|>\max(2\text{ percentage points},0.25w^\*)} \\]

For a 10% SPY target, that means a drift band of 7.5%–12.5%.

Above 12.5%, trim toward 10%. Below 7.5%, restore exposure only if the trend/risk gate allows; otherwise keep the shortfall in cash.

A strategic buy-and-hold ETF core can be managed separately from a tactical pyramid sleeve. If the investor elects to use only the pyramid strategy, the common-stop rules still apply. Do not silently change the strategy into buy-and-hold after observing a market decline.

### 5.5 P-DOWN's mirror

For a P-DOWN position that filled every rung, use the frozen upper anchor \\(A\\).

| Rebound condition                 | Action                               |
| --------------------------------- | ------------------------------------ |
| Recover to \\(A\\), confirm close | Trim most recent/lower-price tranche |
| Recover to \\(A+2ATR_0\\)         | Trim next tranche                    |
| Recover to \\(A+4ATR_0\\)         | Trim next tranche                    |
| Thesis and trend remain intact    | Hold original starter as core        |

Using 46/28/16/10, the sales are 10%, then 16%, then 28%.

This works because the additional dip purchases are tactical exposure accumulated during weakness. Their purpose is to exploit a recovery without permanently increasing concentration.

If the stock never dips and only the starter fills, do not place a belated lower-rung order at a higher price. The campaign expires after 90 sessions, leaving the starter governed by its existing trailing stop and thesis rules.

If every rung fills but price fails to reclaim the midpoint within the defined time limits, apply the Q4 time exit. Do not keep restarting the ladder at successively lower anchors.

### 5.6 What justifies FULL exit?

Use the earliest applicable hard-exit condition:

1. The whole-position protective stop is breached.
2. An external, documented fundamental invalidation flag is raised.
3. Two completed weekly closes fall below the 200-day SMA while its 20-session slope is negative. This additional trend rule applies only where 200-session history exists.
4. The P-DOWN time-stop process completes without recovery.
5. A fundamental valuation or industry-cycle review explicitly marks the original thesis invalid.

A partial trim is appropriate for excessive price extension or portfolio concentration, not for a binary failure of the investment thesis.

### 5.7 Stop-out and re-entry policy

A stopped-out position does not automatically qualify for another purchase merely because its price is lower.

| Rule                                              | Broad ETF                           | Single stock                                   |
| ------------------------------------------------- | ----------------------------------- | ---------------------------------------------- |
| Minimum cooling-off                               | 10 sessions                         | 20 sessions                                    |
| Re-entry technical condition                      | Regime recovery and new 20-day high | New 55-day breakout and valid long-term regime |
| Maximum failed campaigns per rolling 252 sessions | 2                                   | 2                                              |
| Suspension after two failed campaigns             | 90 sessions                         | 90 sessions, plus thesis revalidation          |

Re-entry starts a new campaign with new anchors, ATR, stops and budgets. Never transfer unused tranches from a stopped campaign.

Potential disagreement with Claude — D5: I expect another expert to argue against profit-taking at all in strong growth names, preferring a pure trailing stop. That is a serious alternative. The extension-trim rules should therefore be tested against a no-trim P-UP ablation before being adopted.

## Q6. Applicability matrix — measurable selection criteria

The following are proposed ex-ante screening thresholds. They are not proven classification boundaries.

Define these rolling indicators:

\\[ a=ATR\_{14}/C,\qquad \sigma\_{20}=\operatorname{std}(\ln(C_t/C\_{t-1}),20)\sqrt{252} \\]

\\[ g\_{99}=\text{99th percentile of adverse overnight gaps} \\]

Also measure 20-day average dollar volume (ADV), quoted spread in basis points, and historical trend persistence, for example the rolling correlation between non-overlapping 20-day returns.

| Archetype                         | Candidate rules/characteristics                                                              | Preferred construction                                | When to reject it                                                                  |
| --------------------------------- | -------------------------------------------------------------------------------------------- | ----------------------------------------------------- | ---------------------------------------------------------------------------------- |
| A. Broad index ETFs               | ATR typically below 3%; high ADV; diversified constituents; long-run positive equity premium | Hybrid or DCA                                         | Pyramiding repeatedly underperforms lump sum without a meaningful drawdown benefit |
| B. Mega-cap liquid growth         | ATR 2–6%; ADV above $100m/day; spreads under 10 bps; positive trend persistence              | P-UP                                                  | Negative 200-day regime, frequent failed breakouts, deteriorating earnings         |
| C. Cyclical commodity-like stocks | ATR often 3–9%; earnings and pricing-cycle sensitivity; possible large gaps                  | P-UP, cautious gated P-DOWN                           | Falling earnings expectations, weakening commodity cycle, structural oversupply    |
| D. High-beta growth / AI-power    | ATR often above 5%; high realized volatility; concentrated sector exposure                   | Small P-UP                                            | Gap stress dominates stop risk or liquidity deteriorates                           |
| E. Defensive/high-dividend value  | ATR often below 3%; stable cash flows; lower trend persistence                               | Gated P-DOWN or lump sum                              | Dividend cut risk or sustained cash-flow deterioration                             |
| F. Daily-reset leveraged ETFs     | Embedded leverage; substantial path dependence; volatility drag                              | Neither for this 6–24-month mandate                   | Do not treat them like unleveraged index positions                                 |
| G. Illiquid or binary-event names | ADV below $5m/day, spreads above 30 bps, or recurring >20% gaps                              | Avoid rule-based pyramiding                           | Expected gap loss dominates available risk budget                                  |
| H. Secular decliners/value traps  | Persistent negative revisions, deteriorating cash flows, failure to recover trend            | Neither; avoid or use a separately justified lump sum | Price decline alone is never a sufficient buying signal                            |

### Classifying trend versus mean reversion

Use a rolling 252-session measurement, when available:

\\[ M=\operatorname{corr}(R\_{t-20:t},R\_{t-40:t-20}) \\]

where the returns are non-overlapping 20-session blocks.

A provisional interpretation is:

- \\(M>0.10\\): trend persistence is plausible; test P-UP.
- \\(M<-0.10\\): mean reversion is plausible; test gated P-DOWN.
- Between −0.10 and +0.10: insufficient discrimination; use structural/fundamental filters rather than forcing a label.

These correlation estimates can be noisy. A confidence interval or bootstrap distribution is preferable to treating the thresholds as certain conclusions.

For P-DOWN, require fundamental stability in addition to any negative return autocorrelation. A stock whose earnings power is falling is not necessarily mean-reverting merely because it occasionally rallies.

For names with fewer than 126 trading sessions, do not trust the sign of measured autocorrelation as a strategy classifier.

### Gap and liquidity veto

I would reject automatic pyramiding whenever either condition holds:

\\[ Q\_{\rm gap}\<Q\_{\rm minimum\ useful} \\]

or

\\[ \text{estimated round-trip trading cost}>0.5\\%\text{ of trade notional} \\]

Here \\(Q\_{\rm minimum\ useful}\\) is a practical threshold chosen before trading, such as the smallest share quantity that allows at least two meaningful entries after IBKR's minimum commissions.

For a small account, one adequately sized purchase can be preferable to four tiny orders.

## Q7. Stock-specific parameter tables: SPY, QQQ, NVDA, SKHY

### 7.1 Data snapshot and market regime

I use November 10, 2026, the latest completed U.S. session before this review, as the common reference date. Today's intraday movements are excluded.

ATR percentage is \\(ATR\_{14}/Close\\). It is a daily true-range measure, not annualized standard deviation. The percent steps below are approximations using this snapshot, not live execution thresholds.

| Ticker          | Nov 10 close | ATR(14) | ATR / price | 1.25 ATR add step |
| --------------- | ------------ | ------- | ----------- | ----------------- |
| SPY             | $747.85      | $10.87  | 1.45%       | $13.59 / 1.82%    |
| QQQ             | $673.47      | $16.06  | 2.38%       | $20.08 / 2.98%    |
| NVIDIA (NVDA)   | $169.07      | $8.57   | 5.07%       | $10.71 / 6.34%    |
| SK hynix (SKHY) | $129.66      | \~$9.95 | \~7.67%     | \~$12.44 / 9.59%  |

SPY, QQQ and NVDA use dated November 10 technical snapshots.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://technical-levels.yield-stacker.com\&sz=32)

TA Levels+2

&#x20;SKHY's November 10 close is independently confirmed by its ADR data and historical trading records. Its \~$9.95 ATR is indicative from a 7.67% technical reading; one third-party report has inconsistent closing-price fields, so this ATR must be recomputed from the frozen Yahoo bars before execution.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://adr.db.com\&sz=32)

Depositary Receipts+2



The regime matters:

- SPY is above its 200-day SMA of approximately $730.98, but below its 50-day SMA of $764.96.
- QQQ is below its approximately $681.41 200-day SMA.
- NVDA is well below its approximately $204.54 200-day SMA.
- SKHY lacks 200 U.S. sessions; its November 10 price of $129.66 is substantially below its roughly $165.56 50-day SMA.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://technical-levels.yield-stacker.com\&sz=32)

  TA Levels+3



Therefore, I would not interpret the illustrative prices below as immediate purchase orders. Several initial-entry gates are currently closed.

### 7.2 Recommended parameter matrix

| Parameter                   | SPY                                     | QQQ                             | NVDA                       | SKHY                                          |
| --------------------------- | --------------------------------------- | ------------------------------- | -------------------------- | --------------------------------------------- |
| Preferred scheme            | Hybrid; DCA benchmark strongly relevant | Hybrid, with strict regime gate | P-UP                       | Conditional P-UP; no automatic averaging down |
| Nominal tranches            | 4                                       | 4                               | 4                          | 3                                             |
| Target weights              | 46/28/16/10                             | 46/28/16/10                     | 46/28/16/10                | 51/31/18                                      |
| P-UP spacing                | 1.25 ATR / 1.82%                        | 1.25 ATR / 2.98%                | 1.25 ATR / 6.34%           | 1.25 ATR / 9.59%                              |
| Initial price-only stop     | 2.5 ATR / 3.63%                         | 2.5 ATR / 5.96%                 | 2.5 ATR / 12.67%           | 2.5 ATR / 19.18%                              |
| Initial stop reference      | $720.68                                 | $633.32                         | $147.64                    | $104.78                                       |
| Mature trailing stop        | 3 ATR / 4.36%                           | 3 ATR / 7.15%                   | 3 ATR / 15.21%             | 3 ATR / 23.02%                                |
| Capital scale, SPY = 1.0    | 1.00×                                   | 0.61×                           | 0.29×                      | 0.19×                                         |
| Current construction status | Eligible to evaluate dip starter        | No entry under regime gate      | No entry under regime gate | No entry under short-history trend gate       |

The stop prices are ATR-only reference distances from the November 10 close, not active stops. A valid future entry must recalculate the structural stop and apply its actual execution price.

The capital scaling comes directly from relative ATR percentages:

\\[ f_i=\min\left(1,\frac{1.454\\%}{a_i}\right) \\]

For example:

\\[ f\_{\rm NVDA}=\frac{1.454}{5.069}\approx0.287 \\]

\\[ f\_{\rm SKHY}=\frac{1.454}{7.674}\approx0.189 \\]

These ratios equalize exposure to approximately one ATR of price movement; they do not equalize tail risk.

### 7.3 The per-ticker adding-zone and invalidation rules

| Ticker | Anchor logic                                                                                     | Bottom / no-add condition                                                                                        |
| ------ | ------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| SPY    | Hybrid starter \\(A\\) when the 200-day regime passes; lower rungs within a maximum 3 ATR zone   | \\(L=\max(S\_{63}-0.5ATR,A-3ATR)\\). No adds below \\(L\\); full tactical exit at \\(L-0.75ATR\\)                |
| QQQ    | Same frozen-zone formula, but do not start a P-DOWN campaign below the 200-day regime            | Same \\(L\\) formula; a lost regime cancels new buys                                                             |
| NVDA   | P-UP initial entry only after a valid 55-day breakout and long-term regime recovery              | Below the common stop, stop all adds. If required structure places the stop more than 4 ATR below entry, reject  |
| SKHY   | Initial 20-day breakout, price above rising SMA50, and positive short-history trend confirmation | Frozen initial protective stop; no P-DOWN ladder. A failed breakout or loss of the common stop ends the campaign |

For SKHY, the short-history trend rule replaces the unavailable SMA200 and must be labelled as a separate IPO-history regime rather than pretending to be equivalent to a fully seasoned trend signal.

### 7.4 Gap-stress sizing by security

For the backtest, the adverse-gap fraction is determined from a common volatility formula:

\\[ \boxed{ g_i= \frac{\left\lceil100\max\left( 0.10,\ 0.25I\_{\rm single\ stock},\ 4.5a_i \right)\right\rceil}{100} } \\]

The 25% single-stock floor is a conservative risk-policy assumption, not an estimated 99th-percentile gap.

On the November 10 snapshot, this gives:

| Ticker | Stress gap | Max gap-exposed capital for $500 risk |
| ------ | ---------- | ------------------------------------- |
| SPY    | 10%        | $5,000                                |
| QQQ    | 11%        | \~$4,545                              |
| NVDA   | 25%        | $2,000                                |
| SKHY   | 35%        | \~$1,429                              |

These are instantaneous exposure ceilings. In P-UP, future higher fill prices further constrain the campaign's total share count.

### 7.5 Full NVDA sizing example — \\(B=\\$10,000\\)

Assume \\(E=\\$100,000\\), \\(R=\\$500\\), and initial reference price $169.07, with ATR $8.57.

The volatility-based capital ceiling is:

\\[ B\_{\rm vol}=10,000\times0.287\approx\\$2,867 \\]

A normal 2.5 ATR stop alone would permit:

\\[ \left\lfloor\frac{500}{2.5(8.57)}\right\rfloor=23\text{ shares} \\]

But 25% gap risk permits only 11 shares at the initial reference price.

Now account for the prospective final P-UP fill:

\\[ P\_\star=169.07+3(1.25)(8.57)\approx\\$201.21 \\]

\\[ Q\_{\rm campaign}\le \left\lfloor\frac{500}{0.25(201.21)}\right\rfloor =\boxed{9\text{ shares}} \\]

An integer approximation to the geometric weights is 4/2/2/1 shares.

| Tranche | Illustrative entry | Shares | Cumulative invested | Gap drawdown at current stage |
| ------- | ------------------ | ------ | ------------------- | ----------------------------- |
| 1       | $169.07            | 4      | $676.28             | $169.07                       |
| 2       | $179.78            | 2      | $1,035.85           | $269.67                       |
| 3       | $190.50            | 2      | $1,416.84           | $380.99                       |
| 4       | $201.21            | 1      | $1,618.04           | $452.72                       |

The last column uses a 25% gap from the latest illustrative stage price.

Under this strictly capped four-rung construction, only about $1,618 of the nominal $10,000 budget would be spent if every fill occurred near its target.

This is a real consequence of the chosen risk limits, not a sizing error.

It also reveals an implementation problem: a one-share final rung incurs disproportionately high minimum commissions. Under the Q6 round-trip-cost veto, Codex should merge small rungs into fewer transactions or skip them. The economically executable construction may therefore have two or three tranches rather than four.

### 7.6 Full SKHY sizing example — \\(B=\\$10,000\\)

Assume the same \\(E=\\$100,000\\), \\(R=\\$500\\), with reference close $129.66 and indicative ATR $9.95.

Volatility-based capital ceiling:

\\[ B\_{\rm vol}=10,000\times0.189\approx\\$1,894 \\]

A 2.5 ATR price stop is approximately:

\\[ S_0=129.66-24.875=\\$104.79 \\]

At the starting price, 35% gap risk would permit 11 shares. But SKHY's three-tranche P-UP could add at approximately $142.10 and $154.54.

The prospective final price is:

\\[ P\_\star=129.66+2(1.25)(9.95) \approx\\$154.54 \\]

\\[ Q\_{\rm campaign}\le \left\lfloor\frac{500}{0.35(154.54)}\right\rfloor =\boxed{9\text{ shares}} \\]

A practical integer split is 5/3/1 shares.

| Tranche | Illustrative entry | Shares | Cumulative invested | 35% gap drawdown |
| ------- | ------------------ | ------ | ------------------- | ---------------- |
| 1       | $129.66            | 5      | $648.30             | $226.90          |
| 2       | $142.10            | 3      | $1,074.59           | $397.87          |
| 3       | $154.54            | 1      | $1,229.13           | $486.79          |

At the last illustrative stage, a 25% overnight adverse move would imply approximately $348 of mark-to-market loss, and a 35% move approximately $487, both before transaction costs.

With minimum commissions included, the final one-share rung may again be uneconomic. That is a reason to simplify the construction, not to relax the gap budget.

For an investor who insists on deploying the entire $10,000 SKHY budget, the 35% shock scenario would represent approximately $3,500 of potential mark-to-market loss — seven times the assumed $500 risk limit.

### 7.7 SKHY's special data problem: can Korean shares calibrate the ADR?

This is the most important exception in the four-stock set.

Nasdaq confirms that SKHY first traded when-issued as SKHYV on July 10, 2026, switching to SKHY on July 13. Historical SKHYV data should be carried over to SKHY.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.nasdaqtrader.com\&sz=32)

NASDAQ Trader



The ADR's SEC prospectus specifies that one ADS represents one-tenth of one ordinary share. The ordinary shares trade on the Korean exchange as 000660.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.sec.gov\&sz=32)

SEC+1



Therefore the approximate parity relation is:

\\[ \boxed{ P\_{\rm SKHY,USD} \approx \frac{P\_{\rm 000660,KRW}} {10\times USDKRW} } \\]

This permits a synthetic historical USD series from the Korean listing and FX data.

But there are four important problems:

1. Different trading sessions and time zones. The Korean cash session closes many hours before Nasdaq's U.S. session. The same calendar-date OHLC bars are not simultaneous observations.
2. Different intraday gaps. A Korean intraday low converted using a daily FX close is not the actual intraday low of a tradable U.S. ADR.
3. Different trading frictions. ADR liquidity, spreads, depositary fees and U.S. opening gaps are not reconstructed by simply converting 000660's closes.
4. IPO-era microstructure. The U.S. ADR may experience its own initial price discovery, flows, investor-base effects and discrepancies from theoretical parity.

My recommendation is to use 000660.KS for slow-moving volatility-regime priors, structural cycle context and long-history sensitivity tests, but not to manufacture a supposedly tradable pre-listing SKHY backtest.

The correct research setup is two separately labelled runs:

- SKHY real ADR: July 2026 onward, U.S. OHLCV and real U.S. fills.
- 000660.KS synthetic USD proxy: Korean stock plus point-in-time FX conversion, proxy signals and proxy execution assumptions, never described as real historical ADR performance.

In particular, you cannot honestly report an observed 12- or 24-month SKHY ADR strategy return as of November 2026.

Potential disagreement with Claude — D6: I would reject any pooled SKHY backtest that joins synthetic Korean-derived candles to real ADR candles and then reports a single U.S.-tradable CAGR. Pooling may be acceptable for some predictive-feature estimation after careful adjustment, but not for realized U.S. execution and drawdown claims.

## Q8. Fully specified Python backtest

The objective is to determine whether the pyramid adds enough value to justify its opportunity cost, additional transactions and execution complexity.

This section freezes the trading system and testing protocol. The numerical results must come from running the experiment; I will not invent historical performance figures.

### 8.1 Strategies to compare

| Strategy ID    | Entry behaviour                                             | Exit behaviour                               | Primary purpose                                |
| -------------- | ----------------------------------------------------------- | -------------------------------------------- | ---------------------------------------------- |
| `P_UP`         | 55-day breakout, 1.25 ATR adds, geometric tranches          | Common stop, reverse trims, Chandelier trail | Test confirmation-based construction           |
| `P_DOWN_GATED` | Eligible starter, frozen lower zone, five-session base gate | Common stop, recovery trims, time exit       | Test guarded buying on weakness                |
| `HYBRID`       | Eligible starter, then exclusive P-UP or P-DOWN branch      | Exit corresponding to selected branch        | Test practical combined design                 |
| `LUMP`         | Invest available budget at first window open                | Hold to evaluation date                      | Capital-matched baseline                       |
| `DCA`          | Equal-dollar tranches on scheduled dates                    | Hold to evaluation date                      | Time-diversification baseline                  |
| `BUY_HOLD`     | Fully invested in underlying at window start                | Hold through window end                      | Frictionless underlying total-return reference |

Add a `P_UP_NO_TRIM` sensitivity run to isolate whether partial profit-taking helps or hurts.

`LUMP` and `BUY_HOLD` are intentionally distinct: the former includes the actual planned capital ceiling, unused cash and trading costs; the latter is the raw underlying total-return opportunity-cost benchmark.

For fairness, report an additional risk-constrained lump-sum benchmark that invests at most \\(\min(B\_{\rm eff},R/g)\\). This reveals how much of the comparison is driven by stock selection and risk sizing rather than tranche timing.

### 8.2 Fixed parameter manifest

Use the same volatility formulas and coefficients for every ticker.

```

asof: "2026-11-10"
tickers: [SPY, QQQ, NVDA, SKHY]
reference_ticker: SPY

account_equity: 100000
planned_position_budget: 10000
risk_fraction: 0.005
cash_annual_yield: 0.0
allow_margin: false
allow_fractional_shares: false

data:
  source: yahoo
  interval: 1d
  auto_adjust: false
  repair: false
  include_actions: true
  end_exclusive: "2026-11-11"

indicators:
  atr_period: 14
  atr_method: wilder
  sma_short: 50
  sma_long: 200
  breakout_lookback: 55
  add_confirmation_lookback: 20
  support_lookback: 63
  chandelier_lookback: 63

sizing:
  geometric_ratio: 0.60
  tranche_count_standard: 4
  tranche_count_high_vol: 3
  high_vol_threshold: 0.06
  capital_vol_reference: SPY
  min_usable_cost_efficiency: 0.005

entry:
  up_spacing_atr: 1.25
  up_min_sessions_between: 3
  up_campaign_max_sessions: 126
  down_max_zone_width_atr: 3.0
  down_support_buffer_atr: 0.5
  down_min_spacing_atr: 0.65
  down_min_sessions_between: 5
  down_base_sessions: 5
  down_atr5_atr14_max_ratio: 1.20
  down_arm_expiry_sessions: 15
  down_campaign_max_sessions: 90

risk:
  initial_stop_atr: 2.5
  max_structure_stop_atr: 4.0
  down_stop_buffer_atr: 0.75
  chandelier_atr: 3.0
  gap_atr_multiplier: 4.5
  gap_floor: 0.10
  single_stock_gap_floor: 0.25
  gap_round_up_percent: true

exit:
  extension_step_atr: 2.5
  extension_requires_ma50_stretch_atr: 2.0
  trailing_after_trim1: 2.75
  trailing_after_trim2: 2.5
  down_time_review_sessions: 20
  max_restarts_per_252_sessions: 2
  restart_suspension_sessions: 90

costs:
  per_share_commission: 0.005
  minimum_commission_per_order: 1.00
  commission_cap_fraction: 0.01
  slippage_bps_each_side: 10

evaluation:
  start_frequency: MS
  horizons_calendar_months: [12, 24]
  standard_warmup_sessions: 252
  skhy_case_warmup_sessions: 60
  terminal_valuation: liquidation_at_horizon_close

```

The commission model is an explicit approximation to a U.S. per-share broker tariff, not a claim about the investor's exact IBKR account pricing. Test at least 5, 10, 20 and 50 bps slippage sensitivities.

The event-blackout extension should be separate and disabled in the OHLCV-only baseline unless point-in-time event dates are supplied.

### 8.3 Derived parameters — not per-stock optimization

For each rolling start date \\(t_0\\), using only information available through \\(t_0-1\\):

\\[ a_i=\frac{ATR\_{14,i}}{C_i} \\]

\\[ n_i= \begin{cases} 4,&a_i\le0.06\\\ 3,&a_i>0.06 \end{cases} \\]

\\[ w_j=\frac{0.6^{j-1}}{\sum\_{k=1}^{n_i}0.6^{k-1}} \\]

\\[ \Delta_i=1.25ATR\_{14,i} \\]

\\[ D\_{{\rm initial},i}=2.5ATR\_{14,i} \\]

\\[ D\_{{\rm trailing},i}=3ATR\_{14,i} \\]

\\[ B\_{{\rm eff},i}= B\min\left(1,\frac{a\_{\rm SPY}}{a_i}\right) \\]

The stress-gap fraction uses the formula in Q7.

For P-UP, reserve enough risk for a prospective final fill at:

\\[ P\_\star=P_0+(n_i-1)\Delta_i \\]

Use the smaller of the stop-risk share limit, the capital share limit and the projected gap-risk share limit. Reduce integers further whenever trading costs or actual execution prices invalidate the plan.

For P-DOWN, apply the same volatility/risk formulas, but use its frozen lower-zone construction and risk check at every rung.

No ticker-specific optimization is allowed. NVDA cannot receive a different ATR coefficient because it happens to perform better with that coefficient in hindsight.

### 8.4 Exact backtest execution protocol

1. Create the rolling start dates. Use the first available U.S. trading session of each calendar month after the required warmup. For standard tickers, require 252 preceding completed sessions. Compute all first-day decisions using the preceding close.
2. Set the evaluation horizon. For each start date, use the final trading session on or before the corresponding start date plus 12 or 24 calendar months. Exclude incomplete windows rather than annualizing a shorter window.
3. Process existing protective stops first. At each session's open, if an existing stop has been crossed downward overnight, liquidate at the actual open less slippage. If the open is above the stop but the day's low reaches it, liquidate at the stop less slippage.
4. Process already scheduled entries. Signals formed at yesterday's close can execute at today's open, subject to cash, gap, event, risk and cost gates. No entry may use today's completed high, low or close as knowledge available at today's open.
5. Apply corporate actions and update cash. Account for applicable dividend entitlements, split events and transaction fees. Never permit negative cash or fractional shares.
6. Mark portfolio value at the close. Calculate equity from cash, shares and closing price. Then calculate new indicators, confirmed gates, updated trailing stops and next-session orders.
7. Enforce cooldown and re-entry states. Stop-outs increment the failed-campaign counter. Pending rungs from a stopped campaign are deleted.
8. Close the evaluation window. Apply an assumed closing-auction liquidation with stated slippage and commission to any remaining shares. Include this terminal cost in strategy returns.

Two execution subtleties need explicit handling.

First, when a signal leads to entry at the next open, that newly purchased position can still hit its initial stop later in the same session. The engine must test the opening fill and the subsequent day's low. It must not assume a new position is immune to its first day's downside.

Second, a normal daily candle does not reveal whether an intraday high occurred before an intraday low. Avoid relying on that unknown sequence. All add signals should be close-confirmed and executed next session; pre-existing stops take priority.

### 8.5 Benchmark schedules

For `LUMP`, use the complete \\(B\_{\rm eff}\\) allocation at the first window open, subject to available cash. It has no strategic trailing stop. Its purpose is to measure whether staged deployment beats early full deployment.

For `DCA`, use \\(n\\) equal-dollar allocations on trading-session offsets:

\\[ t_0,\ t_0+21,\ t_0+42,\ldots,t_0+21(n-1) \\]

Reinvest dividends according to an explicitly chosen policy; I recommend accumulating them in cash for the primary implementation and separately reporting a total-return-reinvestment sensitivity.

For `BUY_HOLD`, use a normalized dividend-adjusted total-return series, initially 100% invested, with no fictional staging and no discretionary exits.

Every benchmark uses the identical monthly start and evaluation end date.

### 8.6 Required metrics

For each ticker, strategy and horizon:

| Metric                 | Definition                                                                       |
| ---------------------- | -------------------------------------------------------------------------------- |
| Total return           | \\(V_T/V_0-1\\)                                                                  |
| CAGR                   | \\((V_T/V_0)^{365.25/d}-1\\), using actual elapsed days                          |
| Maximum drawdown       | \\(\min_t(V_t/\max\_{u\le t}V_u-1)\\)                                            |
| Average cost advantage | \\(\bar p\_{\rm strategy}/p\_{\rm lump}-1\\), only for windows with actual fills |
| Fully built rate       | Fraction of eligible windows filling all intended tranches                       |
| Stop-out rate          | Windows containing at least one stop-triggered exit, plus stop-outs per campaign |
| Time in market         | Fraction of evaluation sessions with positive share exposure                     |
| Capital utilization    | Mean invested market value divided by original planned budget                    |
| Worst window           | Minimum total return, with start and end dates                                   |
| Tail outcome           | 5th-percentile return and worst-decile conditional average                       |
| Friction drag          | Total commissions and slippage as a percentage of initial sleeve capital         |
| Re-entry frequency     | Campaign restarts per window                                                     |

Measure drawdown both on the entire position sleeve, including unused cash, and on the active stock exposure.

A pyramid can appear to have low drawdown simply because it never invests much money. The capital-utilization and time-in-market metrics expose that effect.

Rolling windows overlap. Therefore, ordinary independent-sample t-tests are inappropriate. Use a block bootstrap over calendar time, and report confidence intervals around paired excess returns.

### 8.7 Sample eligibility and SKHY's unavoidable limitation

| Data universe                 | 12-month windows             | 24-month windows             | Special handling                                       |
| ----------------------------- | ---------------------------- | ---------------------------- | ------------------------------------------------------ |
| SPY                           | Available historically       | Available historically       | Standard 252-session warmup                            |
| QQQ                           | Available historically       | Available historically       | Standard 252-session warmup                            |
| NVDA                          | Available historically       | Available historically       | Split and corporate-action checks especially important |
| SKHY U.S. ADR                 | 0 complete windows           | 0 complete windows           | Short case study only                                  |
| 000660.KS synthetic USD proxy | Historical windows available | Historical windows available | Separate proxy experiment; not ADR execution           |

For SKHY's short case, permit a 60-session warmup and use a separately flagged regime requiring a rising SMA50 and shorter breakout logic.

Report the observed short-case total return, maximum drawdown, stop status and trade ledger through November 10, 2026. Do not calculate or extrapolate a realized 12- or 24-month CAGR from those approximately 87 completed U.S. sessions.

Also do not compare an incomplete SKHY case directly against a full 24-month NVDA window.

### 8.8 Pre-register rejection criteria

I would reject pyramiding as a default method for an archetype if both of these improvement paths fail on out-of-sample windows:

Return path: median net CAGR at least as high as the capital-matched lump-sum benchmark, without making median maximum drawdown more than 10% worse in relative terms.

Risk path: median net CAGR within 2 percentage points annually of the benchmark, and median maximum-drawdown magnitude reduced by at least 25%, and fifth-percentile terminal return no worse.

Additional operational vetoes:

- Stop-out rate above 40% for 12-month windows without a substantial downside benefit.
- Strategy net performance advantage disappears when slippage rises from 10 to 20 bps.
- The nominal pyramid is fully built in fewer than 20% of eligible campaigns and its partial-exposure performance does not compensate for the cash drag.
- The worst historical window produces an unacceptable account-level loss under the predefined portfolio budget.
- Results depend primarily on the few most favorable windows or one ticker.

Run separate diagnostics for 2000–2009, 2010–2019, and 2020–2026 wherever the ticker's history permits. Do not treat a strategy that only worked in the 2023–2025 technology rally as automatically robust.

The test should also compare results in high-volatility and low-volatility regimes using information available before each window, not labels assigned after observing the full window.

### 8.9 Look-ahead, survivorship and overfitting checklist

These are implementation requirements, not optional caveats.

| Trap                                                                           | Prevention                                                                                            |
| ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| Calculating SMA or ATR using tomorrow's data                                   | Shift signal availability; compute at close and execute next session                                  |
| Using today's high to fill today's breakout at a convenient historical price   | Require close confirmation and next-open execution                                                    |
| Selecting a support low that is not yet confirmed                              | Use prior completed bars only                                                                         |
| Updating a stop at today's close and claiming it filled at today's earlier low | New stop effective next session                                                                       |
| Treating stop price as executable across a negative overnight gap              | Fill at open when opening below stop                                                                  |
| Selecting stocks because they survived and became winners                      | State that favourite-stock selection is external and results are conditional on the supplied universe |
| NVDA's historical splits and dividends                                         | Validate adjusted-share quantities, cash events and commission conventions                            |
| Joining SKHYV and SKHY incorrectly                                             | Apply Nasdaq's documented symbol migration without duplicating sessions                               |
| Backfilling SKHY with Korean OHLC as though it were Nasdaq OHLC                | Keep proxy and real ADR runs separate                                                                 |
| Knowing future earnings or dividend dates in past tests                        | Use point-in-time information, or exclude non-OHLC event filters                                      |
| Using current earnings estimates to build past valuation signals               | Do not include valuation filters in OHLCV-only baseline                                               |
| Optimizing ATR coefficients separately for each ticker                         | Freeze all constants before testing                                                                   |
| Selecting only the strongest monthly starts                                    | Use every eligible monthly start                                                                      |
| Treating overlapping 12/24-month windows as independent                        | Block bootstrap and report effective sample limitations                                               |
| Re-downloading Yahoo history and assuming the bytes are identical              | Save input snapshots, versions and SHA-256 hashes                                                     |

One further issue: Yahoo may revise historical adjusted prices or corporate-action records. A reproducible backtest requires frozen input data in addition to deterministic Python code. A script that downloads fresh Yahoo data each time is not guaranteed to reproduce identical results years later.

## One-page Codex implementation ticket

## PYR-001 — Volatility-Capped Pyramid Backtest

Implementation scope · Research-grade, deterministic, daily-bar engine

Specification

Goal

Implement and compare `P_UP`, `P_DOWN_GATED`, `HYBRID`, `LUMP`, `DCA`, and `BUY_HOLD` for SPY, QQQ, NVDA and SKHY. No per-ticker optimization. Actual results must be derived from frozen data.

Files and module responsibilities

| File                         | Main functions / contracts                                                                         |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| `config/strategy.yaml`       | All constants in Q8.2; frozen strategy version                                                     |
| `src/data/yahoo.py`          | `download_history(ticker,start,end) -> OHLCV+actions`; save CSV/Parquet and SHA-256 manifest       |
| `src/data/validate.py`       | `validate_bars`, `validate_actions`, `merge_skhy_symbols`; assert monotonic dates and valid prices |
| `src/features/indicators.py` | `wilder_atr`, `sma`, `rolling_high_low`, `realized_volatility`; return lag-safe features           |
| `src/strategy/anchors.py`    | `create_up_zone`, `create_down_zone`; frozen anchors, rung levels, thesis bottom                   |
| `src/strategy/gates.py`      | `check_up_entry`, `update_dip_state`, `check_dip_confirmation`, `check_regime`                     |
| `src/risk/sizing.py`         | `volatility_budget`, `gap_fraction`, `candidate_shares`, `validate_post_trade_risk`                |
| `src/risk/stops.py`          | `initial_stop`, `ratchet_stop`, `chandelier_stop`, `check_stop_fill`                               |
| `src/strategy/exits.py`      | `extension_trims`, `recovery_trims`, `thesis_exit`, `time_exit`, `cooldown`                        |
| `src/backtest/broker.py`     | `execute_order`, `apply_costs`, `apply_corporate_actions`; cash-only invariant                     |
| `src/backtest/engine.py`     | `run_window(strategy,ticker,start,end,config) -> EquityCurve,TradeLedger,Events`                   |
| `src/backtest/windows.py`    | `monthly_starts`, `calendar_horizon`, `eligible_windows`                                           |
| `src/report/metrics.py`      | Returns, CAGR, MDD, stop-outs, cost basis, utilization, worst window                               |
| `src/report/export.py`       | Create `summary.csv`, `trades.parquet`, `windows.parquet`, `report.html`                           |
| `tests/`                     | Deterministic synthetic OHLC and execution fixtures                                                |

Required trade-ledger fields

```
run_id, strategy_id, ticker, window_start,
signal_date, execution_date, campaign_id,
tranche_index, event_type, side, shares,
reference_price, fill_price, commission,
slippage_cost, cash_after, shares_after,
average_cost_after, stop_before, stop_after,
capital_used, stop_risk, gap_risk,
trigger_level, zone_top, zone_bottom,
gate_state, rejected_reason
```

Acceptance tests

- No trade has negative cash or breaches post-trade stop/gap limits.
- No signal fills before its information becomes available.
- A negative gap through a stop fills at the opening price, not the stop.
- Five-session dip confirmation resets correctly after a new low.
- Stops never ratchet downward.
- The fixed reference examples produce the expected NVDA/SKHY share ceilings before fees.
- Corporate actions and minimum commissions are reflected in equity.
- SKHY produces zero completed 12- and 24-month ADR windows.
- Identical frozen input hashes and configuration produce identical trades and metrics.

Run command

```
python -m src.backtest.run \
  --config config/strategy.yaml \
  --tickers SPY QQQ NVDA SKHY \
  --horizons 12 24 \
  --output results/pyramid_v1
```

Definition of done

Versioned data manifest, passing tests, complete trade ledger, strategy-comparison tables, 12/24-month rolling metrics, worst-window reports, SKHY short-case disclaimer, and a separate results page stating whether each archetype passes or fails the pre-registered rejection criteria.

## Final recommendation

For this investor, the highest-priority design decisions are:

1. Keep P-UP and P-DOWN separate at the signal level. A hybrid is acceptable only with mutually exclusive add branches.
2. Risk-size before choosing tranche quantities. The $500 scenario-loss policy can be more restrictive than the $10,000 capital budget.
3. Never buy an unconfirmed new low. The five-session stabilization gate and frozen P-DOWN bottom directly address the falling-knife problem.
4. Do not automatically average down in NVDA or SKHY. A genuine semiconductor-cycle deterioration can make an apparently cheap share price misleading.
5. Let winners remain winners. Preserve a core position and compare reverse trims against a no-trim trailing-stop version.
6. Be prepared to reject the entire pyramid idea for SPY. If capital-matched lump sum or DCA delivers better long-horizon results without intolerable drawdowns, the extra pyramid machinery is unnecessary.

The particularly important unresolved empirical question is not whether P-UP obtains better entries than P-DOWN. It is whether conditional exposure plus protection from bad paths compensates for the capital left uninvested during good paths.

That should be the central pass/fail decision of the Codex backtest, rather than which strategy produces the prettiest average cost or highest win rate.