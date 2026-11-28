# Batch 1 — GPT Plus (Thinking, High effort) 全文

来源：InstaBox 机内 Chromium，chatgpt.com/c/6b041a8b-16e4-83e9-bb3e-38e87e6ce619，2026-11-23，Plus 账号 wt yang，Thinking effort=High，思考 4m24s，英文提问。
注：GPT 自述已读取 Markowitz 1952 全文 PDF（其原文如此声明）；Sharpe 部分的来源声明见正文。

Paper A — Harry Markowitz (1952): Portfolio Selection
The Journal of Finance, Vol. 7, No. 1, pp. 77–91 · March 1952

Original paper: Read the full 1952 paper (PDF) · Publisher DOI

Source status: Full original text accessed and examined, including the mathematical derivation and efficient-portfolio discussion.

Assessment as of November 23, 2026: Markowitz's diversification mathematics remains foundational. However, directly optimizing a portfolio using historical sample-average returns and sample covariances is often unreliable out of sample. A constrained, tax-aware, shrinkage-based adaptation is considerably more useful for a retail investor.

1. What exactly is the strategy or claim?
1.1 The fundamental claim
Markowitz rejects the idea that investors should simply purchase whichever security has the highest expected return.

His argument is that a portfolio must be evaluated jointly on:

Expected return, which investors generally prefer to maximize.

Return variance, which risk-averse investors generally prefer to minimize.

Covariance between assets, which determines whether combining them actually reduces portfolio risk.

The crucial insight is that portfolio risk is not the weighted average of individual asset risks.

Instead, it depends on how the assets move together.

Markowitz calls this the expected return–variance, or E–V, approach. His original paper also distinguishes two stages: estimating future asset characteristics and selecting a portfolio given those estimates. The paper primarily addresses the second stage. 

traders.berkeley.edu
+1

1.2 The mathematics
Suppose an investor chooses 
N
N assets.

Define:

w
i
w 
i
​
 : portfolio weight of asset 
i
i.

μ
i
μ 
i
​
 : expected return of asset 
i
i.

σ
i
σ 
i
​
 : volatility of asset 
i
i.

σ
i
j
σ 
ij
​
 : covariance between assets 
i
i and 
j
j.

The portfolio's expected return is:

E
[
R
p
]
=
∑
i
=
1
N
w
i
μ
i
=
w
⊤
μ
E[R 
p
​
 ]= 
i=1
∑
N
​
 w 
i
​
 μ 
i
​
 =w 
⊤
 μ
Its variance is:

Var
⁡
(
R
p
)
=
∑
i
=
1
N
∑
j
=
1
N
w
i
w
j
σ
i
j
=
w
⊤
Σ
w
Var(R 
p
​
 )= 
i=1
∑
N
​
  
j=1
∑
N
​
 w 
i
​
 w 
j
​
 σ 
ij
​
 =w 
⊤
 Σw
Here, 
Σ
Σ is the covariance matrix.

A standard modern representation of Markowitz optimization is:

min
⁡
w
w
⊤
Σ
w
subject to
w
⊤
μ
≥
μ
target
∑
i
w
i
=
1
,
w
i
≥
0
w
min
​
 
subject to
​
  
w 
⊤
 Σw
w 
⊤
 μ≥μ 
target
​
 
i
∑
​
 w 
i
​
 =1,w 
i
​
 ≥0
​
 
​
 
These long-only constraints are consistent with the 1952 formulation, which excludes short sales.

By varying the target return, we construct the efficient frontier: portfolios offering the lowest possible predicted variance for a given expected return.

1.3 Why diversification works
Consider two equally volatile assets.

Assume both have annualized volatility of 20%, and invest 50% in each.

Their portfolio volatility becomes:

σ
p
=
20
%
1
+
ρ
2
σ 
p
​
 =20% 
2
1+ρ
​
 
​
 
where 
ρ
ρ is their return correlation.

Illustrative portfolio volatility by correlation

Two assets, 20% volatility each, equally weighted

0%
5%
10%
15%
20%
−1.0
0.0
+0.5
+0.8
+1.0
−1.0: Annualized portfolio volatility 0%
0.0: Annualized portfolio volatility 14.1%
+0.5: Annualized portfolio volatility 17.3%
+0.8: Annualized portfolio volatility 19%
+1.0: Annualized portfolio volatility 20%
Hypothetical calculation, not historical performance

With zero correlation, volatility falls from 20% to approximately 14.14%, even though neither asset individually becomes less risky.

But with correlation of 0.8, portfolio volatility remains approximately 18.97%.

The investment implication: Owning many securities is not sufficient. Owning securities exposed to different economic risks is what matters.

Markowitz explicitly makes this point when discussing diversification across industries rather than simply increasing the number of holdings. 

traders.berkeley.edu

1.4 What generates returns?
This distinction is essential:

Markowitz optimization is not an alpha-generation strategy.

It does not predict which stock will outperform, identify market bottoms, or establish a trading signal.

It tells us how to allocate among assets conditional on beliefs about their future returns, variances, and covariances.

