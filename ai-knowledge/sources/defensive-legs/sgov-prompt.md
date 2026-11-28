New question, please research and answer in detail.

I need to choose ONE cash-parking vehicle for the defensive / standby leg of a systematic trading strategy at a US brokerage account (Interactive Brokers). Compare SGOV vs BIL vs BOXX and give me a clear ranked recommendation.

The use case (this is what the recommendation must be optimized for):
- This is standby money: it must be available on demand. When a trading signal fires I need to sell it and immediately use the proceeds to buy stocks - no lock-up, no early-withdrawal penalty, no notice period.
- Typical holding period: at least one week, often a few weeks to a few months, occasionally longer, but I cannot commit to holding a year or more.
- Account: taxable US brokerage account (IBKR), amount in the range of a few thousand to a few tens of thousands of US dollars.

Please verify the CURRENT figures yourself (SEC yield, expense ratio, AUM, average volume / bid-ask spread) rather than relying on stale numbers, and cover at least:
1. Current yield and costs: 30-day SEC yield (or the closest equivalent for BOXX), recent realized returns, expense ratios (roughly SGOV ~0.09%, BIL ~0.14%, BOXX ~0.19% - verify), and how much of the gross T-bill yield each fund actually delivers.
2. Mechanism and risk: SGOV and BIL hold Treasury bills directly. BOXX instead replicates T-bill returns using box-spread options on the S&P 500 index (SPX). Explain what that means in practice: counterparty / options-structure risk, behaviour in an extreme market dislocation (spread widening, liquidity, any historical premium/discount episodes), and whether BOXX's NAV progression is as safe as an actual T-bill fund.
3. Distributions and taxes: SGOV/BIL pay monthly distributions taxed as ordinary income at the federal level, with the Treasury-derived portion generally exempt from state income tax. BOXX pays no distributions - gains accumulate in the price, and holdings over one year can qualify for long-term capital gains rates. BUT my typical holding period here is only weeks to a few months: how much of BOXX's tax advantage actually survives at that horizon? Quantify the practical tax difference between the three for a short (e.g. 1-3 month) holding, if you can.
4. Liquidity and trading: AUM, typical bid-ask spreads and trading costs, market hours behaviour, and settlement - after I sell, is there any difference in when the cash becomes usable to buy stocks (T+1)?
5. Day-to-day practicality of "park and pull out anytime": price stability / effective duration (all near zero?), BOXX's near-linear price accrual pattern vs the monthly dividend sawtooth of SGOV/BIL (ex-dividend price drops and record-date timing when selling mid-cycle), and any gotchas when selling after only a week.

Conclusion I need: a first choice and a runner-up FOR THIS SPECIFIC USE CASE (at least one week, exit at any time), plus the conditions under which you would switch the recommendation - e.g. much larger amounts, holding period stretching beyond a year, or a tax-advantaged account instead of a taxable one. Be specific and critical; do not just list pros and cons without committing to a ranking.
