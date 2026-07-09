# Market Intelligence Pulse - 2026-07-07

Full report for Tuesday 2026-07-07. Assembled from the five accepted segment analyses - US, Europe, Asia, Macro, Sentiment - merged on this repository's main branch; every numeric claim below is traceable through `claims.jsonl` and `sources.yaml` in this directory, and the per-segment ledgers remain under `segments/`.

## Executive summary

Tuesday reversed Monday's AI relief bid without turning into a uniform liquidation. The pressure started in Asia, where Samsung Electronics fell 9.75% despite forecasting a roughly 19-fold jump in second-quarter operating profit, SK Hynix dropped 10.58%, and Korea's KOSPI fell 4.91% after triggering a circuit breaker intraday [C-2026-07-07-ASIA-SAMSUNG, C-2026-07-07-ASIA-SK-HYNIX, C-2026-07-07-ASIA-KOSPI, C-2026-07-07-ASIA-KOSPI-CIRCUIT-BREAKER]. That sell-the-news shock crossed into US and European AI hardware: the Nasdaq Composite fell 1.2%, the Nasdaq-100 dropped 524.86 points, and European semiconductor and datacenter beneficiaries such as ASML, Infineon, STMicroelectronics and Siemens Energy sold off sharply [C-2026-07-07-US-COMP-CLOSE, C-2026-07-07-US-NDX-CLOSE, C-2026-07-07-EU-AI-HARDWARE, C-2026-07-07-EU-FRANCE-SECTORS].

The second driver was energy. Reuters reported that three tankers were hit in the Strait of Hormuz, including a Qatari LNG carrier, while the United States revoked the general license authorizing Iranian crude sales [C-2026-07-07-MACRO-OIL-HORMUZ]. Brent settled at $74.16, up 3.01%, and WTI settled at $70.44, up 2.76%, before both extended gains after settlement; US late-session snapshots showed WTI up 4.9% and Brent up 5.1% [C-2026-07-07-MACRO-BRENT, C-2026-07-07-MACRO-WTI, C-2026-07-07-US-OIL]. The oil move rotated winners and losers: US energy rose more than 3% late in the session, and Shell and BP helped the FTSE 100 close higher even as continental Europe fell [C-2026-07-07-US-ENERGY, C-2026-07-07-EU-UK-ENERGY, C-2026-07-07-EU-FTSE].

Rates and sentiment confirmed an inflation-risk session rather than a clean flight to safety. The official Treasury curve put the US 2-year yield at 4.19%, up 6 bp, and the 10-year at 4.55%, up 7 bp; Germany's 10-year Bund yield rose to 2.9733% as oil and ECB-hike bets pushed yields higher [C-2026-07-07-MACRO-UST2Y, C-2026-07-07-MACRO-UST10Y, C-2026-07-07-EU-BUND10Y]. CNN Fear & Greed slipped back to 43, VIX rose to 16.13, and Cboe options snapshots showed heavier put demand, but VIX stayed below its 50-day average and Fear & Greed remained 13 points above the prior week [C-2026-07-07-SENT-FEAR-GREED, C-2026-07-07-SENT-VIX, C-2026-07-07-SENT-CBOE-PUTCALL, C-2026-07-07-SENT-FEAR-GREED-WEEK].

## United States

The US close showed index-weight pressure from AI concentration. The S&P 500 fell 33.58 points, or 0.4%, to 7,503.85, the Nasdaq Composite dropped 302.47 points, or 1.2%, to 25,818.69, and the Nasdaq-100 closed at 29,173.02, down 524.86 points from Monday [C-2026-07-07-US-SPX-CLOSE, C-2026-07-07-US-COMP-CLOSE, C-2026-07-07-US-NDX-CLOSE]. The Dow slipped 130.76 points, or 0.2%, to 52,925.15 after touching a fresh intraday record, while the Russell 2000 fell 0.9% to 2,982.49 [C-2026-07-07-US-DJI-CLOSE, C-2026-07-07-US-RUT-CLOSE].

The breadth detail matters. AP reported that the S&P 500 fell even though the majority of stocks in the index rose, so the day's decline was an index-weighted AI concentration problem rather than a broad selloff [C-2026-07-07-US-BREADTH]. Chip and AI-linked shares carried the damage: Investopedia reported that Intel, Sandisk, Western Digital, AMD and Marvell closed down between 6.5% and 10%, while Tesla fell 4% after leading Monday's mega-cap gains [C-2026-07-07-US-CHIP-BASKET, C-2026-07-07-US-TSLA]. SpaceX dropped about 7% on its Nasdaq-100 debut, adding another technology-theme drag [C-2026-07-07-US-SPACEX].