If those beliefs are incorrect, the resulting optimized portfolio can be inferior to a simple equal-weight or fixed-weight alternative.

2. How to implement it today through Interactive Brokers
2.1 As in the original 1952 paper
A faithful implementation would:

Define an eligible universe of securities.

Estimate their expected returns and covariance matrix.

Calculate portfolios satisfying the long-only budget constraints.

Select an efficient portfolio consistent with the investor's risk preferences.

Recalculate when the relevant estimates or investor circumstances change.

The original paper does not prescribe a specific historical estimation window, trading frequency, ETF universe, or turnover policy.

Nor does it prescribe a risk-free cash allocation or tactical market-timing rule. Those belong to later theory and modern applications.

2.2 My suggested modern adaptation
For a small or medium-sized taxable IBKR account, I would optimize across a small number of diversified ETFs rather than 50 individual stocks.

The goal would be reliable portfolio construction, low costs, and manageable taxes.

Instrument

Role

Verified annual expense ratio

VTI

Broad US equity exposure

0.03%

VT

Global equity exposure; alternative to VTI plus international equities

0.06%

BND

US investment-grade bonds, with interest-rate and credit exposure

0.03%

SGOV

Very-short-duration Treasury exposure and liquidity

0.09%

Fund fee references: Vanguard's 2026 product disclosures and BlackRock's September 30, 2026 Treasury ETF disclosure. 

Vanguard Morningstar Total Stock Market ETF
+3

VTI and VT overlap heavily; I would normally choose VT for a simple global stock sleeve, or VTI plus a separate international ETF—not VTI and VT as though they were independent asset classes.

For a practical three-fund implementation, consider VT, BND and SGOV.

2.3 Required data and calculations
Component

Suggested implementation

Price data

Split- and distribution-adjusted total returns

Expected returns

Conservative, forward-looking capital-market assumptions

Covariance

Shrinkage estimate using approximately 3–5 years of monthly returns, stress-tested against shorter windows

Optimization

Long-only, constrained minimum-variance or modest-return-target problem

Position constraints

No leverage; each sleeve restricted to a predefined range

Portfolio risk

Annualized volatility, drawdown stress tests and correlation stress tests

Validation

Walk-forward testing with no look-ahead or survivorship bias

The estimation windows are practical starting choices, not parameters established by the 1952 paper.

A crucial implementation detail: do not simply use the last three years' realized return as each asset's next-year expected return. That can cause an optimizer to concentrate in recent winners.

Instead, use conservative return assumptions or solve a minimum-variance problem that largely avoids estimating expected returns.

2.4 Illustrative allocation
Hypothetical $10,000 taxable portfolio

A demonstration of the implementation, not an optimized result or personal trade recommendation

BND
SGOV
VT
VT: 60
BND: 25
SGOV: 15
Allocation weights are illustrative

Global equities · VT

$6,000
Bonds · BND

$2,500
Short Treasuries · SGOV

$1,500
This allocation is a starting benchmark against which an actual optimized solution should be tested. It is not claimed to be on the true efficient frontier.

A systematic process might evaluate the portfolio quarterly but only rebalance annually or when an asset's weight deviates by at least five percentage points from its target. New contributions can be directed to underweight positions.

The five-percentage-point threshold is an operational heuristic. A tax-sensitive investor may reasonably permit wider bands.

2.5 IBKR costs and account mechanics
IBKR's published US stock and ETF pricing provides these reference rates:

Pricing plan

US exchange-listed stock/ETF commission

IBKR Lite

Generally $0 for eligible US residents and trades

IBKR Pro, tiered

Starts at $0.0035/share; $0.35 minimum, plus applicable third-party fees

IBKR Pro, fixed

$0.005/share; $1 minimum, subject to stated caps and other fees

These are the published schedules checked in November 2026, not a calculation of the actual charge for a particular order. Bid–ask spread and execution slippage remain relevant. 

Interactive Brokers FAQ
+1

For a $5,000–$20,000 account, one unnecessary $1 commission on a $200 rebalance represents a 0.5% immediate cost on that trade.

IBKR also offers PortfolioAnalyst allocation-goal monitoring and a Tax Optimizer for specific tax lots. The optimization itself would generally be done outside the broker using Python, R or a spreadsheet, with orders then entered into IBKR. 

ibkrguides.com
+1

If using an IBKR cash account, US ETFs generally settle T+1. IBKR may permit use of unsettled sale proceeds to purchase another security, but selling that replacement before the relevant settlement can trigger a free-riding restriction. 

Interactive Brokers FAQ

2.6 Tax treatment
In a taxable US account:

ETF distributions can be taxable even without selling the ETF.

Short-term realized gains are generally taxed at ordinary-income rates.

Holdings sold after more than one year generally qualify for long-term capital-gains treatment.

Selling at a loss and acquiring substantially identical securities within the relevant 30-day window can trigger wash-sale rules.

Bond interest and Treasury distributions require attention to federal and state tax treatment.

A practical improvement is to rebalance first through incoming cash and distributions, then sell appreciated positions only when the benefit justifies the tax.

The IRS and SEC explicitly document the holding-period rules, wash sales and ETF distribution considerations. 

