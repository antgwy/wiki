I'll start by trying to open the paper.

I could open the SSRN abstract page but not the full text. The Scribd link returned only a login/preview shell. So the paper's body, including its exact moving-average length, cost assumptions and execution timing, is unverified below. What I could confirm from the SSRN page:

- The paper is "Leverage for the Long Run" by Michael Gayed.
- It won the 2016 Charles H. Dow Award.
- The version on SSRN was last revised 9 Feb 2021 and is updated through 31 Dec 2020.
- The abstract matches your summary: volatility is the enemy of leverage, streaks help, and moving averages identify those regimes.
- The abstract also says the strategy beats both unlevered buy-and-hold and constant leverage, and is robust across leverage amounts and MA lengths.

Treat the 2026 figures (14.00% vs 11.45% CAGR, 0.55 excess Sharpe, −46.51% max drawdown) as your summary's numbers, not as numbers I checked.

---

## Part 1 – The core idea

**What it exploits.** Equity volatility is state-dependent. It clusters, and it is higher after declines and lower in uptrends (the "leverage effect" documented since Black and Christie). A price above its long moving average is a cheap proxy for a calm, rising state, and a price below it for a stressed one. The strategy applies leverage only in the calm state. Strictly, this is not a pricing anomaly. It is a risk-management rule built on a known, persistent feature of volatility.

**Why volatility hurts leverage.** Compounding is geometric, so growth depends on the arithmetic mean minus a variance penalty. For a constant leverage L, with r the risk-free rate, μ the asset's expected return and σ its volatility, the approximate long-run growth rate is:

g ≈ r + L(μ − r) − ½L²σ²

For a daily-reset leveraged ETF, the drag relative to "L × index return" is about ½·L(L−1)·σ² per year (plus financing). Approximate drag from this formula (my arithmetic):

| Leverage | Drag at σ = 16% | Drag at σ = 30% |
|---|---|---|
| 1.25x | ~0.4%/yr | ~1.4%/yr |
| 2x | ~2.6%/yr | ~9%/yr |
| 3x | ~7.7%/yr | ~27%/yr |

The drag scales with σ². That is why the same leverage is tolerable in calm markets and ruinous in turbulent ones. The growth-optimal (Kelly) leverage is L* = (μ − r)/σ². With an assumed 5% equity premium (my assumption, not data), L* is about 2.2 at 15% vol, 1.25 at 20%, 0.56 at 30% and 0.31 at 40%. So the idea of "lever up in low vol, de-lever in high vol" is theoretically sound. The moving average is a crude, one-parameter way of doing it.

**Why a moving average works as the filter.** Three reasons, in decreasing order of how much I trust them:

1. **Vol persistence plus the leverage effect.** Below the MA, forward volatility is higher, which is the abstract's empirical claim.
2. **Trend persistence.** Bear markets tend to unfold over months, and the 200-day filter historically sidesteps the worst of them (2000–02, 2008). This is the logic of time-series momentum.
3. **Streaks.** Positive-return runs are more likely in uptrends, which helps daily-rebalanced leverage because gains compound on a larger base.

**Critical view.**
- **Few independent episodes.** There are only about 38 years and a handful of true bear-market regimes. The headline gain probably rests on avoiding a few of them. The statistical power is low even though there are thousands of daily observations.
- **The benchmark is weak.** Beating unlevered buy-and-hold with a 2x strategy proves little. The informative comparisons are:
  1. the same MA rule unlevered,
  2. constant 1.5–2x,
  3. a direct volatility-targeted portfolio (the Moreira–Muir style).

  The paper's abstract compares against constant leverage, which is good, but I'd want to see the unlevered-MA and vol-target comparisons.
- **How much the leverage adds.** The CAGR gain of about 2.5 points over the benchmark has to be split between timing and leverage, net of financing costs. The sample is also partly a high-rate era in which T-bills in the "off" state paid a lot.
- **Drawdown.** A −46.5% max drawdown for the 2x rotation is about as bad as the unlevered index's own worst drawdown, so the risk reduction is limited. Anyone who runs this must be able to sit through a roughly 45% loss.
- **Sample start.** The main sample starts in October 1988, which excludes the October 1987 crash (about −20% in one day). That is the scenario that destroys leveraged products.
- **Out-of-sample portion.** The paper was first written in 2016, so only about ten years of the 2026 sample is genuinely out-of-sample.
- **Unclear metric.** I can't tell from your summary whether "excess Sharpe 0.55" is the strategy's Sharpe or the difference versus the benchmark.
- **Provenance.** The Dow Award is a practitioner award, not peer review. The SSRN page lists the author's affiliation as Lead-Lag Publishing. Read it as practitioner research.

---

## Part 2 – Implementation for a US retail investor

*I'm not a financial or tax advisor. Backtest on your own data and consider consulting one before using leverage.*

### A. As in the paper (to the extent I can verify)
- Signal: the broad US equity market (S&P 500) versus a moving average. My recollection, which I couldn't verify, is that a 200-day simple MA is the headline case, so check the paper's tables.
- Above the MA: hold daily-rebalanced leveraged S&P 500 total return (1.25x / 2x / 3x).
- Below the MA: hold T-bills.
- Execution: signal and trade at the same close (per your summary).
- Open questions to check in the full text: whether financing costs, expense ratios and trading frictions are deducted, and exactly which day's return the signal earns.

