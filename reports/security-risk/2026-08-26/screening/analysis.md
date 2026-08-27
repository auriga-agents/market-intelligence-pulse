# Security screening for 26 August 2026: three securities with an unusually large repricing probability

Three securities came out of this screen: Biconomy quoted against the United States dollar on Coinbase Exchange first, AXT Inc second and Aehr Test Systems third. Each is at or above the 95th percentile of the screened population on one probability measure, each clears a minimum lift of 2.0 over the calibration base rate, and each rests on a driver that can be cited to a venue or exchange record rather than to a view. {{claim:screening:claim.ranking}}

This is a statement about the size of the move, not its direction, and it is not a recommendation to buy or sell anything.

## What was screened

The screened population at the selection instant of 2026-08-26T22:00:00Z is 704 separately quoted instruments: 633 equities admitted to trading on the Nasdaq Stock Market, the New York Stock Exchange and NYSE American whose issuers are domiciled in 27 jurisdictions, and 71 United States dollar crypto pairs, 40 on Coinbase Exchange, 23 on Kraken and 8 on Bitstamp. {{claim:screening:claim.population}}

Every one of those instruments was enumerated from a venue's own published listing and priced from that venue's own daily bar record; no aggregator print is used as an anchor anywhere in this screen. {{claim:screening:claim.venues}}

An equity entered the population if the exchange's own screener showed a market capitalisation of at least 2 billion United States dollars and a session turnover of at least 150 million dollars; a crypto pair entered if the venue's own 24-hour statistics showed turnover of at least 2 million dollars, and a crypto pair had to clear 5 million dollars to be selectable. Every instrument also had to carry at least 31 consecutive daily bars ending on the reference date of 25 August 2026 and at least 70 bars in total.

The complete instrument manifest follows. Each name resolves through its venue's own per-instrument daily bar endpoint: `https://api.nasdaq.com/api/quote/<SYMBOL>/historical?assetclass=stocks`, `https://api.exchange.coinbase.com/products/<PRODUCT>/candles?granularity=86400`, `https://api.kraken.com/0/public/OHLC?pair=<PAIR>&interval=1440` and `https://www.bitstamp.net/api/v2/ohlc/<PAIR>/?step=86400&limit=1000`.