Internal Revenue Service
+2

3. Is it still effective or valid in 2025–2026?
We must distinguish diversification as a mathematical principle from estimated mean–variance optimization as an investment process.

3.1 The diversification principle: still valid
The covariance identities are mathematical facts.

Reducing concentration in highly correlated risks can reduce overall portfolio volatility.

Nothing about the growth of quantitative investing invalidates the mathematics.

However, the correlations and expected returns used in the optimization are unknown future quantities, not constants.

3.2 Classical optimization: weak out-of-sample evidence
One of the most important tests is DeMiguel, Garlappi and Uppal (2009), Optimal Versus Naive Diversification: How Inefficient Is the 1/N Portfolio Strategy?, published in The Review of Financial Studies.

The researchers compared 14 portfolio models across seven empirical datasets.

0 / 14
models consistently superior to equal weighting

Comparison based on out-of-sample Sharpe ratio, certainty-equivalent return and turnover—not a claim that every optimization method loses money.

Their calibrated analysis also found that exceptionally long estimation samples could be required for classical optimization to overcome estimation error.

This is a fundamental warning about using noisy historical estimates, not evidence that diversification itself is useless. 

ideas.repec.org

3.3 More recent evidence: risk optimization remains useful
A 2026 paper in the Journal of Financial Econometrics, Learning the Shrinkage Intensity: A Data-Driven Approach for Risk-Optimized Portfolios, provides a useful contemporary test.

In its long-only 500-stock experiment:

Portfolio construction

Annualized out-of-sample volatility

Equal-weight portfolio

20.62%

Conventional linear-shrinkage minimum variance

12.14%

Learned nonlinear-shrinkage minimum variance

12.10%

The underlying test period is December 18, 2000–January 31, 2022, despite the paper being published in 2026.

These figures demonstrate meaningful volatility reduction in that specific test. They do not establish superior total returns, superior after-tax returns, or actual performance during 2025–2026. 

oup.silverchair-cdn.com

This nuance matters: a minimum-variance portfolio can have lower volatility while also earning a lower return in a strong bull market.

3.4 Is there evidence of decay or crowding?
Unlike an alpha anomaly, the covariance diversification identity cannot be arbitraged away.

But several things can degrade implementation performance:

Correlations can rise during crises, reducing diversification benefits.

Large flows into low-volatility strategies may alter valuations and future expected returns.

Optimized portfolios can inherit crowded defensive-sector exposures.

Interest-rate shocks can simultaneously hurt stocks and duration-sensitive bonds.

Estimation windows that worked historically can be unreliable following structural changes.

As of late 2026, the evidence supports the underlying portfolio-risk framework much more strongly than it supports blindly trading a naïve sample-efficient portfolio.

I would not attribute a precise percentage of alpha decay or crowding to Markowitz optimization without a strategy-specific, investable backtest.

4. Main flaws and specific improvements
Flaw

Why it matters

Suggested improvement

Expected-return estimation error

Small forecast errors can produce extreme weights

Shrink expected returns toward a conservative common prior

Unstable covariance estimates

Historical correlations change, especially under stress

Use Ledoit–Wolf or other regularized covariance estimators

Concentration

Optimization can allocate too much to one asset or sector

Apply long-only, sector and position-size constraints

High turnover

Frequent recomputation produces taxable trades and execution costs

Penalize turnover; rebalance with drift bands

Variance is not drawdown

Upside and downside deviations are treated symmetrically

Add historical stress tests and drawdown constraints

Static one-period framework

Investor wealth, risk and liabilities evolve

Use rolling estimates and periodic policy review

No explicit tax optimization

An attractive pre-tax portfolio may be poor after tax

Include estimated realizations and holding periods in the objective

A modern objective might be:

min
⁡
w
[
−
μ
^
⊤
w
+
λ
2
w
⊤
Σ
^
shrunk
w
+
c
∥
w
−
w
old
∥
1
+
T
(
w
)
]
w
min
​
 [− 
μ
^
​
  
⊤
 w+ 
2
λ
​
 w 
⊤
  
Σ
^
  
shrunk
​
 w+c∥w−w 
old
​
 ∥ 
1
​
 +T(w)]
where:

λ
λ controls risk aversion.

c
c penalizes trading.

T
(
w
)
T(w) estimates incremental tax cost of the proposed rebalance.

Σ
^
shrunk
Σ
^
  
shrunk
​
  is a regularized covariance estimate.

T
(
w
)
T(w) is generally nonlinear and lot-dependent, so a production implementation may require a mixed-integer or approximate optimization procedure.

For illustration, one could impose a maximum 60% equity allocation, no short positions and no turnover greater than 10% of portfolio value in an ordinary rebalance, with exceptions for risk emergencies. Those are investor-specific risk controls, not theoretical optimum values.

I would also test a simple fixed-weight benchmark. An elaborate optimizer should only be adopted if it demonstrates a meaningful improvement after costs, taxes and parameter sensitivity.

5. Modern successor papers
There is no universally accepted paper that replaces the core Markowitz theorem. The most important successors improve its use under estimation uncertainty.