### B. Minimal implementable rule set (my adaptation, closest to the paper)
1. **Signal series:** S&P 500 index (SPX) or SPY, daily closes.
2. **Rule:** if the index is above its 200-day SMA, hold SSO (2x). If below, hold SGOV.
3. **Timing:** the paper's same-close assumption is only approximately achievable. Compute the SMA from the prior 199 closes plus the live index level around 3:45 pm ET. Then place a market-on-close order. NYSE MOC cutoffs are typically around 3:50 pm ET, but confirm with your broker. If the index is very close to the MA, the 3:45 reading can differ from the 4:00 close, so you will sometimes trade the "wrong" side.
4. **Rebalancing:** none beyond signal flips. The ETF resets leverage daily.
5. **Account:** preferably tax-deferred (IRA/401k) so that signal flips don't trigger taxable events.

### C. Instruments

**Leveraged leg**
- **Leveraged ETFs.** SSO is 2x, and UPRO and SPXL are 3x. Quoted expense ratios in autumn 2026 are 0.88% for SSO and 0.95% for SPXL, and 0.89% for UPRO. That is roughly 0.9% per year. The ER excludes the swap and futures financing cost embedded in the fund's returns. With the federal funds target range at 3.75–4.00% as of Nov 9, 2026, a 2x fund implicitly borrows about 1x notional at a rate near that level. That is a real hurdle of roughly 4–5% per year in total, before volatility drag.
- **Futures (ES/MES).**
  - You can pick any leverage and rebalance weekly or monthly instead of daily.
  - Financing is embedded in the futures price, and your collateral sits in T-bills.
  - US tax treatment is Section 1256: 60% long-term and 40% short-term, marked to market at year-end. That caps the federal rate on gains at roughly 26.8% before NIIT.
  - Costs: contract rolls, margin management, and the fact that a futures account is not an IRA-style wrapper.
  - The main risk is that you control the leverage and can blow up on margin.
- **Margin loans.** These are usually the most expensive financing for retail investors. They carry margin-call and forced-liquidation risk, so I wouldn't use them.

**Defensive leg**
- **SGOV.** It holds T-bills with a 0.09% expense ratio and a 30-day SEC yield of 3.82% as of Nov 3, 2026. BIL is similar. Cash or a government money market fund works too.
- **SHY is not a T-bill.** Its effective duration is about 1.8 years, so it carries interest-rate risk. The paper's defensive asset is T-bills, so SHY is a different strategy.

### D. Leverage choice

| Choice | How to hold | Comment |
|---|---|---|
| 1.25x | 75% SPY + 25% SSO, rebalanced periodically | Little drag. The gain over buy-and-hold is mostly from timing. |
| 2x | SSO (or futures) | The sensible default. Over five years SSO's max drawdown was about −47%, versus about −64% for SPXL per ETF Central data as of Nov 2026. |
| 3x | UPRO / SPXL | Drag of ~8%/yr even at 16% vol. A single −33% index day wipes out the fund. In practice circuit breakers (7%/13%/20%) make this unlikely, but a −20% limit day still costs about −60%. |

### E. Position size and costs
- Size the strategy as a sleeve, not your whole portfolio. I'd suggest 10–30% of liquid assets, depending on your tolerance for a −45% to −60% drawdown inside that sleeve.
- Costs: about 0.9% expense ratio, plus embedded financing, plus negligible commissions and spreads. The unmodelled costs are slippage at MOC and the signal-day error described above.

### F. Taxes
- **Taxable account:** every switch realizes a gain or loss. Short-term gains are taxed at ordinary rates (up to 37% federal, plus 3.8% NIIT for high earners). The wash-sale rule applies to re-entering within 30 days after a loss, and it is unclear how it treats switching between SSO and UPRO, so ask a tax professional.
- **T-bill fund income:** it is federally taxable, and the Treasury-derived portion is generally state-tax-exempt, but verify for your state.
- **IRA/401k/Roth:** the best place for this strategy because flips are not taxed. You cannot use margin there, but ETFs work.
- **Futures:** the 60/40 and mark-to-market treatment described above.

### G. Whipsaw handling (suggested improvements, not in the paper)
Flips cluster around choppy markets. Options:
1. **Buffer band:** enter when the index is 1% or more above the MA, and exit when it is 1–2% below. This cuts trades but delays the exit.
2. **Confirmation:** require two consecutive closes on the same side.
3. **Graded exposure:** full leverage when well above, 1x when within the band, T-bills when well below.
4. **Check frequency:** a month-end check (as in Faber) reduces taxes and trades. For leveraged positions it is dangerous, because you could hold 2–3x through a fast crash for weeks. A weekly or daily check with a confirmation rule is a better compromise.