```
Nasdaq/NYSE (633): A, AA, AAL, AAOI, AAPL, ABBV, ABNB, ABT, ACN, ADBE, ADI, ADM, ADP, ADSK, AEHR, AEM, AEP, AES, AFL, AFRM, AIG, AJG, AKAM, ALAB, ALB, ALL, ALLE, ALNY, AMAT, AMD, AME, AMGN, AMKR, AMP, AMT, AMZN, ANET, ANF, AON, APA, APD, APGE, APH, APLD, APO, APP, APTV, ARES, ARGX, ARM, AS, ASML, ASTS, ATI, AU, AVGO, AWK, AXON, AXP, AXTI, AZN, AZO, B, BA, BABA, BAC, BBWI, BBY, BDX, BE, BG, BHP, BHVN, BJ, BKNG, BKR, BLK, BMNR, BMO, BMY, BNS, BNY, BOX, BP, BR, BROS, BSX, BTI, BTSG, BURL, BWXT, BX, BZ, C, CACI, CAH, CAKE, CARR, CASY, CAT, CB, CBOE, CBRS, CCJ, CCL, CDE, CDNS, CDW, CEG, CELH, CF, CG, CHD, CHRW, CHTR, CHWY, CHYM, CI, CIEN, CIFR, CL, CLS, CLSK, CLX, CM, CMCSA, CME, CMG, CMI, CMS, CNC, CNP, CNQ, COF, COHR, COIN, COP, COR, COST, CP, CPAY, CPRT, CRCL, CRDO, CRH, CRL, CRM, CRS, CRWD, CRWV, CSCO, CSGP, CSX, CTAS, CTSH, CTVA, CVE, CVNA, CVS, CVX, CW, D, DAL, DASH, DDOG, DE, DECK, DELL, DEO, DG, DGX, DHI, DHR, DINO, DIS, DKNG, DKS, DLR, DLTR, DOCU, DOV, DOW, DPZ, DT, DTE, DTM, DUK, DVN, DXCM, DY, EAT, EBAY, ECHO, ECL, ED, EHC, EIX, EL, ELF, ELV, EME, EMR, ENB, ENPH, ENTG, EOG, EQH, EQIX, EQT, EQX, ERIC, ESS, ET, ETN, ETSY, EW, EXC, EXE, EXPE, F, FANG, FAST, FCFS, FCX, FDS, FDX, FE, FERG, FFIV, FICO, FIG, FIGR, FIS, FISV, FITB, FIVE, FIX, FLEX, FLUT, FN, FNV, FORM, FOXA, FSLR, FTAI, FTNT, FUTU, FWONK, GAP, GD, GDDY, GE, GEN, GEV, GFI, GFS, GGG, GH, GILD, GIS, GLW, GM, GOOG, GOOGL, GPC, GPN, GRMN, GS, GWRE, GWW, HAL, HALO, HBAN, HCA, HD, HDB, HEI, HIG, HIMS, HL, HLT, HNGE, HON, HOOD, HPE, HPQ, HRL, HST, HUBB, HUBS, HUM, HUT, HWM, IBKR, IBM, IBN, ICE, IDXX, ILMN, INSM, INTC, INTU, IONQ, IQV, IR, IREN, IRM, ISRG, IT, ITUB, ITW, JAZZ, JBL, JCI, JNJ, JPM, KDP, KEYS, KGC, KHC, KKR, KLAC, KMB, KMI, KO, KR, KSS, KVUE, LECO, LEU, LH, LHX, LII, LIN, LITE, LLY, LMT, LNG, LOW, LPLA, LRCX, LSCC, LULU, LUV, LVS, LYB, LYFT, LYV, MA, MAIR, MAR, MARA, MCD, MCHP, MCK, MCO, MDB, MDGL, MDLN, MDLZ, MDT, MELI, MET, META, MKC, MKSI, MLM, MMM, MNST, MO, MOD, MOS, MP, MPC, MPWR, MRK, MRNA, MRSH, MRVL, MS, MSCI, MSFT, MSI, MSTR, MTSI, MTZ, MU, NBIS, NBIX, NCLH, NDAQ, NEE, NEM, NET, NFLX, NI, NKE, NOC, NOK, NOW, NRG, NSC, NTAP, NTNX, NTR, NTRA, NTRS, NU, NUE, NVDA, NVO, NVR, NVS, NVT, NVTS, NXPI, O, ODFL, OKE, OKLO, OKTA, OMC, ON, ONDS, ONON, ONTO, ORCL, ORLY, OWL, OXY, P, PAAS, PANW, PATH, PBF, PBR, PCAR, PCG, PCOR, PDD, PEN, PEP, PFE, PFGC, PG, PGR, PH, PINS, PLD, PLTR, PLUG, PM, PNC, PNR, PODD, PPL, PR, PRAX, PRU, PSA, PSX, PTC, PURR, PWR, PYPL, Q, QBTS, QCOM, RACE, RBA, RBLX, RBRK, RCL, RDDT, REGN, RF, RGLD, RGTI, RIO, RIOT, RIVN, RJF, RKLB, RKT, RL, RMD, ROIV, ROK, ROKU, ROL, ROP, ROST, RRX, RSG, RTX, RVMD, RY, SAIA, SAN, SANM, SAP, SBUX, SCCO, SCHW, SE, SEDG, SGI, SHEL, SHOP, SHW, SIMO, SJM, SLB, SLF, SMCI, SMMT, SMR, SMTC, SN, SNAP, SNDK, SNOW, SNPS, SO, SOFI, SOUN, SPG, SPGI, SPOT, SRE, STLD, STM, STRL, STT, STX, SU, SUI, SUNB, SW, SWKS, SYF, SYK, SYRE, SYY, T, TD, TDG, TDY, TEAM, TECK, TEL, TEM, TER, TEVA, TFC, TGT, TJX, TLN, TME, TMO, TMUS, TOST, TPR, TRGP, TRU, TRV, TSCO, TSEM, TSLA, TSM, TT, TTD, TTMI, TTWO, TWLO, TWST, TXG, TXN, TYL, U, UAL, UBER, UL, ULTA, UNH, UNP, UPS, URBN, URI, USAR, USB, V, VALE, VEEV, VG, VICI, VIK, VLO, VMC, VMRK, VRSN, VRT, VRTX, VSH, VST, VTR, VZ, W, WAB, WAT, WBD, WDAY, WDC, WEC, WELL, WFC, WM, WMB, WMT, WPM, WSM, WST, WULF, WWD, XEL, XOM, XYL, XYZ, YUM, ZBRA, ZM, ZS, ZTS

Coinbase (40): AAVE-USD, AERO-USD, AVAX-USD, BCH-USD, BICO-USD, BOBBOB-USD, BTC-USD, DOGE-USD, ENA-USD, ETH-USD, FARTCOIN-USD, FET-USD, FIL-USD, HBAR-USD, HYPE-USD, LIGHTER-USD, LINK-USD, LTC-USD, MDT-USD, MON-USD, NEAR-USD, ONDO-USD, PENGU-USD, PEPE-USD, POL-USD, PUMP-USD, SOL-USD, STX-USD, SUI-USD, TAO-USD, TRUMP-USD, UNI-USD, USDS-USD, USDT-USD, VVV-USD, WLD-USD, XLM-USD, XRP-USD, ZEC-USD, ZRO-USD

Kraken (23): ADAUSD, AKEUSD, BTRUSD, ENAUSD, ETHUSD, EURUSD, FARTCOINUSD, GBPUSD, HYPEUSD, LINKUSD, PENGUUSD, PUMPUSD, SOLUSD, SPXUSD, SUIUSD, TAOUSD, USDCUSD, USDTUSD, XBTUSD, XDGUSD, XMRUSD, XRPUSD, ZECUSD

Bitstamp (8): btcusd, dogeusd, ethusd, hypeusd, solusd, usdcusd, usdtusd, xrpusd

```