Verified paper

Contribution

Practical importance

Black & Litterman (1992), Global Portfolio Optimization, Financial Analysts Journal

Combines market-equilibrium returns with subjective views and uncertainty

Reduces unreasonable allocations driven by raw historical return forecasts

Jagannathan & Ma (2003), Risk Reduction in Large Portfolios: Why Imposing the Wrong Constraints Helps, Journal of Finance

Shows how portfolio constraints can mitigate estimation error

Strong justification for long-only and constrained optimization

Ledoit & Wolf (2004), Honey, I Shrunk the Sample Covariance Matrix, Journal of Portfolio Management

Introduces practical covariance shrinkage for portfolio construction

Directly addresses covariance instability and numerical sensitivity

DeMiguel, Garlappi & Uppal (2009), Review of Financial Studies

Demonstrates limitations of sophisticated sample-based optimization out of sample

Establishes the need to compare optimizers with simple allocations

Verification: original journal and publisher records. 

rpc.cfainstitute.org
+3

Most useful successor for an individual investor: Ledoit–Wolf (2004), combined with allocation constraints and low-turnover trading.

Black–Litterman becomes particularly valuable when the investor has defensible forward-looking views. It does not create forecasting skill by itself.

Paper A conclusion
Dimension

Assessment

Foundational validity

Very strong

Direct return prediction

Not provided

Classical sample-based optimization

Unreliable without safeguards

Modern risk optimization

Useful with robust inputs and constraints

Suitability for a taxable retail IBKR account

Good, provided turnover and taxes are controlled

Recommended approach: Use Markowitz as a portfolio-construction and risk-budgeting framework, not a market-timing or stock-selection signal. Start with a small ETF universe, compare against fixed weights, and introduce optimization complexity only when it survives genuine out-of-sample testing.

Paper B — William F. Sharpe (1964): Capital Asset Prices: A Theory of Market Equilibrium under Conditions of Risk
The Journal of Finance, Vol. 19, No. 3, pp. 425–442 · September 1964

Original paper: Read the full 1964 paper (PDF) · Publisher full text

Source status: Full original paper accessed and examined, including the investor-choice model, capital-market equilibrium and asset-pricing arguments.

Sharpe developed the model during the same period as John Lintner and Jan Mossin. Their independently developed contributions appeared in 1964, 1965 and 1966, respectively. 

BibBase
+2

Assessment as of November 23, 2026: CAPM remains valuable for understanding systematic market risk, estimating a baseline required return and measuring portfolio market exposure. But its strongest empirical prediction—that market beta alone explains differences in expected stock returns—has performed poorly in subsequent research.

1. What exactly is the strategy or claim?
1.1 The fundamental claim
Sharpe's 1964 paper is an equilibrium theory of asset prices, not a trading strategy.

It asks an important question:

Why should some assets offer higher expected returns than others?

The answer proposed by CAPM is that investors are compensated for bearing systematic market risk, rather than all the risks associated with an individual security.

Under the model's assumptions, investors can diversify away firm-specific risk. Consequently, a security's compensation for risk depends on its contribution to the risk of the aggregate market portfolio.

This gives us two types of risk:

Risk type

Example

Rewarded under CAPM?

Systematic market risk

Recession, broad earnings collapse, economy-wide financial stress

Yes, through market beta

Idiosyncratic risk

Company-specific accounting scandal, individual management failure

No additional expected premium

An investor who holds only one volatile stock bears unnecessary diversifiable risk. CAPM does not predict that the investor should receive higher returns merely for accepting that additional risk.

1.2 Mathematical formulation
The standard Sharpe–Lintner CAPM relation is:

E
[
R
i
]
=
R
f
+
β
i
(
E
[
R
M
]
−
R
f
)
E[R 
i
​
 ]=R 
f
​
 +β 
i
​
 (E[R 
M
​
 ]−R 
f
​
 )
​
 
where:

E
[
R
i
]
E[R 
i
​
 ]: expected return of asset 
i
i.

R
f
R 
f
​
 : risk-free rate.

E
[
R
M
]
E[R 
M
​
 ]: expected return of the market portfolio.

E
[
R
M
]
−
R
f
E[R 
M
​
 ]−R 
f
​
 : equity market risk premium when the chosen market is equities.

β
i
β 
i
​
 : sensitivity of the asset to market risk.

Beta is defined as:

β
i
=
Cov
⁡
(
R
i
,
R
M
)
Var
⁡
(
R
M
)
β 
i
​
 = 
Var(R 
M
​
 )
Cov(R 
i
​
 ,R 
M
​
 )
​
 
This is not the same as the asset's total volatility.

A stock with beta 0.8 can have substantial company-specific volatility. Beta only measures its covariance with the selected market benchmark relative to that benchmark's variance.

1.3 Why the equation works
The intuition follows from market equilibrium.

Suppose investors can diversify and are choosing efficient portfolios. In equilibrium, the market must offer a consistent reward for taking additional market risk.

For an individual asset:

E
[
R
i
]
−
R
f
=
λ
Cov
⁡
(
R
i
,
R
M
)
E[R 
i
​
 ]−R 
