# Batch 1 — Claude (Free, Sonnet 5.5 High) 全文

来源：InstaBox 机内 Chromium，claude.ai/chat/64c552ba-2d7c-4c59-8cd9-e77f238dbd3f，2026-11-23，英文提问。
注：Claude 明说未取两篇全文，基于原文知识+标准二手文献；IBKR 费用为其当日查官网。

Two classic papers, analyzed separately

Source note. I did not retrieve the full text of either paper in this conversation, so my account of each rests on my knowledge of the originals plus standard secondary literature. Page-level details are unverified. The IBKR fee details come from IBKR's website, checked today. I did not run searches for 2025–26 academic papers, so "still valid in 2025–26" rests on the literature through roughly 2024 and well-known market episodes. I flag where I'm extrapolating. This is educational, not personalized tax or investment advice.

PAPER A: Markowitz (1952), "Portfolio Selection," Journal of Finance 7(1), 77–91
1. The claim and mechanism

Claim. Maximizing discounted expected return cannot be the investor's rule, because it implies putting everything in the single highest-return security. Real, sensible investors diversify. Markowitz proposes the "expected returns–variance of returns" (E–V) rule: choose among portfolios that offer the highest expected return for a given variance (or the lowest variance for a given expected return).

Math. For weights w (non-negative, summing to 1), expected return μₚ = w′μ and variance σₚ² = w′Σw = ΣᵢΣⱼ wᵢwⱼσᵢⱼ.

Variance depends on covariances, not just on each asset's own risk.
Two assets with 20% volatility each and ρ = 0.5, held 50/50: σₚ = 20% × √0.75 ≈ 17.3%.
Even with infinitely many assets, variance floors at the average covariance. With 20% average volatility and average ρ = 0.3, the floor is about 11%. The law of large numbers does not remove risk because returns are correlated.
The paper makes the point that you need the right kind of diversification, such as across industries with different economic characteristics, not just many names.
The efficient set is the upper-left frontier in (σ, μ) space. The paper develops it geometrically for 3–4 securities, using isomean lines and isovariance ellipses.

What the paper does not contain. It has no risk-free asset (Tobin, 1958), no market-equilibrium argument, and no scalable algorithm (the critical line algorithm is Markowitz 1956). It assumes long-only, fully invested portfolios. It treats the inputs (μ, σ, ρ) as coming from observation plus judgment and does not say how to estimate them.

2. Implementation via IBKR (US taxable account)
As in the paper
Inputs: expected returns, variances and covariances for a set of securities, from data plus judgment.
Solve the long-only quadratic program for the efficient frontier and choose a point on it. The paper offers no formal rule for choosing the point.
No rebalancing rule, no costs and no taxes.
Suggested modern adaptation
Instruments. Use 8–15 low-cost, liquid ETFs, not individual stocks. For example: US total market, developed ex-US, emerging markets, US Treasuries (short and intermediate), TIPS, investment-grade or municipal bonds, REITs, and optionally gold.
Covariance (Σ). Use 5–10 years of daily or monthly returns with a shrinkage estimator (Ledoit–Wolf) or an EWMA blend. Do not use a raw sample covariance.
Expected returns (μ). This is the weak point. Do not extrapolate trailing returns. Instead:
back out equilibrium-implied returns from market weights and then tilt gently (Black–Litterman), or
skip μ entirely and use minimum-variance, risk-parity, or capped equal-weight allocations.
Constraints. Cap each asset at 5–40% and each asset class at a sensible maximum. A turnover or transaction-cost penalty keeps trades small, which is crucial in a taxable account.
Sizing. Dollar position = weight × net asset value, using whole or fractional shares.
Rebalancing. Review quarterly or semi-annually, but trade only when a weight drifts by roughly 5 percentage points (or 25% relative). Direct new contributions and dividends to underweight assets first.
Tooling. Python with the TWS API (ib_async) plus optimizers such as PyPortfolioOpt, Riskfolio-Lib or cvxpy. Manual execution works fine for about 10 positions.
Costs
IBKR Lite charges $0 commission on US-listed stocks and ETFs for US residents, but OTC/pink-sheet stocks and recurring-investment instructions fall under fixed pricing. 
interactivebrokers
IBKR Pro Fixed is $0.005 per share with a $1.00 minimum and a cap of 1% of trade value. Pro Tiered is $0.0005–$0.0035 per share, with rates falling as volume rises and exchange rebates passed through. 
interactivebrokers
interactivebrokers
IBKR notes that rates may change at any time. Check the current schedule before choosing a plan. 
interactivebrokers
ETF expense ratios (about 0.03–0.20% for broad funds) and bid-ask spreads are the real ongoing costs. Execution quality and routing differ between Lite and Pro, so compare them if you trade often.
Taxes (federal; state varies)
Rebalancing can realize gains. Rebalance through cash flows, specify tax lots (IBKR offers lot-matching methods; verify the setting), and harvest losses. Watch the 30-day wash-sale rule across all your accounts, including IRAs.
Qualified dividends and long-term gains get preferential rates, and the 3.8% net investment income tax may apply at higher incomes. Bond-fund interest is ordinary income, so consider municipal or Treasury funds for the bond sleeve (Treasury interest is state-tax exempt).
Physically backed gold ETFs are generally taxed as collectibles (up to 28% on long-term gains). Commodity-futures funds may issue K-1s.
Non-US ETFs can generate foreign tax credits.
3. Is it still valid in 2025–26?