## How the ranking is made

The screen ranks by one number: the modelled probability that an instrument's last daily close changes by at least 12 percent in absolute terms over the following 30 calendar days. The model is a two-parameter logistic driven by a single feature, the natural logarithm of the mean absolute daily logarithmic return over the trailing 30 available daily bars, and its parameters were estimated on a training panel whose feature dates all fall before the calibration interval, so nothing in the reported calibration is in sample. {{claim:screening:claim.method}}

Stated once and in full: this screen ranks a liquidity-filtered, venue-enumerated population of United States listed equities and dollar-quoted crypto pairs by a single probability, that of a 12 percent or larger absolute move in the last daily close over 30 calendar days; it admits only candidates at or above the 95th percentile of that population whose probability is at least 2.0 times the base rate and which rest on a citable structural, scheduled, disclosed or dislocation driver; it takes the first three such candidates walking the ranking downwards, one per underlying asset; and it reports its accuracy as the Brier score of out-of-sample cases against the climatology of those same cases rather than against any external benchmark. {{claim:screening:claim.systematics}}

## Calibration

The calibration rests on 90 resolved out-of-sample cases, three for each of 30 panel instruments drawn systematically from the same population, each identifying its instrument and feature date and each resolving inside the calibration interval that runs from 1 July 2025 to 26 August 2026. {{claim:screening:claim.corpus}}

Across those cases the realised move reached 12 percent in 29 of 90, a base rate of 0.3222222. {{claim:screening:claim.baserate}}

Scored against those same outcomes the issued probabilities give a Brier score of 0.2083306. {{claim:screening:claim.brier}}

The climatology of the corpus, that is the base rate scored against the same outcomes, gives a benchmark Brier score of 0.2183951, so the model beats its own climatology. {{claim:screening:claim.bench}}

It does not beat it by much, and that is the first thing a reader should hold against the three selections. {{claim:screening:claim.ce.margin}}

The bin the three selections fall into is thinner still: six of the 90 cases were issued a probability of at least 0.70, four of the six resolved to a move of at least 12 percent, and the 95 percent Wilson interval for the realised frequency in that bin runs from 0.2999933 to 0.9032286. {{claim:screening:claim.ce.bin}}

The interval reported alongside each probability is a narrower thing than that bin: it is the 95 percent Wilson interval for a frequency of that magnitude at the corpus sample size, 0.8480614 to 0.9618152 for the first security, 0.7942626 to 0.9303638 for the second and 0.7812607 to 0.9220532 for the third. It measures how precisely a rate like that can be pinned down on 90 cases, not how well the model behaves in that range. {{claim:screening:claim.uncertainty}}

