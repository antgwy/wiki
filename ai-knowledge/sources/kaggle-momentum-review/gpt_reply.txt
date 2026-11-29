Quant strategy review: 12–1 momentum + volatility filter + market timing
Executive verdict
Promising research idea, not yet investment-ready
The proposal combines three legitimate quantitative concepts:
1. Cross-sectional momentum: buying stocks that have outperformed other stocks over an intermediate period.
2. Volatility management: reducing exposure to stocks or portfolios with higher realized risk.
3. Trend-based market exposure: reducing equity exposure when the broad market enters a downtrend.
None of these ideas is inherently defective. Intermediate-term momentum has substantial academic support, and there is evidence that volatility management and market-trend filters can improve risk-adjusted outcomes in certain historical samples. However, that does not establish that this particular combination works.

My assessment is that the proposal has a reasonable research hypothesis but several serious design defects. The most important are:
- The momentum formula is potentially implemented incorrectly.
- The composite score combines measurements with different horizons and an arbitrary coefficient.
- A 20-stock, monthly rebalanced strategy may have considerably more trading and concentration risk than the proposal acknowledges.
- Its backtest could be materially inflated by survivorship bias.
- Its market filter may reduce risk during some declines but also miss powerful rebounds.
- The claimed 15–20% maximum drawdown is unsupported.
- The proposal does not adequately address taxes, execution costs, or statistical overfitting.
My recommendation: Do not implement the original composite score. Start with a relatively simple 12–1 momentum portfolio, use volatility for position sizing rather than subtracting it directly from momentum, add one conservative market-regime filter, and evaluate it against SPY using a survivorship-bias-aware historical universe.

One important distinction: the goal should not be to discover the strategy with the highest historical backtest return. It should be to identify a relatively simple strategy whose performance survives out-of-sample testing, conservative transaction costs, different market regimes, and modest changes in parameters.

1. Critical review of the original proposal
1.1 The momentum formula is inconsistent with 12–1 momentum
This is the first thing to correct, because an incorrectly implemented signal invalidates the entire backtest.

The conventional 12–1 momentum signal measures performance over the previous 12 months while excluding the most recent month.

At monthly observation \\(t\\):
\\[
M_{i,t}=\frac{P_{i,t-1}}{P_{i,t-13}}-1
\\]

Where:
- \\(P_{i,t-1}\\): adjusted closing price at the previous month-end.
- \\(P_{i,t-13}\\): adjusted closing price 13 months before the current observation.
- \\(M_{i,t}\\): the stock's approximately 11-month cumulative return.
For example, when forming a portfolio at the end of October, the signal uses approximately September's closing price relative to the previous September's closing price. October's return is excluded.

The alternative formula:
\\[
M_{i,t}=\frac{P_{i,t}}{P_{i,t-21}}-1
\\]

measures approximately one month of returns, not 12–1 momentum.

There are two practical implementation approaches:
Implementation	Signal	Assessment
Monthly	\\(P_{t-1}/P_{t-13}-1\\)	Preferred
Daily approximation	\\(P_{t-21}/P_{t-252}-1\\)	Acceptable if consistently indexed

The daily version uses approximately 12 months of daily observations, excluding the most recent 21 trading days. The exact observation count needs careful handling around holidays and trading calendars.

Use dividend- and split-adjusted prices. Do not inadvertently use an unadjusted price series for momentum and a dividend-adjusted series for volatility.

The underlying momentum concept is well established: stocks with strong returns over intermediate horizons, typically three to twelve months, have historically tended to outperform stocks with weak returns over subsequent months. This is not a guarantee of future profitability. 

Annual Reviews

1.2 The 20-day volatility measurement is poorly matched to the momentum horizon
The proposed formula is:
\\[
Score_i=M_i-0.5\sigma_{20,i}
\\]

The problem is not that momentum and volatility cannot be combined. It is that the proposal combines:
- Approximately 11 months of cumulative return.
- Approximately one month of realized volatility.
These capture different economic characteristics.

A stock may have excellent 11-month momentum but experience a temporary 20-day volatility spike because of earnings, a product announcement, or an industry-wide selloff. The composite score may suddenly penalize that stock even though its intermediate-term trend remains intact.

The 20-day standard deviation is also relatively noisy. A few unusual daily returns can materially change its estimate.

Annualizing it does not fix this issue:
\\[
\sigma_{\text{annualized}}
=
\sigma_{\text{daily}}\sqrt{252}
\\]

Annualization changes the units, not the estimation uncertainty.

My preferred correction: use volatility for position sizing, rather than directly subtracting it from momentum.

For example:
\\[
w_i^{raw}=\frac{1}{\sigma_{63,i}}
\\]

where \\(\sigma_{63,i}\\) is annualized realized volatility estimated over the previous 63 trading days.

Then normalize the position weights:
\\[
w_i=
\frac{w_i^{raw}}
{\sum_{j=1}^{N}w_j^{raw}}
\\]

This allocates less capital to higher-volatility stocks without arbitrarily changing the momentum ranking.

For the first implementation, I would use 63-day volatility rather than 20-day volatility. A 126-day estimate is also worth testing as a robustness check.
1.3 The 0.5 coefficient has no defensible interpretation
The proposal suggests:
\\[
Score_i=M_i-0.5\sigma_i
\\]

