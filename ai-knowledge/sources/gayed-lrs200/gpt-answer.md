# **Leverage for the Long Run: Paper Analysis, Practical Implementation, and Seven Investment Classics**

**My assessment:** *Leverage for the Long Run* presents a compelling framework for managing leveraged equity exposure. Its strongest contribution is not demonstrating that leverage produces high returns, but showing how a simple market-state indicator can help investors distinguish periods when leverage is relatively attractive from periods when it is especially dangerous.

The strategy is conceptually sound and implementable. However, its historical results are not proof of a persistent market inefficiency, and its drawdowns remain large enough to make it unsuitable for many investors.

## **First, what the evidence actually shows**

I reviewed the full original 2016 paper, the publicly accessible 2020 update, and the September 2026 revision's SSRN abstract and the author's published discussion of its results. The full September 2026 PDF was inaccessible through the available source, so I will distinguish verified revised figures from the earlier paper rather than imply that I independently checked every table in the latest revision.

An important bibliographic distinction: the original 2016 research was coauthored by **Michael A. Gayed and Charlie Bilello** and won the **2016 Charles H. Dow Award**. The September 2026 SSRN revision is attributed to Gayed.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://cmtassociation.org\&sz=32)

CMT Association+2



2026 REVISION · OCTOBER 17, 1988 – AUGUST 31, 2026

2× rotation CAGR

# **14.00%**

S&P 500 CAGR

# **11.45%**

2× rotation max DD

# **−46.51%**

The more revealing comparison is against constant leverage:

| Historical metric     | S&P 500 buy-and-hold | 2× rotation | Constant 2×                |
| --------------------- | -------------------- | ----------- | -------------------------- |
| CAGR                  | 11.45%               | 14.00%      | 14.59%                     |
| Annualized volatility | 17.84%               | 23.53%      | Not independently verified |
| Maximum drawdown      | −55.25%              | −46.51%     | −88.75%                    |

Source: the September 2026 revision's abstract and Gayed's published discussion. These are historical modeled results, not expected future returns.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://papers.ssrn.com\&sz=32)

SSRN+1

Two conclusions are immediately apparent:

1. **The rotation strategy did not outperform constant 2× leverage in CAGR in the revised main sample.** It sacrificed 0.59 percentage points of annual growth while avoiding much of the extreme drawdown.
2. **A −46.51% drawdown is still severe.** Recovering from it requires an approximately 87% gain. This is not a low-risk strategy merely because it improves on constant 2× exposure.

The study therefore supports a more defensible claim than “leverage safely beats the market”:

**Changing leverage according to market conditions can improve the tradeoff between compound growth and catastrophic drawdown, but it does not eliminate leverage risk.**

# **Part 1. Understanding the paper's central idea**

## **1.1 The anomaly: market conditions change the attractiveness of leverage**

A conventional leveraged investment maintains a relatively fixed exposure, regardless of the market environment.

For example, a constant 2× S&P 500 strategy attempts to maintain approximately $200 of equity exposure for every $100 of investor capital.

This increases potential gains, but also magnifies losses and the consequences of volatility.

Gayed's strategy introduces a conditional decision:

- When the S&P 500 is in a favorable regime, increase equity exposure using leverage.
- When the S&P 500 is in an unfavorable regime, remove equity exposure and hold Treasury bills.

The paper identifies these regimes using the S&P 500's **200-trading-day simple moving average (SMA)**.

The reported empirical pattern is that equities historically experienced lower subsequent volatility, better average daily returns, and more persistent positive-return sequences when above their moving average. Below it, conditions were generally worse.

The authors hypothesize that investor underreaction contributes to persistent advances, while fear and overreaction contribute to more volatile declines.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://cmtassociation.org\&sz=32)

CMT Association+1



Three mechanisms matter:

| Mechanism                      | Above 200-day SMA           | Below 200-day SMA           |
| ------------------------------ | --------------------------- | --------------------------- |
| Conditional expected return    | Historically more favorable | Historically less favorable |
| Conditional volatility         | Generally lower             | Generally higher            |
| Drawdown and extreme-loss risk | Generally less pronounced   | Generally more pronounced   |

The opportunity is not that leverage is intrinsically mispriced. It is that a fixed-leverage strategy treats these regimes identically, even though their risk/return distributions differ.

A critical qualification: **the evidence establishes a historical statistical relationship, not necessarily a new compensated risk factor or a causal market anomaly.**

Some apparent predictability may reflect established momentum, volatility clustering, risk aversion, and the market's response to changing economic conditions.

### **What exactly is being exploited?**

I would distinguish three sources of potential benefit:

1. **Conditional equity premium:** maintaining more exposure when expected equity returns are favorable.
2. **Conditional variance:** reducing exposure when variance is particularly costly to compound wealth.
3. **Sequence and survival management:** avoiding some severe drawdowns that could permanently impair capital or cause the investor to abandon the strategy.

The third is especially important. A backtest can eventually recover from a tremendous drawdown, while a real investor may be unable or unwilling to continue.

## **1.2 Why volatility hurts leverage: variance drain**

This is the mathematical foundation of the strategy.

Suppose the S&P 500 rises 10% on one day and falls 9.09% the following day.

Two-day compounding example

Ignoring borrowing costs and management fees

| **Exposure** | **Day 1** | **Day 2** | **Total** |
| ------------ | --------- | --------- | --------- |
| 1× S&P 500   | +10%      | -9.09%    | ≈ 0%      |
| 2× daily     | +20%      | -18.18%   | −1.82%    |
| 3× daily     | +30%      | -27.27%   | −5.45%    |

Illustrative calculation, with rounded daily returns.

The index ends approximately where it started, but the leveraged investments lose money.

For 2× leverage, wealth evolves as:

\\[ W_2=100(1.20)(0.81818)\approx98.18 \\]