Table 1 is the complete resolved observation corpus, case by case.

| # | Instrument | Venue | Feature date | Issued probability | Resolved | Outcome |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | btcusd | Bitstamp | 2025-07-01 | 0.1552 | 2025-07-31 | 0 |
| 2 | GOOG | Nasdaq/NYSE | 2025-07-02 | 0.1847 | 2025-08-01 | 0 |
| 3 | TOST | Nasdaq/NYSE | 2025-07-03 | 0.2698 | 2025-08-01 | 0 |
| 4 | ECHO | Nasdaq/NYSE | 2025-07-11 | 0.7585 | 2025-08-08 | 1 |
| 5 | RSG | Nasdaq/NYSE | 2025-07-14 | 0.0788 | 2025-08-13 | 0 |
| 6 | CLX | Nasdaq/NYSE | 2025-07-21 | 0.1347 | 2025-08-20 | 0 |
| 7 | ONDS | Nasdaq/NYSE | 2025-07-21 | 0.7198 | 2025-08-20 | 1 |
| 8 | ASTS | Nasdaq/NYSE | 2025-07-29 | 0.6244 | 2025-08-28 | 0 |
| 9 | MCK | Nasdaq/NYSE | 2025-07-30 | 0.0836 | 2025-08-29 | 0 |
| 10 | HPQ | Nasdaq/NYSE | 2025-08-08 | 0.1776 | 2025-09-05 | 1 |
| 11 | ONDO-USD | Coinbase | 2025-08-07 | 0.5512 | 2025-09-06 | 0 |
| 12 | UNH | Nasdaq/NYSE | 2025-08-11 | 0.3722 | 2025-09-10 | 1 |
| 13 | ETSY | Nasdaq/NYSE | 2025-08-18 | 0.4471 | 2025-09-17 | 0 |
| 14 | SMR | Nasdaq/NYSE | 2025-08-18 | 0.6357 | 2025-09-17 | 0 |
| 15 | CRS | Nasdaq/NYSE | 2025-08-26 | 0.2738 | 2025-09-25 | 0 |
| 16 | PH | Nasdaq/NYSE | 2025-08-27 | 0.1637 | 2025-09-26 | 0 |
| 17 | BKR | Nasdaq/NYSE | 2025-09-04 | 0.1268 | 2025-10-03 | 0 |
| 18 | MRVL | Nasdaq/NYSE | 2025-09-05 | 0.4437 | 2025-10-03 | 1 |
| 19 | ABT | Nasdaq/NYSE | 2025-09-15 | 0.0963 | 2025-10-15 | 0 |
| 20 | IT | Nasdaq/NYSE | 2025-09-15 | 0.4692 | 2025-10-15 | 0 |
| 21 | VZ | Nasdaq/NYSE | 2025-09-15 | 0.0670 | 2025-10-15 | 0 |
| 22 | FN | Nasdaq/NYSE | 2025-09-23 | 0.5099 | 2025-10-23 | 0 |
| 23 | SW | Nasdaq/NYSE | 2025-09-24 | 0.2059 | 2025-10-24 | 0 |
| 24 | DG | Nasdaq/NYSE | 2025-10-02 | 0.1785 | 2025-10-31 | 0 |
| 25 | RBLX | Nasdaq/NYSE | 2025-10-03 | 0.3377 | 2025-10-31 | 0 |
| 26 | CASY | Nasdaq/NYSE | 2025-10-13 | 0.1307 | 2025-11-12 | 0 |
| 27 | NSC | Nasdaq/NYSE | 2025-10-13 | 0.0607 | 2025-11-12 | 0 |
| 28 | AMD | Nasdaq/NYSE | 2025-10-20 | 0.4795 | 2025-11-19 | 0 |
| 29 | LHX | Nasdaq/NYSE | 2025-10-21 | 0.1830 | 2025-11-20 | 0 |
| 30 | ZBRA | Nasdaq/NYSE | 2025-10-22 | 0.2760 | 2025-11-21 | 1 |
| 31 | btcusd | Bitstamp | 2025-11-05 | 0.3078 | 2025-12-05 | 1 |
| 32 | GOOG | Nasdaq/NYSE | 2025-11-06 | 0.1772 | 2025-12-05 | 1 |
| 33 | TOST | Nasdaq/NYSE | 2025-11-07 | 0.3837 | 2025-12-05 | 0 |
| 34 | ECHO | Nasdaq/NYSE | 2025-11-17 | 0.2354 | 2025-12-17 | 1 |
| 35 | RSG | Nasdaq/NYSE | 2025-11-18 | 0.1206 | 2025-12-18 | 0 |
| 36 | CLX | Nasdaq/NYSE | 2025-11-25 | 0.1824 | 2025-12-24 | 0 |
| 37 | ONDS | Nasdaq/NYSE | 2025-11-25 | 0.8509 | 2025-12-24 | 0 |
| 38 | ASTS | Nasdaq/NYSE | 2025-12-03 | 0.6566 | 2026-01-02 | 1 |
| 39 | MCK | Nasdaq/NYSE | 2025-12-04 | 0.1673 | 2026-01-02 | 0 |
| 40 | ONDO-USD | Coinbase | 2025-12-12 | 0.5680 | 2026-01-11 | 1 |
| 41 | HPQ | Nasdaq/NYSE | 2025-12-15 | 0.3031 | 2026-01-14 | 1 |
| 42 | UNH | Nasdaq/NYSE | 2025-12-16 | 0.2287 | 2026-01-15 | 0 |
| 43 | ETSY | Nasdaq/NYSE | 2025-12-23 | 0.3335 | 2026-01-22 | 1 |
| 44 | SMR | Nasdaq/NYSE | 2025-12-23 | 0.7217 | 2026-01-22 | 1 |
| 45 | CRS | Nasdaq/NYSE | 2025-12-31 | 0.2320 | 2026-01-30 | 0 |
| 46 | PH | Nasdaq/NYSE | 2026-01-02 | 0.0897 | 2026-01-30 | 0 |
| 47 | BKR | Nasdaq/NYSE | 2026-01-09 | 0.1926 | 2026-02-06 | 1 |
| 48 | MRVL | Nasdaq/NYSE | 2026-01-12 | 0.3878 | 2026-02-11 | 0 |
| 49 | ABT | Nasdaq/NYSE | 2026-01-20 | 0.0869 | 2026-02-19 | 0 |
| 50 | IT | Nasdaq/NYSE | 2026-01-20 | 0.1898 | 2026-02-19 | 1 |
| 51 | VZ | Nasdaq/NYSE | 2026-01-20 | 0.0900 | 2026-02-19 | 1 |
| 52 | FN | Nasdaq/NYSE | 2026-01-28 | 0.4666 | 2026-02-27 | 0 |
| 53 | SW | Nasdaq/NYSE | 2026-01-29 | 0.2097 | 2026-02-27 | 0 |
| 54 | DG | Nasdaq/NYSE | 2026-02-06 | 0.2392 | 2026-03-06 | 0 |
| 55 | RBLX | Nasdaq/NYSE | 2026-02-09 | 0.5715 | 2026-03-11 | 1 |
| 56 | CASY | Nasdaq/NYSE | 2026-02-17 | 0.1494 | 2026-03-19 | 0 |
| 57 | NSC | Nasdaq/NYSE | 2026-02-17 | 0.1296 | 2026-03-19 | 0 |
| 58 | AMD | Nasdaq/NYSE | 2026-02-24 | 0.5288 | 2026-03-26 | 0 |
| 59 | LHX | Nasdaq/NYSE | 2026-02-25 | 0.1835 | 2026-03-27 | 0 |
| 60 | ZBRA | Nasdaq/NYSE | 2026-02-26 | 0.4256 | 2026-03-27 | 1 |
| 61 | GOOG | Nasdaq/NYSE | 2026-03-13 | 0.1508 | 2026-04-10 | 0 |
| 62 | btcusd | Bitstamp | 2026-03-12 | 0.3384 | 2026-04-11 | 0 |
| 63 | TOST | Nasdaq/NYSE | 2026-03-16 | 0.4823 | 2026-04-15 | 0 |
| 64 | ECHO | Nasdaq/NYSE | 2026-03-24 | 0.3592 | 2026-04-23 | 0 |
| 65 | RSG | Nasdaq/NYSE | 2026-03-25 | 0.1061 | 2026-04-24 | 0 |
| 66 | CLX | Nasdaq/NYSE | 2026-04-01 | 0.2183 | 2026-05-01 | 1 |
| 67 | ONDS | Nasdaq/NYSE | 2026-04-01 | 0.6632 | 2026-05-01 | 1 |
| 68 | ASTS | Nasdaq/NYSE | 2026-04-09 | 0.7370 | 2026-05-08 | 1 |
| 69 | MCK | Nasdaq/NYSE | 2026-04-10 | 0.1536 | 2026-05-08 | 1 |
| 70 | ONDO-USD | Coinbase | 2026-04-18 | 0.4052 | 2026-05-18 | 1 |
| 71 | HPQ | Nasdaq/NYSE | 2026-04-21 | 0.2968 | 2026-05-21 | 0 |
| 72 | UNH | Nasdaq/NYSE | 2026-04-22 | 0.2851 | 2026-05-22 | 0 |
| 73 | ETSY | Nasdaq/NYSE | 2026-04-29 | 0.4390 | 2026-05-29 | 0 |
| 74 | SMR | Nasdaq/NYSE | 2026-04-29 | 0.7263 | 2026-05-29 | 0 |
| 75 | CRS | Nasdaq/NYSE | 2026-05-07 | 0.3970 | 2026-06-05 | 0 |
| 76 | PH | Nasdaq/NYSE | 2026-05-11 | 0.2671 | 2026-06-10 | 0 |
| 77 | BKR | Nasdaq/NYSE | 2026-05-18 | 0.2553 | 2026-06-17 | 0 |
| 78 | MRVL | Nasdaq/NYSE | 2026-05-19 | 0.5605 | 2026-06-18 | 1 |
| 79 | ABT | Nasdaq/NYSE | 2026-05-27 | 0.2276 | 2026-06-26 | 0 |
| 80 | IT | Nasdaq/NYSE | 2026-05-27 | 0.3139 | 2026-06-26 | 1 |
| 81 | VZ | Nasdaq/NYSE | 2026-05-27 | 0.1181 | 2026-06-26 | 0 |
| 82 | FN | Nasdaq/NYSE | 2026-06-04 | 0.6218 | 2026-07-02 | 1 |
| 83 | SW | Nasdaq/NYSE | 2026-06-05 | 0.3253 | 2026-07-02 | 0 |
| 84 | DG | Nasdaq/NYSE | 2026-06-15 | 0.3016 | 2026-07-15 | 0 |
| 85 | RBLX | Nasdaq/NYSE | 2026-06-16 | 0.5141 | 2026-07-16 | 0 |
| 86 | CASY | Nasdaq/NYSE | 2026-06-24 | 0.3320 | 2026-07-24 | 0 |
| 87 | NSC | Nasdaq/NYSE | 2026-06-24 | 0.1463 | 2026-07-24 | 1 |
| 88 | AMD | Nasdaq/NYSE | 2026-07-01 | 0.6432 | 2026-07-31 | 0 |
| 89 | LHX | Nasdaq/NYSE | 2026-07-02 | 0.2378 | 2026-07-31 | 0 |
| 90 | ZBRA | Nasdaq/NYSE | 2026-07-06 | 0.3914 | 2026-08-05 | 1 |