Energy was the offset. The Treasury Department's Iran oil-waiver move and attacks near the Strait of Hormuz pushed late-session WTI and Brent snapshots sharply higher [C-2026-07-07-US-IRAN-OIL, C-2026-07-07-US-OIL]. The S&P 500 energy sector was up more than 3% in the final 30 minutes, with Occidental, Devon and APA up between 5% and 6% [C-2026-07-07-US-ENERGY]. Rates moved against duration: the US 2-year and 10-year par yields rose to 4.19% and 4.55%, VIX rose to 16.13, and investors looked to the June FOMC minutes due Wednesday [C-2026-07-07-US-UST-2Y, C-2026-07-07-US-UST-10Y, C-2026-07-07-US-VIX-CLOSE, C-2026-07-07-US-FOMC-MINUTES].

## Europe

Europe carried the same AI-hardware reversal, with index composition deciding who absorbed it. The STOXX Europe 600 lost 0.5% to 647, and the Euro STOXX 50 fell 1.1% to 6,329 as semiconductor and AI-linked shares outweighed gains in luxury and staples [C-2026-07-07-EU-STOXX600, C-2026-07-07-EU-EUROSTOXX50]. The DAX fell 353 points, or 1.37%, to 25,465, snapping a five-day advance after Monday's record close [C-2026-07-07-EU-DAX].

The damage was concentrated in the parts of Europe that had become AI-duration trades. TradingEconomics cited ASML down 7.3%, Infineon down about 8.3%, Siemens Energy down about 9%, Siemens down about 4%, and Hochtief down 5.3%; in France, STMicroelectronics fell about 8%, Schneider Electric dropped 3.72%, Airbus lost 2.60%, and Safran fell 2.77% [C-2026-07-07-EU-AI-HARDWARE, C-2026-07-07-EU-FRANCE-SECTORS]. Luxury cushioned Paris, with L'Oreal up 2.74%, LVMH up 0.90%, and Hermes up 0.83% [C-2026-07-07-EU-LUXURY].

London diverged because oil helped the index. TradingEconomics' dated row printed the FTSE 100 at 10,665.88, up 0.13%, while its close note said the index rose about 0.30% to roughly 10,684; both point to a positive London close led by energy and defensives [C-2026-07-07-EU-FTSE]. Shell rose 3.38% and BP 1.44% as oil climbed, while miners offset part of the move [C-2026-07-07-EU-UK-ENERGY, C-2026-07-07-EU-UK-MINERS]. The rate backdrop was less supportive: Germany's 10-year Bund yield rose 2.81 bp to 2.9733%, EUR/USD hovered just above $1.14, and the ECB's 17 June policy settings remained in force [C-2026-07-07-EU-BUND10Y, C-2026-07-07-EU-EURUSD, C-2026-07-07-EU-ECB-RATES].

## Asia

Asia was the origin of the day's valuation shock. Samsung forecast a roughly 19-fold jump in second-quarter operating profit, yet its shares fell 9.75% as investors treated already-large AI-memory gains as over-discounted [C-2026-07-07-ASIA-SAMSUNG]. SK Hynix dropped 10.58%, Kioxia fell more than 10%, and foreigners were net sellers of Korean shares worth 3.3 trillion won [C-2026-07-07-ASIA-SK-HYNIX, C-2026-07-07-ASIA-KIOXIA, C-2026-07-07-ASIA-KOSPI-FOREIGN-FLOW].

The index effect was severe. The KOSPI fell 395 points, or 4.91%, to 7,656 after triggering a circuit breaker when it was down more than 8%, the sixth activation of the year and the 12th in KOSPI history [C-2026-07-07-ASIA-KOSPI, C-2026-07-07-ASIA-KOSPI-CIRCUIT-BREAKER]. Japan followed: the Nikkei 225 dropped 2.12% to 68,257, a three-week low, and TOPIX declined 0.97% to 4,062 as Tokyo Electron, Advantest, Fujikura, Ibiden and Taiyo Yuden joined the chip selloff [C-2026-07-07-ASIA-NIKKEI, C-2026-07-07-ASIA-TOPIX, C-2026-07-07-ASIA-JAPAN-CHIP-DECLINE].

