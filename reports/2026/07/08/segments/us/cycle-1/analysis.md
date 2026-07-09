# US Segment - 2026-07-08

> The July 8 US session was a split tape: geopolitical risk from the renewed Iran escalation pulled the broad market lower and pushed oil-sensitive cyclicals down, while AI-chip leadership kept the Nasdaq and Nasdaq-100 positive. The S&P 500 slipped **0.28% to 7,482.71**, the Dow fell **1.09% to 52,348.39**, and the Nasdaq Composite rose **0.20% to 25,870.65** [C-2026-07-08-US-SPX-CLOSE, C-2026-07-08-US-DOW-CLOSE, C-2026-07-08-US-NASDAQ-CLOSE]. Breadth was poor even though the mega-cap technology sleeve held up: Reuters reported that declining S&P 500 constituents outnumbered advancers by **3.5 to 1**, while Yahoo's quote surface showed the Russell 2000 down **0.88% to 2,956.39** [C-2026-07-08-US-BREADTH, C-2026-07-08-US-RUT-CLOSE].

## Index tape

The market's defensive character was clearest in the spread between broad cyclicals and AI-linked growth. The **Nasdaq-100 closed at 29,252.56, up 0.27%**, with Nvidia up **3.65%** and Broadcom up **4.8%** after Apple said it would spend more than $30 billion under a chip-supply agreement [C-2026-07-08-US-NDX-CLOSE, C-2026-07-08-US-NVDA, C-2026-07-08-US-AVGO]. That was enough to leave the Nasdaq Composite positive, but not enough to lift the equal-ish risk surface: Reuters said **nine of 11 S&P 500 sectors declined**, led by industrials down **3.41%** and materials down **2.45%** [C-2026-07-08-US-SECTORS]. The S&P 500 remained up about **9% year to date**, so the session was a risk-off interruption inside an intact 2026 advance rather than a confirmed trend break [C-2026-07-08-US-SPX-YTD].

## Rates, volatility, and dollar

The macro overlay turned less friendly. The US Treasury's official daily par-yield curve put the **2-year yield at 4.21%** and the **10-year yield at 4.56%** on July 8, consistent with Reuters' note that the selloff spread into bonds as oil jumped and inflation worries returned [C-2026-07-08-US-UST2Y, C-2026-07-08-US-UST10Y]. Yahoo's VIX quote surface showed the **VIX at 16.90, up 4.77%**, with the page's previous-close field at **16.13** and a day range of **16.35 to 18.91** [C-2026-07-08-US-VIX]. The dollar was firm but not a clean risk-off surge: the Yahoo Dollar Index page showed a **101.02 previous-close field** at collection, with a one-day performance marker of **-0.32%** and a day range of **100.95 to 101.28** [C-2026-07-08-US-DXY].

## Drivers

The main driver was geopolitical. Reuters reported that President Donald Trump said an interim deal aimed at ending the Iran war was "over" and warned Washington would likely carry out additional strikes, which helped lift Brent crude futures by **5.2%** and hit energy price-sensitive travel names [C-2026-07-08-US-IRAN, C-2026-07-08-US-BRENT]. That oil/rates shock explains why the S&P and Dow closed lower even as chip leadership recovered. The secondary driver was the AI rebound: Broadcom rallied on Apple's spending plan, Nvidia rose on a report that China would allow top AI firms limited H200 purchases, and the PHLX chip index rose **2.23%** [C-2026-07-08-US-SOX].

## Data gaps and conflicts

- Reuters supplied final closes for the S&P 500, Nasdaq Composite, Dow, sector leadership, breadth, oil narrative, and selected movers, but did not include Russell 2000, Nasdaq-100, VIX, or DXY levels in the article.
- Yahoo quote pages are mutable live surfaces. The Russell 2000, Nasdaq-100, VIX, and Dollar Index observations are therefore marked medium confidence and described as quote-surface values collected after the July 8 session rather than immutable official exchange close records.
- The Cboe VIX history CSV was reachable but did not expose a July 8 row at collection time; the segment uses Yahoo for the VIX close-level observation and records that basis explicitly.

## Read

**Risk-off breadth under an AI-chip cushion.** The session was not a clean equity selloff: Nasdaq-100 strength, Broadcom's Apple-linked rally, Nvidia's China-chip headline, and a higher PHLX chip index kept the growth benchmark positive. But the underlying message was defensive: S&P breadth was 3.5-to-1 negative, nine sectors fell, the Russell 2000 lagged, yields rose, VIX climbed, and the oil shock revived inflation risk. For the next cycle, the key question is whether the Iran/oil impulse remains an overnight headline risk or becomes a sustained rates shock that starts to pressure the same AI leadership that held the tape together on July 8.

## Provenance

- `S-2026-07-08-101` - Reuters US market close article for index closes, sectors, breadth, drivers, and selected movers.
- `S-2026-07-08-102` - US Treasury official daily yield curve CSV for July 8 2-year and 10-year yields.
- `S-2026-07-08-103` - Yahoo Finance Russell 2000 quote surface.
- `S-2026-07-08-104` - Yahoo Finance Nasdaq-100 quote surface.
- `S-2026-07-08-105` - Yahoo Finance VIX quote surface.
- `S-2026-07-08-106` - Yahoo Finance US Dollar Index quote surface.

All material numbers in this segment are backed by `sources.yaml` and `claims.jsonl`; mutable quote-surface observations are labelled as such instead of promoted to official closes.
