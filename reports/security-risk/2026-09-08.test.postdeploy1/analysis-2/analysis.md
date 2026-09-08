# Oracle Corporation into its 2026-09-10 results: four straight prints moved the stock more than 6%, and a Federal Reserve decision sits in the same window — analysis as of 2026-09-08

The call on Oracle Corporation (NYSE: ORCL, ISIN US68389X1054, quoted in USD) is two-sided: a probability of 0.62 that the stock reprices by at least 6% against the last completed regular-session close before 2026-09-09T00:00:00Z, at some point in the window from 2026-09-09T00:00:00Z to 2026-09-19T20:00:00Z {{claim:analysis-2:clm.forecast}}. The mechanism carrying the case is the scheduled release of the issuer's first quarter fiscal year 2027 results on 2026-09-10 after the United States close, a dated event inside that window {{claim:analysis-2:clm.orcl-earnings-date}}. Whether the move is a rise or a fall is not stated and is unlicensed here: no out-of-sample, overlap-corrected directional calibration exists for this method, so only the magnitude is issued, and nothing below is a recommendation to buy or sell or a price target.

The numbers behind that sentence, all as of 2026-09-08T12:00:00Z: the issued probability is 0.62 inside an interval from 0.48 to 0.75 at the 0.8 level {{claim:analysis-2:clm.forecast}}. The corpus that licenses it holds 30 resolved observations with a base rate of 0.2 {{claim:analysis-2:clm.calibration.baserate}}. Scored over the same observations, the method's Brier score is 0.15164 {{claim:analysis-2:clm.calibration.brier}}. The climatology benchmark, the constant base rate scored against the same observations, is 0.16, so the method improves on its benchmark {{claim:analysis-2:clm.calibration.benchmark}}. The screening method demands a minimum lift of 1.25 over that base rate, an eligibility floor of 0.25, and the strong threshold that defines the move is 6% {{claim:analysis-2:clm.selection}}.

## What would move the price

An equity reprices around a scheduled results release when the reported quarter and the guidance differ from what the market already carries in the price, and Oracle Corporation publishes its first quarter fiscal year 2027 results on 2026-09-10 after the United States close, inside the horizon; the single regular session after each of its four preceding quarterly releases closed at least 8.526% away from the session before it {{claim:analysis-2:clm.mechanism}}.

Oracle Corporation confirmed on 2026-09-02 that its first quarter fiscal year 2027 results will be released on Thursday 2026-09-10, after the close of the market {{claim:analysis-2:clm.orcl-earnings-date}}. The Federal Open Market Committee decision of 15 and 16 September 2026, which carries a Summary of Economic Projections, falls inside the same horizon and is a second dated source of repricing.

The dated disclosures behind that pattern are on the public regulatory record: the issuer filed results disclosures on 2025-09-09, 2025-12-10, 2026-03-10 and 2026-06-10 {{claim:analysis-2:clm.orcl-8k}}. The monetary-policy meeting of 15 and 16 September 2026 falls between that release and the end of the horizon {{claim:analysis-2:clm.fomc}}. The four realised post-release sessions are set out in Table 1, and they are the magnitude evidence the 6% threshold is measured against; the smallest of them is 8.526% and the largest is 35.949%.

Table 1: Oracle Corporation single-session repricing after each of the four preceding quarterly results releases, as of 2026-09-08T12:00:00Z

| Results release (UTC date) | Reaction session | Prior close (USD) | Session close (USD) | Session move (%) |
|---|---|---|---|---|
| 2025-09-09 | 2025-09-10 | 241.51 | 328.33 | 35.949 |
| 2025-12-10 | 2025-12-11 | 223.01 | 198.85 | -10.834 |
| 2026-03-10 | 2026-03-11 | 149.40 | 163.12 | 9.183 |
| 2026-06-10 | 2026-06-11 | 201.26 | 184.10 | -8.526 |

Each row of Table 1 is a source-bound observation in its own right. The session of 2025-09-10 moved 35.949% against the preceding session close {{claim:analysis-2:clm.orcl.move.2025-09-10}}. The session of 2025-12-11 moved -10.834% against the preceding session close {{claim:analysis-2:clm.orcl.move.2025-12-11}}. The session of 2026-03-11 moved 9.183% against the preceding session close {{claim:analysis-2:clm.orcl.move.2026-03-11}}. The session of 2026-06-11 moved -8.526% against the preceding session close {{claim:analysis-2:clm.orcl.move.2026-06-11}}.