The mechanism is multiplicative compounding. A loss reduces the capital available to benefit from subsequent gains.

### **The continuous-time approximation**

Let:

- \\(L\\) = daily leverage multiple
- \\(\mu\\) = annualized expected arithmetic return of the underlying index
- \\(\sigma\\) = annualized volatility
- \\(r_f\\) = financing rate, for simplicity
- \\(c_L\\) = additional annual product and implementation costs

Then an approximation for expected logarithmic growth is:

\\[ \boxed{ g_L\approx L\mu-\frac{L^2\sigma^2}{2} -(L-1)r_f-c_L } \\]

The key term is:

\\[ -\frac{L^2\sigma^2}{2} \\]

It grows with the **square of leverage**.

Moving from 1× to 2× doubles gross exposure but roughly quadruples the absolute variance penalty in the log-growth approximation.

Moving from 1× to 3× increases that penalty by a factor of nine.

Relative to simply multiplying the underlying index's logarithmic growth by \\(L\\), the extra compounding penalty is approximately:

\\[ \text{Additional variance drag} \approx \frac{L(L-1)}{2}\sigma^2 \\]

This helps explain why 3× leverage is much more sensitive to volatility than 2× leverage.

### **A useful break-even condition**

Under the simplified model, 2× leverage offers greater expected logarithmic growth than 1× when:

\\[ \mu-r_f > 1.5\sigma^2+c_2 \\]

The expression shows that the decision depends jointly on expected returns, volatility, and financing costs.

Consider a purely hypothetical environment with expected index return of 10%, a 4% financing rate, and 1% additional annual cost.

Illustrative expected logarithmic growth

Model assumptions, not forecasts or paper backtest results

1× index

2× exposure

0%4%8%12%16%12% volatility20% volatility

Illustrative annualized approximations

At 12% volatility, modeled 2× log growth exceeds 1×. At 20% volatility, 2× is inferior under these assumptions.

This is the mathematical appeal of conditional leverage: the appropriate multiple should generally fall as volatility increases, all else equal.

Two distinctions are essential.

First, leveraged ETFs do not have some universal, unavoidable *time decay* that forces them toward zero. In a sufficiently strong, smooth bull market, compounding can make returns exceed the nominal leverage multiple over long periods.

Second, volatility drag is not something that suddenly appears after holding an ETF for 30 or 90 days. It emerges from the entire return path, and its effect becomes more material as leverage, volatility, and holding period increase. FINRA emphasizes that daily-reset funds target a single day's return, not a specified multiple of an index's multi-month performance.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://syndication.finra.org\&sz=32)

Syndication+1



### **An important mathematical correction about positive streaks**

The paper emphasizes positive-return streaks, which makes intuitive sense.

However, for an ideal constant-daily-leverage portfolio without time-varying fees:

\\[ W_T=W_0\prod\_{t=1}^{T}(1+Lr_t) \\]

Reordering the same set of daily returns does not change this product.

Therefore, positive streaks do not generate a special compounding advantage merely because the positive days occur consecutively.

What matters is the distribution of returns and volatility during the period when leverage is held, and how a timing rule changes exposure from day to day.

This distinction is explicitly acknowledged in Gayed's 2026 discussion.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.linkedin.com\&sz=32)

Michael A. Gayed, CFA



## **1.3 Why a moving average can serve as a regime filter**

The 200-day SMA is:

\\[ SMA\_{200,t}=\frac{1}{200}\sum\_{i=0}^{199}P\_{t-i} \\]

Here \\(P_t\\) should be the relevant S&P 500 total-return index closing level for a faithful interpretation of the historical research.

The moving average approximately represents the market's recent long-term price level.

If the market is substantially above that average, a sustained positive trend is more likely to have been established. Below it, a sustained decline or deterioration may be underway.

The usefulness comes from three empirical properties.

**Volatility clustering:** market volatility is persistent. High-volatility episodes often occur in clusters rather than independently each day. A falling market that crosses its moving average may be identifying one of these episodes.

**Momentum and delayed adjustment:** prices sometimes adjust gradually to changing expectations, allowing medium-term trends to persist.

**Downside asymmetry:** major market selloffs frequently coincide with volatility spikes, while extended bull markets tend to experience lower volatility.

The signal bundles these tendencies into a rule that requires no explicit economic forecast.

It cannot tell investors why the market is declining, but it may reduce exposure while unfavorable conditions persist.

### **Why 200 days rather than 20, 50, or 100?**

The earlier paper examined several moving-average lengths and favored 200 days partly because it produced less trading.

In the 2020 update, the reported average annual trading frequency was approximately:

| Moving-average length | Average trades per year |
| --------------------- | ----------------------- |
| 10 days               | 38                      |
| 20 days               | 26                      |
| 50 days               | 15                      |
| 100 days              | 10                      |
| 200 days              | 5                       |

These are historical backtest figures, not forecasts of future trading frequency.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.scribd.com\&sz=32)

Leverage (Finance)



The 200-day filter is therefore a compromise:

- Long enough to avoid some short-term noise.
- Short enough to recognize many sustained bear markets.
- Simple enough to implement consistently.
- Slow enough to produce relatively low turnover.

But it has a major weakness: it is lagging.

The S&P 500 can lose substantial value before crossing the moving average, and it can rise significantly before crossing back above it.

The strategy accepts this lag in exchange for avoiding some false signals.

## **1.4 The most important limitations of the evidence**

I would assign the paper **high practical interest, but only moderate confidence that its historical excess performance will persist at the reported magnitude**.

The following objections are material.

### **A. A moving average cannot prevent the first large loss**

A sudden crash may begin when prices are comfortably above the SMA.

A 2× or 3× fund can suffer heavily before the exit signal occurs.

The strategy is better equipped to manage a persistent bear market than to prevent an unexpected overnight shock.