The framework (diversification works through covariance, and risk is a portfolio property) is permanent. Raw mean-variance optimization performs poorly out of sample.

Michaud (1989), Financial Analysts Journal, "The Markowitz Optimization Enigma": optimizers act as "error maximizers," overweighting assets whose inputs are overestimated.
Best & Grauer (1991), Review of Financial Studies: optimal weights are extremely sensitive to the inputs.
Chopra & Ziemba (1993), Journal of Portfolio Management: errors in expected returns do roughly an order of magnitude more damage than errors in variances, and about twice as much as errors in covariances.
DeMiguel, Garlappi & Uppal (2009), Review of Financial Studies: across 14 optimization models, none consistently beat the naive 1/N portfolio out of sample. By their calibration, sample-based mean-variance needs roughly 3,000 months of data with 25 assets to beat 1/N.
Stock–bond correlation instability. In 2022 the US aggregate bond index fell about 13% and the S&P 500 about 18%, so the negative correlation many optimizers had relied on flipped. Briefly in April 2025's tariff shock, Treasuries and equities also sold off together. These are well-known market episodes, not papers I verified.
Correlations rise in crises (Longin & Solnik, 2001, Journal of Finance), exactly when diversification is needed most.
Crowding and decay. There is no clean "decay" measure for optimization itself. Risk-parity and minimum-variance strategies became widely marketed after 2010, and some had sharp drawdowns in 2022. Constrained or shrunk implementations have held up much better than unconstrained ones.
4. Main flaws and improvements
Flaw	Improvement
Parameter explosion: N assets need N means plus N(N+1)/2 covariances. For N = 100 that is 5,150 parameters, while 60 monthly observations make Σ singular.	Shrinkage (Ledoit & Wolf, 2004). A factor structure such as Sharpe's 1963 single-index model cuts the inputs sharply.
Error maximization and corner solutions from noisy μ.	Black–Litterman, resampling, Bayesian shrinkage, and weight caps. Jagannathan & Ma (2003) show that no-short-sale constraints themselves act like shrinkage.
Variance treats upside and downside symmetrically and ignores skewness and fat tails.	CVaR optimization (Rockafellar & Uryasev, 2000) or semivariance. Levy & Markowitz (1979) show mean-variance approximates expected utility well for many utility functions, so the loss is often modest.
Single period, no taxes, no costs, no liabilities.	Add turnover penalties, tax-lot awareness and multi-period or liability-aware design.
Unstable correlations and regime dependence.	Stress-test across regimes. Avoid relying on a stock–bond hedge alone.

Practical upshot: 1/N or capped risk-parity across 8–12 diverse ETFs, with shrunk covariances, captures most of the benefit with far less fragility.

5. Modern successors

