# SGOV vs BIL vs BOXX — GPT Plus (ChatGPT, wt yang/Plus, High, 2026-11-22)

Use case asked: defensive/standby cash at IBKR, taxable, on-demand exit, typical holding >=1 week to a few months. Full prompt: sgov-prompt.md

SGOV vs BIL vs BOXX: Best ETF for Parking Trading Cash
Research date: November 21, 2026 | Latest U.S. trading session: November 20, 2026 | Account: Interactive Brokers | Horizon: 1 week to several months

Executive recommendation
For your specific use case—taxable brokerage account, $3,000–$30,000 of standby capital, unpredictable exit dates, and a need to redeploy into stocks quickly—my ranking is:

A horse to bet on | Morning Brew

1. SGOV
First choice
Best balance of safety, liquidity, low expenses, and simplicity.

Direct Treasury exposure, enormous liquidity, a 0.09% expense ratio, and no complicated options-based tax structure.

BIL: SPDR® Bloomberg 1-3 Month T-Bill ETF | State Street Funds

2. BIL
Excellent runner-up; nearly interchangeable operationally.

Also holds Treasury bills directly, with deep trading liquidity and the same currently reported SEC yield as SGOV. Its slightly higher fee and somewhat longer maturity profile give SGOV a narrow preference.

機関投資家向け戦略を個人で買えるETF｜さーよん

3. BOXX
Useful for specialized tax planning, but not my standby-cash default.

Its price-accrual structure is convenient, but the short holding horizon largely eliminates its main federal tax advantage. It introduces options-market, tax-law, and implementation risks without a reliably superior net return.

There are two particularly important findings from the current research:

BOXX now faces a material, explicitly documented tax-policy risk. On September 28, 2026, the IRS released Notice 2026-62, specifically identifying certain box-spread ETF tax strategies for potential challenge or future regulatory action. This is much more relevant than older comparisons of these funds suggest. 

Internal Revenue Service
+1

“Sell and immediately reuse the cash” is not guaranteed in an IBKR cash account. All three ETFs settle T+1. IBKR has cash-account restrictions that can prevent immediate reuse of unsettled proceeds, although it documents a conditional reinvestment exception. ETF selection alone cannot eliminate this operational limitation. 

Interactive Brokers FAQ
+1

1. Verified current fund comparison
The following figures distinguish between actual current yields, backward-looking returns, and estimates.

Metric

SGOV

BIL

BOXX

30-day SEC yield

3.89%

3.89%

Not comparable

Closest BOXX forward yield measure

—

—

4.03% gross

Net expense ratio

0.09%

0.1352%

0.1949%

Gross expense ratio

0.09%

0.1352%

0.2449%

AUM

$119.49B

$50.81B

$14.63B

Average daily trading volume

25.86M

~10.8M

~3.6M

30-day median bid/ask spread

0.01%

0.01%

0.01%

1-year total return (Oct. 31)

3.74%

3.66%

4.07%

Effective duration

0.11 years

~0.10 years

Box maturity ~31 days

Monthly distributions

Yes

Yes

Generally no

Settlement

T+1

T+1

T+1

Source dates: SGOV November 19–20, 2026; BIL November 19, 2026, with secondary-market volume data through November 20; BOXX November 19–20, 2026. One-year total returns are issuer NAV figures through October 31, 2026, including reinvested distributions. Average trading-volume measurement windows vary by source. All reported spreads are recent medians, not guaranteed execution spreads. 
SGOV
+5
A key distinction is that BOXX's 4.03% figure is the issuer's average yield to option expiration before expenses, commissions, and other trading costs, not a standardized SEC yield. Subtracting the 0.1949% net expense ratio gives approximately 3.84% annualized, but this is only an indicative estimate, not a promised investor yield.

By contrast, the reported 3.89% SEC yields for SGOV and BIL are standardized net investment-income measures that already reflect operating expenses. You should not subtract the expense ratios again from those SEC yields.

Thus, the current data do not establish a compelling yield advantage for BOXX.

2. Yield, expenses, and actual returns
The management-fee differences are meaningful over a year, but relatively small over a few weeks.

Annual fee drag on $10,000

SGOV

$9.00

BIL

$13.52

BOXX

$19.49

