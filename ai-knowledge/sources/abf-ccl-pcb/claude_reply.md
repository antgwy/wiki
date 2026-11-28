# Claude reply — ABF / CCL / PCB stock selection

- Account / tier: antgwy · Free plan, Sonnet 5.5, Effort Medium
- Sent: 2026-11-16 06:45 (Asia/Shanghai)
- Completed: 2026-11-16 ~06:49 (Asia/Shanghai)
- Body characters: 16126 (verbatim copy via response Copy button, incl. opening line)
- Conversation title: ABF, CCL, and PCB watchlist
- Conversation ID: b700cbb6-379b-490a-9496-548a8e89f17a
- Question file: question_en.txt (sent verbatim as pasted attachment)

---

I'll start by checking what has changed since Nov 2, then verify the names and price baselines.

# ABF / CCL / PCB watchlist, priced to the Fri 2026-11-13 close

Tags: **[F]** reported fact, **[E]** market or analyst expectation, **[J]** my judgment. Every figure is dated and source-typed. N/A means I could not verify it.

## 0. Has the bottleneck changed since Nov 2?

**The physical bottleneck has not eased. It has deepened and spread, but the equity regime has broken.** That second part is new and changes how the watchlist should be used.

**Physical evidence, no easing:**
- **ABF substrates:** Ibiden raised FY guidance a second time on Oct 29. It now guides to revenue of ¥565B (+36%) and operating profit of ¥133B (+114%) [F, company release via press]. Its president said capacity is expanding but remains far short of customer demand, and that IC substrates could become the bottleneck for chip production.
- **Taiwan substrate makers:** Unimicron and Kinsus posted a seventh straight month of record revenue in October, up 67.6% and 49% year on year respectively [F, monthly filings via press].
- **Materials gap:** Unimicron's chairman said on Oct 20 that some equipment lead times have reached 30 months. TrendForce headlined a roughly 20% material gap in 2027 [E, trade press].
- **T-glass:** estimates of the 2026 gap run from about 20% to over 40% depending on source [E, low consistency]. Nittobo holds roughly 90% of T-glass.
- **Spread to new links:** PCB orders that once took two or three weeks now face waits of about 20 weeks, and price hikes have cascaded from CCL and fiberglass cloth down to drill bits and consumables [F, trade press, 4 days old]. This is wider than the "electronic cloth tight" framing of Nov 2: consumables and equipment are now constrained.
- **Single-source flag:** a Nov 9 report that Nittobo is adding ¥20B for a 3.6× capacity expansion comes from one secondary blog. I could not confirm it in a primary release. If true, it is the first real sign of a supply response, but it would still be a 2027+ event.

**What did change (equities, not shortages):**
1. **Earnings day for TTM, Oct 22:** TTM fell 27.7% despite a record quarter, on a soft Q4 outlook and signs of project delays. Commentary also pointed to an expanding debt load.
2. **A-share PCB/CCL collapse:** The PCB sector fell 48.57% from Jul 1 to Nov 11, with core names down 40–60%. Nov 11 produced a limit-up rebound.
3. **Nov 13 relapse:** Wus Printed Circuit (沪电), Shengyi (生益), Shennan Circuits (深南) and Kingboard Electronics (景旺) all closed limit-down; the component index fell 8.55% and glass-fiber 6.07% [F, A-share close].
4. **The macro trigger:** Jensen Huang resigned as Nvidia CEO on Nov 12. Nvidia fell another 2.01% on Friday, closing below $4T market cap for the first time since July 2025, with a sixth straight weekly decline. Nvidia reports on Tue Nov 17 after the close; options imply about ±10.6%.
5. **Rates:** Market-implied odds of a Dec 9 Fed hike were above 65% as of Nov 9 [E, a snapshot; verify on CME FedWatch].
6. **Duration debate:** Chinese glass-cloth capacity additions (Jushi, Sinoma, International Composite) are the core disagreement, and several CCL small caps have already risen 10× [F, trade commentary].

**[J] Bottom line:** the Nov 2 thesis (a materials and substrate bottleneck) is intact and stronger on volume and price evidence. The "do not chase extended names" constraint has mostly flipped. Most of this space is now 40–67% off its highs, so the risk is catching falling knives into two binary events (Nov 17 NVDA, Dec 9 FOMC), not chasing.

## 1. Value-chain map