Table 1. The 90 resolved calibration cases, in resolution order: instrument, venue, feature date, the probability the frozen model issued on that date, the date the case resolved, and the realised binary outcome.

## The three securities

### Biconomy against the United States dollar

Biconomy (BICO) quoted against the United States dollar on Coinbase Exchange is the first-ranked security of this screen and sits at the 100.0000 percentile of the screened population by issued probability. {{claim:screening:claim.pctl.1}}

Its reference close, the last completed daily close at or before 2026-08-26T00:00:00Z, is 0.019697 United States dollars. {{claim:screening:claim.close.1}}

The screen puts the probability that this close changes by at least 12 percent in absolute terms by 2026-09-25T22:00:00Z at 0.9267713, against a base rate of 0.3222222 for the same event across the calibration cases. {{claim:screening:claim.fc.1}}

The condition that admitted it is structural rather than scheduled: the highest trailing realised volatility anywhere in the screened population, combined with a 24-hour turnover on its own venue of about 8.06 million United States dollars, roughly two orders of magnitude thinner than the turnover floor the equity leg has to clear. {{claim:screening:claim.driver.1}}

Against it: that same turnover is the thinnest of the three by a wide margin, so part of the measured volatility is the price of a thin book rather than a repricing of the asset itself. {{claim:screening:claim.ce.1}}

