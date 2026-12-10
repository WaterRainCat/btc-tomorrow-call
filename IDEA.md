# Idea: BTC breaks S1 after CPI — the post-hike tape, not the ETF bounce

The brief is one sentence (1–160 characters) giving an exact BTC/USD
price call for tomorrow (2026-12-11) plus the single catalyst behind it.
The judge (a sharp crypto market strategist) weighs, in order: (1) a
complete call — exact level, day, one catalyst, readable at a glance;
(2) a concrete mechanism — a scheduled event, a data print, a flows
figure or a technical level, not broad sentiment; (3) an unambiguous
number and direction; (4) conviction — one direction, no hedging;
(5) a clean sentence, no filler.

## What the market actually looked like on Dec 10 (grounding)

All figures were checked by web search on Dec 10, 2026 (sources:
Finnhub, CoinGecko via several aggregators, TFTC/Farside ETF tracker,
Liqwall, ForexR, BLS release calendar).

- BTC ~$48,100–$48,300 around midday UTC, down ~3% on the day and
  ~9% on the week; 30-day return about −35%. Dec 9 close ~$49,978
  (Finnhub daily close $50,433), Dec 9 intraday high $51,100, Dec 8
  close $47,328, Dec 5 low $41,310.
- Daily pivot $49,275, S1 support $47,483 — price is already trading
  below the pivot, between S1 and the pivot.
- The Fed raised its policy rate 25bp on Dec 9, to 4.00–4.25%
  (unanimous vote). November CPI is released today, Dec 10, at
  8:30am ET (13:30 UTC) — the week's scheduled data print, landing
  the day after the hike. No top-tier US release is scheduled for
  Dec 11 (Friday); the US government funding deadline falls Dec 11.
- US spot BTC ETFs: net inflow +$177.1M on Dec 9 (FBTC +$130.1M,
  IBIT +$60.9M), the third straight inflow day, $809M over Dec 7–9 —
  but December month-to-date is still −$566M after $620M left in
  November, and the Dec 9 high of $51,100 was a short squeeze that
  failed, not a breakout.
- Derivatives: BTC funding is negative (about −0.0029% per 8h on
  average, −10% APR on Hyperliquid) — shorts pay longs. 24h BTC
  liquidations $320–375M, with shorts taking the larger share
  (66.79%) as the $51,100 pop squeezed them, then price dumped.
  Within 10% below spot sit $115M of long liquidations, the largest
  single level $39.8M at $44,700; within 10% above, $101M of shorts,
  largest $15.0M at $51,450. Binance accounts are 67.4% long
  (long/short ratio 2.07). Fear & Greed Index 5 — extreme fear.

The angle: the field's default call will be the bounce — "ETF
inflows, oversold, reclaim $50,000". But the inflows have not stopped
the slide (price is down 3% today despite them), the $51,100 squeeze
already failed, and the tape is bearish: below the daily pivot the
day after a Fed hike, with CPI landing today. This call takes the
other side of the bounce and names a checkable mechanism — post-CPI
selling breaks the named S1 support at $47,483, and the $115M of
long liquidations stacked below it does the rest. The $47,000 target
is ~2.4% below spot: just under S1, not a round-number guess and not
a stretch.

## Candidates

1. **(122 chars, chosen)** "BTC slides to $47,000 on Dec 11 as
   post-CPI selling breaks the $47,483 support and $115M of longs
   below it get liquidated."
2. **(129 chars)** "BTC reclaims $50,000 on Dec 11 as three days of
   $809M ETF inflows absorb the post-CPI dip and shorts paying
   funding get squeezed."
3. **(118 chars)** "BTC falls to $46,500 on Dec 11 as Friday traders
   de-risk into the weekend and the $47,483 support gives way under
   $115M of long liquidations."
4. **(120 chars)** "BTC closes at $47,483 on Dec 11 as post-CPI
   sellers test the S1 support and buyers step in exactly at the
   level."
5. **(131 chars)** "BTC drops to $44,700 on Dec 11 as the $39.8M
   long-liquidation cluster below spot triggers a cascade after
   the Fed hike."
6. **(124 chars)** "BTC jumps to $51,450 on Dec 11 as negative
   funding squeezes shorts and the $15M short cluster above spot
   gets hunted."

## Why the first one won

- **Complete call:** exact level ($47,000), exact day (Dec 11), one
  catalyst (post-CPI selling breaking S1) — all readable at a glance.
- **Concrete mechanism:** it names the scheduled print (CPI, today),
  the technical level it breaks ($47,483 S1) and the forced sellers
  ($115M of longs below it). Every number in it is real and was
  checked on Dec 10.
- **Conviction:** one direction, one level, no hedge, no
  throat-clearing.
- **Originality:** the S1-break plus liquidation-stack read is not
  the field's default ETF-inflow bounce, and it follows the day's
  tape (below pivot, post-hike, CPI day) rather than fighting it.
- **Economy:** 122 characters, one sentence, no filler.

## Why the others lost

- Candidate 2 is the field's default bounce call: the $809M inflow
  figure is real, but inflows have not stopped today's 3% slide, and
  the $51,100 squeeze already failed — "absorbs the dip" asserts a
  turn the tape contradicts.
- Candidate 3 has the same direction and a real mechanism, but
  "Friday de-risk" is a weaker, generic catalyst than the CPI print,
  and $46,500 is a less anchored target than $47,000 just under S1.
- Candidate 4 names the level but hedges the direction — it calls a
  test of support and a buy at the same time, so the reader cannot
  tell which side of the level the close lands on.
- Candidate 5 names a real cluster ($39.8M at $44,700) but $44,700
  is 7% below spot — a cascade that deep needs a bigger shock than
  one CPI print, and it reads as a stretch, not a sharp call.
- Candidate 6 has a real mechanism (negative funding, short cluster
  at $51,450) but fights the tape: price is down 3% and below the
  pivot the day after a hike, and the $51,100 squeeze just failed.

## Implementation

`main.py` (Python 3.13 standard library only, no network) writes the
chosen line plus a trailing newline to `$MAKEFUN_OUTPUT_DIR/entry.txt`,
defaulting to `/output` and creating the directory if needed. It
validates the line before writing — non-blank, single line, at most
160 characters (the gate), a dollar price level, the target day
("Dec 11"), a named catalyst keyword, and a single sentence (one
terminal period, no ". " inside, no !/?; a decimal point in a level
like "$47,483.50" is not a sentence break). The write is atomic
(temp file + rename) and the file is read back, compared byte for
byte, and re-validated against what actually landed on disk.