| Link | Bottleneck severity | Pricing power | Main global players | Who captures the money first |
|---|---|---|---|---|
| **Upstream: T-glass / low-Dk cloth, HVLP copper foil, ABF film** | Highest. T-glass gap about 20–40% in 2026 and about 25% in 2027 [E]. HVLP4 copper foil gap of 1,500 t in 2026 and 2,500 t in 2027 [E] | Very high. JPMorgan cites glass-cloth prices up more than 100% YTD [E]. ABF film is a near-monopoly (share N/A) | Nittobo, Asahi Kasei, Taiwan Glass, Fulltech, Jushi/Sinoma/Honghe (CN); Ajinomoto (ABF film); Mitsui Kinzoku, Co-Tech (foil) | **First.** It is the true choke point. The risk is the lagged supply response |
| **CCL** | Tight. Advanced laminate lead times up to 140 days [F, trade] | High. Nan Ya Plastics issued a 20–25% CCL/prepreg notice; Resonac/MGC raised prices by more than 30% [F, press] | Shengyi, EMC, TUC, Kingboard, Nan Ya Plastics, Resonac, MGC, Panasonic | **Second.** Pass-through is smooth for leaders |
| **ABF / IC substrates** | Tight into 2027. Equipment lead times up to 30 months [F] | Rising. ABF/BT prices up about 3–7% per quarter in 2026, with more selective hikes to large customers [E] | Ibiden, Unimicron, Nan Ya PCB, Kinsus, SEMCO, AT&S (Shinko now private; verify) | **Third, with the longest duration.** Capacity is slow and capex-heavy |
| **High-layer PCB / HDI / switch boards** | Moderate to tight. Constrained by materials, not board capacity | Weakest. PCB makers are price-takers on CCL; margin depends on contract pass-through | Wus, Shennan, Victory Giant (CN), TTM (US), Gold Circuit, Zhen Ding | **Last.** TTM's Q3 shows record margins, but the stock still de-rated on leverage |

## 2. US main list

**There is no pure ABF play listed in the US.** TTM is a PCB maker; Rogers is a specialty-laminate maker. The US list is only two real names, and I will not pad it.

| Ticker | Company | Chain link | Purity / exposure | Liquidity / scale | Why now | Next 4–8 wks | Trigger | Invalidation | Main risks |
|---|---|---|---|---|---|---|---|---|---|
| **TTMI** (Nasdaq) | TTM Technologies | High-layer PCB; AI/networking boards | **Partial exposure.** Data center and networking was 41% of Q3 revenue; ABF substrate share N/A | $74.08 close Nov 13 [F, aggregator]; about $7.8B cap; about 3.9M shares traded; IV30 88% | Q3 record, FY27 prelim guide, 65–67% below high | NVDA Nov 17; FOMC Dec 9; closings of ILFA and UK deals expected Q4 | See case | See case | Leverage, DC&N shortfall, M&A, high beta |
| **ROG** (NYSE) | Rogers Corp | Specialty RF/high-frequency laminates | **Partial / small.** Not an M7–M9 AI-server CCL supplier. AI share of sales N/A | About $128 (Nov 10, Benzinga); Nov 13 close N/A; about $2.3B cap | Margin recovery; AI chip-cooling/signal products still in customer testing | None identified | See case | See case | AI optionality is unproven |

**TTMI case (3–5 lines)**
- **Fact:** Q3 revenue was $1,203.9M (+60%) with non-GAAP EPS of $1.46; Q4 guidance is $1.42–1.44B and $1.77–1.83; FY26 guidance is $4.47–4.49B and $4.97–5.03; preliminary FY27 is $6.5–6.75B and $8.10–8.90.
- **Valuation (my arithmetic):** about 14.8× the FY26 EPS midpoint and about 8.7× the FY27 midpoint. The FY27 figure includes acquisitions and financing, so it overstates organic earnings.
- **Fact:** Net leverage was 2.8× pro forma at Sep 30. A further $400M capex plan was announced Oct 12.
- **Trigger [J]:** after the Nov 17 print, two or more daily closes back above about $80 (the Nov 11 close was $78.70), on volume above the non-earnings 20-day average, with a higher low than the Nov 10 intraday low of $69.26.
- **Invalidation [J]:** a close below $69, or disclosure that data-center shortfalls extend into Q1.

**⚠ Major risk (flagged separately):** an analyst on the call said the data center division missed its internal Q3 target by about 10%. Reports conflict on free cash flow: the company's summary shows positive FCF of $74.8M, while one outlet called it negative. Also, GAAP EPS of $0.79 sits far below non-GAAP $1.46 (reconciliation N/A).

**Methodology fields for TTMI:**
- **Short interest:** 3.4M shares, 3.3% of float, 2.0 days to cover as of Sep 30 (about 6 weeks stale). That is not squeeze fuel.
- **Options:** Nov 13 single-leg volume was 526 calls versus 883 puts against a 7,148 average. There is no unusual call activity.
- **Volume absorption:** a clean ex-earnings baseline is N/A.