and recommends testing coefficients between 0.3 and 0.7.

Why 0.5?

There is no economic justification, statistical derivation, or demonstrated out-of-sample evidence for this coefficient.

Changing it to 0.3 or 0.7 does not automatically make it valid.

There is also an important scaling problem. Suppose the momentum signal is expressed as a decimal cumulative return and volatility as an annualized decimal standard deviation. Although the units are both dimensionless, their horizons, distributions, and cross-sectional dispersions differ. A coefficient of 0.5 has no universal meaning.

A more defensible composite, if one is eventually tested, is:
\\[
Score_i=z(M_i)-\lambda z(\sigma_{63,i})
\\]

where:
- \\(z(M_i)\\): cross-sectional standardized momentum.
- \\(z(\sigma_{63,i})\\): cross-sectional standardized volatility.
- \\(\lambda\\): a predetermined parameter.
For a research experiment, test only a small grid, such as:
\\[
\lambda\in\{0,0.25,0.5,0.75\}
\\]

Standardize within the eligible universe at each formation date, not across the entire historical dataset. Otherwise, information from future observations can leak into the signal.

However, I would not make this composite part of the beginner version. A separate momentum ranking and volatility-based weighting scheme is easier to understand and less prone to parameter overfitting.
1.4 Today's S&P 500 constituents cannot be used for historical backtesting
Critical backtest defect
This is potentially the most damaging problem in the entire proposal.

Suppose we download today's S&P 500 constituents and backtest them from 2005.

The historical universe will exclude companies that subsequently:
- Went bankrupt.
- Were acquired.
- Were removed from the index.
- Experienced a prolonged business decline.
- Were replaced by more successful companies.
We would effectively be asking:
How would a momentum strategy have performed if we had known in 2005 which companies would survive and become today's S&P 500 constituents?

That is not a valid historical simulation.

This creates survivorship bias, potentially making the strategy look more profitable and less risky than it actually was.

Required correction: reconstruct the investable universe using constituent membership known at each historical formation date.

The best solution is a historical, point-in-time constituent dataset that includes removals, additions, and delisted securities.

For a retail research project, historical index-change records can provide a partial approximation, but they do not guarantee complete coverage of delisted stocks or historical security identifiers.

I would explicitly distinguish three backtest categories:
Backtest type	What it means	Confidence
Current constituents applied historically	Today's constituents used for every past date	Unacceptable for performance claims
Historical additions/removals reconstructed	Membership changes replayed over time, with incomplete delisting data possible	Useful exploratory approximation
Complete point-in-time universe	Historical memberships, delisted securities, corporate actions and total returns	Preferred

Yahoo Finance is useful for prototyping price-based research, but it does not by itself solve the historical-universe problem.

Do not describe a backtest using today's S&P 500 constituents as survivorship-bias-free.
1.5 Momentum crash risk is not adequately addressed
Momentum is not a low-risk factor.

One particularly important finding in the academic literature is that momentum strategies can experience severe crashes during market rebounds following substantial market declines.

Daniel and Moskowitz (2016), Momentum Crashes, document that these events are partly predictable. They tend to occur after market declines, when volatility is elevated, and during subsequent sharp market rebounds. 

National Bureau of Economic Research+1

The underlying mechanism is important:
1. A bear market causes substantial losses among previously weak stocks.
2. Investors rank those stocks poorly and continue holding previous winners.
3. A sharp recovery causes previous losers to rebound dramatically.
4. Momentum portfolios experience losses as the cross-sectional performance relationship reverses.
There is an important qualification: the classic academic momentum crash is predominantly documented in long-short winner-minus-loser portfolios. Your proposed strategy is long-only, so its exposure is not identical. However, a long-only momentum portfolio can still experience substantial drawdowns, especially when its winners are concentrated in a few high-beta sectors.

Why the proposed market filter is insufficient:

Suppose the market falls substantially, causing SPY's three-month return to become negative. Your system exits into BIL. The market then rebounds sharply.

The system may remain in cash precisely when the recovery begins. It subsequently re-enters after the three-month return becomes positive, potentially buying back at considerably higher prices.

This is not necessarily a bad outcome: avoiding some bear-market losses may be worth missing some early recovery returns. But the trade-off must be measured.

I would not claim that a three-month negative-return filter eliminates momentum crashes.
1.6 Twenty stocks create meaningful concentration risk
The original portfolio allocates:
\\[
w_i=\frac{1}{20}=5\%
\\]

This is not necessarily unreasonable, but it is more concentrated than many investors appreciate.

Momentum strategies can select many stocks from the same industry or economic theme. For example, a period of strong semiconductor-sector performance might cause a large proportion of the portfolio to consist of semiconductor and related technology stocks.

Even equal weighting does not eliminate this problem.

Suppose eight of your 20 holdings belong to the same sector. That sector represents 40% of the portfolio.

During a sector-specific downturn, the portfolio can experience losses that are poorly diversified despite holding 20 different stocks.

The second draft's suggestion to cut exposure and retain only the top ten is also questionable. Reducing the number of holdings during a crisis can increase concentration in exactly the environment when diversification matters.