## Where the price stands now

The threshold is measured against the last completed regular-session close before 2026-09-09T00:00:00Z, which had not been established when this analysis was fixed: the session of 2026-09-08 was still open, so no value from it is framed as a close. The last completed regular session closed at 158.78 USD on 2026-09-04, and no session was held on 2026-09-07 {{claim:analysis-2:clm.orcl.close}}. The recent completed sessions are listed in Table 2: the stock was already moving several percent a day into the release, and none of those sessions closed as much as 6% away from the one before it.

Table 2: Oracle Corporation recent completed regular sessions, as of 2026-09-08T12:00:00Z

| Session | Prior close (USD) | Session close (USD) |
|---|---|---|
| 2026-08-31 | 150.85 | 149.12 |
| 2026-09-01 | 149.12 | 141.32 |
| 2026-09-02 | 141.32 | 145.75 |
| 2026-09-03 | 145.75 | 154.04 |
| 2026-09-04 | 154.04 | 158.78 |

## The other side of the case

The release date is public and widely anticipated, so a large part of the event risk is already carried in the price before the window opens and the realised move can be muted {{claim:analysis-2:clm.counter.priced-in}}.

No equity observation enters the scored calibration corpus, so the probability rests on the cited scheduled driver and on this issuer's own realised post-release moves rather than on a calibrated equity sample {{claim:analysis-2:clm.counter.no-equity-corpus}}.

The four post-release sessions that carry the magnitude case are only four observations, and one of them, a move of 35.949%, is large enough to dominate any average taken over them {{claim:analysis-2:clm.counter.thin-sample}}.

## What would prove this wrong

This case is wrong if Oracle Corporation publishes its first quarter fiscal year 2027 results on 2026-09-10 and no completed regular session inside the horizon closes at least 6% away from the last completed regular-session close before 2026-09-09T00:00:00Z. This case is also wrong if the release moves out of the horizon, because the mechanism it rests on would then not fire inside the dated window at all {{claim:analysis-2:clm.falsifier}}.

## How this security was selected

The selection was systematic rather than anecdotal: a provider-limited population of 404 candidates was ranked by the probability that an absolute two-sided repricing reaches its stated threshold inside its dated window, only the top three were carried, and a candidate had to clear 1.25 times the corpus base rate of 0.2, an eligibility floor of 0.25; this security entered at rank 2 and the 99.5th percentile under the scheduled-event driver class {{claim:analysis-2:clm.selection}}. The population count and the percentile are carried from the approved upstream selection and were not re-enumerated in this analysis, which is recorded as a gap rather than presented as an independent measurement.

## The calibration corpus

The calibration window runs from 2026-08-29T00:00:00Z to 2026-09-08T12:00:00Z. An observation resolves to 1 when the absolute close-to-close move of a completed UTC daily bucket reaches 3% of its prior close, equality counting as a hit, and the probability issued for each case is the walk-forward frequency of such moves over the thirty completed buckets immediately preceding it. The corpus holds 30 resolved observations from three USD-quoted spot products, and every close was re-retrieved from the venue endpoint for this analysis. All 30 rows, with bucket start, bucket end, prior close and derived outcome, are in Table 3.

Table 3: Resolved calibration observations with bucket start, bucket end, prior close and derived outcome, calibration window 2026-08-29T00:00:00Z to 2026-09-08T12:00:00Z