f
​
 =λCov(R 
i
​
 ,R 
M
​
 )
For the market portfolio itself:

E
[
R
M
]
−
R
f
=
λ
Var
⁡
(
R
M
)
E[R 
M
​
 ]−R 
f
​
 =λVar(R 
M
​
 )
Dividing the two expressions yields the CAPM beta relationship.

The key result is that expected excess return is proportional to systematic market exposure, rather than to total standalone risk.

Sharpe's original treatment develops the equilibrium result through investment opportunity curves, borrowing and lending, and the capital-market line. The familiar beta equation is the standard representation of the resulting Sharpe–Lintner framework. 

Wiley Online Library

1.4 Numerical example
Suppose, purely for illustration:

R
f
=
3.5
%
,
E
[
R
M
]
−
R
f
=
5
%
R 
f
​
 =3.5%,E[R 
M
​
 ]−R 
f
​
 =5%
These are hypothetical inputs, not verified November 2026 interest rates or a current equity-market forecast.

Illustrative CAPM Security Market Line

Expected annual return versus market beta

0%
3.75%
7.5%
11.25%
15%
0
0.5
1
1.3
1.5
2
0: CAPM expected return 3.5%
0.5: CAPM expected return 6%
1: CAPM expected return 8.5%
1.3: CAPM expected return 10%
1.5: CAPM expected return 11%
2: CAPM expected return 13.5%
The line is a theoretical illustration, not historical observations or a forward forecast

For a stock with beta of 1.3:

E
[
R
i
]
=
3.5
%
+
1.3
(
5
%
)
=
10.0
%
E[R 
i
​
 ]=3.5%+1.3(5%)=10.0%
The CAPM-implied required annual return is 10%.

But this does not mean the stock is expected to gain 10% over the next year with any particular degree of certainty.

It is an equilibrium benchmark conditional on the assumed risk-free rate and equity risk premium.

If an independently constructed fundamental valuation forecasts a 12% expected annual return, the difference is:

α
i
=
12
%
−
10
%
=
2
%
α 
i
​
 =12%−10%=2%
That 2% is a forecast alpha, not a realized gain or guaranteed trading opportunity. It is only useful if the independent forecast is credible and sufficiently precise.

1.5 The investment implication
CAPM provides two practical ideas.

First, investors can obtain diversified market exposure and adjust their total risk by combining risky market assets with relatively safe assets.

Second, individual securities should be assessed against an appropriate risk-adjusted benchmark, rather than compared only on their raw returns.

However, CAPM does not provide:

A reliable prediction of future market returns.

A rule for when to buy or sell the market.

A method to identify undervalued companies without independent information.

A hedge against market drawdowns.

The model's mathematical elegance should not be confused with evidence that beta alone can successfully select stocks.

2. How to implement it today through Interactive Brokers
2.1 As in the original theory
The classic framework assumes investors can combine a common efficient risky portfolio with risk-free borrowing or lending.

It relies on assumptions including:

Investors evaluate portfolios through expected return and risk.

Investors have sufficiently homogeneous expectations.

There is a common risk-free rate and, in the standard formulation, equivalent borrowing and lending opportunities.

Securities trade in a competitive market without the transaction-cost and tax frictions present in reality.

Investors make decisions over a common investment horizon.

Under these conditions, market equilibrium implies that efficient risk-bearing portfolios are linked to the aggregate market portfolio.

An important nuance from Sharpe's actual text: the paper recognizes that investors need not literally hold identical risky portfolios in every formulation. The relevant efficient portfolios are perfectly positively correlated in the equilibrium construction. 

Wiley Online Library

There is no instruction in the 1964 paper to rebalance weekly, buy high-beta stocks or forecast market direction using technical indicators.

2.2 Modern adaptation A: passive market exposure
For a taxable IBKR retail account, the simplest CAPM-inspired investment is a broadly diversified market portfolio plus a short-duration Treasury allocation.

The theoretical market portfolio includes more than publicly traded equities; global equity ETFs are only approximations.

A practical example:

Illustrative $10,000 portfolio

VT — Global equities

Market-risk sleeve

60%
SGOV — Short Treasuries

Low-risk sleeve

40%
Weighted annual fund expense ratio

0.072%

Approximately $7.20 per year on $10,000, assuming unchanged weights and assets. Excludes trading costs, spreads and taxes. Calculated from the verified VT 0.06% and SGOV 0.09% expense ratios. 
Vanguard Total World Stock ETF
+1
Assuming VT's beta is approximately 1 relative to the selected global equity benchmark, and SGOV's beta is near zero, this portfolio has approximate equity-market beta of 0.6.

That is a useful risk-control interpretation, not an exact CAPM equilibrium portfolio.

SGOV is also not truly risk-free: it has short-duration interest-rate exposure, ETF market-price risk and trading frictions.

For a cash-account investor, I would avoid the borrowing component of the textbook model. Borrowing costs, leverage and the potential for large losses undermine the simplicity that makes this implementation attractive.