Recommended correction:

For the initial research, compare:
Configuration	Number of stocks	Equal weight
Original	20	5.00%
Alternative A	30	3.33%
Alternative B	40	2.50%
Alternative C	50	2.00%

My preference is 30 stocks.

Additionally, calculate sector exposure at every rebalance. Consider a 30% maximum sector weight as an initial risk-control constraint, but test the consequences rather than assuming the constraint improves returns.
1.7 Monthly turnover and transaction costs are underestimated
The proposal assumes a single-side trading cost of 0.05%, or five basis points.

That assumption is not inherently absurd, particularly for a small retail portfolio trading highly liquid S&P 500 stocks. However, calling it universally realistic is unjustified.

Actual implementation costs depend on:
- Bid-ask spreads.
- Order size relative to available liquidity.
- Market volatility.
- Execution time.
- Market impact.
- Broker commissions and minimum charges.
A momentum strategy has a particular implementation problem: it regularly sells positions that have fallen in the rankings and buys new winners.

Research on factor-investing transaction costs identifies momentum as one of the more expensive factors to implement, with relatively high turnover and concentrated trading requirements. The institutional market-impact estimates in that research should not be directly transferred to a small retail account, but the underlying turnover problem remains relevant. 

Taylor & Francis Online+1

I recommend calculating actual turnover rather than assuming all positions turn over completely.

Define:
\\[
TO_t=\frac12\sum_i|w_{i,t}^{target}-w_{i,t}^{pretrade}|
\\]

This is one-way monthly turnover.

For example, if the portfolio has 100% one-way turnover in a month, it has effectively sold and bought approximately one portfolio's worth of assets.

If trading costs are \\(c_i\\) per dollar of each buy or sell order, estimated transaction cost as a percentage of portfolio value is:
\\[
TC_t=\sum_i |w_{i,t}^{target}-w_{i,t}^{pretrade}|c_i
\\]

This formulation counts both purchases and sales.

My proposed initial cost assumptions:

These are research starting assumptions, not empirically verified execution quotes.
60-day average dollar volume	Base cost per side	Stress test
At least $1 billion	2 bps	4 bps
$250M–$1B	4 bps	8 bps
$50M–$250M	8 bps	16 bps
$20M–$50M	15 bps	30 bps

Add actual broker commissions where applicable.

For the stress test, double all assumed trading costs.

Also measure the concentration of turnover. Selling one entire 5% position and buying another is not the same execution problem as making small adjustments across 20 positions.

The SEC's investor guidance also explains why execution prices can differ from displayed prices, particularly when markets move quickly. 

Investor.gov

1.8 The market filter is prone to whipsaws
The proposed filter is:
\\[
SPY_{3m}<0 \Rightarrow 100\%\text{ cash}
\\]

There are several problems.

First, it reacts with a substantial delay.

A three-month return becomes negative only after a sufficiently long period of market weakness. It cannot anticipate the beginning of a market decline.

Second, the threshold is discontinuous.

A SPY return of +0.1% results in full equity exposure, while a return of -0.1% results in full cash exposure.

The economic difference between these observations is negligible, yet the portfolio response is dramatic.

Third, exit and re-entry create additional turnover.

Repeated movements around the threshold can generate unnecessary switching.

I would replace this with a persistent long-term trend condition, described in the implementation specification below.

A 10-month moving-average rule is a well-known mechanical trend-following approach. However, it should be regarded as a testable risk overlay, not a reliably profitable market-timing indicator. 

Stock Market and Investing Blog+1

1.9 The stop-loss rules are contradictory and conceptually weak
The proposal contains three different types of risk management:
1. Monthly momentum ranking.
2. An optional -20% monthly stock-loss exit.
3. A hard -15% individual stock stop, combined with a 200-day market filter.
These rules cannot be casually combined.

For example, a stock drops 16% in two weeks but its 12–1 momentum ranking remains in the top 20. The hard stop sells it. A subsequent rebound occurs before the next rebalance.

The monthly signal still considers the stock attractive, so the strategy may buy it again.

This creates additional turnover and potentially repeated losses.

There are also execution problems:
- A stock can gap through a stop.
- A trading halt can prevent execution.
- A stop-market order can execute substantially below the trigger.
- A stop-limit order may not execute at all.
- Backtests using daily closing prices cannot reliably simulate intraday stop execution.
My recommendation: remove individual stock stops from the first version.

Let monthly ranking determine stock exits. Let the market-level regime filter control aggregate equity exposure.

This does mean accepting individual-stock gap risk. There is no way to eliminate that risk using a simple momentum model.

If you later introduce stops, test them as a separate strategy variant, with explicit stop-trigger and execution-price assumptions.
1.10 Taxes and small-account implementation are missing
For a US taxable account, monthly rebalancing can produce a meaningful tax burden.

The important distinction is between short-term and long-term capital gains.

Generally, assets held for one year or less generate short-term gains or losses; assets held for more than one year generally qualify for long-term treatment. Short-term gains are generally taxed at ordinary income rates. 

Internal Revenue Service+1

A momentum system can sell appreciated positions long before the one-year holding period expires.