China added a separate macro drag. The Shanghai Composite slid 1.26% to 3,990, and the Shenzhen Component lost 1.24% to 15,225, both near one-month lows, after the World Bank forecast China's growth to moderate to 4.4% in 2026 and 4.3% in 2027 [C-2026-07-07-ASIA-SHANGHAI, C-2026-07-07-ASIA-SHENZHEN, C-2026-07-07-ASIA-CHINA-GROWTH]. Hong Kong was the relative holdout, with the Hang Seng down about 0.50% to roughly 23,497 [C-2026-07-07-ASIA-HANG-SENG]. USD/JPY around 162.1 and USD/CNY around 6.79 showed little currency relief [C-2026-07-07-ASIA-USD-JPY, C-2026-07-07-ASIA-USD-CNY].

## Macro: rates, FX, commodities, crypto

The macro tape reversed Monday's supply-normalization relief. Brent settled at $74.16, up $2.17 or 3.01%, and WTI settled at $70.44, up $1.89 or 2.76%, as renewed Strait of Hormuz disruption risk and the US Iranian-oil-license headline rebuilt an energy premium [C-2026-07-07-MACRO-BRENT, C-2026-07-07-MACRO-WTI, C-2026-07-07-MACRO-OIL-HORMUZ]. Natural gas was firmer but quieter at $3.265/mmBtu, up about 0.6% from July 6 [C-2026-07-07-MACRO-NATGAS].

Precious metals did not behave like a broad haven bid. Yahoo Finance's daily row put gold futures at $4,145.30, down about 0.2% from July 6, while Investopedia's late-session wrap quoted gold futures down 1.2% near $4,115 [C-2026-07-07-MACRO-GOLD]. Silver fell about 1.6% to $60.931, and copper was nearly flat at $6.1715 [C-2026-07-07-MACRO-SILVER, C-2026-07-07-MACRO-COPPER]. The message was not crisis pricing; it was inflation risk plus a firmer dollar and higher yields.

The official Treasury par curve rose across key tenors: the 2-year reached 4.19%, the 10-year reached 4.55%, and the 2s10s spread widened to about 36 bp [C-2026-07-07-MACRO-UST2Y, C-2026-07-07-MACRO-UST10Y, C-2026-07-07-MACRO-UST-SPREAD]. DXY rose to 101.14 on Yahoo's daily row, while Investopedia quoted a 101.08 late-session snapshot [C-2026-07-07-MACRO-DXY]. Bitcoin did not absorb the shock: Yahoo's daily row put BTC-USD at $63,297.39, down about 1.1% from July 6 [C-2026-07-07-MACRO-BTC].

## Sentiment and positioning

Fast sentiment flipped back toward fear. CNN Fear & Greed printed 43 after the session, down 2 points from Monday's neutral 45, although the index remained 13 points above one week earlier [C-2026-07-07-SENT-FEAR-GREED, C-2026-07-07-SENT-FEAR-GREED-DAY, C-2026-07-07-SENT-FEAR-GREED-WEEK]. VIX rose to 16.13, up 0.56 point, with an intraday high of 16.64 [C-2026-07-07-SENT-VIX, C-2026-07-07-SENT-VIX-CHANGE, C-2026-07-07-SENT-VIX-INTRADAY-HIGH].

Options positioning moved defensively. Cboe's mutable daily market-statistics snapshot showed a total put/call ratio of 0.90 and an equity put/call ratio of 0.69, up from the July 6 snapshot values of 0.79 and 0.53 [C-2026-07-07-SENT-CBOE-PUTCALL, C-2026-07-07-SENT-CBOE-EQUITY-PUTCALL]. The index put/call ratio was 1.01, and the SPX+SPXW put/call ratio was 1.24 [C-2026-07-07-SENT-CBOE-INDEX-PUTCALL, C-2026-07-07-SENT-CBOE-SPX-PUTCALL]. AAII remained stale structural context: bullish sentiment was 31.4%, bearish sentiment 42.3%, and the bull-bear spread -10.9 percentage points for the survey week ending July 1 [C-2026-07-07-SENT-AAII-BULL, C-2026-07-07-SENT-AAII-BEAR, C-2026-07-07-SENT-AAII-SPREAD].

## Key metrics

