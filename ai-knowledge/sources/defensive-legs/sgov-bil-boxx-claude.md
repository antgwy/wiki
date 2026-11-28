# SGOV vs BIL vs BOXX — Claude (antgwy/Free, Sonnet 5.5 High, 2026-11-22)

Use case asked: defensive/standby cash at IBKR, taxable, on-demand exit, typical holding >=1 week to a few months. Full prompt: sgov-prompt.md

SGOV vs BIL vs BOXX for standby cash: ranked recommendation

First choice: SGOV. Runner-up: BIL. Third: BOXX. For money you may need within weeks, BOXX's one real advantage (long-term capital gains treatment after a year) doesn't apply. Its remaining edge is a small pre-tax yield pickup that state income tax can erase. In exchange you take on a clearinghouse and valuation risk, plus an open IRS question that could be applied retroactively. SGOV and BIL are close to interchangeable. SGOV is slightly cheaper and more liquid.

Snapshot (data as of Nov 13–20, 2026)
	SGOV	BIL	BOXX
30-day SEC yield	3.89% (Nov 19)	3.89% on State Street's page, but Schwab shows 3.80%	Not meaningfully published (see below)
Gross forward yield	4.08% average yield to maturity	about 4.07–4.08%	4.35% average yield to option expiration, before fees (Nov 17)
Expense ratio	0.09%	0.1353%	0.1949% net, 0.2449% gross, waiver running to at least Feb 1, 2027
AUM	$119.5B	about $48.5B	about $14.6B
Avg daily volume	25.9M shares	about 11.5M shares	about 2.4M to 4.1M shares
Median bid/ask spread	0.01%	about 0.01% in State Street's mid-2026 data	0.01 (Nov 17)
Duration	0.11 yrs	about 0.1 yrs	33 days average to option expiry
Distributions	Monthly	Monthly	Designed to pay none 
www.ishares.com
 +19
1. Yield and costs

By my arithmetic (gross yield minus fee), the forward net yields are roughly:

SGOV: about 3.99%, which is about 98% of the gross T-bill yield.
BIL: about 3.94%, which is about 97%.
BOXX: about 4.16%, which is about 102% of the T-bill yield. The box rate sits a bit above T-bill rates, so even after the higher fee it nets out slightly ahead.

Realized results agree with this. To Sep 30, 2026, SGOV's 1-year NAV return was 3.74% and its YTD return was 2.71%. BOXX's NAV returns were 4.00% and 2.87% over the same periods. That is a pre-tax edge of about 15–25 bp a year. Year to date, SGOV is at 3.27% (Nov 19) and BIL at 3.21% (Nov 18), which is about the fee gap. 
www.ishares.com
 +3

Three caveats:

BOXX has a thin and mixed track record against T-bills. Its audited return since inception through Sep 2025 was 4.91% annualized, against 4.99% for its T-bill benchmark. 
summitward
BOXX's "SEC yield" is an accounting artifact. Schwab lists it as negative. Use the yield to option expiration instead, and subtract fees yourself. 
Yahoo Finance
The BOXX waiver runs only to at least Feb 1, 2027. If it lapses, the fee rises about 5 bp.
2. Mechanism and risk

A correction to your premise. BOXX no longer uses SPX index options. It moved over fiscal 2024–2025 to options on SPY, because index options are §1256 contracts that can't be handed over in kind without recognizing gain. The audited holdings are FLEX options on SPY and QQQ, European-style so early assignment can't break the box. That choice is the same in-kind redemption mechanism the IRS notice describes (section 3). 
summitward
summitward

What it is. A box spread pays a fixed amount at expiration, so it behaves like a zero-coupon bond. The equity exposure cancels out, leaving a fixed payoff. The credit exposure is to the OCC clearinghouse, not the US Treasury. Alpha Architect's own deck shows the OCC at S&P AA stable versus AA+ for the US. That is a modest gap and not a "default" risk in any ordinary sense. 
alphaarchitect

Where it differs from T-bill funds.

Valuation: The prospectus warns that some holdings may be valued on factors other than market quotations, more often in turmoil. FLEX options aren't continuously quoted the way T-bills are. 
alphaarchitect
Creations: The fund expects a substantial share of creations to be for cash, which can widen spreads and premiums/discounts. 
alphaarchitect
Stress: In stressed markets, the shares' liquidity may mirror that of the underlying holdings. 
alphaarchitect

Dislocation behavior. I found no documented episode where BOXX traded at a meaningful premium or discount. But it launched in Dec 2022 and has never lived through a 2008 or March 2020 style funding crisis. This part is my inference, not a documented fact. New York Fed research cited in one write-up shows box rates peaking about 130 bp above Treasury rates in Oct 2008. In a flight to quality, T-bill fund NAVs tick up. A box fund's marks could slip instead. With a duration near 0.09 years, a 100 bp widening is only about a 0.1% NAV hit, so this is small but pointed the wrong way. For you the timing is awkward: your exit signal likely fires in equity stress, exactly when option and funding markets are least orderly. 
summitward

Is BOXX's NAV as safe as a T-bill fund? It's smooth and has tracked T-bills closely, but it isn't the same kind of safe. T-bill funds carry sovereign risk. BOXX carries clearinghouse, valuation and tax-law risk.

3. Taxes at your horizon

BOXX's tax advantage disappears under one year. The benefit requires long-term capital gain treatment. At a holding period under a year, the short-term gain rate equals the tax rate on interest income at the highest brackets. What's left is deferral, worth a few dollars unless your hold straddles a year-end. Deferral also isn't guaranteed: BOXX paid a $0.29/share capital gains distribution in Aug 2024. 
advisorperspectives
aol