| Observation | Asset | Bucket start (UTC) | Bucket end (UTC) | Prior close (USD) | Bucket close (USD) | Issued probability | Outcome |
|---|---|---|---|---|---|---|---|
| analysis-2:obs.btc.2026-08-29 | Bitcoin | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 77839.19 | 78233.93 | 0.13 | 0 |
| analysis-2:obs.btc.2026-08-30 | Bitcoin | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 78233.93 | 77665.14 | 0.13 | 0 |
| analysis-2:obs.btc.2026-08-31 | Bitcoin | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 77665.14 | 78562.74 | 0.13 | 0 |
| analysis-2:obs.btc.2026-09-01 | Bitcoin | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 78562.74 | 77398.69 | 0.13 | 0 |
| analysis-2:obs.btc.2026-09-02 | Bitcoin | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 77398.69 | 77307.36 | 0.13 | 0 |
| analysis-2:obs.btc.2026-09-03 | Bitcoin | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 77307.36 | 81263.99 | 0.13 | 1 |
| analysis-2:obs.btc.2026-09-04 | Bitcoin | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 81263.99 | 79675.12 | 0.17 | 0 |
| analysis-2:obs.btc.2026-09-05 | Bitcoin | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 79675.12 | 79831.57 | 0.17 | 0 |
| analysis-2:obs.btc.2026-09-06 | Bitcoin | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 79831.57 | 80339.13 | 0.17 | 0 |
| analysis-2:obs.btc.2026-09-07 | Bitcoin | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 80339.13 | 79091.97 | 0.17 | 0 |
| analysis-2:obs.eth.2026-08-29 | Ether | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 0.13 | 0 |
| analysis-2:obs.eth.2026-08-30 | Ether | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 0.13 | 0 |
| analysis-2:obs.eth.2026-08-31 | Ether | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 0.13 | 0 |
| analysis-2:obs.eth.2026-09-01 | Ether | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 2467.29 | 2417.25 | 0.13 | 0 |
| analysis-2:obs.eth.2026-09-02 | Ether | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 2417.25 | 2390.83 | 0.13 | 0 |
| analysis-2:obs.eth.2026-09-03 | Ether | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 2390.83 | 2507.47 | 0.13 | 1 |
| analysis-2:obs.eth.2026-09-04 | Ether | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 2507.47 | 2456.6 | 0.17 | 0 |
| analysis-2:obs.eth.2026-09-05 | Ether | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 2456.6 | 2480.61 | 0.17 | 0 |
| analysis-2:obs.eth.2026-09-06 | Ether | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 2480.61 | 2514.31 | 0.17 | 0 |
| analysis-2:obs.eth.2026-09-07 | Ether | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 2514.31 | 2489.62 | 0.17 | 0 |
| analysis-2:obs.sol.2026-08-29 | Solana | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 104.15 | 105.61 | 0.23 | 0 |
| analysis-2:obs.sol.2026-08-30 | Solana | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 105.61 | 101.75 | 0.23 | 1 |
| analysis-2:obs.sol.2026-08-31 | Solana | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 101.75 | 103.04 | 0.27 | 0 |
| analysis-2:obs.sol.2026-09-01 | Solana | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 103.04 | 99.94 | 0.27 | 1 |
| analysis-2:obs.sol.2026-09-02 | Solana | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 99.94 | 100.4 | 0.3 | 0 |
| analysis-2:obs.sol.2026-09-03 | Solana | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 100.4 | 103.94 | 0.3 | 1 |
| analysis-2:obs.sol.2026-09-04 | Solana | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 103.94 | 101.95 | 0.33 | 0 |
| analysis-2:obs.sol.2026-09-05 | Solana | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 101.95 | 103.18 | 0.33 | 0 |
| analysis-2:obs.sol.2026-09-06 | Solana | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 103.18 | 106.56 | 0.33 | 1 |
| analysis-2:obs.sol.2026-09-07 | Solana | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 106.56 | 103.79 | 0.37 | 0 |

Each row of Table 3 carries its own source-rooted claim, restated here so that no close is asserted without its evidence.

Bitcoin, completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: close 78233.93 USD, prior close 77839.19 USD {{claim:analysis-2:obs.btc.2026-08-29}}.

Bitcoin, completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: close 77665.14 USD, prior close 78233.93 USD {{claim:analysis-2:obs.btc.2026-08-30}}.

Bitcoin, completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: close 78562.74 USD, prior close 77665.14 USD {{claim:analysis-2:obs.btc.2026-08-31}}.

Bitcoin, completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: close 77398.69 USD, prior close 78562.74 USD {{claim:analysis-2:obs.btc.2026-09-01}}.

Bitcoin, completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: close 77307.36 USD, prior close 77398.69 USD {{claim:analysis-2:obs.btc.2026-09-02}}.

