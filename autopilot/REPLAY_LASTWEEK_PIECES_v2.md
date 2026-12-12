# LAST WEEK (Mon 7 - Fri 11 Dec 2026) REPLAYED (v2 17:44Z box clock: NY part replaced by EX-NYPM's v2 with the cap and WL05 columns) WITH EACH SURVIVING PIECE, day by day (W-OPS, 17:14Z box clock; merge of EX-LON's Asia / London part and EX-NYPM's NY part; plain words; times in UTC and in Mountain time = UTC minus 7 hours). READ THIS FIRST: this is a REPLAY of what happened on the live trades, on the price path, one week only; it is CHAIN LEVEL: the exact engine has paid about 0.1 to 0.3 of what a path replay shows, so use the SIGNS and the big days, not the dollar totals. The week is the in-table trades (the 70 Asia / London trades and the 4 NY books listed); the 72 trades outside the table are not here.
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
## 2. NY / NP (EX-NYPM v2, 105 trades, 12 books; actual = live lots as traded; 'cap' = lots limited to the cap-10k table (per-lot result unchanged, fees ignored); WL05 = stop to entry once a trade has traded 0.5 T and fallen back to entry, books ON = NODE, OFI, BOLL, DOW, DELTA; chain level; times UTC, Mountain = UTC minus 7)
| day | session | trades | actual $ | with cap $ | with WL05 $ | with cap + WL05 $ |
|---|---|---|---|---|---|---|
| 2026-12-07 | NY AM | 2 | +7160 | +7160 | +7160 | +7160 |
| 2026-12-07 | NY PM | 1 | +1995 | +1995 | +1995 | +1995 |
| 2026-12-08 | NY AM | 11 | +18194 | +14990 | +18194 | +14990 |
| 2026-12-08 | NY PM | 2 | +6024 | +6024 | +6024 | +6024 |
| 2026-12-09 | NY AM | 7 | +3526 | -1007 | +3526 | -1007 |
| 2026-12-09 | NY PM | 2 | +6365 | +4330 | +2235 | +2265 |
| 2026-12-10 | NY AM | 44 | +35148 | +28506 | +52049 | +31916 |
| 2026-12-10 | NY PM | 9 | +25631 | +11182 | +22402 | +9082 |
| 2026-12-11 | NY AM | 21 | -61999 | -41300 | -62174 | -41922 |
| 2026-12-11 | NY PM | 6 | +11990 | +10677 | +11990 | +10677 |
| TOTAL | | 105 | +54034 | +42557 | +63401 | +41180 |


FRIDAY 11 DEC NY AM IS THE WORST DAY: actual -61,999; with the cap -41,300; with WL05 -62,174; both -41,922. THURSDAY 10 DEC NY AM: actual +35,148, WL05 +52,049 (the two NODE trades 141 and 170 carry it), cap +28,506.

LIVE LOTS vs THE CAP TABLE (last week): the live NY lots are ABOVE the cap-10k table on NODE (median 9, max 18 vs 5), DOW (6-12 vs 6), DELTA (up to 18 vs 8), konmc01 (6-8 vs 4), FIB (up to 8 vs 4), OFI (up to 9 vs 8): the live engine last week was uncapped (28.6% of ALL 252 live trades risked more than 10k; LO-CRUDE 8 of 8; relay question 34 asks the per-book cap): the 'with cap' columns are a HYPOTHETICAL floor.

## 3. ONE LINE FOR JOSH: stop-to-entry (WL05) last week: Asia / London +4,820 (BE0, one kolnb09 trade) plus the half-cut +2,015; NY / NP +9.4k (actual +54.0k -> +63.4k) but the NY cap, if it had applied, would have cost -11.5k (to +42.6k); with both +41.2k. In Asia / London the half-cut helps a few KO-FIB days and costs one, stop-to-entry saves two big NODE losers and gives back seven winners. One week; chain level; the exact engine decides.