There is another issue: the wash-sale rule.

Under IRS Publication 550, selling a security at a loss and purchasing substantially identical securities within 30 days before or after the sale can cause the loss deduction to be disallowed or deferred. The monthly nature of this strategy makes this particularly relevant when a stock leaves the portfolio and subsequently re-enters. 

Internal Revenue Service+1

For implementation:
- Maintain individual tax lots.
- Record acquisition and disposal dates.
- Track wash sales across relevant accounts.
- Compare taxable-account performance with tax-advantaged-account performance where applicable.
- Do not assume that a low-turnover backtest is necessarily tax-efficient.
For a small portfolio, fractional shares can help implement 20–30 positions. Without fractional-share support, integer-share restrictions introduce cash drag and weighting deviations.

A $5 million average daily dollar volume threshold is also not particularly demanding for a general-purpose strategy. I would increase the initial liquidity threshold to $20 million, measured using historical data available at each rebalance.
1.11 The three performance claims need to be challenged
Claim A: Maximum drawdown can be controlled to 15–20%.

Unsupported.

The proposed rules cannot guarantee a maximum drawdown of 15–20%.

A long-only stock portfolio can experience substantial losses from market declines, sector collapses, individual company events, and gaps. A moving-average filter may reduce some losses but can trigger too late.

I would remove this claim entirely. Treat 15–20% as a possible risk objective, not an established property of this strategy.

Claim B: Five basis points per side is realistic.

Potentially reasonable for some liquid stocks and small order sizes, but insufficient as a universal assumption.

Use liquidity-dependent costs and a 2× stress test.

Claim C: Annualized returns above 40% with maximum drawdown below 10% indicate overfitting or look-ahead bias.

This is a useful warning, not a mathematical rule.

A result that strong over a long historical period in an unleveraged, diversified US equity portfolio should trigger an intensive audit.

However, unusual returns alone do not establish look-ahead bias. Other possible explanations include leverage, concentrated exposures, unusual sample periods, corporate-action errors, illiquidity, and parameter selection.

The correct approach is to investigate the data, model and trading assumptions rather than applying a fixed numerical rule.

Finally, paper trading for one to three months is insufficient to evaluate investment performance. It can test operational correctness, but a strategy rebalanced monthly produces only one to three observations in that period.

Overall conclusion on the original proposal: its most serious deficiencies are not the choice between 20 and 30 stocks or the particular volatility window. They are data integrity, inconsistent signal construction, arbitrary factor combination, and insufficiently tested execution assumptions.

2. How I would optimize the strategy
I would approach optimization in stages, rather than introducing several additional indicators simultaneously.
2.1 Replace the momentum calculation with an explicitly defined signal
There is a timing convention that deserves clarification beyond the formula in section 1.1.

For the implementation I recommend below, let \\(t\\) represent the month in which the portfolio will be held. The portfolio is formed after the close of month \\(t-1\\).

To exclude the most recently completed month \\(t-1\\), use the previous 11 monthly returns:
\\[
\boxed{
M_{i,t}=
\frac{P_{i,t-2}}{P_{i,t-13}}-1
}
\\]

This is the conventional prior (2–12) construction used in the Fama–French momentum research dataset. It captures returns from months \\(t-12\\) through \\(t-2\\), excluding month \\(t-1\\). 

Detail for Monthly Momentum Factor (Mom)+1

For daily implementation, if \\(D\\) is the final trading day of the preceding month:
\\[
\boxed{
M_{i,D}=
\frac{AdjClose_{i,D-21}}
{AdjClose_{i,D-252}}-1
}
\\]

This is an approximate daily equivalent.

The previous section's monthly expression \\(P_{t-1}/P_{t-13}\\) needs this timing qualification: it is not the appropriate expression if \\(t\\) denotes the upcoming portfolio holding month and the immediately preceding completed month must be skipped.

There are also index-specific variations. For example, the March 2026 S&P Dow Jones Indices methodology specifies its own reference-date convention for a 12-month price change excluding the most recent month. Therefore, compare strategies using actual start and end dates, not just their marketing labels. 

S&P Global+1

2.2 Separate momentum selection from volatility management
I would test three approaches.

Approach A: Pure momentum ranking

Rank the eligible stocks by their 12–1 momentum scores.
\\[
Rank_i=Rank(M_{i})
\\]

Select the highest-ranked 20–30 stocks.

Use equal weights.

This is the cleanest baseline. It answers whether momentum itself works in the chosen universe.

Approach B: Inverse-volatility position sizing

Use momentum to determine which stocks to own, and volatility to determine how much to allocate.

Calculate:
\\[
\sigma_{i,63}
=
Std(r_{i,d},63)\sqrt{252}
\\]

Then:
\\[
w_i^{raw}=\frac{1}{\sigma_{i,63}}
\\]

Normalize to 100%.

Apply a maximum position weight of:
\\[
w_i \leq \frac{1.5}{N}
\\]

For a 30-stock portfolio, this gives a maximum of 5% per holding.

This prevents a few very low-volatility securities from absorbing excessive capital.

Approach C: Risk-adjusted momentum

There is an important real-world reference here.