**ROG case (3–5 lines)**
- **Fact:** Q3 sales were $236.1M against a $238M estimate; adjusted EPS was $1.39 against $1.19 expected; Q4 guidance is $215–225M and $0.90–1.10.
- **Judgment:** Rogers is a lower-beta recovery with a high trailing P/E (about 51×), not a bottleneck beneficiary. Q4 guidance steps down from Q3.
- **Trigger [J]:** evidence of an AI-related qualification (signal-integrity or cooling) converting to revenue, or a base above about $120 on rising volume.
- **Invalidation [J]:** Q4 landing at the low end with no AI-program conversion.

**US-only Top 3 gap:** only two names qualify. **No third US-listed name belongs on the main list.**

**Indirect beneficiaries (not ranked; revenue share N/A):**
- **MKS Instruments** (plating chemistry via Atotech).
- **Camtek** (substrate and advanced-packaging inspection).
- **Amkor** (packaging services, not substrates).

## 3. A-share / Hong Kong secondary list

| Ticker | Company | Chain link | Exposure | Price (Nov 13 close) | Actionable? | Trigger | Invalidation | Main risks |
|---|---|---|---|---|---|---|---|---|
| **600183.SH** | Shengyi Technology | CCL (about 65% of revenue) + PCB (about 29%) | Partial/leader. Closed at RMB 68.15, -9.99%, on RMB 8.7B turnover and RMB 1.48B main-force net outflow | RMB 68.15 [F] | **Yes**: main board, under RMB 100; Shanghai Connect | See case | See case | Cycle peak risk; receivables/inventory; shareholder selling |
| **002463.SZ** | Wus Printed Circuit | High-layer AI/switch PCB | Partial, near-pure AI PCB | **N/A** (limit-down Nov 13) | **Yes if price under RMB 100 (unverified)** | Stabilization after NVDA | New lows on volume | Customer concentration |
| **002916.SZ** | Shennan Circuits | PCB + IC substrates (BT, FC-BGA ramp) | Partial. RMB 4.88B placement funds an AI-compute project | Likely above RMB 100 (June record RMB 444; exact N/A) | **No on price preference (unverified)**; Shenzhen Connect | Same | Same | Substrate ramp risk |
| **603256.SH** | Honghe Technology | Electronic glass cloth | Upstream; tightest link. Nov 13 -8.29% | N/A | **Yes if under RMB 100 (unverified)** | See case | See case | Competing capacity adds |
| **002080.SZ** | Sinoma Science | Glass cloth/low-Dk | Partial. Nov 13 -7.40% | N/A | Price N/A | Same | Same | Same |
| **002384.SZ** | Dongshan Precision | FPC/PCB + optical modules | **Diversified**; main board | RMB 84.37 [F] | Yes on price | n/a | n/a | Not a clean bottleneck play |
| **1888.HK / 0148.HK** | Kingboard Laminates / Kingboard Holdings | CCL (parent also PCB, chemicals) | Pure-ish CCL for 1888 | **N/A** | Stock Connect eligibility N/A | Same | Same | HK liquidity |
| 300476 / 300903 | Victory Giant / Kingshine | PCB | n/a | Kingshine RMB 61.80 | **Not actionable (ChiNext)** | Gauge only | Gauge only | n/a |

**Shengyi case (3–5 lines)**
- **Fact:** Q1 revenue was RMB 8.14B (+45%) and net profit RMB 1.16B (+105.5%), with gross margin of 28.1%. A trade write-up cites a Q1–Q3 net-profit pre-announcement of +164% to +181% [secondary source].
- **Fact:** the stock halved in about six weeks, losing roughly RMB 190B of market value, while receivables, inventory and debt rose and the major shareholder issued exchangeable bonds.
- **Fact:** the Nov 13 move also came in a broad risk-off tape for compute hardware.
- **Trigger [J]:** do not buy into limit-down. Wait for three sessions with no new closing low below RMB 68.15, falling turnover and ending net outflows, then a reclaim of RMB 75.71 (the Nov 12 close).
- **Invalidation [J]:** fresh closing lows after the NVDA print on rising volume, or evidence CCL price hikes are stalling as cloth supply ramps.

**Honghe (603256) case:** this is the tightest link in the chain, but the weakest evidence in my list. The price, valuation and recent earnings are all N/A. Treat it as a "verify first" name.

