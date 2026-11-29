# Claude 回复原文（Claude Free / Sonnet 5.5 Medium，英文提问，2026-11-12）

> 路由说明：InstaBox 机内 Chromium 的 Claude 网页版（Free 账号，显示名 antgwy；对话 https://claude.ai/chat/1aebb609-b110-4712-81fd-1f0b8ae00b33 ），新建对话提问，问题文本与 GPT 完全相同（question_en.txt，英文）。界面模型显示为 Sonnet 5.5 Medium。经韩国住宅 VPN 出口提问（VPN_ON，出口 IP 14.42.117.153，country=KR，g204=204）。提取方式：点击答复自带 Copy 按钮后回读远程剪贴板，全文 22,092 字符。

# Pyramid build / hold / exit design: Q1–Q8

**Conventions.** B = planned position capital. E = account equity, assumed $50,000 for all examples. N = max(ATR14, ATR60) in dollars. n = N/price. R = full-build risk budget = 0.75% E = $375 for single stocks. L_gap = gap-loss budget = 3% E = $1,500. k = stop multiple. s = P-UP spacing. d = P-DOWN spacing.

I'm not a financial advisor, and this is a design spec, not a recommendation to trade.

Two honesty notes up front:
- **Volatility figures.** I can't verify live market data for 2026-11-11 (SKHY listed after my knowledge ends). Every ATR% below is a **design assumption**, labelled as such. The code in Q8 recomputes them from data, and the tables should be regenerated from that output.
- **Evidence citations.** They are from memory (Moskowitz-Ooi-Pedersen 2012, Moreira-Muir 2017, Kaminski-Lo 2014, Constantinides 1979, the Vanguard 2012 lump-sum vs DCA study, Curtis Faith's Turtle rules). Verify them before relying on them.

---

## 0. Disambiguation: which scheme fits which situation

| Scheme | Fits when | Fails when |
|---|---|---|
| **P-UP** | Trend persistence, thesis confirmed by price, liquid, modest gaps | Mean-reverting or range-bound names, gap-prone names |
| **P-DOWN (a)** decreasing | Value anchor exists, name is mean-reverting inside a zone, thesis not price-dependent | Value traps and decliners (you buy each leg down) |
| **P-DOWN (b)** increasing ("inverted") | Almost never | Details in Q1 |
| **Hybrid** | Only with a single wide initial stop (below) | Naive version contradicts itself |

**Is the hybrid coherent?** Only in one form. The naive hybrid is self-contradictory because the stops are opposite:
- P-UP needs a tight stop (3N) so that T1 can be large.
- P-DOWN needs a stop below the whole dip zone, about 9–10N below T1, or the stop fires before the second dip fill.

A coherent hybrid uses one initial stop at the zone bottom, sizes T1 to that wide stop, and lets P-UP adds only ratchet the stop upward. The cost is a small T1.

NVDA example: n1 = 375 / (9 × $6) = 6.9 shares ≈ $1,390, about 14% of B.

**[Reviewer-disagreement flag]** I recommend choosing the scheme by regime at the start (trend intact → P-UP; pulled back inside a pre-defined zone → gated P-DOWN) rather than running a hybrid permanently.

---

## Q1. Theory

### 1.1 Core result: pyramiding is risk shaping, not alpha
Under a martingale (no drift, no serial correlation), any non-anticipating sizing rule has zero expected P&L before costs (optional stopping). So lump sum, DCA, P-UP and P-DOWN have **equal expected return**. They differ in two ways:
- **Distribution shape.** P-UP is convex and truncates left-tail participation. P-DOWN is concave and sells convexity.
- **Costs and exposure.**

Edges exist only if returns have:
- **Positive drift.** Lump sum wins, since it has the most exposure. Constantinides 1979 showed DCA is suboptimal, and the Vanguard study found lump sum beat DCA in about 2/3 of rolling periods.
- **Positive serial correlation** (time-series momentum, MOP 2012). This favours P-UP and trend exits.
- **Negative serial correlation.** This favours P-DOWN.

### 1.2 Average cost and breakeven arithmetic
Dollar weights w_i at prices P_i. Average cost per share = 1 / Σ(w_i / P_i).

**P-UP path** (prices 100/110/120/130, step s = 10%):

| Weights | Avg cost | Cushion at last fill (130) |
|---|---|---|
| Lump at 100 | 100.0 | +30% |
| Equal 25×4 | 113.9 | +14.1% |
| **40/30/20/10** | **109.1** | **+19.1%** |

**P-DOWN path** (prices 100/92/84/76):

| Weights | Avg cost | Rebound needed from 76 | Loss at stop 70, fully built (% of B) |
|---|---|---|---|
| Lump at 100 | 100 | +31.6% | 30.0% |
| Equal | 87.1 | +14.6% | 19.6% |
| (a) 40/30/20/10 | 91.3 | +20.1% | 23.3% |
| (b) 10/20/30/40 | 83.3 | +9.6% | 15.9% |

**Honest judgment of (b).** Conditional on all fills and a fixed B, (b) has a lower average cost and a *smaller* loss at the same stop. It is not a martingale, because B is capped. The harm is elsewhere:
1. Exposure goes from 10% to 100% exactly as P(thesis broken) rises (Bayes below).
2. Gap-through-zone-bottom hits a 100%-invested book.
3. In rebounds that stop at partial fills it participates least.
4. It is the form most prone to being "topped up" past B under stress, which is the real martingale failure.

Verdict: (a) by default. (b) only for broad ETFs with no idiosyncratic decay risk, and with a hard cap.

### 1.3 Max loss evolution as tranches are added
Loss at stop S = Σ n_j (P_j − S). Under P-UP with the stop trailing at P_last − kN, risk is capped at R after T2 and then **falls and turns negative (locked profit)**, per the NVDA table in Q7. Under P-DOWN, the stop is fixed at the zone bottom, so risk **rises** with each fill:

\\[ Risk_i = \Sigma n_j (P_j - S). \\]

This asymmetry is the strongest argument for P-UP over P-DOWN for risk-averse holders.

### 1.4 Bayesian updating (illustrative likelihoods, not estimated)
Prior P(thesis intact) = 0.60.

- **Breakout.** Suppose P(+2N within 20d | intact) = 0.55 and P(… | broken) = 0.30.
  - Posterior = 0.33 / (0.33 + 0.12) = **0.73**.
- **Dip of −2.5N.** Suppose P(… | intact) = 0.45 and P(… | broken) = 0.75.
  - Posterior = 0.27 / (0.27 + 0.30) = **0.47**.

So price confirmation raises the case for adding and a dip lowers it. A dip-add must therefore be earned by a stabilisation gate (Q3), not assumed.

### 1.5 Where pyramiding is provably or likely harmful
- **Mean-reverting names.** P-UP buys the local highs.
- **Value traps.** P-DOWN averages into decay.
- **Gap-prone names.** Stops fill at the open, so the ratchet does not bound the loss (Q4).
- **Whipsaw cost.** If a stock rises 10% and then reverses, P-UP participates with 40% of B, or 4% of B, versus 10% for a lump sum.

---

## Q2. Tranche design

**Number of tranches: 4.** Fewer lacks granularity; more adds cost and chasing without risk benefit.

**Weights, derived.** Let T1 be sized so that stop risk = R: n1 = R / (kN). Require total open risk after each add to be ≤ R, with the stop moving to P_last − kN and add spacing s·N:

Risk_2 = N[k(n1 + n2) − s·n1] ≤ k·N·n1 → **n2 ≤ (s/k) n1**.

Share counts decay geometrically at ρ = s/k. With k = 3 and s = 2: ρ = 2/3, giving ratios 1 : 0.667 : 0.444 : 0.296, which normalise to **41.5 / 27.7 / 18.5 / 12.3 ≈ 40/30/20/10**. So 40/30/20/10 is exactly the constant-risk solution for k = 3, s = 2N. A tighter s = 1.5N would give ρ = 0.5 and roughly 53/27/13/7.

**Sizing rule:**

n_i = min( w_i · B / P_i , n1 · ρ^(i−1) ), with n1 = min( w1·B/P1 , R / (kN) ).

**Cumulative exposure caps:**
- Per-position capital = min(B, ≈ R/(k·n) at first fill).
- Total open risk across positions ≤ 5% E.
- Broad ETF: capital cap only, with no risk cap. Stop distance is small relative to the dollars involved, so risk is rarely binding.
- Single volatile name: both caps, plus the gap check (Q4). The gap check usually binds first.

---

## Q3. Spacing and anchors

**Comparison.** The same-k formula is what makes the rules transferable.

| Method | Verdict |
|---|---|
| Fixed % | Wrong across tickers: 5% is 1.5N for SPY and 0.6N for SKHY |
| **ATR multiples** | **Use for spacing.** Normalises across names |
| Technical levels | Use as **gates**, not as spacing |
| Valuation bands | Outer limit only, to avoid adding into a stretched price |
| Time | Minimum 5 sessions between fills |

**P-UP trigger for tranche i+1** (all must hold, executed next open):
- close ≥ P_i + 2.0 × N (frozen at the fill of tranche i)
- close > SMA50, and SMA50 rising
- ≥ 5 sessions since the last fill
- not in an event blackout
- post-add risk check ≤ R

**P-DOWN geometry.** T1 at P0. Zone levels L_j = P0 − j·3N for j = 1..3.

- **Zone top** = P0.
- **Zone bottom (thesis presumed broken)** Z_bot = max(P0 − 10N, SMA200 − 1N). The *higher* value is the tighter, safer floor.
- Adding **stops entirely** if close < Z_bot, or if close < SMA200 at the start of the zone.

**Dip-add gate (all must hold)**, written to avoid buying halfway down:
1. Level reached: close ≤ L_j.
2. **Higher low:** min(close, last 5 sessions) > min(close, sessions 6–25 back).
3. **Volatility falling:** ATR5 / ATR20 ≤ 1.0.
4. **Reclaim:** close > EMA10 and EMA10 slope ≥ 0.
5. Close ≥ Z_bot + 1N.
6. No event blackout.

**Time-out.** If the gate is not met within 20 sessions of the level being touched, the slot is **skipped, not queued**. The gate replaces blind limit ladders.

**Blackouts.** Earnings T−3 to T+1 sessions. For SKHY, also the Micron earnings date and Korea's monthly export print.

---

## Q4. Stops

**Whole-position stop, not per-tranche.** Per-tranche stops sell the best-priced lots on noise and fragment the position. Per-tranche risk is used for **sizing only**.

**Stop formula:**

\\[ S_t = max( S_{t-1}, P_lastfill - 3N, HighestClose_since_T1 - 3N ) \\]

(Chandelier component only after T2 fills.) Stops are intraday resting orders. Fill = min(open, stop) − slippage, which covers gaps.

**Ratchet.** When T2 fills, the stop on all shares moves from P1 − 3N to P2 − 3N, which is P1 − N when s = 2N. After T3 it is above T1's cost.

**Breakeven.** Once close ≥ avg cost + 3N, S = max(S, avg cost + 0.2N).

**Thesis stop (manual flag, not codable).** Pre-write 2–3 falsifiable events per name and review them on a calendar. Examples:
- **NVDA:** data-center revenue growth decelerating for two quarters, or a hyperscaler capex cut.
- **SKHY:** DRAM or HBM contract price down two consecutive months, or HBM share loss.

**Time stop.** After 60 sessions with only T1 filled and price ≤ avg cost + 1N, cancel the add slots and exit half.

**Gap constraint** (the −25% case). Position value V × g ≤ L_gap, so **V_max = L_gap / g**.
- At g = 25%: V_max = $1,500 / 0.25 = **$6,000**.
- So T1 ≤ $6,000 as a hard limit through earnings. T1 = 0.4B = $4,000 passes, but the full build does not.
- **Rule:** before a blackout, trim to V_max or accept a documented exception.

---

## Q5. Mirror image: holding and selling

**Trim sizes: do NOT mirror 40/30/20/10 downward.** Trimming the biggest tranche first fights trend persistence. Use small trims and keep a core:
- Stretch z = (P − SMA50) / N. At z ≥ 8, trim 25% of shares.
- At z ≥ 12, trim a further 25%.
- A valuation stretch can trigger the same trim (for example forward P/E in its top decile versus its own 5-year history).
- Keep at least 50% until the trailing stop fires.

**Trailing stop tightening**, by m = (P − avg cost) / (3N):

| m | Trail |
|---|---|
| < 2 | 3N |
| 2–4 | 2.5N |
| > 4 | 2N |

**Full exit triggers:**
- Stop hit.
- Thesis-break flag.
- Close < SMA200 for 3 sessions (name-level).
- Target or valuation.

**Partial trim only** for stretch or valuation.

**Rebalancing bands (ETFs).** Rebalance when weight drifts ±25% relative to target (for example 20% target → bands at 15–25%), checked monthly.

**After a stop-out:**
- Cool-off 10 sessions.
- Restart only if close > the stop level that was hit *and* the regime test (close > SMA50 > SMA200) passes.
- Restart size = 50% of the original T1.
- Maximum 2 restarts in 12 months, then a mandatory thesis review.

**P-DOWN mirrors:**
- *Starter only, never dipped.* At 60 sessions, either release the remaining slots as P-UP slots (only on a confirmed breakout), or hold the starter as a core and return the rest to cash.
- *All filled, then rebound.* Stop moves to avg cost at +1N above avg cost. Sell 1/3 at avg + 3N and another 1/3 at avg + 6N. Trail the rest at 3N.

---

## Q6. Applicability matrix

**Measurable criteria** (computed on 3 years of daily data, refreshed quarterly):
- Variance ratio VR(20) > 1.0 → trending; < 1.0 → mean-reverting.
- ATR14% and its 1-year percentile.
- Gap frequency = % of days with |open/prev close − 1| > 2N.
- Earnings-day move std.
- Max drawdown, 5-year.
- ADV in dollars ≥ 50 × position.
- Spread < 5 bps.

| Archetype | Scheme | Deciding characteristics |
|---|---|---|
| (a) Broad index ETFs | **Neither.** Lump sum or DCA | Low vol, positive drift, gap-light. A pyramid just under-invests |
| (b) Mega-cap liquid growth | **P-UP** | VR > 1, gaps moderate, liquid |
| (c) Cyclical commodity-like (memory) | **Gated P-DOWN, small size** | Mean-reverting across the cycle but with violent trends; gaps frequent. Use the cycle indicator as the gate |
| (d) High-beta small/mid growth, AI-power | **P-UP with small T1** | High ATR%, gaps; size by the gap formula |
| (e) Defensive / high-dividend value | **Gated P-DOWN or DCA** | Low vol, mean-reverting, value anchor exists |
| (f) Daily-reset leveraged ETFs | **Neither. Avoid** | Path decay: volatility drag makes pyramiding mathematically hostile |
| (g) Illiquid or binary-event | **Avoid** or fixed small lump | Gaps exceed any stop; the gap formula gives V_max ≈ 0 |
| (h) Secular decliners / value traps | **Avoid** | Any P-DOWN is harmful |

**Disqualifiers (hard):**
- Gap frequency > 5% of days, or earnings std > 15%.
- Revenue decline over 3 consecutive years.
- VR(20) < 0.8 for P-UP, or VR(20) > 1.2 for P-DOWN.

---

## Q7. Worked parameter tables

**Volatility inputs: design assumptions, regime-typical, NOT measured on 2026-11-11 data.** Replace with the code's `atr_pct` output.

| | SPY | QQQ | NVDA | SKHY |
|---|---|---|---|---|
| Assumed ATR14% | 0.9% | 1.3% | 3.0% | 4.0% |
| Basis | long-run typical | long-run typical | recent regime | **assumption, only ~88 sessions** |

| | SPY | QQQ | NVDA | SKHY |
|---|---|---|---|---|
| **Scheme** | Lump/DCA; optional gated P-DOWN | Lump/DCA; light P-UP | **P-UP** | **Gated P-DOWN or small P-UP** |
| Tranches / weights | 3: 50/30/20 | 3: 50/30/20 | 4: 40/30/20/10 | 4: 40/30/20/10 |
| Spacing (P-UP), 2N | 1.8% | 2.6% | **6.0%** | **8.0%** |
| Spacing (P-DOWN), 3N | 2.7% | 3.9% | 9.0% | 12.0% |
| Initial stop, 3N | none (trend exit only) | 3.9% | **9.0%** | **12.0%** |
| Trailing | SMA200 weekly | 3N | 3N → 2N | 3N → 2N |
| Zone bottom | n/a (index) | n/a | max(P0−10N, SMA200−1N) | same |
| Size multiple (SPY = 1.0) | **1.0** | **0.7** | **0.30** | **0.22** |

The multiples are ATR-ratio parity: 0.9/1.3 = 0.69, 0.9/3.0 = 0.30, 0.9/4.0 = 0.225.

### Worked example: NVDA, B = $10,000
Hypothetical P1 = $200, N = $6, k = 3, s = 2N = $12. R = $375.

| Fill | Price | Shares | Cost | Stop after | Open risk after |
|---|---|---|---|---|---|
| T1 | 200 | 20 | $4,000 | 182 | 20 × 18 = $360 |
| T2 | 212 | 13 | $2,756 | 194 | 20×6 + 13×18 = **$354** |
| T3 | 224 | 8 | $1,792 | 206 | −120 + 78 + 144 = **$102** |
| T4 | 236 | 4 | $944 | 218 | −360 − 78 + 48 + 72 = **−$318 (locked profit)** |

Total: 45 shares, $9,492 deployed, avg cost $210.9.

**Gap check.** $9,492 × 25% = $2,373 = 4.7% of E, which **exceeds** L_gap = $1,500. The pre-earnings cap is V_max = $6,000. So with SPY's B = $10,000, a vol-parity B for NVDA would be about $3,000.

### Worked example: SKHY, B = $10,000
Hypothetical P1 = $100, N = $4 (4.0%), k = 3, s = 2N = $8. Stop distance = $12.

n1 = min(0.4 × 10,000 / 100 = 40, 375 / 12 = 31.25) → **31 shares, risk-binding.**

| Fill | Price | Shares | Cost | Stop after | Open risk after |
|---|---|---|---|---|---|
| T1 | 100 | 31 | $3,100 | 88 | 31 × 12 = $372 |
| T2 | 108 | 20 | $2,160 | 96 | 31×4 + 20×12 = **$364** |
| T3 | 116 | 13 | $1,508 | 104 | −124 + 80 + 156 = **$112** |
| T4 | 124 | 9 | $1,116 | 112 | −372 − 80 + 52 + 108 = **−$292** |

Total: 73 shares, **$7,884 deployed (79% of B)**. The risk cap, not B, limits the position. Gap check: $7,884 × 25% = $1,971 = 3.9% E, over the cap, so trim to $6,000 before earnings (T3 and T4 off).

### SKHY data problem: can 000660.KS calibrate it?
**Partially legitimate.** Because parameters come from a volatility **formula** with the same k for all tickers, nothing needs per-ticker optimisation. That makes a proxy for *validation* acceptable. Problems:
- **FX.** KRW/USD adds volatility and correlation; convert to USD at same-day close.
- **Session mismatch.** KS closes before the US open, so the ADR gaps on US-session information (Micron, Nasdaq). Align by lagging one day.
- **Price limits.** KS has ±30% limits, which truncate its tails.
- **ADR specifics.** ADR ratio (verify, I don't assume it), premium/discount to the local line, new-listing flows and thin early history.
- **Different holder base and liquidity.**

**Rules:**
- Use 000660.KS for *distribution shape and sanity checks* (does ATR% scale as expected, how do stops behave across a full cycle).
- **Never optimise parameters on it** and apply them to SKHY.
- Label every proxy run "000660.KS (USD-converted), proxy".

---

## Q8. Backtest spec

**Data.** Yahoo daily OHLCV, `auto_adjust=True`. Splits are handled by adjustment. Dividends are included in the adjusted series. ATR is computed on the adjusted series.

**Variants:**
- **P-UP:** T1 at start (40%), then the Q3 up-trigger. Stop and ratchet per Q4.
- **P-DOWN-GATED:** T1 at start (40%), then the Q3 gated dip-adds, stop at Z_bot − 0.5N.
- **LUMP:** 100% B at start.
- **DCA:** 4 equal tranches at sessions 0, 10, 20, 30.
- **BH:** buy-and-hold of the underlying.

**Fixed parameters, the same for all tickers:** k = 3, s = 2, d = 3, gate N_g = 5, cap = 10N, R = 0.75% E.

**Costs.** $0.005 per share (minimum $1) + slippage: SPY/QQQ 5 bps, NVDA 10 bps, SKHY 25 bps. Stop fills add 1× slippage. Cash earns 0% in the base case; rerun with 4%.

**Execution.** Signals on the close of day t, fill at the open of t+1. Stops are intraday with fill = min(open, stop) − slippage.

**Windows.** First trading day of each month. Horizons 252 and 504 sessions, with full-horizon windows only.
- SPY/QQQ/NVDA: full history.
- **SKHY:** 88 sessions, labelled a **case study** (single path, no 12-month horizon possible).
- 000660.KS: a labelled proxy run.

**Metrics per window:** total return (CAGR for the 24-month horizon), strategy max drawdown, average cost versus lump-sum cost, % of windows fully built, stop-out rate, time-in-market, worst window, and **exposure-matched BH** (BH scaled by the strategy's average exposure), which is the fair comparator since P-UP and P-DOWN hold cash.

**Pre-registered rejection rules, per archetype.** Reject pyramiding for that archetype if **any** holds:
1. Median (strategy − exposure-matched BH) return ≤ 0 **and** median MaxDD ratio vs LUMP > 0.85.
2. Stop-out rate > 40% with median stop-out loss > 0.5R.
3. Block-bootstrap (block = 20 sessions) 80% CI of mean excess return versus exposure-matched BH is wholly below zero.

**Traps:**
- **Look-ahead.** Indicators on the same bar as the fill; using close for both signal and fill; ATR60 at the window start.
- **Survivorship.** NVDA and SKHY were picked *because* they won. This is selection bias; treat results as upper bounds.
- **Overfitting.** Any tuning of k, s or d per ticker; one parameter set only.
- **Overlapping windows.** The effective sample size is about years / horizon. Eight years at 24 months is roughly 4 independent windows.
- **Regime dependence.** 2023–26 was an AI bull run.
- **Yahoo data quality.** Adjusted-close revisions, 000660.KS holiday misalignment, KRW series.
- **Rounding and fractional shares, and tax/wash-sale ignored.**

**[Reviewer-disagreement flags]**
- I use one k for all tickers. Some reviewers will argue ETFs need k = 4.
- I use ATR14 with a max against ATR60. A reviewer may prefer ATR20 (Turtle N).
- I reject increasing-size P-DOWN by default even though the fixed-B arithmetic flatters it.

---

## Codex implementation ticket (Q8 backtest)

**Goal.** Deterministic, reproducible daily backtest of the five variants in Q8, exposure-matched, with costs.

**Files**
- `config.py`: all parameters (k, s, d, N_g, R, costs by ticker, windows). No magic numbers elsewhere.
- `data.py`: `load(ticker) -> DataFrame[open, high, low, close, volume]` (Yahoo, `auto_adjust=True`, cached to parquet). `load_proxy(ticker_ks, fx) -> DataFrame` (USD-converted, lagged one day).
- `indicators.py`: `atr(df, n)`, `N(df) = max(atr14, atr60)`, `sma`, `ema`, `higher_low(df, t, a, b)`, `atr_ratio(df, t)`. All use data ≤ t only.
- `engine.py`: single-position state machine `run(df, start_idx, horizon, strategy) -> Result`. Handles fills (next open), stop (intraday, gap rule), costs, and the ratchet.
- `strategies/`: `pup.py`, `pdown_gated.py`, `lump.py`, `dca.py`, `bh.py`. Each implements `signals(df, t, state) -> list[Order]`.
- `windows.py`: `monthly_starts(df)`, `valid(df, start, horizon)`.
- `metrics.py`: `summarize(result, lump_result, bh_result) -> dict` (total return, CAGR, MaxDD, avg cost vs lump, % fully built, stop-out flag, time-in-market, exposure-matched BH).
- `stats.py`: `block_bootstrap_ci(excess, block=20, level=0.8)`.
- `run.py`: loops ticker × variant × window × horizon → `results.parquet` + `report.md` (per-archetype verdict from the Q8 rejection rules).

**Inputs/outputs.** Inputs: tickers, config. Outputs: `results.parquet` (one row per ticker/variant/start/horizon), `report.md`.

**Acceptance tests**
1. **Determinism.** Two runs produce byte-identical `results.parquet`.
2. **No look-ahead.** Truncating data after t leaves every signal at t unchanged (property test over random t).
3. **Flat series.** P-UP never adds; DCA fills at exactly sessions 0/10/20/30.
4. **Synthetic ramp.** P-UP fills at the expected prices (P1, P1+2N, P1+4N, P1+6N, with N frozen at the previous fill) and the stop follows the ratchet table.
5. **Gap.** A gap-down through the stop fills at the open, not at the stop.
6. **Lump = BH.** LUMP equals BH net of one round-trip of costs.
7. **Average cost.** Computed average cost equals Σcost / Σshares.
8. **Gate.** On a synthetic falling series with no higher low, P-DOWN-GATED makes no dip-add; after a synthetic V-bottom it does.
9. **Gap cap.** No strategy holds V > L_gap / g through a blackout.
10. **SKHY.** The 88-session case study returns a single labelled path; a 12-month horizon request raises a clear error.