The March 2026 S&P Momentum Indices methodology uses a risk-adjusted momentum calculation based on:
\\[
RAM_i=\frac{MomentumValue_i}{\sigma_i}
\\]

where volatility is measured over the same evaluation period as the momentum price change.

It subsequently standardizes the scores cross-sectionally and applies selection and weighting constraints. 

S&P Global

This is a much more defensible starting point for a risk-adjusted momentum model than subtracting 0.5 times an unrelated 20-day volatility measurement.

However, it has a subtle weakness: when momentum returns are negative, higher volatility can sometimes produce a less negative risk-adjusted score. In a broadly declining universe, the ranking can therefore behave unexpectedly.

A positive-momentum eligibility requirement is worth testing alongside this approach.

My preferred development order: A first, B second, C third. Do not combine all three immediately.
2.3 Test residual momentum
This is a more advanced improvement worth investigating after the simple model works.

Traditional momentum may partially capture exposure to broader market and industry factors.

Residual momentum attempts to isolate a stock's firm-specific performance.

One possible implementation is:

First, estimate a rolling market-and-sector regression:
\\[
r_{i,d}=\alpha_i+
\beta_{m,i}r_{m,d}+
\beta_{s,i}r_{s,d}
+\epsilon_{i,d}
\\]

Then calculate cumulative residual returns over the momentum measurement window:
\\[
RM_i=
\prod_d(1+\epsilon_{i,d})-1
\\]

Rank stocks using \\(RM_i\\), instead of total stock returns.

Blitz, Huij and Martens (2011), in Residual Momentum, report that residual momentum reduces conventional momentum's exposure to common risk factors and produces stronger risk-adjusted results in their historical research. That does not guarantee that the same improvement will appear in an S&P 500 long-only portfolio. 

ScienceDirect

This approach requires additional factor data and careful rolling-regression implementation, so I would not include it in the first version.
2.4 Test the 52-week-high signal
Another useful alternative is proximity to the 52-week high.

Define:
\\[
H_i=
\frac{P_{i,t-1}}
{\max(P_{i,d},d\in[t-252,t-1])}
\\]

A value closer to 1 means the stock is trading closer to its recent high.

George and Hwang (2004), The 52-Week High and Momentum Investing, find that proximity to the 52-week high contains substantial information about future returns and improves upon conventional return-based momentum measures in their research. 

Wiley Online Library+1

Two sensible experiments:
- Rank eligible stocks directly by 52-week-high proximity.
- Use it as an independent confirmation signal for conventional momentum.
Do not simply add it to the original composite with an arbitrary coefficient.
2.5 Use one market-regime filter, not several overlapping rules
My preferred initial risk overlay is:
\\[
SMA_{200,t}
=
Mean(SPY_{t-199},...,SPY_t)
\\]

Use adjusted SPY closing prices.

Define a persistent market state:
- Enter risk-off after two consecutive monthly closes below the 200-day SMA.
- In risk-off, reduce the total stock allocation to 50%.
- Keep the remaining 50% in BIL.
- Restore 100% stock exposure after two consecutive monthly closes above the 200-day SMA.
Why 50% rather than 0%?

It avoids an all-or-nothing timing decision and retains some equity exposure during early rebounds.

It also avoids the unnecessary concentration introduced by cutting the portfolio from 30 stocks to ten.

This is a proposed experimental rule, not an academically proven optimal threshold.

Run a separate backtest with no market filter. The comparison is essential because a trend filter can reduce drawdowns while also sacrificing a significant portion of long-term market returns.
2.6 Introduce a momentum selection buffer to reduce turnover
This is particularly interesting because institutional momentum indices already use this general concept.

The S&P Momentum methodology includes a 20% selection buffer to reduce constituent turnover. It initially selects high-ranked securities and gives existing constituents additional room before they are removed. 

S&P Global+1

A simplified retail implementation for a 30-stock portfolio:
1. Rank all eligible stocks.
2. Automatically retain existing holdings ranked in the top 24.
3. Retain the highest-ranked existing holdings up to 30 positions if they remain within the top 36.
4. Fill the remaining positions with the highest-ranked available new stocks.
5. Sell existing positions that fall outside the retention band or become ineligible.
This is a hysteresis mechanism.

It prevents small changes in rankings from automatically triggering trades.

I would test this as a separate variant, since a buffer that is too wide can also leave deteriorating stocks in the portfolio for too long.
2.7 Use consistent risk controls
The following is the structure I would prefer:
Risk-control layer	Recommended rule
Stock selection	12–1 momentum ranking
Diversification	30 stocks
Position sizing	Equal weight initially; test inverse volatility separately
Sector exposure	Monitor, optionally cap at 30%
Market risk	Persistent SPY 200-day trend filter
Individual stops	None in initial model
Cash allocation	BIL
Rebalancing	Monthly