### AXT Inc

AXT Inc common stock is the second-ranked security of this screen and sits at the 99.7159 percentile of the screened population by issued probability. {{claim:screening:claim.pctl.2}}

Its reference close, the last completed daily close at or before 2026-08-26T00:00:00Z, is 67.45 United States dollars. {{claim:screening:claim.close.2}}

The screen puts the probability that this close changes by at least 12 percent in absolute terms by 2026-09-25T22:00:00Z at 0.8802009, against a base rate of 0.3222222 for the same event across the calibration cases. {{claim:screening:claim.fc.2}}

The condition that admitted it is a disclosed structural position: the exchange's latest published short interest at the selection instant is the 14 August 2026 settlement figure of 10,751,824 shares, up from 10,058,207 shares two weeks earlier. {{claim:screening:claim.driver.2}}

Against it: the published days-to-cover at that settlement is 1.0, so the short position is small relative to the security's own trading volume and carries little mechanical squeeze pressure. {{claim:screening:claim.ce.2}}

### Aehr Test Systems

Aehr Test Systems common stock is the third-ranked security of this screen and sits at the 99.5739 percentile of the screened population by issued probability. {{claim:screening:claim.pctl.3}}

Its reference close, the last completed daily close at or before 2026-08-26T00:00:00Z, is 95.59 United States dollars. {{claim:screening:claim.close.3}}

