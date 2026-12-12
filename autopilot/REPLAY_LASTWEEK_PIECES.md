# LAST WEEK (Mon 7 - Fri 11 Dec 2026) REPLAYED WITH EACH SURVIVING PIECE, day by day (W-OPS, 17:14Z box clock; merge of EX-LON's Asia / London part and EX-NYPM's NY part; plain words; times in UTC and in Mountain time = UTC minus 7 hours). READ THIS FIRST: this is a REPLAY of what happened on the live trades, on the price path, one week only; it is CHAIN LEVEL: the exact engine has paid about 0.1 to 0.3 of what a path replay shows, so use the SIGNS and the big days, not the dollar totals. The week is the in-table trades (the 70 Asia / London trades and the 4 NY books listed); the 72 trades outside the table are not here.
THE TWO PIECES REPLAYED
- HALF-CUT (KO-FIB only, 60 s rule): one minute after the entry, if the trade has never been up more than 0.10 of its stop and is now down at least 0.25 of its stop, sell half the lots (rounded: Asia / London part rounds half up) at the next price less one tick; the rest keeps its normal exit. Exact test over 32 weeks: +17.8k.
- STOP TO ENTRY (BE0) after the engine has sold its half at 0.5 of the target: if the trade reached 0.5 T and then came back to its entry price before the live exit, close at entry less one tick (fee 4.84 a lot). Exact test over 32 weeks: NY AM +31.7k, NY PM +20.3k, London +7.7k (history negative), Asia OFF. In this replay it is applied to the below-entry books only: Asia / London AS-FADE, KO-RVWB, AS-PNF, LO-BOND, kolnb09; NY NODE, OFI, BOLL, DOW. (Asia BE0 is OFF in the spec; its replay lines are shown for completeness.)
NOT replayed: KO-RVWB runner at 0.75 T (needs the live legs, not on the box for the live week), the model cuts and the runner dial (need exact cells).
## 1. ASIA AND LONDON (70 in-table trades): per day and session (actual dollars | with half-cut | with stop-to-entry | with both)
| day (UTC) | session | trades | actual | with half-cut | with BE0 | with both |
|---|---|---|---|---|---|---|
| Mon 7 Dec | Asia | 6 | +19,829 | +19,829 | +19,829 | +19,829 |
| Tue 8 Dec | Asia | 8 | +9,957 | +11,097 | +9,957 | +11,097 |
| Tue 8 Dec | London | 2 | +6,377 | +6,377 | +6,377 | +6,377 |
| Wed 9 Dec | Asia | 3 | +13,852 | +13,852 | +13,852 | +13,852 |
| Wed 9 Dec | London | 1 | -4,859 | -4,859 | -39 | -39 |
| Thu 10 Dec | Asia | 5 | +16,901 | +19,301 | +16,901 | +19,301 |
| Thu 10 Dec | London | 3 | +632 | +632 | +632 | +632 |
| Fri 11 Dec | Asia | 30 | +7,644 | +6,119 | +7,644 | +6,119 |
| Fri 11 Dec | London | 12 | +19,805 | +19,805 | +19,805 | +19,805 |
TOTAL: actual +90,138; half-cut +92,153 (+2,015); stop-to-entry +94,958 (+4,820); both +96,973. The five trades the pieces changed: (1) Tue 8 Dec KO-FIB trade 32 (12 lots), entry 01:11 UTC (Mon 18:11 Mountain): live -7,668; half-cut sells 6 lots at 60 s: 1,140 per the table below (the live trade still loses; the half-cut line for that day is +1,140 better). (2) Wed 9 Dec kolnb09 trade 80 (4 lots), entry 11:45 UTC (04:45 Mountain): live -4,859; it reached 0.5 T at 854 s, came back to entry at 985 s: stop-to-entry closes at entry: +4,820 better. (3) Thu 10 Dec KO-FIB trade 106 (24 lots), 02:33 UTC (Wed 19:33 Mountain): live -15,641; half-cut sells 12 lots: -480 on the day line. (4) Thu 10 Dec KO-FIB trade 107 (12 lots), 04:14 UTC (Wed 21:14 Mountain): live -7,703; half-cut sells 6 lots: +2,880. (5) Fri 11 Dec KO-FIB trade 197 (9 lots), 02:11 UTC (Thu 19:11 Mountain): live +1,246; half-cut sells 5 lots: -1,525 (it cuts a trade that would have recovered). Plain reading: the half-cut helped on 3 KO-FIB days (+3,155 net before the cost day) and cost 1,525 on one; stop-to-entry saved one London loss.
## 2. NY (books NY-NODE, NY-OFI, NY-BOLL, NP-DOW; stop-to-entry only; live lots; no half is sold in the live NODE book so BE0 applies to all lots)
| day (UTC) | book | trades | actual | with stop-to-entry | change |
|---|---|---|---|---|---|
| Tue 8 Dec | NP-DOW | 2 | +6,024 | +6,024 | 0 |
| Wed 9 Dec | NP-DOW | 2 | +6,364 | +2,234 | -4,130 |
| Thu 10 Dec | NP-DOW | 2 | +7,405 | +3,940 | -3,465 |
| Thu 10 Dec | NY-BOLL | 1 | +3,595 | -15 | -3,610 |
| Thu 10 Dec | NY-NODE | 29 | +10,716 | +31,228 | +20,512 |
| Thu 10 Dec | NY-OFI | 3 | +4,196 | +4,196 | 0 |
| Fri 11 Dec | NP-DOW | 1 | -1,520 | -1,520 | 0 |
| Fri 11 Dec | NY-BOLL | 3 | +4,745 | +3,565 | -1,180 |
| Fri 11 Dec | NY-NODE | 7 | -19,074 | -18,070 | +1,004 |
| Fri 11 Dec | NY-OFI | 2 | -17,131 | -17,131 | 0 |
TOTAL NY: actual +5,320; with stop-to-entry +14,451 (+9,131). The trades it changed (times UTC = Mountain +7): Thu 10 Dec NY-NODE trade 141 (9 lots, exit 15:08 UTC = 08:08 Mountain): live -16,510, it touched 0.5 T at 63 s and was back at entry at 76 s: stop-to-entry -45: +16,465 saved; NY-NODE trade 170 (18 lots, exit 17:00 UTC = 10:00 Mountain): live -15,840: +15,750 saved. The same rule cost 3 winners on NODE (trades 121, 151, 164: -5,909, -3,364, -2,430), 3 on NP-DOW / BOLL (-4,130, -3,465, -3,610) and -1,220 on a BOLL winner. Plain reading: ONE Thursday NODE string (two 9-18 lot trades that came back to entry) is the whole gain: without trades 141 and 170 the week is NEGATIVE (-23,084 on the changed trades); this is why the exact test (NY AM +31.7k over 32 weeks, 18 weeks better and 14 worse) is the evidence, not this week.
## 3. ONE LINE FOR JOSH: with both pieces last week would have been about +11,000 better chain-level (Asia / London +6,835, NY +9,131 less the NODE concentration); the half-cut helps a few KO-FIB days and costs one, stop-to-entry saves two big NODE losers and gives back seven winners. One week; chain level; the exact engine decides.
