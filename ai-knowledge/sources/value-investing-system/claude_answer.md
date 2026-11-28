# Claude answer — "good company, fallen a lot, looks cheap" value-investing losses

- Source: Claude (account antgwy · Free plan, as displayed), model Sonnet 5.5 Medium (as displayed in the UI), Chat mode
- Sent: 2026-11-19 03:22:39 (Asia/Shanghai) / 2026-11-18 19:22:39 UTC; answer complete by ~03:25 (Asia/Shanghai), in one response, no "continue" needed
- Thinking duration: no numeric duration displayed by the Claude UI (activity labels shown: "Deciding whether to run a web search", "Questioning whether the loss-recovery claims hold up")
- Conversation: claude.ai/chat/e23c0cc5-7eae-4e08-8d0a-ef5a06ea90cf (title: Investment framework and caveats)
- Question file: PROMPT_EN.md prompt body (sent verbatim; Claude UI converted the long paste to a PASTED attachment)
- Body characters: 14140 (full-page copy via Ctrl+A/Ctrl+C; raw page copy in claude_reply_raw.txt)
- Quota note: no free-limit banner appeared before or after this answer.

---

Caveats: I’m not a financial advisor, and I haven’t verified the prices in the post. I’m treating them as stated. Everything below is a framework to adapt to your own situation and risk tolerance, not a recommendation on any specific security.

First, what the six cases actually show

Before accepting the Munger diagnosis, look at the data:

Several of these weren’t “fell a lot” purchases. Nvidia ($190 to $180) is a 5% dip. Tencent (476 to 400) is about 16%. Goldman (700 to 600) is about 14%. Those are ordinary fluctuations in high-volatility stocks, not margins of safety. The investor was buying near highs while believing he was buying cheap, which is a worse error than anchoring on a past peak.
The outcomes are of very different severity. Goldman -10% and Nvidia -20% are within normal volatility. Tencent at -6% over 8 years is a flat result, which is an opportunity-cost problem, not a permanent loss. Alibaba -58%, Zijin -35% and CATL -30% are the real damage.
The sample is selected on the outcome. These are the losers. Nobody posts the dip-buys that worked. The post can’t tell you whether the method has negative expected value.
It’s one factor bet, not six. China internet, EVs, a copper and gold miner, AI capex and an investment bank are all high-beta, sentiment-sensitive, cyclical-or-narrative-driven exposures. Six correlated bets behave like one or two.
Position size is missing from the story, and it’s the variable that determines whether this was an annoyance or a disaster.
1. The coping playbook

Step 1: Triage the portfolio, not the stocks. Compute your exposure by cluster (China tech, cyclicals, AI, financials), not by ticker. Estimate the loss if each cluster falls another 40%. If that number would force you to sell or change your life, you’re oversized, whatever the “quality” of the businesses.

Step 2: Separate luck, process and sizing. For each loss, ask:

Did the thesis variable I relied on actually break? (Process or cognition problem.)
Was the thesis fine, but the price I paid already embedded optimism? (Valuation problem.)
Was the thesis and price reasonable, but I put too much in? (Sizing problem.)
Was it just volatility? (Noise. Do nothing.)

Step 3: Decompose each return. Return = change in EPS + change in multiple + dividends and buybacks. This is the most useful diagnostic you can run:

EPS rose but the multiple fell (Tencent-style): you paid for sentiment, not for a business that failed.
EPS fell: your thesis was wrong.
The multiple was high at purchase: you weren’t buying cheap.

Step 4: Re-underwrite every holding as if you held cash (see Section 4).

Step 5: Adopt a core/satellite structure. Put most of your capital in low-cost diversified index funds (or the dividend and quality holdings you trust) and cap individual “hard” stocks as a satellite. This is where I disagree with the radical commenter’s “don’t trust passive”: the evidence favors index funds against most active managers, and a core means your stock-picking mistakes can’t be fatal.

Step 6: Keep a decision journal. Before each buy, write the thesis, the reference class, what would prove you wrong, and the position size. Review it at fixed intervals. Don’t revenge-trade or swing to the opposite extreme after a drawdown.

2. Where Munger is right, where he overstates, and where the radical view fails

Where the critique is correct:

Anchoring on a past high is real. A discount to the peak says nothing about value.
Low forward P/E on peak cyclical earnings is a classic trap.
Macro narratives (EVs, AI, China recovery) can be true while shareholders earn little. Industry growth and industry profits are different things.
Checkbox investing (buyback, #1 share, “moat”) without inversion is a real failure mode.

Where it overstates or is hindsight:

It’s unfalsifiable. You can generate a list of five plausible risks for any company, including the banks and utilities the radical commenter prefers. Inversion only helps if you assess which risks are priced and which are observable early. Listing them afterward proves nothing.
The recoveries do matter. You note that Tencent, Nvidia and Zijin later recovered. If so, the specific claim in point 3 (earnings halve, PE doubles) didn’t play out for at least some of them. That doesn’t vindicate the purchases. A decision is judged by its expected value at the time, and by whether the investor survived to see the recovery. It does show that “your cognition was flawed” is too strong. For those names the flaws were more likely sizing, holding period and the temptation to sell at the lows.
“Too hard” is usable only if operationalized. As a rule it can become an excuse never to own technology or cyclicals, which is where much of the market’s return has come from. Make it quantitative (Section 3, item 2). Notably, Munger-associated vehicles themselves held BYD and Alibaba, which are not simple businesses.
“Would I bet my entire net worth?” is the wrong standard. Nothing passes that test. The practical answer for an ordinary investor is diversification and position sizing, not a search for certainty. Also, certainty is priced, and the price you pay still matters. Pure “buy certainty” can mean paying a high multiple for quality.
“Cut the watchlist by 80%” doesn’t address the problem. The length of the watchlist isn’t the issue. The buy criteria are.

Where the radical comment is wrong:

Banks and utilities carry their own risks: credit quality, margin compression, regulation, rate sensitivity and dividend cuts. High yield can be a value trap too.
His own account contradicts the rule. He says Zijin wiped out his other gains, meaning he held a hot cyclical anyway, and probably at a size that mattered. The lesson is about sizing and valuation, not about avoiding categories.
“Don’t imagine the future” is impossible. Every valuation embeds forecasts. The skill is bounding them honestly.
“Don’t trust funds or passive investing” is poor advice for an ordinary investor, as noted above.
His recent success in dividend banks is also an outcome, not proof of method.
3. Pre-buy tests for each flaw

1. De-anchoring the valuation

Run a reverse DCF: what growth, margins and reinvestment does today’s price imply? Judge whether those assumptions are conservative.
Compute earnings power value (current normalized earnings, no growth, divided by your required return) and compare it to the price. Paying meaningfully above it means you’re paying for growth.
Compare free-cash-flow yield to the long-term government bond yield and your required return.
Ask: “If this stock had no price history and I saw only today’s financials and price, would I buy it?”
Require a margin of safety (for example 25-30%) against a conservative base-case value, not against the peak. Ignore the drawdown figure entirely.

2. Deciding “too hard”

Write the one or two variables that determine cash flows in five years (for Tencent, game approvals and ad growth; for CATL, per-kWh margin and technology route; for Nvidia, customer capex and share).
Build bear/base/bull values with probabilities. If you can’t write them in a page, it’s too hard.
If the bear-to-bull range is very wide (say, bear value less than a third of bull) and you can’t judge the odds, pass or cap the position at a small size.
Use the reference class: what fraction of leaders in this industry ten years ago are still leaders now? High turnover means a higher bar.
“Too hard” means “I can’t bound the outcome range.” It doesn’t mean “I don’t like the sector.” Hard-but-bounded names can be small satellite positions.

3. Normalizing cyclical earnings

Use 7-10 year average earnings or through-cycle margins. Don’t use trailing or forward peak EPS.
For miners, value at a mid-cycle commodity price (for example the cost-curve marginal price or a long-run average) and ask what the company earns there.
Check where current margins sit in their own history. Top-quartile margins mean assume mean reversion. A low P/E at a margin peak is a warning, not a bargain.
For Nvidia-type cases, treat revenue as customer capex times share. Look at hyperscaler capex as a share of their operating cash flow, and model a flat or declining capex scenario.
For Goldman-type financials, use price to tangible book against through-cycle return on tangible equity.

4. Narrative versus cash flow

Return on invested capital versus cost of capital, both the level and the incremental return on new investment.
Cumulative free cash flow over five years versus cumulative net income (conversion above roughly 80% is reassuring). Revenue growth with negative cumulative FCF is narrative.
Industry profit pool: is the company capturing the profit growth, or is competition (price wars, capacity expansion) transferring it to customers? Watch gross margin trend and capacity utilization.
Net shareholder yield: buybacks minus stock compensation and dilution, plus dividends. Announced buybacks are not net buybacks.

5. Inversion

Run a pre-mortem: assume the stock is down 50% in three years and write the five likeliest causes with rough probabilities.
For each cause, name a leading indicator you can observe early (market share, margin, capex guidance, regulatory notices) and a pre-committed action.
Do the same at portfolio level: which single event (China regulation, AI capex cut, rate shock, commodity drop) hits three of your holdings at once?
4. What to do with existing holdings

Decide by evidence, not price. The framework is: would I buy this today with new cash, at this size, given what I now know? If not, why do I hold it? (Sunk cost and taxes are real but secondary considerations.)

Action	Evidence that supports it
Hold	Thesis variables intact or improving; normalized earnings and FCF stable or growing; price at or below conservative value; position within its cap.
Add	Fundamentals unchanged or better while price fell; price now offers a margin of safety against normalized value; position below target size; the add is pre-planned, not a reaction to pain.
Trim	Position above its cap or cluster limit; price now above normalized value; a thesis variable weakened but not broken; better use of the capital.
Exit	A pre-written kill criterion has been hit (for example, share and margin both deteriorating for several quarters, capital allocation or accounting breach); the thesis can no longer be stated; or you’ve learned the business was outside what you can bound.

What to check for each (conditions only, not recommendations):

Tencent: gaming and ad revenue growth, regulatory posture, free cash flow, net buyback pace.
CATL: per-kWh gross margin, capacity utilization, share trend, technology-route risk, industry pricing.
Alibaba: cloud growth and margin, core commerce take rate versus competitors, free cash flow after new investment programs.
Zijin: price versus value at mid-cycle copper and gold, unit costs, production growth. If it has recovered strongly, test whether today’s price embeds peak metal prices.
Nvidia: hyperscaler capex plans, gross margin, customer concentration, in-house chip efforts.
Goldman: through-cycle return on tangible equity, trading and banking revenue mix, price to tangible book.

A review trigger at -25% should force a re-underwrite, not a sale.

5. Sizing, staging and waiting

Sizing

Set a per-position cap by how hard the business is: perhaps 5% for hard names (tech, cyclicals, China), more only for bounded, easy ones.
Set a cluster cap (for example 20-25% for all correlated holdings combined).
Size by plausible loss: if a stock can realistically fall 55%, a 5% position risks about 2.75% of the portfolio.
A rough illustration with your six: their average loss in the post is about -26%. At 5% each (30% of the portfolio) that’s roughly an 8% hit. Painful, survivable, and probably far smaller than what happened to him if he held 15-25% each.

Staging

Split the buy into three tranches, but gate the later ones on evidence (for example, two earnings reports confirming the thesis, or a price decline with fundamentals unchanged), not on price alone.
Honest caveat: staging only modestly reduces loss in a persistent decline. For Alibaba, equal-dollar buys at $150, $110 and $63 give an average cost near $95. The loss at $63 is about 34% instead of 58% on the same dollars. That’s better, but only because you bought more at the low. If the thesis had been broken you would also have added to a loser, which is why the evidence gate matters.

Waiting rules

After a large fall, wait for stabilization (for example, two earnings reports, or no new lows for several months) before reaching full size. This costs some upside (you’d have bought Nvidia or Tencent higher) but cuts down on catching falling knives. It’s a heuristic, not a law.
Use limit prices tied to conservative value, and accept holding cash when nothing qualifies.
Add a time stop: if after two to three years neither the thesis nor the price has progressed, reassess opportunity cost.
Top five changes, ranked by impact
Position-size and cluster caps. This is the biggest lever, requires no forecasting skill, and is what converts the post’s losses from tolerable to catastrophic or not.
Written thesis, kill criteria and leading indicators before buying. This replaces price-based reactions with evidence-based ones, and is the practical form of inversion.
Value on normalized earnings and a reverse DCF. This fixes anchoring, cyclical peak P/E and the “cheap” mistake in one step.
Evidence-gated staging and cooling-off periods. They reduce the cost of being early without needing perfect timing.
A core of diversified index funds, with “hard” stocks as a capped satellite and a scenario-width test for “too hard”. This lets you keep exposure to technology and cyclicals without letting any one mistake define your results.

The overall verdict: the evidence points less to “flawed cognition” than to mixing three problems: dip-buying that wasn’t really cheap, correlated concentration, and no evidence-based rules for adding, holding or exiting. Fixing process and sizing matters far more than shrinking the circle of competence to dividend stocks.