Bitcoin, completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: close 81263.99 USD, prior close 77307.36 USD {{claim:analysis-2:obs.btc.2026-09-03}}.

Bitcoin, completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: close 79675.12 USD, prior close 81263.99 USD {{claim:analysis-2:obs.btc.2026-09-04}}.

Bitcoin, completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: close 79831.57 USD, prior close 79675.12 USD {{claim:analysis-2:obs.btc.2026-09-05}}.

Bitcoin, completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: close 80339.13 USD, prior close 79831.57 USD {{claim:analysis-2:obs.btc.2026-09-06}}.

Bitcoin, completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: close 79091.97 USD, prior close 80339.13 USD {{claim:analysis-2:obs.btc.2026-09-07}}.

Ether, completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: close 2457.68 USD, prior close 2442.79 USD {{claim:analysis-2:obs.eth.2026-08-29}}.

Ether, completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: close 2416.86 USD, prior close 2457.68 USD {{claim:analysis-2:obs.eth.2026-08-30}}.

Ether, completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: close 2467.29 USD, prior close 2416.86 USD {{claim:analysis-2:obs.eth.2026-08-31}}.

Ether, completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: close 2417.25 USD, prior close 2467.29 USD {{claim:analysis-2:obs.eth.2026-09-01}}.

Ether, completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: close 2390.83 USD, prior close 2417.25 USD {{claim:analysis-2:obs.eth.2026-09-02}}.

Ether, completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: close 2507.47 USD, prior close 2390.83 USD {{claim:analysis-2:obs.eth.2026-09-03}}.

Ether, completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: close 2456.6 USD, prior close 2507.47 USD {{claim:analysis-2:obs.eth.2026-09-04}}.

Ether, completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: close 2480.61 USD, prior close 2456.6 USD {{claim:analysis-2:obs.eth.2026-09-05}}.

Ether, completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: close 2514.31 USD, prior close 2480.61 USD {{claim:analysis-2:obs.eth.2026-09-06}}.

Ether, completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: close 2489.62 USD, prior close 2514.31 USD {{claim:analysis-2:obs.eth.2026-09-07}}.

Solana, completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: close 105.61 USD, prior close 104.15 USD {{claim:analysis-2:obs.sol.2026-08-29}}.

Solana, completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: close 101.75 USD, prior close 105.61 USD {{claim:analysis-2:obs.sol.2026-08-30}}.

Solana, completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: close 103.04 USD, prior close 101.75 USD {{claim:analysis-2:obs.sol.2026-08-31}}.

Solana, completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: close 99.94 USD, prior close 103.04 USD {{claim:analysis-2:obs.sol.2026-09-01}}.

Solana, completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: close 100.4 USD, prior close 99.94 USD {{claim:analysis-2:obs.sol.2026-09-02}}.

Solana, completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: close 103.94 USD, prior close 100.4 USD {{claim:analysis-2:obs.sol.2026-09-03}}.

Solana, completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: close 101.95 USD, prior close 103.94 USD {{claim:analysis-2:obs.sol.2026-09-04}}.

Solana, completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: close 103.18 USD, prior close 101.95 USD {{claim:analysis-2:obs.sol.2026-09-05}}.

Solana, completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: close 106.56 USD, prior close 103.18 USD {{claim:analysis-2:obs.sol.2026-09-06}}.

Solana, completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: close 103.79 USD, prior close 106.56 USD {{claim:analysis-2:obs.sol.2026-09-07}}.

## What it means

Three findings carry this case. The issuer has a dated, primary-sourced release inside the horizon; each of its four preceding releases was followed by a single session that repriced the stock by more than the threshold this analysis measures; and the same horizon also contains a scheduled monetary-policy decision, so two independent dated sources of repricing overlap.

What would change the verdict is a change in the calibration rather than a change in tone: an equity-resolved corpus scored on the same multi-day threshold would either confirm the issued probability or move it, and until such a corpus exists the number rests on a crypto-resolved corpus and on this issuer's own history. A separately reviewed out-of-sample, overlap-corrected directional calibration would additionally license a rise or fall call, which this analysis does not make.

The single observable to watch next is the results release itself on 2026-09-10 after the United States close, and then the first completed regular session after it, measured against the last completed close before the window opened.