### H. Robust variant (my suggestion)
1. Use 2x maximum, via SSO or futures, held as a sleeve.
2. 200-day SMA with a ±1% band and two-day confirmation, checked daily near the close.
3. Add a volatility cap: if 20-day realized volatility is above about 25% (an arbitrary threshold to tune), drop to 1x or to T-bills regardless of the MA. This is the Kelly insight applied directly.
4. Hold the defensive leg in SGOV, in an IRA if possible.
5. Backtest with a one-day signal lag, with explicit financing and expense costs, and with Black Monday 1987 as a stress case.

### I. Key risks and limitations
- **Leveraged-ETF decay:** path dependence means the ETF's multi-day return differs from L times the index's. Choppy sideways markets are the worst case.
- **Gap risk:** the filter reacts only after the fall. In a crash like February–March 2020, the exit would come after the index was already down roughly 10–15% (I haven't verified the exact day). A one-day drop of −12%, like March 16, 2020, costs about −24% at 2x and −36% at 3x.
- **V-shaped recoveries:** the filter sells low and re-enters high. The April 2025 rebound may be a recent example, but check it on your own data.
- **Same-close assumption:** if the paper's signal uses the same close it trades on, that is look-ahead bias in a literal backtest. A one-day-lag backtest will show a smaller edge, though I can't tell by how much without the data.
- **Regime dependence:** the high-rate era helped the T-bill leg in the backtest. At current yields near 4% it still helps, but in a zero-rate regime the "off" state earns nothing.

---

## Part 3 – Canonical investment papers (ranked by how canonical they are)

Citation counts are Google Scholar orders of magnitude from memory, so treat them as estimates.

1. **Harry Markowitz (1952), "Portfolio Selection," *Journal of Finance* 7(1).**
   - Field: portfolio theory.
   - Core finding: investors should evaluate portfolios by mean and variance, and diversification lowers risk for a given expected return.
   - Prestige: Nobel Prize in Economics 1990 (Markowitz, shared with Sharpe and Miller). Citations: roughly 10^4–10^5 (estimate).

2. **William Sharpe (1964), "Capital Asset Prices: A Theory of Market Equilibrium under Conditions of Risk," *Journal of Finance* 19(3).**
   - Field: asset pricing (CAPM).
   - Core finding: in equilibrium, expected excess returns are proportional to market beta.
   - Prestige: Nobel Prize 1990. Citations: roughly 10^4 (estimate).

3. **Fischer Black and Myron Scholes (1973), "The Pricing of Options and Corporate Liabilities," *Journal of Political Economy* 81(3).**
   - Field: derivatives pricing.
   - Core finding: an option can be priced by replicating it with a dynamically hedged position in the underlying and the risk-free asset.
   - Prestige: Nobel Prize 1997 (Scholes and Merton; Black had died in 1995). Citations: roughly 10^4 (estimate). It is also the basis of the modern derivatives industry.

4. **Daniel Kahneman and Amos Tversky (1979), "Prospect Theory: An Analysis of Decision under Risk," *Econometrica* 47(2).**
   - Field: behavioral finance and economics.
   - Core finding: people evaluate outcomes relative to a reference point, weigh losses more than gains (loss aversion), and distort probabilities.
   - Prestige: Nobel Prize 2002 (Kahneman). Citations: roughly 10^5 (estimate), among the most cited papers in economics.

5. **Eugene Fama and Kenneth French (1993), "Common Risk Factors in the Returns on Stocks and Bonds," *Journal of Financial Economics* 33(1).**
   - Field: factor models.
   - Core finding: size and value factors, alongside the market, explain much of the cross-section of average stock returns.
   - Prestige: Fama shared the 2013 Nobel Prize (for empirical analysis of asset prices). Citations: roughly 10^4–10^5 (estimate). The three-factor model is standard in performance attribution.

6. **Narasimhan Jegadeesh and Sheridan Titman (1993), "Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency," *Journal of Finance* 48(1).**
   - Field: momentum.
   - Core finding: stocks that did well over the past 3–12 months continue to outperform over the next 3–12 months.
   - Prestige: I can't name a specific award. The case rests on citations (roughly 10^4, estimate) and practitioner status: momentum is a standard factor in quant investing and is part of most multifactor models.

7. **John L. Kelly Jr. (1956), "A New Interpretation of Information Rate," *Bell System Technical Journal* 35(4).**
   - Field: position sizing and leverage.
   - Core finding: the bet size that maximizes long-run log-wealth growth is determined by edge and variance, and over-betting reduces growth.
   - Prestige: citations are lower, roughly 10^3 (estimate), but it is a practitioner classic. It is used for sizing by systematic traders such as Edward Thorp. It is also the theoretical basis for the volatility-and-leverage logic in Part 1.

**A closer cousin of Gayed's kind, outside the ranking:** Mebane Faber (2007), "A Quantitative Approach to Tactical Asset Allocation," *Journal of Wealth Management*. It is a practitioner paper on moving-average timing. Press coverage reports it as the most downloaded paper on SSRN, with more than 150,000 downloads as of 2015, and later reporting puts it at more than 200,000. That is evidence of popularity, not of validity, and it has no award that I can verify.

I left out some other well-known papers because I couldn't verify a specific award or a reliable citation count for them.