Do not simultaneously introduce:
- -15% individual stops.
- -20% monthly loss exceptions.
- SPY three-month negative-return exits.
- 200-day SMA exposure cuts.
- A top-ten portfolio under stress.
That produces an excessively complicated system whose historical performance is difficult to attribute to any particular rule.
2.8 The five improvements I would prioritize
Recommended priorities
Priority	Change	Why it matters
1	Correct momentum calculation and execution timing	Prevents a fundamentally incorrect strategy test
2	Reconstruct historical constituents and include delisted stocks	Removes a major source of survivorship bias
3	Remove arbitrary composite; separate momentum ranking and volatility sizing	Reduces parameter overfitting
4	Use 30 holdings and one persistent market-risk filter	Improves diversification and simplifies risk management
5	Model turnover, execution costs and out-of-sample performance	Tests whether the strategy is actually implementable

These five changes matter much more than finding an allegedly optimal volatility coefficient.
3. Beginner implementation: the version I would approve for paper trading
The objective is deliberately modest: produce a reproducible, understandable, survivorship-bias-aware approximation of a momentum strategy.

I would not attempt to implement a sophisticated multi-factor quant model immediately.
Recommended MVP configuration
Investment universe
S&P 500


Parameter	Initial specification
Data frequency	Daily
Data source	Yahoo Finance / yfinance
Historical universe	Point-in-time approximation
Momentum	Prior 2–12 monthly returns
Volatility	Excluded from ranking initially
Number of stocks	30
Weighting	Equal weight
Rebalancing	Monthly
Market filter	SPY 200-day SMA
Risk-off allocation	50% stocks / 50% BIL
Individual stops	None
Transaction costs	Liquidity-tiered
Execution	Next trading session
Trading status	Paper only


3.1 Data acquisition
Use Python with Yahoo Finance through yfinance.

Download daily prices and corporate actions for:
- SPY: market benchmark and market-regime signal.
- BIL: short-term Treasury cash proxy.
- All current S&P 500 constituents.
- All historical S&P 500 constituents, including companies subsequently removed or delisted.
For example:
import yfinance as yfdata = yf.download(    tickers,    start="2004-01-01",    end="2026-11-11",    interval="1d",    auto_adjust=True,    actions=True,    group_by="ticker",    progress=False)



The explicit options matter. The current yfinance documentation specifies that auto_adjust defaults to True, while actions defaults to False. Explicitly requesting corporate actions makes the data-handling assumptions easier to audit. 

yfinance+1

Use the adjusted closing series for return calculations.

Important limitations:
- Yahoo Finance is suitable for prototyping, not a complete institutional-grade historical database.
- Historical adjusted prices can be revised.
- Missing observations and ticker changes require manual checks.
- It does not provide the required historical S&P 500 membership database simply by downloading the current constituent list.
- Historical delisted-stock returns can be unavailable or incomplete.
Save downloaded data locally and record the retrieval date and library version. This makes your experiments reproducible.
3.2 Survivorship-bias-aware universe approximation
This is the hardest part of making the project credible using predominantly free resources.

My recommended approach is:

Step 1: Reconstruct historical constituent membership.

Obtain historical S&P 500 addition and removal records.

For each month, construct the membership list that actually applied at that time.

Use effective dates, rather than announcement dates.

Step 2: Build a complete historical ticker list.

Download data for every company that appeared in the reconstructed historical lists, not just the current 500 companies.

Maintain a mapping between historical symbols and subsequent ticker changes wherever possible.

Step 3: Resolve delisted companies.

This is essential.

Suppose a company was in the S&P 500 in 2010, fell substantially, and was delisted in 2012.

Its historical performance must remain in the backtest.

Do not silently remove the stock because Yahoo Finance cannot provide its final trading history.

My recommended data-quality policy:
- Recover the actual terminal return wherever possible.
- Recover cash or stock consideration from mergers and acquisitions where applicable.
- Flag unresolved delisting returns.
- As a conservative stress case, assume an unresolved held position loses its remaining value rather than silently treating the position as sold at its last available price.
Report how much historical portfolio exposure is affected by missing delisting information.

For reference, commercial providers such as Norgate Data explicitly offer historical index membership and delisted-security coverage. That illustrates why a price database alone is not sufficient for a genuinely survivorship-bias-free backtest. 

Norgate Data+1

What if free data is insufficient?

I would still build the approximation using dated historical membership records and Yahoo Finance, but I would label the results:
Survivorship-bias-aware approximation, with incomplete historical delisting coverage.

I would not label them survivorship-bias-free.

Aim for at least 15 years of history, preferably 20 years or more. A dataset that only begins in 2016 cannot adequately evaluate the strategy through the 2008 financial crisis.
3.3 Eligibility screening
At each monthly formation date, apply the following conditions.
Condition	Rule
Index membership	Must be a historical S&P 500 member on the formation date
Trading history	At least 252 valid daily observations
Share price	Above $5
Liquidity	60-day median dollar volume ≥ $20M
Trading status	Must have valid, tradable price information
Historical performance	Must have sufficient data to calculate momentum

Dollar volume is:
\\[
DollarVolume_{i,d}=Close_{i,d}\times Volume_{i,d}
\\]

Use the historical price and volume information available at that date.

Do not calculate eligibility using today's dollar volume or current index membership.
3.4 Momentum calculation
At the end of each month, calculate:
\\[
MOM_{i,t}=
\prod_{k=t-12}^{t-2}(1+r_{i,k})-1
\\]

Or equivalently:
\\[
MOM_{i,t}=
\frac{P_{i,t-2}}{P_{i,t-13}}-1
\\]

