You are reviewing a trader's draft framework. Please give a deep, critical, quantifiable analysis — not generic advice. The trader trades US stocks and index ETFs (SPY/QQQ), horizon weeks to months, account goal is capital preservation first. Prior pre-registered backtests of simpler trend systems by this trader FAILED (a dual-timeframe trend system captured only ~13% median of trends; an 8-state regime classifier worked as a diagnostic but its strategy underperformed buy-and-hold; a 200-day leveraged rotation failed on Sharpe and cost stress). So please be explicit about what would make THIS framework different, and what would just repeat those failures.

THE IDEA
Stocks and indices spend long stretches in a trend. If you can judge the trend, you can choose long or short. But success depends heavily on (a) WHICH instrument and (b) WHEN. Examples of the trader's intuitions:
- Do NOT short structurally strong stocks (e.g. AAPL-type secular leaders).
- Do NOT go long meme stocks (social-driven, low-float, squeeze-prone).
- Be extra cautious with high-beta names.

DRAFT FRAMEWORK (5 layers)

Layer 0 — Instrument suitability classification (BEFORE any trend signal):
- Type A Secular leader: long history of earnings growth, mega-cap, index heavyweight — long-only; shorting forbidden except under extreme conditions (to be defined).
- Type B Normal large/mid cap cyclical — long and short both allowed.
- Type C Meme / squeeze-prone: high short interest, low float, social-media driven, parabolic moves — trend-following longs forbidden; shorts only on exhaustion, if at all.
- Type D High-beta (beta > ~1.5-2, high ATR%): allowed but size cut, wider stops, extra confirmation.
- Type E Index ETF (SPY/QQQ): its trend IS the market regime.

Layer 1 — Market regime (index level): SPY/QQQ vs 200-day MA, MA slope, breadth, VIX level/trend. Determines overall risk-on / risk-off and whether longs, shorts, or neither are favoured at portfolio level.

Layer 2 — Individual trend state (multi-timeframe): weekly = primary trend, daily = tradable direction. Components: MA alignment & slope (20/50/200), price structure (HH/HL vs LH/LL), ADX / trend strength, relative strength vs SPY/QQQ, distance from 52-week high/low.

Layer 3 — Direction Permission Matrix: Asset Type (Layer 0) x Market Regime (Layer 1) x Individual Trend (Layer 2) -> one of {Long only, Short only, Both, Flat/No trade}. E.g. Type A + bull regime + uptrend = Long only; Type A + bear regime + downtrend = Flat or tiny short? (open question); Type C + uptrend = Flat (do not chase).

Layer 4 — Entry timing, scored SEPARATELY from trend strength: a strong trend can still be a bad entry if overextended. Entry score considers: pullback to support/MA vs breakout+retest, distance from 20/50-day MA in ATR units, RSI, consecutive up/down days, volume confirmation, proximity to earnings (blackout window?).

Layer 5 — Risk: position size inversely to ATR% and beta; hard invalidation level defined before entry; time stop if trend does not follow through; earnings/event risk handling; special short-side risks (squeeze, borrow, gap-up, unlimited loss).

QUESTIONS TO ANSWER
1. Critique: what is wrong, missing, or dangerously vague in this draft? Which layers create false precision?
2. Make Layer 0 OBJECTIVE: give measurable criteria (thresholds, lookbacks) for "secular leader — do not short", "meme — do not long", and "high-beta — caution", so classification is by data, not by ticker name or opinion. How often should classification be updated, and how do you handle a stock migrating between types (e.g. a leader breaking down for real, like a secular decline)?
3. Make Layers 1-2 quantifiable: exact indicators, thresholds, hysteresis/confirmation rules to avoid whipsaw in the ~70% of time markets are range-bound. Weekly vs daily conflict: which wins?
4. Fill in the Direction Permission Matrix explicitly as a table, including the hard cases: (a) strong leader in a genuine bear market/breakdown, (b) meme stock in a strong uptrend, (c) high-beta stock aligned with index trend, (d) index uptrend but stock downtrend and vice versa.
5. Entry timing: define an Entry Score (0-100) separate from a Trend Score (0-100), with components and a minimum entry threshold. When is a breakout entry better than a pullback entry, by trend type?
6. Long/short ASYMMETRY: how should short rules differ from mirror-image long rules (confirmation speed, size, stops, holding period, squeeze filters)?
7. Backtest design: propose a PRE-REGISTERED backtest that could falsify this framework — universe, period, costs, benchmarks, and pass/fail criteria stated in advance. What is the single most likely way this framework fails in backtest or live trading?
8. Simplify: if the trader could only keep 5-7 rules total, which rules carry most of the value?

Answer in English, structured by question number, with concrete numbers/thresholds wherever you propose a rule. Flag any rule you think should be DELETED.