No single paper supersedes it, but these materially extend or correct it:

Tobin (1958), Review of Economic Studies: adds the risk-free asset and the separation theorem (Nobel 1981).
Markowitz (1959) book, plus his 1956 critical-line algorithm.
Merton (1972), JFQA: analytic derivation of the efficient frontier.
Black & Litterman (1992), Financial Analysts Journal: the standard fix for the expected-return problem.
Ledoit & Wolf (2004), Journal of Multivariate Analysis: well-conditioned covariance estimation.
DeMiguel et al. (2009): the key empirical benchmark.
López de Prado (2016), Journal of Portfolio Management: Hierarchical Risk Parity, which avoids matrix inversion.

Markowitz shared the 1990 Nobel Prize in economics (with Sharpe and Miller) for this work.

PAPER B: Sharpe (1964), "Capital Asset Prices: A Theory of Market Equilibrium under Conditions of Risk," Journal of Finance 19(3), 425–442

Lintner (1965, Review of Economics and Statistics) and Mossin (1966, Econometrica) derived the same pricing relation independently. Treynor wrote an earlier, unpublished manuscript (1961–62) that is also cited as a precursor.

1. The claim and mechanism

Claim. If everyone chooses mean-variance-efficient portfolios, the market as a whole must hold the market portfolio. This gives a pricing law: only systematic (undiversifiable) risk earns a premium.

Assumptions:

investors are mean-variance optimizers with identical beliefs
single period
unlimited borrowing and lending at one risk-free rate
no taxes or transaction costs
investors are price takers

Math:

With a risk-free asset, every investor holds the same risky tangency portfolio and varies only the lend/borrow mix. The line from the risk-free rate through that portfolio is the Capital Market Line. Market clearing makes the tangency portfolio the value-weighted market.
At the optimum, each asset's excess return per unit of marginal contribution to portfolio variance must be equal. Marginal variance contribution is Cov(Rᵢ, Rₘ). This yields:

E(Rᵢ) − R_f = βᵢ [E(Rₘ) − R_f], where βᵢ = Cov(Rᵢ, Rₘ)/Var(Rₘ).