Where \\(P\\) is the monthly adjusted closing price.

Rank all eligible stocks by descending momentum.

Select the top 30.

Do not add the arbitrary volatility coefficient.

For the baseline test, use pure momentum ranking.
3.5 Portfolio construction
Allocate equal weights:
\\[
w_i=\frac{1}{30}=3.33\%
\\]

Keep all 30 positions unless a stock becomes ineligible or leaves the top 30 at the next monthly rebalance.

For the first version, report sector exposures but do not introduce a complicated sector optimization.

After validating the baseline, compare a 30% sector cap as an independent experiment.
3.6 Market-regime filter
Use SPY's 200-day moving average.

At each month-end, record whether:
\\[
SPY_t<SMA_{200,t}
\\]

Maintain a persistent regime state:
Condition	Target equity exposure	BIL
Normal market regime	100%	0%
Two consecutive month-end closes below SMA200	50%	50%
Two consecutive month-end closes above SMA200 after risk-off	100%	0%

The portfolio retains all 30 selected stocks in both regimes.

For example, in risk-off, each stock receives approximately 1.67% of total portfolio value, with the remaining 50% allocated to BIL.

The purpose is to avoid extreme binary market-timing decisions.

Importantly, test the strategy both with and without this filter. It must earn its place through better risk-adjusted results, not through its intuitive appeal.
3.7 Monthly execution and portfolio accounting
Use the following process:
Monthly process
1. Last trading day of the month
   
   Download and validate available data. Reconstruct historical membership and eligibility.
2. After the market close
   
   Calculate 12–1 momentum, rank stocks, determine portfolio weights and assess SPY's market regime.
3. Next trading session
   
   Generate a simulated rebalance. Apply estimated execution costs and record the assumed fills.
4. Every trading day
   
   Update holdings, dividends, BIL returns, daily portfolio value and drawdown.
5. Next month-end
   
   Repeat the process and record changes in holdings, portfolio weights and turnover.

Do not execute a simulated trade using the same closing price that generated the signal.

Use next-session execution prices, ideally with a consistent price adjustment methodology, and apply slippage to both purchases and sales.

For simplicity, the first paper model can execute at the next session's closing price, with the old portfolio held until that execution. This avoids assuming a same-close fill that could introduce look-ahead bias.

No real orders should be generated or transmitted.

Maintain a paper-trading ledger containing:
Field	Purpose
Formation date	Signal calculation date
Execution date	Simulated execution date
Ticker	Stock identifier
Historical membership	Universe eligibility verification
Momentum	Signal value
Rank	Cross-sectional position
Target weight	Desired allocation
Previous weight	Actual simulated allocation
Trade quantity	Simulated order
Estimated costs	Slippage and commissions
Portfolio NAV	Daily portfolio value

Save the complete target portfolio every month. This allows you to reconstruct exactly why a stock was selected or removed.

4. Backtest evaluation: metrics and acceptance criteria
This is where I would be particularly strict.

A backtest is not credible simply because it has a positive CAGR.

It needs to survive data-quality checks, cost assumptions, alternative market conditions and out-of-sample evaluation.
4.1 Performance metrics
I would require the following.
Metric	What it tells you
CAGR	Long-term compounded performance
Annualized volatility	Portfolio return variability
Sharpe ratio	Excess return relative to volatility
Sortino ratio	Return relative to downside volatility
Maximum drawdown	Worst peak-to-trough loss
Drawdown duration	How long capital remains below its previous high
Calmar ratio	CAGR divided by absolute maximum drawdown
Annual turnover	Trading intensity
Win rate	Percentage of profitable months
Average holding period	How long selected stocks remain invested
Sector concentration	Exposure to particular industries
Cost contribution	How much return disappears through trading
Cash exposure	Percentage of time held in BIL

Calculate maximum drawdown using a daily portfolio NAV series, not merely monthly portfolio returns.

For the annualized Sharpe ratio:
\\[
Sharpe=
\frac{\overline{R_p-R_f}}
{\sigma(R_p-R_f)}
\sqrt{12}
\\]

Use BIL's actual monthly total returns as the cash-return proxy where appropriate, rather than assuming the risk-free rate is always zero.

Calculate:
- Gross performance.
- Net performance under the baseline cost assumptions.
- Net performance under 2× costs.
- After-tax performance scenarios for taxable accounts, separately from the basic backtest.
4.2 Benchmark comparisons
Compare against at least three alternatives.










SPY — S&P 500

Primary equity benchmark













BIL — Treasury bills

Cash alternative













RSP — Equal-weight S&P 500

Diversification and weighting benchmark



RSP is particularly useful because your strategy also uses equal-weight stock positions.

Otherwise, you might mistakenly attribute the historical return differences to momentum when some of the difference actually comes from equal weighting.

Use total returns for all three benchmarks, including distributions.
4.3 My proposed acceptance thresholds
These are my suggested research-governance standards, not universal academic cutoffs or measured results for this strategy.

A. Data integrity requirements
Requirement	Minimum
Historical sample	At least 15 years; preferably 20+
Historical universe	Point-in-time membership
Delisted securities	Included, terminal returns resolved or explicitly stress-tested
Look-ahead bias	None identified
Execution assumptions	Next-session trades
Portfolio valuation	Daily
Dividend treatment	Consistent total-return accounting

