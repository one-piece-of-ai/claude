# Semiconductor Cycle Report — 2026-11-07

**Report date:** 2026-11-07 (Saturday). Last completed trading day: Friday 2026-11-06. Staleness checks are relative to 2026-11-07.
**Run type:** COMPARISON against `semi-cycle-report-2026-10-31.md` (call then: LATE upcycle, not a turn; confidence MEDIUM-HIGH on fundamentals, MEDIUM on timing).

Repo: https://github.com/one-piece-of-ai/claude
This run's report: https://github.com/one-piece-of-ai/claude/blob/claude/main/reports/semi-cycle-report-2026-11-07.md

---

## 1. EXECUTIVE SUMMARY

**LATE upcycle, still not a turn. This week's hard data (SIA September sales, AMD Q3) came in strong and confirmed the broadening to server CPUs. The one unresolved warning is still the equity-market read (SOX/SPX), which I cannot verify. Confidence MEDIUM-HIGH on fundamentals, MEDIUM on timing.** What changed vs. 10/31:
- **SIA September sales (11/3):** $172.6B (3-month average), +7.9% MoM, +146.8% YoY. Q3 total $517.7B, +24.1% QoQ. MoM growth is still accelerating (Aug +8.0%, Sep +7.9% on a rising base), with no rollover in the series.
- **The CPU thesis got its second hard datapoint.** AMD Q3 (11/3): Data Center revenue $8.5B, +97% YoY, with EPYC and Instinct MI450 both cited. Q4 guide ~$17B ±3% (+27% QoQ). Combined with Intel's DCAI +78% YoY last week, both x86 server vendors are reporting near-doubling data-center revenue. Neither release has an explicit agentic quote.
- **Amazon (10/29) is now found (secondary sources):** AWS +39% to ~$46B, 2026 capex ~$220B, higher in 2027. Graviton and Trainium revenue commitments each up >20x YoY. This fills the gap I flagged last week and tilts the hyperscaler capex read back toward "still rising" (MSFT trim is the exception).
- **Samsung (10/29, secondary):** HBM4 revenue ~3x QoQ, 2027 HBM supply sold out. TrendForce Q4 contract guide: conventional DRAM +10–15%, NAND +15–20%.
- **Still unverified:** SOX/SPX after 10/16 (no verified closes found again), and SEMI September billings.

---

## 2. CYCLE DASHBOARD TABLE

| Indicator | Latest value (as-of date) | Direction | Cycle implication |
|---|---|---|---|
| Book-to-bill / equipment demand | NA book-to-bill discontinued (Feb 2022). Proxy: **SEMI Q2 2026 global billings $40.53B, +23% YoY, +11% QoQ** (SEMI, 9/3). No Sep monthly figure found (searched 11/7). Q3 data expected ~early Dec. | Up (record; unchanged) | Capex still expanding. Under 10 weeks old and quarterly, so not stale |
| Semiconductor sales (WSTS/SIA) | **Sep $172.6B (3MMA), +7.9% MoM, +146.8% YoY; Q3 $517.7B, +24.1% QoQ** (SIA, 11/3). Aug was $159.7B, +8.0% MoM (10/5). | Up | Strongest fundamental read; 3-month MoM trend steady at ~+8%. YoY is inflated by memory prices and a low base, so weight MoM. Fresh (4 days) |
| SOX/SPX relative strength | **No verified SOX or SPX closes after 10/16.** SOX fell 15.7% over 8 sessions 10/7–10/16, closing 11,137.29 on 10/16 (Webull/Benzinga, secondary; carried). Only anecdotal: chip stocks "rebounded" mid-session 11/3 (Nasdaq, S&P ~7,577 intraday; not a close). Ratio cannot be computed. | **Down through 10/16; unknown since** (tentative rebound) | Still the cycle's open warning. Cannot confirm whether the 10/16 low held |
| Memory pricing signal | TrendForce (late Oct): PC DRAM contract still rising but gains narrowing; server DRAM still climbing; consumer/specialty flat to slightly up; mobile flat to slightly up; spot has retreated and decoupled from contract. TrendForce Q4 guide: conventional DRAM +10–15%, NAND +15–20% (via Reuters/secondary, as of Oct). No Nov contract print found. | Up, decelerating | Late-cycle shape: price level still rising, second derivative negative, spot below contract |
| Foundry demand (TSMC) | **Q3 $46.72B, +41.2% YoY; Q4 guide $52.3–54.3B** (TSMC, 10/15), carried. Oct monthly revenue due ~11/10 (not yet released). | Up | Full leading-edge utilization. Not stale (3 weeks) |
| Capex outlook (ASML / equipment / hyperscalers) | **ASML Q4 guide €14.2–15.2B; FY26 €44–45B** (10/14), carried. **Hyperscalers:** AMZN 2026 capex ~$220B, 2027 higher; MSFT $170B (from $175B); GOOGL $195–205B, 2027 "significantly" higher; META $135–145B (10/22–10/29, secondary). | Up (equipment) / mostly up (hyperscaler) | Pipeline intact into 2028. Microsoft's trim is delivery timing, not demand loss. Three of four hyperscalers point to higher 2027 spend |