### **B. The filter can underperform dramatically during bull markets**

The 2020 paper reported the following historical examples for an unleveraged moving-average rotation:

| Bull market           | Buy-and-hold | 200-day MA rotation |
| --------------------- | ------------ | ------------------- |
| Oct. 1990 – July 1998 | +390.3%      | +303.1%             |
| Oct. 2002 – Oct. 2007 | +120.6%      | +42.9%              |
| Mar. 2020 – Dec. 2020 | +70.2%       | +26.9%              |

These are selected episodes from an older version of the study, not the 2026 main-sample results.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.scribd.com\&sz=32)

Leverage (Finance)



The strategy can miss strong recoveries following sharp crashes, particularly when the market reverses faster than the long-term average.

### **C. Whipsaws create systematic losses**

Consider a market oscillating around the 200-day SMA:

Illustrative whipsaw sequence

Not historical data

A typical whipsaw means selling after a decline and repurchasing after a recovery. Repeated many times, this can cause substantial underperformance even without an outright bear market.

### **D. The backtest's execution assumption matters**

The September 2026 revision preserves an idealized same-day-close convention.

It assumes that a signal available before the closing-order cutoff remains unchanged at the close and that the portfolio obtains the modeled closing execution price. The revised abstract expressly states that intraday signal stability and actual fills were not independently verified.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://papers.ssrn.com\&sz=32)

SSRN



That is a meaningful limitation. A trader cannot observe the final official closing value and simultaneously guarantee execution at that already-determined closing price.

### **E. The earliest historical returns were not achievable with today's ETFs**

Leveraged S&P 500 ETFs did not exist in 1928.

The original long-history analysis therefore represents simulated leveraged index returns, not the historical returns of tradable funds.

The revised study addresses some historical reconstruction and implementation questions, but modeled history still must be distinguished from actual ETF performance.

### **F. Borrowing costs and investor taxes change the results**

The older research used simplified leverage-cost assumptions. The 2026 revision's published description includes trading costs, a 1% annual leveraged-product fee, and financing at the cash proxy plus a one-percentage-point spread.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.linkedin.com\&sz=32)

Michael A. Gayed, CFA



This is a considerable improvement, but it is not a substitute for evaluating an actual broker account after taxes.

### **My conclusion on Part 1**

The most defensible insight is that **leverage should be conditional on the prospective return and volatility environment**, not treated as a fixed commitment.

A 200-day SMA is a useful, imperfect proxy for that environment. It is not an independently validated forecast of market crashes or future alpha.

# **Part 2. Implementing the strategy as a US retail investor**

There are two distinct questions:

1. How to implement the published research as faithfully as possible.
2. How to adapt it for real execution and a more conservative risk budget.

These should not be conflated.

## **2.1 Exact underlying signal**

**Signal asset:** S&P 500 Total Return Index.

**Signal frequency:** daily.

**Indicator:** 200-day simple moving average of closing total-return index levels.

**Regime logic:**

\\[ Signal_t= \begin{cases} 1,&TR_t>SMA\_{200,t}\\\ 0,&TR_t\le SMA\_{200,t} \end{cases} \\]

Where 1 means leveraged equity exposure and 0 means Treasury bills.

The distinction between the S&P 500 price index and total-return index matters.

The price index, commonly quoted as SPX, excludes reinvested dividends. The total-return index includes dividends. Over long periods they generate different moving-average levels and can occasionally produce different crossing dates.

The original research explicitly describes using daily closing levels of the total-return series.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://cmtassociation.org\&sz=32)

CMT Association



For practical replication:

- Prefer a licensed S&P 500 Total Return Index series with historical daily closes.
- Do not casually substitute UPRO's or SSO's own 200-day SMA.
- If using dividend-adjusted SPY prices as a proxy, recognize that it is an implementation approximation, not guaranteed to reproduce the paper's exact signals.
- Use consistent data adjustments throughout the backtest and live operation.

## **2.2 The published rule versus executable trading**

| Component     | Published framework                | Practical retail execution        |
| ------------- | ---------------------------------- | --------------------------------- |
| Index         | S&P 500 total return               | Same, or documented SPY proxy     |
| Indicator     | 200-session SMA                    | Same                              |
| Observation   | Closing signal                     | Confirm after official close      |
| Execution     | Modeled same-day close             | Next trading session              |
| Risk-on       | Daily-reset leveraged S&P exposure | SSO or UPRO                       |
| Risk-off      | Treasury-bill return               | SGOV, BIL, or T-bills             |
| Review        | Daily                              | Daily                             |
| Signal change | Switch exposure                    | Execute after signal confirmation |

The right-hand column is an operational adaptation, not an identical reproduction.

My preference is to evaluate the signal after the US equity market closes at 4:00 p.m. Eastern Time and execute the required changes during the following regular session.

For a simple rule, target execution after 9:35 a.m. Eastern Time, rather than during the opening auction, with appropriate limit-order controls.

This avoids look-ahead bias, although it introduces overnight exposure and potential opening-price slippage.

## **2.3 Selecting the leveraged instrument**