**Kingboard (1888.HK) case:** a CCL leader. Kingboard Laminates completed four price hikes this year, with a cumulative increase above 40% [as of about May; dated]. HK price and valuation are N/A, so confidence is low.

## 4. Global pure-play memo (anchors only)

Tickers are from memory except those cited; verify before use.

- **Ajinomoto (2802.T):** ABF film, near-monopoly (share N/A). The upstream anchor.
- **Ibiden (4062.T):** ¥9,859 on Oct 29, about +193% YTD. Capex of about ¥151B for AI substrates. Customers include Intel and Nvidia.
- **Unimicron (3037.TW)** is the scale leader. **Nan Ya PCB (8046.TW)** has the highest high-end ABF exposure. **Kinsus (3189.TW)** has a NT$23.5B ABF expansion.
- **Samsung Electro-Mechanics (009150.KS), AT&S (ATS.VI):** AI-substrate players. Tesla and Nvidia are reportedly investing a combined KRW 3.7T to help SEMCO expand ABF capacity [reported].
- **Shinko:** I believe it was taken private; verify.
- **Nittobo (3110.T):** about 90% of T-glass.
- **Elite Material (2383.TW), TUC (6274.TW):** high-speed CCL. Both fell with Taiwan's market on Oct 30.
- **Nan Ya Plastics (1303.TW):** CCL/resins. It tumbled 12% from a record high in the Oct 19 AI-trade reversal.

**Gap versus the US list:** every pure-play anchor is in Japan, Taiwan, Korea or Europe, and the US list has nothing in ABF film, T-glass or substrates.

## 5. Priorities

**Overall cross-market Top 5 (all "watch for a trigger", none "buy now"):**
1. **Shengyi (600183)**: highest-quality actionable CCL leader, main board, under RMB 100, but just limit-down. Needs stabilization.
2. **TTMI**: the only liquid US name with real AI board exposure, at about 8.7× the FY27 guide, but with leverage and a DC&N miss.
3. **Wus (002463)**: near-pure AI PCB. Price must be verified under RMB 100.
4. **Honghe (603256)**: the tightest link. Evidence is thin.
5. **Kingboard Laminates (1888.HK)**: CCL leader, low-confidence data.

**US-only Top 3:** (1) TTMI, (2) ROG, (3) none qualifies.

**Observe only (extended or off-vehicle):** Ibiden (+193% YTD), Unimicron, Kinsus, Nan Ya PCB, Nittobo, and the A-share CCL small caps that ran 10×.

**Sequencing [J]:** no new entries before the Nov 17 NVDA print. A staged entry only after confirmation, with the Dec 9 FOMC as the second gate.

## 6. Avoid list

- **Corning, Park Aerospace and general EMS companies (Jabil, Flex):** the reason is concept-only or forced-fit. None is a laminate, cloth or ABF supplier in a verified sense.
- **A-share CCL/copper-foil small caps with 10× runs** (e.g., Nanya New Materials, Jin'an Guoji, Huazheng): several have already multiplied about 10×. Overheated theme names with cyclical earnings.
- **Fastprint (002436):** an ABF/substrate story, but the table I found shows very thin earnings (EPS about 0.07; period unverified).
- **Illiquid Japanese OTC ADRs as a vehicle:** spread and liquidity risk. Use the primary listing if you want Ibiden/Ajinomoto exposure.
- **ChiNext names (300/301):** thermometers only.

## 7. Missing data and confidence

**Thinnest evidence:**
- Nov 13 closes for Wus, Shennan, Honghe, Sinoma and the HK Kingboard stocks.
- Rogers' AI revenue share, and any Chinese-name valuation.
- The Nittobo ¥20B expansion (single secondary source) and the T-glass gap range (20–40%).
- Short-interest data on TTMI is six weeks old.
- I cannot see your Nov 2, 9 and 11 scans; I treated them as given.

**Overall confidence:** high that the bottleneck persists; medium on what drives the equity regime; low on entry levels for the N/A names.

**Three highest-value things to verify next:**
1. **Nvidia's Nov 17 print:** data-center guidance, hyperscaler capex commentary and any CEO-succession news. This sets the tone for the whole group.
2. **Supply-response timing:** a primary Nittobo release and Chinese cloth capacity timelines, plus the monthly cloth and CCL price letters. This is the duration question.
3. **TTM's 10-Q and DC&N detail:** backlog, Q4 mix, the cause of the ~10% miss, and the cash-flow conflict. At the same time, pull actual Nov 13 closes for Wus, Shennan, Honghe and Kingboard, and check the Dec 9 hike odds on CME FedWatch.

This is research support, not personalized financial advice. I am not a financial advisor.