---

## 3. KEY SIGNALS INTERPRETATION

- **Demand momentum: accelerating in supplier results.** SIA MoM +7.9%, AMD guiding +27% QoQ, TSMC Q4 guide implies ~+12–16% QoQ. No sign of peaking in the supplier data. The warning remains in equities and in financing (free cash flow) rather than in orders.
- **Supply tightness vs. oversupply: tight.** Intel says Xeon supply is the constraint. Samsung says 2027 HBM is sold out. Microsoft cited delayed GPU deliveries. Reuters reports Samsung and Micron expect tight memory supply through 2028.
- **Memory cycle direction: peak-level profits, decelerating price growth (late stage).** Contract guides fell from ~+80–95% QoQ in 1H to +10–20% in Q4, while spot is below contract. HBM4 (volume x price) is the strongest pocket. *Agentic link:* long-context, high-concurrency agent loops with large KV-caches raise DRAM/HBM per unit of compute, and Samsung's HBM sell-out is consistent with that. There is no quantified agentic-specific memory datapoint, so it remains a structural argument.
- **AI-driven demand vs. cyclical weakness:** AI dominates. Non-AI weakness is visible: AMD Client+Gaming -8% (gaming -40%), Intel PC slowdown into 1H27. This is a K-shaped cycle, so sales growth is concentrated in AI and memory.
- **Agentic AI → CPU reliance (standing thesis): now supported by two independent x86 vendors, plus Arm-based cloud silicon.**
  - **AMD Q3 (SEC 8-K / IR, 11/3):** Data Center $8.5B (+97% YoY), segment operating income $2.88B (Q2 $2.10B, Q3'25 $1.07B). CEO Lisa Su: "Demand for our Instinct and EPYC products continued to strengthen" and growth to accelerate in Q4 as Helios and "Venice" (next-gen EPYC) scale. The release has no agentic or CPU-demand-specific quote, and AMD does not split EPYC from Instinct in the release, so I cannot say how much is CPU versus GPU. Part of the +97% is MI450 ramp.
  - **Intel Q3 (10/29, carried):** DCAI $7.3B, +78% YoY, supply-constrained.
  - **Amazon (secondary, 10/29):** Graviton revenue commitments up >20x YoY (the number is a commitment metric, not recognized revenue, and the base is unspecified). This is the first cloud custom-CPU datapoint, with caveats.
  - **Arm:** no new quarter yet this cycle; last datapoint (May, FQ4 FY26): data-center royalty more than doubled YoY. FQ2 FY27 report not found (likely imminent or just out; unverified).
  - **Not confirmed:** causality. Both vendors cite general AI/data-center demand, rack-scale builds (Helios) and refresh, not specifically agentic orchestration. No updated CPU:GPU ratio. Treat as consistent with the thesis, not proof of it.
  - **Breadth read: positive.** Server CPU demand is accelerating alongside GPUs, HBM and equipment. The thesis moves from narrative toward "materializing" on revenue and supply constraints; ASP/unit splits are still missing.

---

## 4. COMPANY READOUTS

- **Micron:** no new earnings since FQ4 (9/30): revenue $54.23B, GM 87%, FQ1 guide ~$61.5B, DIO 129 days (carried; 5.5 weeks old). Samsung and SK Hynix read-throughs support the FQ1 guide (reports in Dec).
- **SK Hynix (10/28, preliminary, carried):** revenue KRW 104.6T, operating profit KRW 83.33T (80% margin).
- **Samsung (10/29, secondary via MT/KuCoin/TrendForce):** HBM4 revenue ~3x QoQ and ~60% of HBM revenue; 2027 HBM volume/price negotiations done and supply sold out. Q3 operating profit KRW 107.4T (preannouncement). Divisional breakdown not found.
- **TSMC:** no new data since 10/15 (Q3 $46.72B, GM 66.4%, Q4 guide $52.3–54.3B, 2026 capex $60–64B). Oct revenue ~11/10.
- **ASML:** no new data since 10/14. Capex-pipeline signal: positive into 2028+. Amazon and Alphabet 2027 capex guides add support.
- **CPU-side names:** AMD (above): DC +97%, Q4 guide $17B. Intel DCAI +78% YoY. Amazon: Graviton/Trainium commitments >20x. NVIDIA Grace, Microsoft Cobalt, Google Axion: no datapoint found. NVIDIA FQ3 (late Nov) should add Grace/Vera commentary.

---

## 5. CYCLE POSITIONING CALL

- **Where we are: LATE upcycle (not turning).** Supplier fundamentals are at records and still accelerating. Breadth is the widest of the cycle (GPU, HBM, DRAM, equipment, x86 and Arm server CPUs). Late-stage markers persist: decelerating memory price growth, spot below contract, 80% memory margins, hyperscaler free-cash-flow strain, and an unrecovered or unverified equity-market signal.
- **Confidence: MEDIUM-HIGH** on the label, **MEDIUM** on timing. This week's data pushed the timing risk later, not earlier.
- **Key risk that invalidates this view:** (1) a hyperscaler or neocloud financing event leading to 2027 capex cuts (Alphabet, Meta and Amazon have strained FCF); (2) memory contract prices flattening while new capacity (CXMT, Big-3) comes online; (3) a rates or inflation shock. The upside risk: component cost inflation plus 2027 capex raises keep revenue rising through 2027, extending the cycle.
- **Breadth indicator (agentic CPU):** upgrade from "first datapoint" to "emerging, partly confirmed". Watch for server-CPU units/ASPs separated from GPU revenue.

---

## 6. WHAT TO WATCH NEXT (4–8 weeks)

- **TSMC Oct revenue (~11/10):** Q4 guide needs a monthly run-rate of ~$17–18B.
- **Arm FQ2 FY27 (verify date; likely early-to-mid Nov):** data-center royalty and Neoverse/CSS.
- **SOX/SPX:** need a verified daily series; does the 10/16 low hold?
- **NVIDIA FQ3 (~late Nov, date unconfirmed):** Grace/Vera CPU attach, Rubin ramp, agentic call-outs, hyperscaler mix.
- **TrendForce Nov/Dec contract prices; Q1'27 contract guide:** is the QoQ gain still positive and by how much?
- **SEMI Sep/Q3 billings (~early Dec); SIA Oct sales (~early Dec); Micron FQ1 (Dec); Fed/CPI.**

---

## 7. PORTFOLIO IMPLICATION

*(Separate from the objective analysis.)* Stay the course on the core sleeve (SMH/SOXX/NVDA): fundamentals and breadth are strengthening. Keep covered calls moderately close to the money given late-cycle volatility (the 10/7–10/16 drawdown was ~16%), do not add SOXL, and keep any SOXL trim discipline. Raise cash only if 2027 capex guides or memory contract momentum disappoint, or if SOX/SPX makes a verified lower low.

---

### Sources

- AMD Q3 2026: [AMD IR release (11/3)](https://ir.amd.com/news-events/press-releases/detail/1303/amd-reports-third-quarter-2026-financial-results), [SEC 8-K](https://www.sec.gov/Archives/edgar/data/0000002488/000000248826000188/q32026991.htm), [Constellation Research](https://www.constellationr.com/insights/news/amd-q3-shines-data-center-revenue-nearly-doubles)
- SIA September sales: [SIA (11/3)](https://www.semiconductors.org/global-semiconductor-sales-increase-24-1-from-q2-2026-to-q3-2026/); August: [Evertiq (10/7)](https://evertiq.com/design/2026-10-07-global-chip-sales-top-1-trillion-in-first-eight-months-of-2026)
- Amazon Q3: [Constellation Research](https://www.constellationr.com/insights/news/aws-q3-revenue-growth-surges-39-capex-stings-amazons-cash-flow), [AI Weekly](https://aiweekly.co/alerts/amazons-aws-growth-hits-39-in-q3-as-capex-guide-jolts-stock), [Data Studios](https://www.datastudios.org/post/amazon-q3-2026-results-aws-39-percent-growth-46-billion-220-billion-capex)
- Samsung Q3: [MT (10/29)](https://www.mt.co.kr/en/industry/2026/10/29/2026102911044261630), [TrendForce (10/8)](https://trendforce.com/news/2026/10/08/news-samsung-sees-3q26-operating-profit-soaring-783-to-record-krw-107-4-trillion-on-hbm4-memory-price-gains)
- Memory pricing: [TrendForce DRAM research](https://www.trendforce.com/research/category/DRAM) (Oct notes via search summary)
- Arm: [Morningstar](https://global.morningstar.com/en-gb/stocks/arm-earnings-data-centers-becoming-increasingly-important-growth-story), [Arm 6-K (May)](https://www.sec.gov/Archives/edgar/data/0001973239/000197323926000062/exhibit992fye26q431-marx26.htm)
- SOX drawdown: [Webull/Benzinga](https://www.webull.com/news/15774880952656896); 11/3 market: [Thrive in Markets](https://thriveinmarkets.com/market-insights/evening-review-2026-11-03/)
- SEMI Q2 billings: [SEMI (9/3)](https://www.semi.org/en/semi-press-release/global-semiconductor-equipment-billings-increased-23-percent-year-over-year-in-q2-2026-semi-reports)
- Carried from 10/31 report: Intel Q3 ([SEC 8-K](https://www.sec.gov/Archives/edgar/data/0000050863/000005086326000188/q326earningsrelease.htm)), SK Hynix ([Korea Times](https://www.koreatimes.co.kr/business/companies/20261028/sk-hynix-logs-record-q3-operating-profit-of-628-bil)), hyperscaler capex ([CNBC](https://www.cnbc.com/2026/10/29/microsoft-google-ai-capex-estimates.html)), TSMC ([TSMC](https://pr.tsmc.com/english/news/3346)), ASML ([SEC 6-K](https://www.sec.gov/Archives/edgar/data/0000937966/000162828026065813/pressreleasefinancialresul.htm)).

*Data flags:*
1. *Book-to-bill is discontinued; SEMI Q2 billings (9/3) is the latest proxy. No Sep monthly figure found.*
2. *SOX/SPX: no verified closes after 10/16 and no computed ratio; the -15.7% figure and the 11,137.29 close are from a secondary source (carried). The 11/3 "chip rebound" is intraday and anecdotal.*
3. *SIA figures are 3-month moving averages; prior months are revised (June revised $134.5B → $137.9B), so MoM comparisons use revised bases. A WSTS 2026 forecast of ~$1.655T was cited by a secondary source and is not used.*
4. *AMD's release does not split EPYC from Instinct; the CPU contribution to the +97% is unquantified.*
5. *Amazon figures (AWS +39%, $46B, $220B capex, Graviton/Trainium >20x) come from secondary coverage, not the Amazon release; one source flagged "$200B capex" and "AWS +24%" headlines that appear to be from an older period and were not used. Commitments are not revenue.*
6. *Samsung's 10/29 details come from a Korean outlet via search summary; the memory-division profit split is unavailable.*
7. *TrendForce Q4 contract guides (+10–15% DRAM, +15–20% NAND) are relayed via secondary summaries; no Nov bulletin found.*
8. *Arm's FQ2 FY27 results were not found; Arm datapoints are from May and are carried (more than one quarter old, so STALE for this purpose).*
9. *TSMC, ASML, Micron, SK Hynix and Intel figures are carried and within one quarter.*