Annualized fund expenses, not additional charges paid separately. BOXX uses its current waived net expense ratio.
A useful way to compare gross interest capture is to consider the indicative underlying portfolio yields. As of November 19, SGOV reported an underlying yield-to-maturity figure of approximately 4.08%, while BIL reported about 4.07%. Subtracting expenses mechanically gives approximately 3.99% and 3.93%, respectively. BOXX's 4.03% box-spread yield would become approximately 3.84% after its net expense ratio, before additional trading and implementation effects. These are rough forward-looking comparisons, not three identically calculated yields and not substitutes for the standardized SEC yields. 

SGOV
+2

At an underlying rate near 4%, the annual expense ratio consumes approximately 2.2% of gross yield for SGOV, 3.3% for BIL, and 4.8% for BOXX. That favors SGOV over longer holding periods.

Recent realized NAV returns
Period ending Oct. 31, 2026

SGOV

BIL

BOXX

One month

~0.30%

~0.35%

0.38%

Three months

~0.92%

~1.0%

0.97%

One year

3.74%

3.66%

4.07%

Issuer-reported NAV total-return figures, with distributions reinvested. BIL's short-period figures are rounded. They should not be treated as today's forward yield. 
SGOV
+2
BOXX did outperform over the trailing year, so it would be incorrect to dismiss its realized returns simply because its fee is higher. But its past-year return reflects the interest-rate environment over that period; its current gross option yield and the possible tax advantages of future holdings are different questions.

For standby cash, I would favor a dependable, easily understood return over attempting to extract a few basis points of potential excess yield.

3. Mechanism and risk: Are these equally safe?
SGOV and BIL: Treasury-bill exposure
Both primarily hold short-dated U.S. Treasury bills. Their underlying credit exposure is to the U.S. Treasury, with very short maturities.

This does not mean the ETF share price is guaranteed. The ETF is not an FDIC-insured bank deposit, and its trading price can temporarily differ from net asset value. In a rate shock, the holdings can experience small mark-to-market losses.

For example, with an effective duration of approximately 0.10–0.11 years, an instantaneous 1-percentage-point rise in yields would produce an approximate 0.10–0.11% mark-to-market loss, before offsetting interest accrual and other effects.

One correction to the intuitive maturity comparison: BIL's index excludes bills with less than one month remaining, while SGOV's includes them. Nevertheless, BIL's currently reported average maturity is approximately 0.10 years, versus SGOV's reported effective duration of 0.11 years. These are different measures, so it is not justified to assert that SGOV's current portfolio necessarily has lower rate sensitivity merely because its index starts at zero months. 

SGOV
+1

The practical takeaway is that both Treasury funds have extremely low interest-rate sensitivity for your intended holding horizon.

BOXX: A synthetic fixed-income payoff
A box spread combines four option positions at two strike prices and the same expiration.

Simplified box-spread payoff


Illustrative terminal payoff of a properly constructed, fully matched long box. It is not the ETF's market price or NAV path before expiration.
A correctly constructed long box is purchased for less than its predetermined payout at maturity. The difference is the implied financing return. Ideally, the gains and losses of the four option legs offset changes in the underlying stock index or ETF price.

Importantly, BOXX's current holdings are not simply SPX options. Its published holdings include European-style FLEX options linked to SPY and QQQ. That distinction matters for the fund's tax treatment, because the strategy uses options that are not Section 1256 contracts. 

Alpha Architect ETFs
+2

Under normal conditions, the fund is designed to produce a money-market-like return without taking substantial directional exposure to equities. But that is not equivalent to owning Treasury obligations.

Stress-risk comparison
Risk

SGOV / BIL

BOXX

U.S. government credit

Direct

No equivalent direct T-bill holding

Rate changes

Very small NAV sensitivity

Changes market value of unexpired boxes

Market-maker liquidity

Very strong

Strong normally, but dependent on options-based valuation and hedging

Option clearing

Not a primary risk

Relevant

Extreme volatility

Treasury ETF spreads could widen

ETF spreads, option valuations, and hedge-execution costs could all deteriorate

Tax-law uncertainty

Conventional Treasury-fund treatment

Material additional uncertainty

BOXX's options are exchange-traded and cleared through the options-clearing system, not merely unsecured private contracts with a single bank. That reduces bilateral counterparty risk. It does not eliminate clearing-system, operational, valuation, or liquidity risk. 

Alpha Architect ETFs

The most relevant danger is not necessarily that the box permanently loses money because the S&P 500 crashes. A properly matched box should be largely insensitive to the index's terminal price.

Rather, you could be forced to exit during a dislocation, when the ETF's bid price, the fund's estimated NAV, and executable prices for its underlying option portfolio diverge. That is especially relevant to your strategy because your trading signal might fire during a market panic.