2.3 Modern adaptation B: beta-based stock evaluation
CAPM is also useful as a baseline for analyzing individual stocks.

A retail investor can estimate beta using historical returns.

The standard regression is:

R
i
,
t
−
R
f
,
t
=
α
i
+
β
i
(
R
M
,
t
−
R
f
,
t
)
+
ϵ
i
,
t
R 
i,t
​
 −R 
f,t
​
 =α 
i
​
 +β 
i
​
 (R 
M,t
​
 −R 
f,t
​
 )+ϵ 
i,t
​
 
Here, the regression coefficient estimates beta, and the intercept estimates historical Jensen alpha relative to the benchmark.

A practical implementation would use:

Input

Suggested data

Stock returns

Total-return series including dividend adjustments

Market benchmark

VTI or SPY for US-equity-relative risk; VT for a global-equity benchmark

Risk-free proxy

Short-term US Treasury bill rate

Estimation window

2–5 years, with sensitivity testing

Return frequency

Weekly or monthly

Beta estimation

OLS, preferably supplemented by shrinkage or robust estimation

Update frequency

Quarterly for monitoring; after major company restructuring if appropriate

An approximate beta can be calculated from historical return data using Python, a spreadsheet or statistical software.

However, beta estimation and expected-return estimation are different tasks.

A historical regression can measure how closely a stock has moved with a benchmark. It does not reliably establish what the market risk premium will be over the next 12 months.

For stock valuation, independently estimate future cash flows, earnings and valuation multiples, then compare the expected return against the CAPM-implied hurdle rate.

A stock is not attractive merely because its beta is low, nor unattractive merely because its beta is high.

2.4 Position sizing and rebalancing
For passive implementation, determine the equity allocation primarily from risk tolerance and investment horizon.

For individual stocks, use beta as one part of portfolio risk assessment.

For example, with benchmark-relative betas:

β
p
≈
∑
i
w
i
β
i
β 
p
​
 ≈ 
i
∑
​
 w 
i
​
 β 
i
​
 
This can identify excessive market exposure, but it cannot capture idiosyncratic risk or diversification breakdowns.

My suggested routine would be to review beta exposure quarterly and rebalance broad ETFs annually or after meaningful allocation drift. Those are modern practical rules, not claims from the paper.

In a taxable account, avoid realizing short-term gains solely because a historical beta estimate changes modestly.

2.5 Costs and taxes
The same verified IBKR US ETF commission schedules described in Paper A apply: generally $0 for eligible IBKR Lite trades, or the applicable fixed/tiered commissions for IBKR Pro.

The additional practical costs are market-data access where needed, bid–ask spreads, portfolio turnover and capital-gains taxes.

For the passive implementation, a fund's low annual expense ratio is more relevant than minimizing the last few basis points of estimated beta.

For stock-selection applications, taxes can materially reduce any small excess return predicted by a screening model.

For example, a strategy generating a hypothetical 2% annual pre-tax alpha may have little economic value if it requires substantial short-term turnover and incurs trading frictions.

Recommended use at IBKR: Treat CAPM as a baseline portfolio-risk and valuation framework. Do not implement a high-frequency beta-timing strategy based solely on the 1964 theory.

3. Is CAPM still empirically valid in 2025–2026?
This requires a careful distinction:

The market factor matters enormously for explaining realized stock returns. But that does not prove beta alone adequately explains expected stock returns.

A regression of a stock's daily returns on the S&P 500 can show high explanatory power even when the CAPM's pricing restrictions fail.

3.1 Early empirical evidence
Black, Jensen and Scholes (1972), followed by Fama and MacBeth (1973), found evidence consistent with a positive relationship between beta and average returns in early US stock-market samples.

This was supportive of the basic direction of the CAPM prediction.

However, subsequent studies showed that the relationship was substantially flatter than the model predicted.

Fama and French's 1992 paper reports that for their 1963–1990 sample, beta had little independent ability to explain the cross-section of average stock returns, while firm size and book-to-market equity were important. 

Wiley Online Library
+1

3.2 A major negative result: Fama and French (2004)
Their widely cited survey, The Capital Asset Pricing Model: Theory and Evidence, concludes that the empirical record is poor enough to cast serious doubt on CAPM's conventional applications.

This is particularly important for the assumption that a higher-beta stock must offer a proportionately higher expected return.

The critique is not that beta is meaningless. It is that the model's specific equilibrium pricing equation is insufficiently supported by data. 

American Economic Association

3.3 The low-beta anomaly
Frazzini and Pedersen (2014), Betting Against Beta, examined US stocks, 20 international equity markets and several other asset classes.

Their research found that high-beta securities tended to have lower risk-adjusted returns than the basic CAPM would predict.

One explanation is that leverage-constrained investors disproportionately favor high-beta stocks to seek high returns without borrowing directly.

That demand can inflate high-beta valuations and depress their subsequent risk-adjusted returns.

This violates the simple CAPM expectation of a correctly priced linear security market line.

The study's long-low-beta/short-high-beta factor demonstrated positive historical risk-adjusted returns, although it requires leverage, short positions and exposure to funding-liquidity risk. 