[Buy SSO ETF – SSO ETF Quote Today & Investment Insights - Public.com](https://images.openai.com/static-rsc-4/L7rJXJF-oL5Dlc6cAz1xu0AaWCw_jFKb4wa0ffxxdFgGrfuKUc1WRS9kxdTPo7DOVtbJ46-WsK5X95HhHxfafkW3xsi5AMVjsc7Y67bK7qoPYz9hVerUOLDcJS16YTd6WZGsXn9OXaLvICNGsUZYtnqzZosARh11i7jw0Tb9ctw?purpose=inline)

**ProShares Ultra S&P500 (SSO) — 2× daily exposure**

My preferred instrument for a straightforward leveraged implementation. Its target is twice the S&P 500's *daily* performance before fees and expenses, not twice its return over any arbitrary holding period.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.proshares.com\&sz=32)

ProShares



[(UPRO) ProShares UltraPro S&P 500 ETF performance metrics – Composer](https://images.openai.com/static-rsc-4/rA36mCPVaR9nuLSF5F6_XLD1yg1XBYYFzK9TG1ICQOtKjOD48CnJiHJiTK302CQW5d__Ryw2vziRj6KvJ69Z_vfoQeBfpm80zU2n3YuXE2M6hv5vLj5KCtEYpZNUqFpkTMraMarC3vMbY8-T9i99Lo4_A1nM7kx5K0GhDjUEebE?purpose=inline)

**ProShares UltraPro S&P500 (UPRO) — 3× daily exposure**

Implements the higher-risk version of the strategy. Its daily leverage target makes adverse compounding and gap risk substantially more consequential.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.proshares.com\&sz=32)

ProShares



[(SPXL) Direxion Daily S&P 500  Bull 3x Shares ETF performance metrics – Composer](https://images.openai.com/static-rsc-4/vArsArxVMiNI7C1P5pb-uyCs3pKRgndMXNkogLT83pdMqKdSHW6zWOrM0BoAB1RSJ6HuI1iI5LALIVO3uPQWBTExFFUrjGgB7pNA36FmzBT55J7YkyJ9-HZ5rMIfS_5Bibtm_F9zYbnYkHPNnX1YL38nQuVwMyaM9XgKqRwzr3w?purpose=inline)

**Direxion Daily S&P 500 Bull 3X Shares (SPXL) — 3× daily exposure**

An alternative to UPRO. Compare current bid-ask spreads, fund expenses, liquidity, premium/discount behavior, and tracking before selecting one.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.direxion.com\&sz=32)

Direxion



All three can be held through a standard brokerage account, subject to account-level trading permissions and restrictions.

The advantage is convenience: the fund handles daily rebalancing internally.

The disadvantages include derivatives costs, financing costs, fund expenses, tracking differences, and market-price risk.

**Do not assume that these costs equal only the advertised management fee.** Derivatives financing can be reflected in the fund's realized returns even where it is not separately quoted as a simple annual expense ratio.

### **Other methods**

| Instrument            | Benefits                                                                        | Important drawbacks                                        | Suitability                                       |
| --------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------- |
| SSO / UPRO / SPXL     | Simple, defined daily leverage target, no separate margin loan for the investor | Fees, derivatives financing, daily reset                   | Best operational simplicity                       |
| SPY plus margin       | Flexible exposure, direct index ETF ownership                                   | Financing rates, margin calls, forced liquidation          | Usually less attractive for small retail accounts |
| ES futures            | Capital-efficient, highly liquid                                                | Large contract notional, variation margin, roll complexity | Experienced futures traders                       |
| MES futures           | Smaller S&P 500 futures contract                                                | Still substantial notional and margin exposure             | Experienced traders with sufficient capital       |
| Unleveraged SPY / VOO | Simple, no leverage-related financing                                           | Lower exposure                                             | Conservative alternative                          |

The CME Micro E-mini S&P 500 futures contract has a multiplier of $5 per S&P 500 index point. Its notional exposure can therefore be large relative to a small portfolio, even though initial margin is much smaller.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.cmegroup.com\&sz=32)

CME Group



A small retail investor should not confuse a low futures margin requirement with a low-risk position.

In addition, a futures position does not directly replicate a daily-reset leveraged ETF unless exposure is actively adjusted. Futures pricing, collateral income, contract rolls, and financing also need to be modeled.

## **2.4 Selecting the defensive asset**

[A horse to bet on | Morning Brew](https://images.openai.com/static-rsc-4/-Ydz1GdNi6nyS38iNaRa3XaCs82r-goovkgiSc0ur5QS_Wq_CAHM339DxSo3uhbyqUaapO13gyE9Ex5ZZBolRefVmU5MsL6uWl-HpVGUBJkgxYVoG149BpQ4AGTUa8lzAmmFfOJh7pmsWbgYurshff4F0oYsnGGX14hzr8Af24A?purpose=inline)

**iShares 0-3 Month Treasury Bond ETF (SGOV)**

Holds very short-term Treasury exposure. My preferred practical defensive proxy, especially when simple ETF-to-ETF switching matters.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.ishares.com\&sz=32)

SGOV



[BIL: SPDR® Bloomberg 1-3 Month T-Bill ETF | State Street Funds](https://images.openai.com/static-rsc-4/_iqLvmouyM-nTY-JymrtaqVSwr1BrelmvjSurMhs-Jgc0a0v8q-MhIadK8FBkS1WY0dVun8mR1zjy6YJczXv3lNir-Ew7YPjHdu07j3iZVLFVPjR_RkS-bgNDtCHY4tBFKey2YXYSzUlzzO-aUD-E6nf_xO08FelbQzAnMLf62U?purpose=inline)

**SPDR Bloomberg 1-3 Month T-Bill ETF (BIL)**

Another close proxy, tracking Treasury bills with remaining maturities of roughly one to three months.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.ssga.com\&sz=32)

SSGA



[(SHY) iShares 1-3 Year Treasury Bond ETF ETF performance metrics – Composer](https://images.openai.com/static-rsc-4/m9kWeBu4BrYVIT_vAZF_1k2WwprtECnVMi2ivk9eUFq0vcbwOskqTJoADRt3AbDfZ9Di28lQ7CLid9LtVDxKgizXft7L1MU0qmvU7ADud76EPOuKRWDLFhZPCsNc-TltVIbN61G97fctp-YNa-bFpIse-guFfFAG86BzwB-Sbdw?purpose=inline)

**iShares 1-3 Year Treasury Bond ETF (SHY)**

Less faithful to the paper. Its longer maturity profile produces meaningfully greater interest-rate sensitivity than a Treasury-bill ETF.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.ishares.com\&sz=32)