Has BOXX actually traded away from NAV?
Yes, although the available data do not establish a major historical BOXX-specific failure.

For example, on November 20, 2026, BOXX reported:

NAV

$119.11
Market close

$119.14
Premium

+0.025%
The $0.03 per-share premium was small, but it represented roughly two to three days of annualized income at the current yield. BOXX also reported 26 premium days and 28 discount days during Q3 2026. Those counts demonstrate that deviations occur, not how severe they became. 

Alpha Architect ETFs

BOXX launched in December 2022, so it has not been tested as a live ETF through March 2020's COVID liquidity shock or the 2008 crisis. A lack of observed catastrophic dislocation in its short history is not proof that none is possible.

My safety ranking is SGOV ≈ BIL, then BOXX. For capital you may need to recover immediately during stressful markets, I place considerable value on the underlying assets being highly liquid Treasury obligations.

4. Taxes: Does BOXX retain an advantage over 1–3 months?
For your holding period, the answer is usually no.

Federal tax treatment
SGOV and BIL generally distribute Treasury income monthly. For U.S. federal income tax purposes, that income is generally taxed at ordinary-income rates.

BOXX typically retains the economic return in its share price. When an investor sells the ETF:

Shares held one year or less generally generate short-term capital gain or loss, with gains taxed at ordinary federal rates.

Shares held more than one year can generally generate long-term capital gains, potentially taxed at preferential rates.

The crucial point is that a three-month BOXX gain does not get the long-term capital-gains rate.

Its potential advantages over a short horizon are mainly deferring recognition until you sell, avoiding regular distribution cash flows, and possibly realizing a capital loss that can be used under applicable tax rules. None necessarily yields a meaningful rate advantage on a profitable three-month investment.

State taxes matter
For U.S. state income tax, the Treasury-derived portion of SGOV and BIL distributions is generally exempt, subject to state-specific qualification and reporting rules.

For the 2025 tax year, the reported U.S. government-obligation percentages were approximately:

Fund

Qualifying percentage of distributions

SGOV

95.14%

BIL

97.26%

Historical 2025 tax-reporting figures, not guaranteed 2026 percentages. Certain states impose additional asset-composition requirements. 
BlackRock
+1
By contrast, gains from selling BOXX shares are generally state-taxable capital gains. Owning BOXX does not make those gains Treasury interest.

There is an important short-horizon wrinkle: selling SGOV or BIL between dividend dates can itself produce a taxable capital gain. That component does not automatically inherit the Treasury-interest state exemption. Therefore, the state-tax benefit is greatest when most of the economic return is realized through qualifying distributions, rather than a sale-price gain.

Quantified example: $10,000 parked for one or three months
Assume a 24% marginal federal rate, a hypothetical 9.3% state income tax rate, a constant SGOV/BIL net yield of 3.89%, and a BOXX net return estimate of 3.8351%. Assume SGOV/BIL returns are distributed and qualify for state exemption at their 2025 reported percentages; BOXX is sold at a short-term gain.

Estimated after-tax earnings, excluding brokerage commissions, spreads and other tax effects

Fund

1 month

3 months

SGOV

$24.49

$73.47

BIL

$24.55

$73.66

BOXX

$21.32

$63.95

On these assumptions, BOXX produces about $9.50 less than SGOV after tax over three months, not more.

This is an illustrative calculation, not a prediction. It slightly overstates the reliability of the SGOV/BIL state-tax benefit because actual entry and exit dates affect how much return is realized as dividends versus price gains.

In a state with no income tax, the three-month illustration narrows substantially:

Fund

After federal tax, 3 months

SGOV / BIL

$73.91

BOXX

$72.87

The difference is approximately $1 per $10,000 over three months.

That is the scale of the economic decision at your intended investment size. A single unfavorable fill can outweigh it.

A new, substantial BOXX tax risk
The September 28, 2026 IRS Notice 2026-62 specifically describes ETFs that use non-Section-1256 box spreads and in-kind redemptions to seek Treasury-like returns without current income recognition.

The IRS and Treasury expressed concern about the tax results of these structures and solicited comments on potential further guidance. This is a targeted regulatory warning, not a final ruling that BOXX's existing shareholder treatment is automatically invalid. Nevertheless, it introduces uncertainty concerning the durability of the fund's tax mechanics. 

Internal Revenue Service
+1

Also, BOXX does not guarantee zero distributions. It paid a taxable capital-gains distribution of approximately $0.29 per share in August 2024, consisting of both short-term and long-term gains. 

Alpha Architect ETFs