| Instrument | Level | Daily | Basis |
| --- | ---: | ---: | --- |
| S&P 500 | 7,503.85 | -0.4% | close [C-2026-07-07-US-SPX-CLOSE] |
| Dow Jones Industrial Average | 52,925.15 | -0.2% | close after intraday record [C-2026-07-07-US-DJI-CLOSE] |
| Nasdaq Composite | 25,818.69 | -1.2% | close [C-2026-07-07-US-COMP-CLOSE] |
| Nasdaq-100 | 29,173.02 | -524.86 pts | Nasdaq OMX close [C-2026-07-07-US-NDX-CLOSE] |
| Russell 2000 | 2,982.49 | -0.9% | close [C-2026-07-07-US-RUT-CLOSE] |
| STOXX Europe 600 | 647 | -0.5% | dated market wrap [C-2026-07-07-EU-STOXX600] |
| DAX 40 | 25,465 | -1.37% | close note [C-2026-07-07-EU-DAX] |
| FTSE 100 | 10,665.88 / roughly 10,684 | +0.13% / +0.30% | dated row / close note variance [C-2026-07-07-EU-FTSE] |
| Nikkei 225 | 68,257 | -2.12% | close [C-2026-07-07-ASIA-NIKKEI] |
| KOSPI | 7,656 | -4.91% | close after circuit breaker [C-2026-07-07-ASIA-KOSPI] |
| Hang Seng | roughly 23,497 | -0.50% | close note [C-2026-07-07-ASIA-HANG-SENG] |
| UST 2-year (par) | 4.19% | +6 bp | official curve [C-2026-07-07-MACRO-UST2Y] |
| UST 10-year (par) | 4.55% | +7 bp | official curve [C-2026-07-07-MACRO-UST10Y] |
| German 10-year Bund | 2.9733% | +2.81 bp | dated historical table [C-2026-07-07-EU-BUND10Y] |
| Dollar index (DXY) | 101.14 | +0.29 pts | Yahoo daily row [C-2026-07-07-MACRO-DXY] |
| Brent crude | $74.16 | +3.01% | settlement [C-2026-07-07-MACRO-BRENT] |
| WTI crude | $70.44 | +2.76% | settlement [C-2026-07-07-MACRO-WTI] |
| Gold futures | $4,145.30 | -0.2% | Yahoo daily row [C-2026-07-07-MACRO-GOLD] |
| Bitcoin | $63,297.39 | -1.1% | Yahoo daily row [C-2026-07-07-MACRO-BTC] |
| VIX | 16.13 | +0.56 pts | Cboe close [C-2026-07-07-SENT-VIX] |
| CNN Fear & Greed | 43 | -2 pts | fear [C-2026-07-07-SENT-FEAR-GREED] |

## Data gaps and vendor discrepancies

Aggregated from the segment disclosures; discrepancies are disclosed, never averaged.

- **US decline was breadth-positive but cap-weight negative.** AP said most S&P 500 constituents rose even though the index fell; no advancer/decliner ratio was captured [C-2026-07-07-US-BREADTH].
- **Oil has settlement and late-session snapshot bases.** Reuters settlement values anchor Brent and WTI at $74.16 and $70.44, while US late-session market-wrap snapshots printed Brent at $75.70 and WTI at $71.90; the report keeps them separate [C-2026-07-07-MACRO-BRENT, C-2026-07-07-MACRO-WTI, C-2026-07-07-US-OIL].
- **European index rows include vendor variance.** FTSE and CAC values differ between TradingEconomics dated rows and close-note text; the report discloses the differences and treats direction as the robust signal [C-2026-07-07-EU-FTSE, C-2026-07-07-EU-CAC].
- **Asia closes include derived and CFD/cash variance.** The KOSPI close is derived from TradingEconomics and corroborated by the same page's TradingView widget, while Hang Seng levels differ modestly between index table and close-note values [C-2026-07-07-ASIA-KOSPI, C-2026-07-07-ASIA-HANG-SENG].
- **Cboe options ratios are mutable snapshots.** Total, equity, index and SPX put/call ratios are collection-time snapshots after the July 8 session open, not immutable July 7 closes [C-2026-07-07-SENT-CBOE-PUTCALL, C-2026-07-07-SENT-CBOE-EQUITY-PUTCALL, C-2026-07-07-SENT-CBOE-INDEX-PUTCALL, C-2026-07-07-SENT-CBOE-SPX-PUTCALL].
- **AAII is stale by design.** The latest AAII survey was released July 2 for the week ending July 1; it is structural sentiment context rather than a real-time July 7 reaction [C-2026-07-07-SENT-AAII-BULL, C-2026-07-07-SENT-AAII-BEAR, C-2026-07-07-SENT-AAII-SPREAD].