SHY



Directly held Treasury bills are also reasonable, but ETFs are easier to rotate in and out of on short notice.

Idle brokerage cash is not always equivalent to Treasury bills because the interest paid on cash may be materially lower, or zero.

For the closest implementation, I would use **SGOV or BIL**, rather than SHY.

## **2.5 Which leverage multiple should be used?**

The key decision is not the multiple that produced the highest historical ending wealth. It is the multiple whose losses the investor could realistically survive.

| Multiple | Characteristics                                                    | Assessment                                       |
| -------- | ------------------------------------------------------------------ | ------------------------------------------------ |
| 1.00×    | No amplified equity exposure; still benefits from the trend filter | Best for validation and conservative investors   |
| 1.25×    | Moderate leverage, lower variance drag and financing burden        | Attractive cautious extension                    |
| 1.50×    | Intermediate exposure with more return potential and risk          | Reasonable to test                               |
| 2.00×    | Closest simple ETF implementation of the featured strategy         | Suitable only with meaningful drawdown tolerance |
| 3.00×    | Maximum amplification among the studied choices                    | Not my default recommendation                    |

A simple method for approximating fractional leverage is to mix SSO with Treasury bills.

For example, during the risk-on regime:

| Target equity exposure | SSO allocation | SGOV allocation |
| ---------------------- | -------------- | --------------- |
| 1.00×                  | 50%            | 50%             |
| 1.25×                  | 62.5%          | 37.5%           |
| 1.50×                  | 75%            | 25%             |
| 2.00×                  | 100%           | 0%              |

These are **approximate instantaneous exposure targets**, not guaranteed constant leverage over multi-day periods.

As SSO and SGOV prices change, portfolio weights drift. Maintaining the target exactly would require rebalancing, generating additional trading and possibly taxable events.

Also, 50% SSO plus 50% SGOV is not the same return process as holding 100% unleveraged SPY because the SSO portion retains its own internal daily reset, expenses, and financing.

### **A check using actual ETFs**

Gayed's 2026 published discussion reports a separate hypothetical SSO/BIL rotation backtest over May 31, 2007 – August 31, 2026:

| Metric           | SSO/BIL rotation | SSO buy-and-hold |
| ---------------- | ---------------- | ---------------- |
| CAGR             | 13.72%           | 14.42%           |
| Maximum drawdown | −38.23%          | −84.67%          |

This comparison uses ETF histories rather than simulating those specific ETFs before their inception. It remains a hypothetical rotation backtest rather than an audited live portfolio.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.linkedin.com\&sz=32)

Michael A. Gayed, CFA



Again, the benefit is primarily controlling the depth of losses versus constant leverage, not achieving the maximum possible CAGR.

## **2.6 Minimal implementable strategy**

This is the simplest practical version I would test first.

**Strategy A — Basic 200-day rotation**

Paper-inspired

Paper signal with next-session execution, rather than the paper's modeled same-day close.

1. Use the daily S&P 500 total-return closing level and its 200-session SMA.
2. After each trading day's official close, calculate the signal.
3. If the index closes **above** the SMA, the target allocation is 100% SSO.
4. If the index closes **at or below** the SMA, the target allocation is 100% SGOV.
5. When the target regime differs from the current regime, rebalance during the next regular trading session, targeting execution after 9:35 a.m. ET.
6. Use marketable limit orders with explicit price protections. Check fills before submitting any replacement order.
7. Do not change allocation based on intraday SMA crossings.
8. Reinvest distributions and include them in performance calculations.

### **Minimal pseudocode**

```
# Paper-inspired signal; executable timing adaptation.sma200 = tr_close.rolling(200).mean()# Signal determined only after day t closes.risk_on = tr_close > sma200# Target at the following session's execution time.if risk_on[t]:    target = {"SSO": 1.00, "SGOV": 0.00}else:    target = {"SSO": 0.00, "SGOV": 1.00}# Trade only when the target changes.# Execute no earlier than the next session.# Account for spreads, commissions, and settlement.
```

That is sufficient to create a reproducible strategy specification.

There is no need to add RSI, MACD, or a discretionary forecast. Adding indicators without testing them risks creating an overfitted strategy.

### **Practical example**

Suppose the index closes Monday below its 200-day SMA.

You confirm the signal after Monday's closing index values have been published.

On Tuesday during regular trading hours, you sell SSO and acquire SGOV, subject to order fills, available funds, and settlement requirements.

If the index closes above the SMA on Wednesday, the strategy signals a new allocation to SSO for Thursday.

This may produce poor performance in a choppy market, but it follows the rules rather than requiring discretionary interpretation.

## **2.7 A more robust variant I would actually prefer testing**

The published strategy is intentionally simple. For real capital, I would investigate a slightly less sensitive strategy with lower leverage.

**Strategy B — Buffered, lower-leverage rotation**

Suggested modification

These parameters are proposed controls, not validated improvements from Gayed's paper.

1. Use the same S&P 500 total-return 200-session SMA.
2. Enter risk-on only after **two consecutive closes above 101% of the SMA**.
3. Enter risk-off only after **two consecutive closes below 99% of the SMA**.
4. Between those bands, maintain the existing regime rather than trading.
5. During risk-on, target 75% SSO and 25% SGOV, approximately 1.5× instantaneous equity exposure.
6. During risk-off, hold 100% SGOV.
7. Check signals daily; execute changes in the next regular session.
8. While risk-on, review allocation monthly and rebalance only if weights drift more than 5 percentage points from target.

The resulting signal is a hysteresis band.

Above 101% of SMA for 2 closes

Risk-on

75% SSO / 25% SGOV

Between the thresholds

Hold state

No signal-driven trade