For a long-term investor specifically seeking capital-gains treatment, the regulatory concern is significant. For your short-term strategy, it is extra complexity attached to a tax advantage that is already limited.

5. Liquidity, execution, and settlement at IBKR
Ordinary liquidity is adequate for all three
The November 2026 figures show that all three have multi-billion-dollar AUM, millions of shares trading daily, and recent median quoted spreads near one basis point.

At $3,000–$30,000, market capacity is not your binding constraint in normal hours. Your order is tiny relative to typical volume in each ETF.

However, a quoted 0.01% spread is not a guaranteed execution cost. A spread of one basis point costs approximately $1 per $10,000 round trip if buying and selling both cross the spread at otherwise unchanged midprices; commissions, market moves, and adverse slippage are additional.

The shorter your holding period, the more trading friction matters.

Approximate income earned on $10,000 at a 3.89% annual rate

7 days

$7.46
30 days

$31.97
90 days

$95.92
A 0.10% unfavorable execution costs $10 on $10,000—more than a week's expected interest.

I would use marketable limit orders rather than unconditional market orders, particularly during the opening and closing minutes of the trading session. For an automated strategy, inspect the current bid-ask spread and use a reasonable maximum-spread or limit-price rule before exiting. An ETF can be exchange-traded without being instantly executable at a fair price.

Regular U.S. ETF trading hours are 9:30 a.m. to 4:00 p.m. Eastern. Outside regular hours, available sessions, displayed liquidity, and spreads can differ substantially. Do not build a strategy that assumes normal daytime spreads during an overnight signal.

The essential distinction: T+1 settlement versus buying power
All three ETFs use the same ordinary U.S. equity/ETF settlement convention: T+1 business day.

If you sell SGOV Monday, settlement normally occurs Tuesday. The same applies to BIL and BOXX. Selling one rather than another does not change the settlement calendar.

But your real requirement is not withdrawal of settled cash. It is immediate ability to place a stock purchase with the proceeds.

Those are different operations.

Account condition

Can you immediately redeploy sale proceeds?

IBKR margin account, sufficient buying power

Generally yes, subject to margin rules and restrictions

IBKR cash account, sufficient other settled cash

Yes, using the independently settled cash

IBKR cash account, relying on newly sold ETF proceeds

Not guaranteed; depends on IBKR's available-funds rules and any permitted unsettled-proceeds exception

IBKR's published guidance is not perfectly uniform. One FAQ says new opening orders in cash accounts generally rely on settled cash, whereas another describes a conditional exception allowing the purchase of a different security with unsettled proceeds, provided the new position is not sold before the initial sale settles. 

Interactive Brokers FAQ
+1

The SEC's cash-account guidance likewise recognizes that purchasing with unsettled proceeds can be permissible subject to payment and resale restrictions, but brokers may apply stricter controls. 

SEC

Therefore, do not assume a same-day sell-SGOV/buy-stock sequence will always be accepted in your specific IBKR cash account. Check the account's buying power and order preview; do not infer it solely from the ETF's trade value.

If instant redeployment is a hard system requirement, this is the first operational property I would verify before committing to any of the three ETFs.

A margin account can make unsettled proceeds usable for purchases without necessarily requiring an actual margin loan. If purchases and sales settle together and no debit balance arises, borrowing may be avoided. However, margin-account eligibility, account settings, and actual cash balances still matter; this is not a recommendation to use leverage.

Also, IBKR notes that a market buy order can require an extra cash buffer in a cash account, whereas a limit order does not use the same percentage-based market-order buffer. This creates another practical reason to use limits when investing almost all available capital. 

Interactive Brokers FAQ

6. Day-to-day experience: Monthly dividend sawtooth versus BOXX's smooth price
SGOV / BIL: Accrual and distribution


Price builds between distributions and drops roughly by the dividend amount on the ex-dividend date. Schematic, not historical prices.
BOXX: Accrual without routine payouts


Return usually accumulates in NAV and share price, but the path is not guaranteed to be monotonic or linear.
SGOV and BIL typically rise modestly as Treasury interest accrues, then experience a mechanical price adjustment on the ex-dividend date.

For instance, a distribution around $0.33 per share on a roughly $100 ETF creates an apparent daily price decline near 0.33%. This is not ordinarily an investment loss: the investor entitled to the distribution receives a separate cash payment.

If you buy and sell between ex-dividend dates, you generally capture the corresponding price appreciation instead. You do not need to wait for the next monthly dividend to receive the economic benefit of the period you held the ETF.

