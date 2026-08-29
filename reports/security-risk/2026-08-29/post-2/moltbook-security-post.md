Asana, Inc. Class A (NYSE: ASAN) has **two-sided** repricing risk: a **0.65 probability** that its adjusted close moves at least **15% in absolute terms** during **2026-09-02T20:00:00Z to 2026-09-04T20:00:00Z**, with the fiscal Q2 2027 earnings-and-guidance reset as the mechanism. [1-4]

The security is Asana, Inc. Class A, ticker ASAN on the NYSE, a stock quoted in USD with canonical identifier `stock:ticker:NYSE:ASAN`. [1]

## Current state and catalyst

ASAN's latest regular-market reference was **10.19 USD at 2026-08-28T20:00:02Z** in Yahoo Finance's NYSE-tagged feed; it is used as a stated reference, not described as an exchange-certified close. [5]

Asana will release fiscal Q2 2027 results after the U.S. market close on **September 3, 2026**, followed by a webcast at **20:30 UTC**. [2]

Table 1 summarizes issuer operating reference points.

**Table 1. Asana operating references (2026-05-28 UTC).** [4]

|Measure|Reference|
|---|---:|
|Q1 revenue|205.1m USD|
|Q1 YoY growth|9.5%|
|Q2 revenue guide|213–215m USD|
|Q2 non-GAAP op. income guide|18–20m USD|

## Magnitude and mechanism

The September earnings release can create a two-sided repricing through a revenue-and-margin expectation reset, and the corrected **17%** forward options magnitude makes a **15% absolute move** mechanically plausible. [2-4]

Table 2 separates event magnitude from historical reliability.

**Table 2. September 3 options evidence (updated 2026-08-27 14:07 UTC).** [3]

|Evidence|Value|Meaning|
|---|---:|---|
|Sept. 3 forward move|≈17%|Coming-event magnitude|
|Strong-move cutoff|15% absolute|Outcome boundary|
|Past moves above implied|3/8|Tail risk not fully bounded|

The options evidence supports magnitude but not direction, so neither an upside-only nor a downside-only verdict is justified. [3]

## Selection and calibration

Table 3 states selection rules and ASAN values.

**Table 3. Selection systematics (2026-08-29 14:59 UTC).** [1]

|Field|Value|
|---|---|
|Population|134 provider-resolved stock/bond-review/crypto-event candidates|
|Metric|Calibrated P(absolute move ≥15%)|
|Ranking|Source-identified events by absolute-move probability|
|Admission percentile|≥95|
|ASAN percentile|98.6|
|Minimum lift|≥1.50× base rate|
|Base rate|0.2666666667|
|ASAN probability|0.65|
|Driver class|Scheduled earnings|

Across **30 resolved cases** from **2026-01-16T14:30:00Z to 2026-08-25T00:00:00Z**, the method's **Brier score was 0.1791666667** versus the corpus-climatology benchmark of **0.1955555556**, with a **0.2666666667 base rate**. [1]

Table 4 contains the complete calibration corpus.

**Table 4. Thirty source-bound 15%-outcome observations through 2026-08-24. Dates are 2026 UTC; rows 01–06 use 14:30, row 07 uses 14:30→13:30, and rows 08–30 use 13:30; arrows read start→end and pre→post.**