Below 99% of SMA for 2 closes

Risk-off

100% SGOV

The appeal is fewer reactions to small crossings and a smaller loss during unexpected risk-on declines.

But there is a tradeoff. Delaying an exit can increase losses in a rapid crash, and delaying re-entry can cause the strategy to miss a recovery.

**I would not claim that the buffered version is superior without testing it.** It is potentially easier to execute and less sensitive to noise, but its net performance needs independent validation.

The initial regime should be initialized from historical observations. If implementing today, use the prior signals to establish state rather than arbitrarily declaring the current regime risk-on or risk-off.

## **2.8 Transaction costs, taxes, and operational details**

### **Trading costs**

For each historical simulation, include:

\\[ \text{Net return} = \text{Gross strategy return} -\text{fund costs} -\text{trading friction} \\]

Trading friction includes commissions, bid-ask spreads, slippage, and any relevant market impact.

Use actual ETF total returns when available. Those already incorporate fund expenses and most internal financing effects; do not deduct these again.

For a synthetic leveraged index, however, financing and management costs must be modeled explicitly.

It is especially important to model changes in financing rates. A leverage strategy that performed well when short-term rates were near zero can behave differently when those rates are substantially higher.

### **Tax considerations**

In a US taxable brokerage account, frequent rotation can realize gains and losses.

- Holding an ETF for one year or less generally produces short-term capital gains or losses.
- Re-entering substantially identical securities within the applicable 30-day wash-sale window can defer recognition of a loss.
- Treasury-bill interest is subject to federal income tax but generally exempt from state and local income taxes. Treasury ETF distributions may qualify for similar treatment in part, depending on the fund's reported income composition and state rules.
- Tax-advantaged accounts can reduce the impact of recurring taxable realizations, subject to account restrictions.
- Certain qualifying futures are generally subject to Section 1256 mark-to-market and 60/40 tax treatment, rather than ordinary stock ETF taxation. Applicability depends on the contract and taxpayer.

The IRS documents the relevant wash-sale, Treasury interest, and Section 1256 rules.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.irs.gov\&sz=32)

Internal Revenue Service+2



Taxes are a major reason that a strategy's pre-tax CAGR may not translate into higher investor wealth.

### **Brokerage settlement**

Since May 28, 2024, US equities and ETFs generally settle on T+1.

In a cash account, proceeds from selling one ETF may be usable for another purchase before settlement, subject to broker rules. However, selling that replacement position before the original funds settle can cause a free-riding violation.

Interactive Brokers documents this restriction, so it needs to be considered when designing rapid ETF rotations.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.interactivebrokers.com\&sz=32)

Interactive Brokers FAQ+1



An implementation should track settled cash, available buying power, and potential settlement violations. It should not assume unlimited instant reuse of cash.

### **Order execution**

Use limit or marketable-limit orders in ordinary liquid trading conditions, with protection against unusually wide spreads.

Avoid blindly routing orders at the open or during a volatility halt.

If only one side of the rotation fills, the strategy needs a defined procedure for correcting the remaining allocation.

Do not use a market order with no price protection merely because a signal says to exit.

## **2.9 The risks that can still cause the strategy to fail**

| Risk                      | What can go wrong                                               | Mitigation                                                        |
| ------------------------- | --------------------------------------------------------------- | ----------------------------------------------------------------- |
| Overnight gap             | A sharp decline occurs before the exit is tradable              | Keep leverage moderate; accept residual gap risk                  |
| Whipsaws                  | Repeated entries and exits cause losses                         | Consider a buffer or confirmation rule, then test it              |
| Leveraged-ETF compounding | Volatility reduces multi-day returns                            | Avoid excessive leverage                                          |
| Financing costs           | High interest rates erode the advantage of leverage             | Model actual funding and realized ETF performance                 |
| Slow recovery signal      | The strategy misses a strong rebound                            | Accept that the SMA is a defensive filter, not a bottom predictor |
| Regime misclassification  | A stable-looking market enters a sudden high-volatility episode | Limit exposure independently of the signal                        |
| Tax drag                  | Short-term realizations reduce after-tax growth                 | Compare after-tax results                                         |
| Data/execution mismatch   | Backtest returns rely on unobtainable fills                     | Next-session execution and actual ETF histories                   |
| Structural change         | Historical trend and volatility relationships weaken            | Out-of-sample testing and periodic review                         |

A particularly important observation is that the strategy uses the same broad equity market both to generate the signal and to determine the leveraged exposure.

Consequently, it provides limited diversification while risk-on. It may reduce equity exposure in a bear market, but it does not hedge the leveraged position against all shocks.

## **2.10 What I would require before allocating meaningful capital**

I would compare four implementations over identical dates:

- **A:** S&P 500 buy-and-hold.
- **B:** Constant 2× exposure.
- **C:** Paper-inspired 200-day SSO/SGOV rotation using next-session execution.
- **D:** Buffered 1.5× rotation using the same execution convention.

The evaluation should include CAGR, volatility, Sharpe and Sortino ratios, maximum drawdown, time to recovery, turnover, exposure by regime, worst rolling one- and three-year performance, and after-tax results.

More importantly, isolate performance by market episode: the 2008 financial crisis, 2018 volatility shock, 2020 pandemic crash and rebound, 2022 inflation/rate shock, and subsequent years through the latest available data.

The rule should also survive realistic transaction costs and small changes in its parameters. If it works at 200 days but fails at 190 and 210 days, or works only with same-day-close execution, I would have low confidence in its robustness.

An out-of-sample and walk-forward approach matters more than finding the single highest historical Sharpe ratio.

### **Recommendation for implementation**

For a retail investor with a multi-month investment horizon, I prefer **testing the 1.25×–1.5× buffered version first**, with a maximum portfolio allocation defined in advance and no margin borrowing.