The screen puts the probability that this close changes by at least 12 percent in absolute terms by 2026-09-25T22:00:00Z at 0.8635348, against a base rate of 0.3222222 for the same event across the calibration cases. {{claim:screening:claim.fc.3}}

The condition that admitted it is a disclosed structural position: the exchange's latest published short interest at the selection instant is the 14 August 2026 settlement figure of 4,342,530 shares on an average daily share volume of 2,550,077, a published days-to-cover of 1.702902 against 1.387626 two weeks earlier. {{claim:screening:claim.driver.3}}

Against it: the position of 4,342,530 shares is the smaller of the two equity short positions in absolute terms, and a days-to-cover of 1.702902 is well below the level at which covering flow would dominate the security's own turnover. {{claim:screening:claim.ce.3}}

## What was passed over

Exactly one instrument ranked above the three selections was passed over, and it was passed over by a rule stated before the ranking rather than by judgement after it; the six instruments immediately below the third selection are near misses that lost only to the limit of three. {{claim:screening:claim.nearmiss}}

Table 2 records the top of the ranking and the disposition of every name in it.

| Rank | Security | Venue | Issued probability | Disposition |
| --- | --- | --- | --- | --- |
| 1 | BICO-USD | Coinbase | 0.9268 | Selected, ranked first |
| 2 | AKE/USD | Kraken | 0.8857 | Passed over: 24-hour turnover of about 2.10 million dollars is below the 5 million dollar selectable floor |
| 3 | AXTI | Nasdaq/NYSE | 0.8802 | Selected, ranked second |
| 4 | AEHR | Nasdaq/NYSE | 0.8635 | Selected, ranked third |
| 5 | AAOI | Nasdaq/NYSE | 0.8484 | Near miss: ranks below the third selection and the screen admits three securities |
| 6 | CIFR | Nasdaq/NYSE | 0.8404 | Near miss: ranks below the third selection and the screen admits three securities |
| 7 | MRNA | Nasdaq/NYSE | 0.8390 | Near miss: ranks below the third selection and the screen admits three securities |
| 8 | NBIS | Nasdaq/NYSE | 0.8325 | Near miss: ranks below the third selection and the screen admits three securities |
| 9 | SNDK | Nasdaq/NYSE | 0.8199 | Near miss: ranks below the third selection and the screen admits three securities |
| 10 | MDT-USD | Coinbase | 0.8069 | Near miss: ranks below the third selection and the screen admits three securities |

Table 2. The ten highest-ranked instruments at the selection instant, with the issued probability and the disposition of each.

## Coverage boundaries

This screen does not cover the world. It covers no equity venue outside the United States, no traded sovereign or corporate bond, and only three crypto venues, so what it produces is the top of that population and not the top of the global investable universe. {{claim:screening:claim.ce.coverage}}