Idiosyncratic risk is diversified away and unpriced. Sharpe's original notation differs from this modern textbook form.
2. Implementation via IBKR (US taxable account)
As in the paper
Hold the value-weighted portfolio of all risky assets.
Set risk by lending (cash/T-bills) or borrowing at the risk-free rate.
The only inputs are the risk-free rate and your risk tolerance. No forecasts are needed.
Suggested modern adaptation
Instruments.
A global equity ETF (for example VT) or a US/ex-US pair weighted roughly by market cap (US ~60%+, ex-US the remainder).
Bonds and cash via T-bill ETFs, Treasury funds, or Treasuries bought directly on IBKR.
Note that the "true" market portfolio also includes bonds, real estate, private assets and human capital. A stock index is only a proxy (Roll's critique, below).
Sizing. Under mean-variance utility, the risky weight is w = (E[Rₘ] − R_f)/(γσₘ²). With a 4.5% equity premium, 16% volatility and risk aversion γ = 3, w ≈ 59%. At γ = 2 it is about 88%. These inputs are illustrative, not forecasts. Most retail investors simply choose a stock/bond split and don't use leverage.
Leverage (optional, and risky). Margin borrowing exists but costs more than the risk-free lending rate, which breaks the CAPM assumption. Margin interest deductibility is limited to net investment income, and margin calls can force selling at lows. In a taxable account, index futures such as micro E-mini contracts receive 60/40 tax treatment (Section 1256) but are marked to market each year, so this is an advanced route.
Rebalancing. Annually or with ±5-point bands, funded by new cash and dividends where possible. Cap-weighted index funds rebalance themselves.
Costs and taxes. Commissions are as in Paper A: Lite is $0 on US-listed stocks and ETFs for US residents, and Pro Fixed is $0.005 per share, $1.00 minimum, 1% cap. Broad ETF expense ratios run roughly 0.03–0.10%. Taxes: qualified dividends, long-term gains, and T-bill interest taxed federally but not by states. VT and VXUS may generate foreign tax credits. Tax-loss harvest between similar but not "substantially identical" funds. 
interactivebrokers
interactivebrokers
3. Is it still valid in 2025–26?

As a positive theory of the cross-section of returns: no, only weakly. As a practical foundation for passive investing: yes, for different reasons.

Black, Jensen & Scholes (1972): the security market line is too flat. Low-beta stocks earn more, and high-beta stocks less, than CAPM predicts.
Fama & MacBeth (1973), Journal of Political Economy: broadly supportive for 1935–68.
Roll (1977): the theory is untestable in principle because the true market portfolio is unobservable.
Fama & French (1992), Journal of Finance: for 1963–90, beta had little explanatory power once size and book-to-market were included. Fama & French (2004), Journal of Economic Perspectives, concluded that the CAPM's empirical problems probably invalidate its use in applications.
Low-beta/low-volatility anomaly. Frazzini & Pedersen (2014, JFE) explain it with leverage constraints and find large "betting against beta" profits. But Novy-Marx & Velikov (2022, JFE) report that much of the profit shrinks after transaction costs. Ang, Hodrick, Xing & Zhang (2006, JF) document that high idiosyncratic volatility predicts low returns.
Decay and crowding.
McLean & Pontiff (2016, JF) find that anomaly returns fall about 26% out-of-sample and about 58% post-publication.
Hou, Xue & Zhang (2020, RFS) find many anomalies fail to replicate.
Low-volatility ETFs tend to lag cap-weighted indexes in strong bull markets by construction. This is a general property, not a specific 2025–26 figure I verified.
What survived.
The equity premium over bills has been positive in the US since 1964.
Sharpe (1991), "The Arithmetic of Active Management," Financial Analysts Journal: before costs, active investors collectively earn the market return, so after costs they earn less. S&P's SPIVA scorecards have repeatedly shown that the large majority of US active funds underperform their benchmarks over long horizons.
Cap-weighted indexes are now concentrated: the top 10 US stocks are around a third or more of the S&P 500, based on widely reported 2025 figures that I did not re-verify.
4. Main flaws and improvements
Flaw	Improvement
Market portfolio unobservable (Roll).	Use broad global proxies, and treat beta as approximate.
Beta fails to price the cross-section; the SML is flat.	Multi-factor models (below).
Borrowing rate > lending rate, homogeneous beliefs, no taxes.	Black's (1972) zero-beta CAPM; Frazzini & Pedersen's leverage-constraint version.
Single period; ignores skewness, liquidity and labor income.	Merton's ICAPM (1973); co-skewness (Kraus & Litzenberger, 1976); liquidity factors (Pástor & Stambaugh, 2003).
Betas are noisy and drift.	Shrink toward 1. A common rule of thumb is the Blume adjustment: adjusted β ≈ 0.67 × raw + 0.33.
Equity premium puzzle (Mehra & Prescott, 1985): the observed premium is far larger than consumption-based theory implies.	Use valuation-based forward-looking premium estimates rather than fixing it at the historical mean.

For a retail investor, the quantitative takeaway is that CAPM-style cap-weighted investing gives you the market premium cheaply. It does not guarantee that higher beta earns proportionally higher return.

5. Modern successors
Fama & French (1993) three-factor model and (2015) five-factor model: the standard empirical replacements for CAPM (Fama shared the 2013 Nobel).
Carhart (1997), Journal of Finance: adds momentum. Jegadeesh & Titman (1993) document momentum.
Merton (1973), Econometrica: ICAPM.
Ross (1976), Journal of Economic Theory: Arbitrage Pricing Theory.
Breeden (1979), Journal of Financial Economics: consumption CAPM.
Hou, Xue & Zhang (2015), Review of Financial Studies: the q-factor model.

Sharpe shared the 1990 Nobel Prize in economics. CAPM remains the default for teaching, performance benchmarking and corporate cost-of-capital work, but multi-factor models have effectively superseded it in empirical asset pricing.

Closing caveats. Fee schedules, tax rates and thresholds change, so verify them with IBKR and a tax professional before acting. Past evidence, including the studies above, does not guarantee future results.