State tax then cuts against BOXX. Treasury interest is exempt from state tax, and SGOV's distributions were 95.14% exempt for 2025. BOXX's gain is fully state-taxable. 
summitward

Here is my after-tax math for $20,000 held 3 months, 24% federal bracket. For BIL I assumed the same state-exempt share as SGOV, which I did not verify. Divide by about 3 for a 1-month hold.

State income tax	SGOV	BIL	BOXX
0%	~$152	~$150	~$158
5%	~$151	~$149	~$148
9%	~$151	~$149	~$139

Pre-tax inputs are about $199 (SGOV), $197 (BIL) and $208 (BOXX). The gap barely changes with your federal bracket, because it comes from state tax and the pre-tax edge, not from rate arbitrage.

No state income tax: BOXX is ahead by roughly $6 per quarter on $20k, about $25 a year. That is a rounding error.
Any meaningful state income tax: SGOV wins.
Held past a year: the federal long-term edge is real, about 50–60 bp a year for a top-bracket investor, with break-even state rates of roughly 5% to 16% depending on bracket. That isn't your use case. 
summitward

The IRS overhang. Notice 2026-62 (Sept 28, 2026) describes box-spread funds, names no fund, and changes nothing yet. It says future guidance could apply retroactively, and the IRS may challenge such strategies on examination. BOXX's prospectus describes the downside: a deficiency dividend paid to then-current shareholders, and shareholders potentially owing back taxes, penalties and interest. The comment deadline was Oct 28. I found no proposed rule since then. I leaned on law-firm and tax-press summaries plus one detailed independent write-up, and did not read the notice PDF itself. 
BOXX After IRS Notice 2026-62: What Changed and Who Should Still Buy
 +2

One exception that matters for a trader. If your strategy has net realized capital losses or carryforwards, BOXX's gain, even short-term, is a capital gain those losses can absorb. SGOV/BIL dividends are ordinary income and can't be absorbed that way. That is the one scenario where BOXX can win at short horizons. It assumes the capital-gain treatment survives.

4. Liquidity and trading

All three are deep enough that $5k–$50k is trivial.

Cost: SGOV and BOXX both show a ~1-cent spread. On $20k that's about $2 crossing the spread once, plus roughly $1–2 per ticket in IBKR commissions (verify your plan).
Break-even: one day of SGOV income on $20k is about $2.14, while a round trip costs roughly $4. You break even after about 2–3 days, and a one-week hold is comfortably positive.
Execution: use limit orders and avoid the first and last minutes. Extended-hours trading is possible on IBKR, but spreads are wider.
Settlement: ETF sales settle T+1 for all three, so there is no difference in when proceeds become spendable. In a margin account, proceeds are available for new purchases immediately. In a cash account, check IBKR's unsettled-cash rules.
Capacity: SGOV trades roughly $2.6B a day versus roughly $0.3–0.5B for BOXX, so SGOV has the most headroom if you scale up.
5. Day-to-day practicality

Price stability. All three have near-zero duration, so a 100 bp rate shock moves NAV about 0.1%. SGOV's 52-week NAV range is only $100.27–$100.74. 
ishares

The dividend sawtooth (SGOV/BIL). SGOV's Nov 2 ex-date distribution was about $0.329, with payment on Nov 5. NAV drops by about that amount (~0.33%) on the ex-date and then re-accrues about 1 cent a day. 
ishares

Backtests: make sure your signal engine and P&L use total-return adjusted prices. Otherwise you'll book a fake 0.3% drawdown every month.
Cash timing: the dividend arrives a few days after the ex-date. If your signal fires in that gap, that ~0.3% isn't spendable yet.
Holding through the ex-date: you get the dividend as ordinary income and a price drop that roughly offsets it as a short-term capital loss.

Selling after only a week. If no ex-date falls in your window, you collect the interest as price appreciation. That is taxed as a short-term capital gain rather than state-exempt dividend income. The dollar effect is negligible.

BOXX. It accrues about 1.4 cents a day and has no ex-date mechanics, which is cleaner for a systematic strategy. The exception is the surprise-distribution tail described in section 3.

Ranking and when I'd switch
SGOV. It has the lowest fee, the most liquidity, Treasury backing, state-exempt interest and no tax-law question.
BIL. It costs about 4.5 bp more, roughly $9 a year per $20k, and is otherwise equivalent. Treat it as a contingency pick, for example if SGOV's spread ever misbehaves.
BOXX. It adds risk and complexity without delivering its tax benefit at your horizon.

I'd reconsider BOXX if:

You'd reliably hold more than a year, ideally several. You're also in a top bracket with little or no state income tax, and the amount is big enough that 50–60 bp a year matters. Size it as a minority position and check the status of Notice 2026-62 first.
You have large capital loss carryforwards or your strategy produces net capital losses.

I'd stay with SGOV or BIL if:

The account is tax-advantaged. BOXX has no tax purpose there.
Your state taxes income meaningfully.
Rates fall materially. The tax arbitrage shrinks and fees dominate.
The IRS moves toward a rule on box-spread funds.

Larger amounts. At several hundred thousand dollars or more, SGOV's liquidity still holds up. At that size it's also worth comparing direct T-bills, which have no expense ratio.

Data caveats. BIL's SEC yield differs by source and date, so treat BIL and SGOV as equal within about 10 bp. Some BOXX figures come from third-party data pages. This isn't tax advice, and a CPA should confirm anything involving your specific state and loss position.