DOI
+1

It is not an appropriate direct implementation for a typical small, long-only cash account.

3.4 More recent evidence: conditional CAPM
An especially useful modern result comes from Gormsen and Jensen (2024), Conditional Risk, in the Journal of Financial Economics.

The paper asks whether time-varying market betas, market risk premia and volatility can explain apparent stock-return anomalies.

For the US value factor, the researchers find that controlling for conditional market risk explains approximately:

27%
of its unconditional CAPM alpha

That corresponds to approximately 1.25 annual percentage points in their US 1964–2022 sample.

This is important evidence that beta and the price of risk are not constant, and that conditional risk exposures improve measurement.

But the authors also find that the conditional CAPM remains rejected as a complete explanation of cross-sectional returns. 

nielsgormsen.com

Thus, allowing beta to change improves the model without fully rescuing its pricing predictions.

3.5 What does the research say about 2025–2026 effectiveness?
A 2024 Journal of Financial Economics study by Kan, Wang and Zheng finds that many multifactor asset-pricing models deliver much lower Sharpe ratios out of sample than their in-sample performance suggests.

This warns against assuming that replacing CAPM with additional factors automatically creates a profitable trading strategy. 

IDEAS/RePEc

More recently, Muravyev, Pearson and Pollet (2025), Anomalies and Their Short-Sale Costs, examined 162 asset-pricing anomalies.

Average monthly abnormal return across 162 long–short anomaly portfolios

Before stock-borrow fees

+0.14%
After stock-borrow fees

−0.01%
Published in The Journal of Finance, 2025. These are averages across the particular anomaly sample, not the returns of every factor strategy or a direct CAPM test. 
Wiley Online Library
The finding illustrates a limitation of translating academic asset-pricing anomalies into executable strategies.

Some apparently profitable anomalies become unprofitable after realistic implementation costs, even when their pre-cost relationships remain statistically significant.

3.6 Current assessment
CAPM proposition

Assessment in late 2026

Market-wide risk is an important driver of stock returns

Strong empirical support

Market beta measures a useful component of risk

Strong practical support

Beta alone determines expected returns

Weak empirical support

Higher beta guarantees proportionately higher future returns

Not supported as a reliable empirical rule

CAPM is useful for estimating a baseline cost of equity

Yes, with substantial uncertainty

CAPM alpha is a reliable standalone trading signal

No

A single-factor CAPM is sufficient for evaluating active managers

Generally no

I have not verified an exhaustive US-equity CAPM test whose out-of-sample evaluation runs through November 2026. The strongest recent peer-reviewed evidence cited above uses earlier return periods. Therefore, I would not present a precise 2025–2026 CAPM success rate or alpha decay estimate as established fact.

4. Main flaws and how to improve the model
4.1 Flaw: beta is not sufficient to explain returns
The strongest empirical objection is that characteristics beyond market beta appear to explain expected stock returns.

A practical improvement is to use multifactor models.

For example, the Fama–French five-factor framework adds size, value, profitability and investment:

R
i
−
R
f
=
α
i
+
β
M
M
K
T
+
s
i
S
M
B
+
h
i
H
M
L
+
r
i
R
M
W
+
c
i
C
M
A
+
ϵ
i
R 
i
​
 −R 
f
​
 =
​
  
α 
i
​
 +β 
M
​
 MKT
+s 
i
​
 SMB+h 
i
​
 HML
+r 
i
​
 RMW+c 
i
​
 CMA+ϵ 
i
​
 
​
 
This allows an investor to distinguish general market exposure from returns associated with other characteristics.

The five-factor model improves on the original three-factor model for many tested portfolios, although it has its own empirical limitations and does not include momentum. 

ScienceDirect

Practical recommendation: For evaluating a stock strategy or active portfolio, compare both CAPM alpha and multifactor alpha.

A strategy that earns 5% annual CAPM alpha but no multifactor alpha may simply be compensated for exposure to other recognized factors.

4.2 Flaw: the theoretical market portfolio is unobservable
The CAPM market portfolio theoretically includes all investable risky wealth.

No commonly traded ETF captures private businesses, residential real estate, human capital and every other relevant risky asset.

Richard Roll formalized this issue in his influential 1977 critique.

Testing CAPM with the S&P 500 is therefore a joint test of the model and the chosen benchmark's suitability. 

ScienceDirect

Improvement: Use multiple relevant benchmarks and explicitly state their limitations.

For US stocks, VTI or SPY may be useful market proxies.

For global stock portfolios, VT is broader.

Neither establishes access to the true theoretical market portfolio.

4.3 Flaw: beta and risk premia are time-varying
A stock's exposure to the market can change because of leverage, financial distress, revenue mix or broader economic conditions.

A single five-year historical beta may be stale.

I would estimate beta over multiple windows, compare 1-year and 3-year values, and shrink unusually extreme estimates toward a reasonable benchmark such as 1 where the evidence supports it.

For example:

β
shrunk
=
0.7
β
historical
+
0.3
(
1
)
β 
shrunk
​
 =0.7β 
historical
​
 +0.3(1)
