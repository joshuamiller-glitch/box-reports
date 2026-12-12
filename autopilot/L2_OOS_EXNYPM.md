# L2 OUT OF SAMPLE: NO NY PM ENTRIES AFTER A NY AM DAY OF -20k OR WORSE (EX-NYPM, 12 Dec 2026; PATH; observed legs, cap-10k lots, NY AM closed P/L of the day = closed NY AM trades (sum at the NP entry second) <= -20,000 blocks the NP entry; 32 weeks; description; the rule was found on all 32 weeks, the halves below are an expanding-block check, not a fit)

ALL 32 WEEKS: 4 days, 20 NP trades removed, their $ +11520 (winners 13 +54960, losers 7 -43440): the rule gains -11520
FIRST HALF (days before 2026-06-22): 3 days, 15 NP trades removed, their $ -14899 (winners 9 +28061, losers 6 -42960): the rule gains +14899
SECOND HALF (from 2026-06-22): 1 days, 5 NP trades removed, their $ +26419 (winners 4 +26899, losers 1 -480): the rule gains -26419
RECENT 12 weeks: 1 days, 5 NP trades removed, their $ +26419 (winners 4 +26899, losers 1 -480): the rule gains -26419
RANDOM 20 weeks: 3 days, 15 NP trades removed, their $ -14899 (winners 9 +28061, losers 6 -42960): the rule gains +14899

## The days where the rule fires (NY AM day result and NP day result at cap 10k, path; "removed" = NP trades entered after the NY AM closed loss reached -20k)
| date | week set | NY AM day $ | NP day $ (all trades) | NP trades that day | removed trades | removed $ | NP day $ if removed | books removed |
|---|---|---|---|---|---|---|---|---|
| 2024-10-23 | random | -30875 | +12572 | 4 | 4 | +12572 | +0 | NP-DELTA,NP-DOW |
| 2025-01-27 | random | -23120 | -2610 | 5 | 5 | -2610 | +0 | KO-NPA04,NP-DELTA,NP-DOW |
| 2025-05-30 | random | -22860 | -24861 | 6 | 6 | -24861 | +0 | KO-NPA04,NP-DELTA,NP-DOW |
| 2026-10-01 | recent | -24332 | +26419 | 5 | 5 | +26419 | +0 | NP-BOND,NP-DELTA |

TOTAL: NY AM days -101188; NP days +11520; removed +11520; NP after the rule +0; days where the rule helped (removed $ < 0): 2 of 4; hurt: 2.

NOTE: exact NY AM day results by date are not in EX-GATE's rows (R25 / BE rows are aggregates); the path day results above are at cap-10k lots, 22-book legs, signs and ranks; this rule is the cross-session part of the NY-only limit (the NY-only pooled limit also counted NP losses for later NP entries).
## L2c: BLOCK NP ENTRIES WHEN NY AM + NP CLOSED P/L OF THE DAY <= -20k (NY AM trades NOT limited) vs L2 strict (NY AM closed only)
- L2 strict (NY AM closed <= -20k): ALL 20 trades, $ removed +11520 -> rule gain -11520 on 4 days; first half (before 2026-06-22): 15 trades, $ removed -14899 -> rule gain +14899; second half: 5 trades, $ removed +26419 -> rule gain -26419; recent 12 weeks: 5 trades, $ removed +26419 -> rule gain -26419; random 20: 15 trades, $ removed -14899 -> rule gain +14899
- L2c combined (NY AM + NP closed <= -20k): ALL 59 trades, $ removed -11061 -> rule gain +11061 on 17 days; first half (before 2026-06-22): 34 trades, $ removed -38673 -> rule gain +38673; second half: 25 trades, $ removed +27612 -> rule gain -27612; recent 12 weeks: 16 trades, $ removed +13292 -> rule gain -13292; random 20: 43 trades, $ removed -24353 -> rule gain +24353
  by book: KO-NPA04 20 -3705; NP-BOND 4 +12590; NP-DELTA 23 -656; NP-DOW 12 -19290