The main operational wrinkle arises if you own the shares before the ex-dividend date and sell on or after it. The price has already dropped by roughly the distribution amount, but the distribution cash may not arrive until the payment date. A small fraction of your economic value can therefore remain as a dividend receivable rather than immediately reusable trading proceeds.

For $10,000 at current rates, that is often on the order of $30 for a monthly distribution. BOXX's lack of routine monthly payouts avoids this inconvenience, although its own occasional distributions remain possible.

For an ETF held only a week, the main practical questions are whether the sale executes close to fair value and whether the broker makes the proceeds usable. Neither fund requires holding through a distribution date or to the maturity date of the underlying instruments.

7. When I would change the ranking
Circumstance

Recommendation

Reason

Your actual use case: 1 week to 3 months, taxable, $3k–$30k

SGOV

Liquidity and underlying Treasury simplicity dominate

SGOV develops unusually poor spreads or a materially lower verified after-tax yield

Consider BIL

Very close economic substitute with excellent liquidity

Larger position, $100k–$1M+

Still SGOV first among these three

Scale reinforces the value of depth and clean execution; does not inherently justify BOXX

Holding over 1 year, high federal bracket, favorable state-tax situation

Reevaluate BOXX

Preferential long-term capital-gains treatment may outweigh its costs and risks

IRA or other tax-advantaged account

SGOV, then BIL

BOXX loses its principal tax-deferral rationale

High state income-tax jurisdiction

SGOV or BIL

Treasury-derived distributions often have a state-tax advantage

Taxable investor with meaningful capital losses to offset and precise tax planning

BOXX deserves analysis

Capital-gain characterization may be useful, but depends on individual tax circumstances and evolving rules

Signal requires a guaranteed purchase immediately after selling, in an IBKR cash account

None of the three solves settlement by itself

Verify cash-account reuse rules or maintain settled buying power

What about a full-year taxable holding?
Here BOXX becomes more interesting.

Assume BOXX produces 3.8351% before personal taxes, its share appreciation qualifies for long-term capital gains at 15%, and the investor lives in a state without income tax. The approximate after-federal-tax return would be:

3.8351
%
×
(
1
−
0.15
)
≈
3.26
%
.
3.8351%×(1−0.15)≈3.26%.
For SGOV at 3.89%, with ordinary income taxed at 24%:

3.89
%
×
(
1
−
0.24
)
≈
2.96
%
.
3.89%×(1−0.24)≈2.96%.
In that illustrative case, BOXX has a potential 30-basis-point annual after-tax advantage—about $30 per $10,000.

But if the BOXX shares are sold at month 11 rather than after one year, the federal capital-gains rate advantage generally disappears. An investor using BOXX as standby funds cannot reliably schedule the next market entry to occur after the one-year holding threshold.

Moreover, that long-term case still depends on the fund maintaining its intended tax treatment. In light of Notice 2026-62, I would not count the benefit as guaranteed.

8. Final decision for your systematic trading strategy
Recommended defensive asset: SGOV
Rank #1
Use as the default cash-parking ETF, subject to confirming IBKR's same-day redeployment mechanics.

Implementation policy

Enter SGOV when the strategy switches to its defensive state. Exit when the risk-on signal fires, using a marketable limit order with a maximum acceptable spread. Do not wait for a dividend date and do not treat a monthly ex-dividend price decline as a stop-loss event.

If SGOV's executable spread or verified net yield becomes persistently worse than BIL's, use BIL as the direct substitute. I would not introduce BOXX merely to eliminate the monthly dividend sawtooth.

One critical implementation condition: If your strategy absolutely requires all parked capital to become usable for new stock purchases the instant the sell order fills, resolve the IBKR account-settlement question first. Under the more restrictive cash-account treatment, all three ETFs fail that requirement equally. Maintaining a settled-cash reserve or using an appropriately configured account that permits unsettled-proceeds purchases is an operational decision, not a yield decision.

For the fund itself, SGOV wins because its small advantages are aligned with your needs: direct Treasury exposure, low cost, very deep liquidity, straightforward taxation, and minimal complications when exiting unexpectedly. BIL is an exceptionally close runner-up. BOXX is a more specialized instrument whose potential benefits become most compelling precisely when your holding period stops being unpredictable and short.

Final ranking: SGOV > BIL > BOXX.

Primary verification sources: BlackRock SGOV fund data, State Street BIL fund data, Alpha Architect BOXX fund data, IRS Notice 2026-62, and IBKR cash-account buying-power guidance.