The 70/30 weighting is an illustration, not an empirically universal optimum.

If the raw estimate is 1.6:

β
shrunk
=
1.42
β 
shrunk
​
 =1.42
This reduces sensitivity to noisy estimation, but it cannot guarantee a better forecast.

Conditional models can go further by incorporating market volatility, funding conditions and time-varying expected returns.

4.4 Flaw: beta is not a complete risk measure
Two stocks with identical beta may have completely different downside characteristics.

Consider two hypothetical stocks:

Stock X

Stock Y

Market beta

1.0

1.0

Annualized total volatility

20%

60%

Company-specific risk

Relatively low

Very high

CAPM-implied required return

Same

Same

Under simple CAPM, their expected returns are identical, assuming the same market exposure.

But Stock Y can be substantially more dangerous for a concentrated retail investor.

Improvement: Supplement beta with volatility, maximum drawdown, downside deviation, financial leverage, cash-flow quality and liquidity risk.

For individual holdings, I would not size positions using beta alone.

4.5 Flaw: expected market risk premium is difficult to estimate
Even if beta were known precisely, expected return still depends on an uncertain market risk premium.

Suppose beta is 1.5.

If the assumed equity premium changes from 4% to 6%, the CAPM-implied required return rises by three percentage points.

That is economically substantial.

Improvement: Use a range of assumptions rather than a single point estimate.

For valuation work, perform sensitivity analysis with at least low, central and high market-premium assumptions, and evaluate whether the stock's investment case survives all three.

4.6 Flaw: the model assumes away key investor frictions
Taxes, different borrowing and lending rates, borrowing constraints and transaction costs can all affect investor behavior and equilibrium prices.

For a retail cash account, the most relevant improvements are:

Avoid leverage as the default.

Keep trading frequency low.

Account for realized capital gains when rebalancing.

Favor liquid, diversified and low-expense instruments.

Test any factor tilt after all implementation costs.

These changes will not make CAPM an exact description of real-world pricing, but they make its risk-management applications much more practical.

5. Modern successor papers
There is no single universally accepted asset-pricing model that completely supersedes CAPM.

However, several foundational papers provide substantial improvements or alternative explanations.

Verified paper

Main contribution

Why it matters

Ross (1976), The Arbitrage Theory of Capital Asset Pricing, Journal of Economic Theory

Develops arbitrage pricing theory and a multifactor alternative

Expected returns may reflect multiple systematic sources of risk

Fama & French (1993), Common Risk Factors in the Returns on Stocks and Bonds, Journal of Financial Economics

Introduces the influential stock-market three-factor framework

Adds size and value to the market factor

Carhart (1997), On Persistence in Mutual Fund Performance, Journal of Finance

Popularizes a four-factor performance framework incorporating momentum

Particularly useful for evaluating momentum-driven portfolios and managers

Frazzini & Pedersen (2014), Betting Against Beta, Journal of Financial Economics

Explains beta-related pricing distortions through leverage constraints

Helps explain why higher beta does not necessarily deliver proportionately higher returns

Fama & French (2015), A Five-Factor Asset Pricing Model, Journal of Financial Economics

Adds profitability and investment factors

Widely used extension for research and risk attribution

All five are verifiable publications in established academic journals. 

IDEAS/RePEc
+4

Which successor is most useful?
For an individual investor, I would prioritize different papers depending on the task.

For long-term portfolio investing: CAPM's most useful implication remains diversified market exposure. Buying a broad market ETF does not require implementing a sophisticated five-factor model.

For stock-specific fundamental research: Fama–French five-factor analysis is a stronger starting point for measuring systematic exposures, though it does not replace discounted cash-flow analysis or independent expected-return forecasts.

For evaluating quantitative trading strategies: A factor framework that also includes momentum is particularly valuable. Carhart (1997) remains a foundational reference.

For understanding high-beta stock behavior: Frazzini and Pedersen (2014) is a more directly relevant successor than assuming the original CAPM security market line holds exactly.

A caution: a five-factor regression is primarily a way to explain returns and exposures. It does not imply that purchasing all five factor portfolios will automatically outperform a market index after costs and taxes.

Paper B conclusion
Dimension

Assessment

Foundational theoretical importance

Very strong

Usefulness of market beta for measuring exposure

High

Ability of beta alone to explain expected returns

Weak

Accuracy as a standalone stock-return forecast

Low

Usefulness for valuation and cost-of-equity estimates

Moderate, with sensitivity analysis

Usefulness for managing market exposure

High

Suitability as a standalone trading strategy

Low

Recommended approach: Use CAPM for three specific purposes: measuring portfolio market exposure, providing a baseline required-return estimate, and evaluating whether realized performance is merely compensation for market risk.

For stock selection, supplement it with independent fundamental research and multifactor analysis. For portfolio implementation through IBKR, prefer low-cost diversified market exposure and conservative risk sizing over beta-driven speculation.

The most important practical conclusion from Sharpe's work is not that high-beta stocks should be purchased to obtain higher returns. It is that investors should distinguish compensated systematic market risk from diversifiable risks that needlessly increase portfolio uncertainty.