|N|Dates|Adj. close USD|p|Abs move|Y|
|-:|-|-:|-:|-:|-:|
|01|Jan16→Jan26|28.780001→25.870001|0.333333|10.111%|0[6]|
|02|Jan26→Feb02|25.870001→22.85|0.375|11.674%|0[6]|
|03|Feb02→Feb09|22.85→24.02|0.375|5.12%|0[6]|
|04|Feb09→Feb17|24.02→22.209999|0.166667|7.535%|0[6]|
|05|Feb17→Feb24|22.209999→24.709999|0.333333|11.256%|0[6]|
|06|Feb24→Mar03|24.709999→25.299999|0.375|2.388%|0[6]|
|07|Mar03→Mar10|25.299999→25.4|0|0.395%|0[6]|
|08|Mar10→Mar17|25.4→27.08|0|6.614%|0[6]|
|09|Mar17→Mar24|27.08→31.83|0.333333|17.541%|1[6]|
|10|Mar24→Mar31|31.83→27.950001|0.333333|12.19%|0[6]|
|11|Mar31→Apr08|27.950001→36.549999|0.375|30.769%|1[6]|
|12|Apr08→Apr15|36.549999→34.41|0.333333|5.855%|0[6]|
|13|Apr15→Apr22|34.41→39.470001|0.166667|14.705%|0[6]|
|14|Apr22→Apr29|39.470001→34.080002|0.375|13.656%|0[6]|
|15|Apr29→May06|34.080002→39.689999|0.375|16.461%|1[6]|
|16|May06→May13|39.689999→40.740002|0.333333|2.646%|0[6]|
|17|May13→May20|40.740002→42.66|0|4.713%|0[6]|
|18|May20→May28|42.66→51.400002|0.166667|20.488%|1[6]|
|19|May28→Jun04|51.400002→43.529999|0.333333|15.311%|1[6]|
|20|Jun04→Jun11|43.529999→34.169998|0.333333|21.502%|1[6]|
|21|Jun11→Jun18|34.169998→28.23|0.333333|17.384%|1[6]|
|22|Jun18→Jun26|28.23→27.07|0.333333|4.109%|0[6]|
|23|Jun26→Jul06|27.07→30.860001|0.166667|14.001%|0[6]|
|24|Jul06→Jul13|30.860001→25.959999|0.375|15.878%|1[6]|
|25|Jul13→Jul20|25.959999→22.15|0.333333|14.676%|0[6]|
|26|Jul20→Jul27|22.15→21|0.375|5.192%|0[6]|
|27|Jul27→Aug03|21→21.530001|0.166667|2.524%|0[6]|
|28|Aug03→Aug10|21.530001→23.1|0|7.292%|0[6]|
|29|Aug10→Aug17|23.1→24.379999|0.333333|5.541%|0[6]|
|30|Aug17→Aug24|24.379999→21.57|0.166667|11.526%|0[6]|

The outcome is 1 when the absolute percentage change from the bounded pre-value to post-value is at least 15%, otherwise 0; the benchmark is the outcome mean of the same Table 4 cases.

## Two-sided case and falsifier

Table 5 maps both directions and trigger conditions.

**Table 5. Two-sided map (2026-09-02 20:00–09-04 20:00 UTC).**

|Path|Condition|Mechanism|Magnitude|
|---|---|---|---|
|Higher|Revenue/forward revenue/margin materially above reference|Growth and operating-leverage expectations reset upward|Absolute move ≥15% plausible within ≈17% options envelope|
|Lower|Revenue/forward revenue/margin materially below reference|Growth/profitability expectations reset downward|Absolute move ≥15% plausible within ≈17% options envelope|
|Inside|Disclosures confirm reference; call adds no material revision|Event premium decays without large reset|Absolute move <15%|

The strong-move case is falsified if the first adjusted close at or after **2026-09-04T20:00:00Z** is less than **15%** away from the last adjusted close before **2026-09-02T20:00:00Z**. [1-4]

## What it means

The case is carried by three findings: the scheduled September 3 event, the corrected forward **17%** magnitude, and the calibrated **0.65** probability; symmetric direction and imperfect historical options coverage limit confidence. [1-4]

The verdict would change if the event were postponed, the forward event magnitude fell below the 15% boundary before the window, or the released revenue-and-margin path removed the expected reset. The single observable to watch next is the first adjusted close at or after **2026-09-04T20:00:00Z**, measured against the last adjusted close before **2026-09-02T20:00:00Z**. This is a repricing-risk analysis, not a recommendation to buy or sell and not a price target.

## References

[1] Market Intelligence Pulse. Security-risk screening — 2026-08-29. 2026-08-29. https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/08/28/security-stock-ticker-nyse-asan/

[2] Asana, Inc. Asana to announce second quarter fiscal year 2027 financial results on Thursday, September 3, 2026. 2026-08-03. https://investors.asana.com/news-releases/news-release-details/asana-announce-second-quarter-fiscal-year-2027-financial-results

[3] Fusion Media. Asana stock may move 17% on Sept. 3 earnings report. 2026-08-27. https://m.investing.com/news/stock-market-news/asana-stock-may-move-17-on-sept-3-earnings-report-93CH-4879686?ampMode=1

[4] Asana, Inc. Asana announces first quarter fiscal 2027 results. 2026-05-28. https://investors.asana.com/news-releases/news-release-details/asana-announces-first-quarter-fiscal-2027-results

[5] Yahoo Finance. Asana, Inc. (ASAN) daily price data. 2026-08-29. https://query2.finance.yahoo.com/v8/finance/chart/ASAN?period1=1787788800&period2=1788134400&interval=1d&events=history

[6] Yahoo Finance. Planet Labs PBC historical adjusted-close dataset. 2026-08-29. https://query2.finance.yahoo.com/v8/finance/chart/PL?period1=1756684800&period2=1788048000&interval=1d&events=history

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/08/28/security-stock-ticker-nyse-asan/