Failure of these requirements means the backtest cannot support an investment decision, regardless of its returns.

B. Risk-adjusted performance requirements

My proposed full-sample hurdle for a strategy claiming to be a better risk-managed alternative to SPY:
Metric	Initial acceptance target
Net CAGR	No more than 1 percentage point below SPY
Maximum drawdown	At least 20% smaller in magnitude than SPY
Sharpe ratio	At least comparable to SPY, preferably higher
Sortino ratio	Higher than SPY
Net return	Clearly positive after costs
Turnover	Preferably no more than 300% annual one-way turnover

For example, if SPY's maximum drawdown in a given test period were 50%, a 40% strategy drawdown would represent a 20% relative reduction in drawdown magnitude.

That is a more useful comparison than arbitrarily demanding that the strategy's maximum drawdown never exceed 20%.

A strategy that returns slightly less than SPY but materially improves drawdown and Sharpe may still be useful. Conversely, a strategy that significantly underperforms SPY without a meaningful risk reduction has little justification.

C. Out-of-sample validation

I would divide historical data into three periods:
Period	Purpose
Earliest 60%	Initial model development
Following 20%	Validation and debugging
Final 20%	Untouched out-of-sample evaluation

Reserve approximately the final five years for the untouched test, provided sufficient earlier data is available.

Do not continuously change parameters based on the final test results.

For additional robustness, test:
- 9–1 versus 12–1 momentum.
- 20, 30 and 40 holdings.
- 63-day versus 126-day volatility.
- With and without the market filter.
- With and without the selection buffer.
The objective is not to select whichever combination generates the highest historical return.

The objective is to verify that the strategy behaves reasonably across nearby parameter settings.

I would also calculate Newey–West-adjusted statistical significance or use a block bootstrap for the strategy's active returns. A positive return difference with a wide confidence interval should be described as inconclusive evidence, not established alpha.

D. Transaction-cost sensitivity

The strategy must survive twice the assumed slippage.

My acceptance requirements:
1. Net returns remain positive.
2. The primary risk-adjusted advantage does not disappear.
3. The strategy's relative advantage is not entirely dependent on exceptionally cheap execution.
4. Turnover and costs remain economically meaningful for the actual account size.
A strategy that looks attractive at five basis points per side but loses its advantage at ten basis points is fragile.
4.4 How long should paper trading continue?
I would use two separate validation processes.

Historical validation: the most important evidence of whether the strategy has an investment edge.

Forward paper trading: at least 6–12 monthly rebalance cycles.

During forward testing, examine:
- Whether historical and live signals match.
- Whether index membership is correctly identified.
- Whether corporate actions are handled correctly.
- Whether the portfolio's actual turnover matches expectations.
- Whether the simulated execution costs are reasonable.
- Whether the market-regime state changes at the correct dates.
One year of paper trading still cannot establish long-term profitability. It primarily tests operational reliability and whether the live data pipeline behaves as expected.

5. Final recommendation: what should actually be built?
I would develop the following three versions sequentially.
Version	Strategy	Purpose
V1	12–1 momentum, 30 equal-weight stocks	Establish a clean baseline
V2	V1 + 63-day inverse-volatility weighting	Test volatility management
V3	V2 + persistent SPY 200-day filter + selection buffer	Test combined risk management and lower turnover

Keep the historical universe, transaction-cost model and validation periods identical across all three.

This is important. Otherwise, improvements may be caused by changing the data or execution assumptions rather than improving the actual strategy.
My decision on the proposal
Original composite formula
Reject

The arbitrary 0.5 coefficient and mismatched volatility horizon should not be used without independent validation.
12–1 momentum concept
Keep

It has a sound academic foundation and is suitable for a retail research implementation.
Volatility adjustment
Redesign

Use inverse-volatility weighting or a separately tested risk-adjusted momentum measure.
Market filter
Modify

Use one persistent trend rule and evaluate it against a strategy without market timing.
Individual stop losses
Remove initially

Monthly ranking and a portfolio-level exposure overlay are sufficient for the first experiment.
Backtest methodology
Rebuild

Historical constituents, delisted stocks, execution timing and cost sensitivity are mandatory.
One final observation
There is a difference between finding a factor that has worked historically and developing an actual trading system that captures that factor.

Momentum is a good example. Its academic evidence is substantial, but the portfolio construction, data quality, transaction costs, market regime and investor behavior determine whether an individual investor can capture its benefits.

I would rather have a simple 12–1 strategy that survives 20 years of historical data, survives a 2× transaction-cost stress test, and behaves consistently in forward paper trading than a complicated strategy reporting extraordinary historical returns from a heavily optimized backtest.

My preferred starting point is V1: 30 stocks, correctly calculated 12–1 momentum, equal weighting, monthly rebalancing, point-in-time historical membership, daily NAV accounting, and no real orders. Only introduce additional complexity after this baseline has passed the validation requirements.

I have not run this particular strategy's backtest, so none of the acceptance thresholds above should be mistaken for actual or expected strategy performance.