I would not automatically choose 100% SSO simply because the paper's featured model uses 2× exposure. A strategy with approximately 1.5× exposure may be easier to follow through a prolonged decline, even if its expected return is lower.

This is particularly relevant to your previously stated preference for managing drawdowns and avoiding highly speculative short-term trades.

# **Part 3. Seven genuinely canonical investment papers**

The following is deliberately **not** a list of papers related to Gayed.

It spans portfolio theory, asset pricing, behavioral finance, factors, momentum, position sizing, and institutional portfolio construction.

I ranked the works approximately by foundational influence across finance, with some judgment involved because prominence across unrelated fields cannot be measured precisely.

For prestige verification, I use documented awards or verifiable use in major financial models and practitioner workflows. I do not report unverified Google Scholar citation estimates.

## **1. Harry Markowitz (1952)**

**Paper:** [Portfolio Selection](https://doi.org/10.1111/j.1540-6261.1952.tb01525.x?utm_source=chatgpt.com)

The Journal of Finance · Portfolio theory and diversification

**Core finding:** Portfolio risk depends not only on the risks of individual assets but also on their covariances. Investors can construct efficient portfolios by balancing expected return against total portfolio risk.

**Why it is canonical:** This is the foundation of modern portfolio theory, mean-variance optimization, and the efficient frontier.

**Verifiable prestige:** Markowitz received the **1990 Nobel Memorial Prize in Economic Sciences** for his pioneering work in portfolio selection. The American Finance Association specifically identifies his 1952 article in its discussion of Nobel-recognized finance research.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://afajof.org\&sz=32)

The American Finance Association+1



**Why read it:** It teaches why portfolio-level risk can be more important than evaluating investments independently.

**Critical limitation:** Expected returns and covariances are difficult to estimate; optimizer outputs can be extremely sensitive to estimation errors.

## **2. Daniel Kahneman and Amos Tversky (1979)**

**Paper:** [Prospect Theory: An Analysis of Decision under Risk](https://ideas.repec.org/a/ecm/emetrp/v47y1979i2p263-91.html?utm_source=chatgpt.com)

Econometrica · Behavioral economics and decision-making

**Core finding:** People evaluate gains and losses relative to reference points and exhibit loss aversion and nonlinear probability weighting, violating important predictions of classical expected-utility theory.

**Why it is canonical:** Prospect theory is a foundational framework for behavioral finance and behavioral economics.

**Verifiable prestige:** Kahneman received the **2002 Nobel Memorial Prize in Economic Sciences**. The Nobel committee's scientific background explicitly identifies the 1979 prospect-theory paper as a seminal contribution. Tversky, who died in 1996, did not receive the prize.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.nobelprize.org\&sz=32)

Nobel Prize+1



**Why read it:** It helps explain why investors realize gains too early, hold losses too long, and interpret equivalent outcomes differently depending on their reference point.

**Critical limitation:** Prospect theory describes decision biases; it is not automatically a profitable trading signal.

## **3. William F. Sharpe (1964)**

**Paper:** [Capital Asset Prices: A Theory of Market Equilibrium under Conditions of Risk](https://doi.org/10.1111/j.1540-6261.1964.tb02865.x?utm_source=chatgpt.com)

The Journal of Finance · Asset pricing and CAPM

**Core finding:** In the CAPM framework, expected excess return is proportional to an asset's exposure to systematic market risk, measured by beta.

\\[ E[R_i]-R_f =\beta_i(E[R_m]-R_f) \\]

**Why it is canonical:** CAPM remains a reference model for cost-of-equity estimation, corporate finance, portfolio evaluation, and performance attribution.

**Verifiable prestige:** Sharpe received the **1990 Nobel Memorial Prize in Economic Sciences**. His Nobel lecture directly discusses CAPM and his 1964 contribution.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.nobelprize.org\&sz=32)

Prize Lecture+1



**Why read it:** It distinguishes market risk from diversifiable asset-specific risk and explains the theoretical role of beta.

**Critical limitation:** Empirical stock returns frequently deviate from simple beta-based predictions. CAPM is a benchmark, not a complete description of asset prices.

## **4. Eugene F. Fama and Kenneth R. French (1993)**

**Paper:** [Common Risk Factors in the Returns on Stocks and Bonds](https://doi.org/10.1016/0304-405X\(93\)90023-5?utm_source=chatgpt.com)

Journal of Financial Economics · Factor investing and asset pricing

**Core finding:** Common variation in stock returns can be described using market, size, and value-related factors, while bond returns also contain common term-structure and default-related components.

The familiar equity three-factor model is:

\\[ R_i-R_f= \alpha_i+\beta_mMKT+\beta_sSMB+\beta_hHML+\varepsilon_i \\]

**Why it is canonical:** The Fama–French three-factor model became one of the central frameworks for analyzing investment performance and separating systematic factor exposure from unexplained residual returns.

**Verifiable prestige:** This paper is a documented practitioner and academic classic. Kenneth French maintains a widely used research data library of factor returns, while subsequent research confirms that the 1993 model is extensively used in portfolio evaluation, academic asset pricing, and financial practice.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://doi.org\&sz=32)

DOI+2



**Why read it:** It shows how apparent manager skill can sometimes be explained by systematic exposure to size or value characteristics.

**Critical limitation:** Factor definitions can change, premiums are unstable, and historical statistical explanations are not equivalent to guaranteed future returns.

## **5. John L. Kelly Jr. (1956)**

**Paper:** [A New Interpretation of Information Rate](https://doi.org/10.1002/j.1538-7305.1956.tb03809.x?utm_source=chatgpt.com)

Bell System Technical Journal · Information theory, betting, and position sizing

**Core finding:** Under the relevant assumptions, maximizing expected logarithmic wealth provides an optimal long-run compound-growth criterion.

For a simple binary bet, the well-known Kelly fraction is:

\\[ f^\*=\frac{bp-q}{b} \\]

where \\(b\\) is net odds per dollar risked, \\(p\\) is winning probability, and \\(q=1-p\\).

**Why it is canonical:** This paper gave rise to the Kelly criterion, subsequently adopted and developed in gambling mathematics, investment sizing, and capital-growth research.

**Verifiable prestige:** It is a clear practitioner classic. Edward O. Thorp explicitly traces his use of Kelly sizing to the 1956 work, and the mathematical framework is extensively developed in *The Kelly Capital Growth Investment Criterion*, covering both gambling and investment applications.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://onlinelibrary.wiley.com\&sz=32)

Wiley Online Library+2



**Why read it:** It directly addresses how much capital should be committed when an investment has a positive estimated edge.

**Critical limitation:** Full Kelly sizing can generate severe drawdowns, and estimation errors can make the theoretical optimum dangerously aggressive. Fractional Kelly is often more practical.

## **6. Narasimhan Jegadeesh and Sheridan Titman (1993)**

**Paper:** [Returns to Buying Winners and Selling Losers: Implications for Stock Market Efficiency](https://doi.org/10.1111/j.1540-6261.1993.tb04702.x?utm_source=chatgpt.com)

The Journal of Finance · Momentum investing

**Core finding:** Portfolios that buy stocks with strong past returns and sell stocks with weak past returns generated significant subsequent returns over intermediate holding horizons in the historical sample.

**Why it is canonical:** This is a foundational empirical study of cross-sectional stock momentum. The finding contributed to the development of momentum factors and systematic momentum investment strategies.

**Verifiable prestige:** Its practitioner-classic status is evident in the widespread use of winner-minus-loser momentum factor portfolios and subsequent momentum research. The original article and its main empirical finding are documented by the American Finance Association.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://afajof.org\&sz=32)

The American Finance Association+2



**Why read it:** It provides a research foundation for momentum-based stock selection and performance attribution.

**Critical limitation:** Momentum strategies can experience sharp reversals, substantial turnover, and crowded-position losses. The paper does not establish that buying any stock after a strong recent rise will be profitable.

## **7. Fischer Black and Robert Litterman (1992)**

**Paper:** [Global Portfolio Optimization](https://rpc.cfainstitute.org/research/financial-analysts-journal/1992/faj-v48-n5-28?utm_source=chatgpt.com)

Financial Analysts Journal · Institutional asset allocation

**Core finding:** Combining market-implied equilibrium expected returns with investor-specific views can generate more stable and intuitive portfolio allocations than unrestricted mean-variance optimization.

**Why it is canonical:** The Black–Litterman model is one of the best-known practical asset-allocation frameworks in institutional investing.

**Verifiable prestige:** Goldman Sachs identifies the Black–Litterman model as a major development in its institutional investment history, describing its adoption for international equity, fixed-income, and currency allocation. The original 1992 article is published in the CFA Institute's *Financial Analysts Journal*.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.goldmansachs.com\&sz=32)

Goldman Sachs+1



**Why read it:** It offers a practical framework for turning uncertain market views into portfolio weights without allowing small estimation differences to dominate allocations.

**Critical limitation:** Results depend on assumptions about market equilibrium, view confidence, and covariance estimates. The model organizes uncertain forecasts; it does not make them accurate.

## **Suggested reading sequence**

The ranking above is by canonical importance, but reading them in publication order is not necessarily optimal.

For someone primarily interested in turning investment research into executable portfolio rules, I would read:

**A practical reading progression**

1. **Markowitz (1952):** portfolio risk and diversification.
2. **Sharpe (1964):** market exposure and systematic risk.
3. **Kelly (1956):** sizing positions and managing long-run compound growth.
4. **Fama–French (1993):** identifying systematic sources of returns.
5. **Jegadeesh–Titman (1993):** empirical momentum and market persistence.
6. **Black–Litterman (1992):** combining forecasts with robust allocation.
7. **Kahneman–Tversky (1979):** understanding behavioral mistakes that interfere with rational execution.

These seven works are not competing versions of one trading system. They address different levels of investment decision-making, from understanding individual decisions to building and evaluating portfolios.

# **Final synthesis: What should an investor actually take away?**

The broad insight from *Leverage for the Long Run* is more valuable than the specific choice of a 200-day SMA.

It suggests that **the amount of market risk an investor takes should vary with the investment environment**, rather than being determined only by a fixed preference for leverage.

But four distinctions matter:

1\. **A profitable historical backtest is not proof of a durable anomaly.** The 200-day rule may be partly capturing known properties of trends and volatility. The evidence should be tested out of sample with executable fills.

2\. **Better than constant leverage does not mean low-risk.** The revised 2× strategy still experienced a maximum historical drawdown of 46.51%, despite having materially less severe losses than constant 2×.

3\. **The most important benefit is risk management, not maximum CAGR.** This is particularly clear in the revised comparison where constant 2× earned a slightly higher CAGR but suffered a much greater drawdown.

4\. **Position sizing remains a separate decision from signal design.** Even if the 200-day filter is useful, it does not justify automatically investing an entire portfolio at 2× or 3× leverage.

My preferred research implementation would be a clean 200-day SSO/SGOV rotation with next-session execution, tested against both passive SPY and constant SSO. For actual risk budgeting, I would investigate the 1.25×–1.5× buffered variant and demand evidence that the additional complexity improves realizable, after-cost outcomes.

The broader lesson from the canonical papers is complementary: Markowitz tells us how to combine risks, Sharpe and Fama–French how to understand systematic exposures, Kelly how to size risk, and behavioral finance why following a well-designed process remains difficult.

**A robust investment strategy needs all three: a defensible source of expected return, a realistic implementation, and a level of risk that allows the investor to survive the path.**