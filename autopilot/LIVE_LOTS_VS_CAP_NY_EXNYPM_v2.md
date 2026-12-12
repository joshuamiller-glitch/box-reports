# LIVE LOTS vs THE CAP-10k TABLE, NY / NP BOOKS, LAST WEEK (EX-NYPM, 12 Dec 2026; live lots from EXGATE_LIVEWEEK_LABELS v5 (lots as traded) and cross-checked against LIVEWEEK_ACTUAL_trades_v1.csv (gross / (points per lot x 20)) and the engine replay LASTWEEK_ACTUAL_ENGINE_trades_v2.csv)

| book | trades | live lots by day (7 / 8 / 9 / 10 / 11 Dec) | median | max | cap-10k lots | median / cap | risk per trade at the median lots (lots x stop x 20) | cap risk |
|---|---|---|---|---|---|---|---|---|
| KO-NK2 | 4 | - / 2 / 4 / 2 / 2 | 2 | 4 | 3 | 0.7 | $4800 | $7200 |
| KO-NPA04 | 2 | 4 / - / - / 3 / - | 4 | 4 | 6 | 0.6 | $1750 | $3000 |
| NP-DELTA | 11 | - / - / - / 18,9,3,3,5,5 / 9,3,6,9,3 | 5 | 18 | 8 | 0.6 | $6000 | $9600 |
| NP-DOW | 7 | - / 6,6 / 6,12 / 9,9 / 6 | 6 | 12 | 6 | 1.0 | $9600 | $9600 |
| NY-BOLL | 4 | - / - / - / 3 / 3,3,3 | 3 | 3 | 4 | 0.8 | $7200 | $9600 |
| NY-EMA | 3 | - / - / - / 3 / 3,3 | 3 | 3 | 6 | 0.5 | $4800 | $9600 |
| NY-FIB | 17 | 4,4 / 8,4,4,4,4,4,2 / 8,4 / 3,3,3,2 / 3,6 | 4 | 8 | 4 | 1.0 | $9600 | $9600 |
| NY-NODE | 36 | - / - / - / 9,9,9,9,9,9,9,5,5,9,9,9,9,9,9,9,9,9,9,9,9,9,9,9,9,9,18,18,18 / 9,9,5,5,9,18,18 | 9 | 18 | 5 | 1.8 | $16200 | $9000 |
| NY-OFI | 5 | - / - / - / 5,5,9 / 5,9 | 5 | 9 | 8 | 0.6 | $6000 | $9600 |
| konma04 | 13 | - / 2,2,2 / 2,1,2 / 2,2,2,3 / 1,2,2 | 2 | 3 | 3 | 0.7 | $2400 | $3600 |
| konmc01 | 3 | - / - / 8 / 6 / 6 | 6 | 8 | 4 | 1.5 | $14400 | $9600 |

FINDINGS: (1) live lots by day match the engine replay of last week at live lots (LASTWEEK_ACTUAL_ENGINE: NODE 9 / 18, DELTA 9 / 18, konma04 2, KO-NK2 2-3, FIB 3): the exact engine run at LIVE lots reproduces the live lots; (2) live lots are the live sizer (session lots x ER(20) 5-minute multiplier 1.5 / 0.5 and the zone half, SIZER_LIVE_DEF.md), NOT the cap-10k rule: NODE trades at 9 lots (risk $16.2k at the 90-pt stop) and 18 lots (risk $32.4k) against a cap-10k lot count of 5 ($9.0k); DELTA 3-18 lots vs 8 (max 18; an earlier "25" was an implied-lots artefact); DOW 6-13 vs 6; konmc01 6-8 vs 4; (3) THE cap-10k FLOOR IS NOT APPLIED ON THE LIVE NY / NP BOOKS: the cap numbers in the spec floor section (K10 exact set) are a research cell; on NODE, DELTA, DOW, konmc01 and FIB the live lots exceed it; OFI (5-9 vs 8), BOLL, EMA, konma04, KO-NK2, KO-NPA04 are at or under it. (4) The EXACT rows (WL05, HC120 ...) are on the cap-10k cell (NODE 5 lots): at live lots the NODE dollar gain is about 9 / 5 = 1.8 times (x2 on 18-lot days), i.e. WL05 NODE +30.8k exact at the cap is about +55k at the live median lots; relay question 34: whether to apply the cap on NY live is a separate (floor) decision with the numbers in NY_FLOOR_NUMBERS_EXNYPM.md.
IMPORTANT CONSEQUENCE FOR THE SPEC: the LABEL LOTS used in my path replays and in EX-GATE's label files ARE the live lots (NODE 9 / 18, DELTA 3-18, DOW 6-13 ...: equal to the live fills last week and to the engine replay at live lots). So draft 9's line 'LABEL LOTS ARE NOT LIVE LOTS' should read 'label lots = live lots; the exact K10 rows are at the cap-10k lots'. This also explains part of the 'exact = 0.2-0.7 of path' ratio: path dollars are at live lots, exact rows at the cap (NODE 5 vs 9 / 18 live: ratio 0.46 on lots alone; DOW 0.64; DELTA 0.82; konmc01 0.62). The floor numbers in NY_FLOOR_NUMBERS_EXNYPM.md (label lots -> capped) therefore ARE the incremental effect of applying the cap on the live NY lots (not zero), subject to EX-GATE confirming that live lots = sizer lots (the statement that live lots follow the ER(20) sizer is inferred from SIZER_LIVE_DEF.md and the fills, not from a live-code read).


CORRECTION (v2): an earlier version listed DELTA lots up to 25: an artefact of implying lots as gross / (points per lot x 20) on a trade with a tiny per-lot result; the live DELTA lots (v5 labels = fills) are 3, 3, 3, 3, 5, 5, 6, 9, 9, 9, 18 (max 18); the only 25+ lot trade in the live week is a 32-lot konmd03 (W-OPS).
