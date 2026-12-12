# ASIA: PER-BOOK NUMBERS AND THE HALF-REACHERS THAT END BELOW ZERO (EX-LON, 12 Dec 2026; EXGATE_KC10_BASE_TRADES_69N_v1.csv (exact Sunday base KC10 = cap 10k + clip, no pair, 964 trades, 14 Sep - 9 Dec 2026) matched to the tape trade of the same book and entry time for the best excursion (903 of 964 matched; the tape ends 4 Dec, so the unmatched trades are 5-9 Dec); reached 0.5 T = best open profit >= 0.5 x the engine target (KO-FIB 60 pts, KO-RVWB 30, AS-PNF 22.5, AS-RSI 30, AS-FADE 22.5, KO-FADE 60, KO-V3B16 30); exact dollars at the exact lots; the Asia analogue of EX-NYPM's NY-NODE count (136 trades, -233.7k))

| book | trades (matched) | worst night | largest loss | reached 0.5 T (matched) | of those ending BELOW ZERO (n, dollars) | of those: full stop by the stop order (<= -0.9 R) | of those: exit at the lock (-0.1 R to -0.6 R) | of those: result >= 0 | +50% then full stop | all half-reachers $ |
|---|---|---|---|---|---|---|---|---|---|---|
| AS-FADE | 349 (320) | -10040 | -2820 | 177 | 15, -1635 | 0 | 12 | 162 | 0 | +177920 |
| AS-PNF | 116 (115) | -15919 | -10008 | 59 | 1, -148 | 0 | 1 | 58 | 0 | +213353 |
| AS-RSI | 70 (66) | -8644 | -9559 | 30 | 0, +0 | 0 | 0 | 30 | 0 | +77581 |
| KO-FADE | 44 (41) | -6134 | -5069 | 17 | 0, +0 | 0 | 0 | 17 | 0 | +98577 |
| KO-FIB | 159 (151) | -24073 | -9757 | 29 | 0, +0 | 0 | 0 | 29 | 0 | +220705 |
| KO-RVWB | 188 (174) | -15494 | -9719 | 109 | 3, -607 | 0 | 3 | 106 | 0 | +308229 |
| KO-V3B16 | 38 (36) | -7488 | -9679 | 15 | 0, +0 | 0 | 0 | 15 | 0 | +45105 |
| ALL SEVEN | 964 | | -10008 | 436 | 19, -2390 | | | | | |

READING: +50% then a full stop = 0 on every book (the half is sold at 0.5 T and the stop moves to the lock: the engine cannot take a full stop after the half). The Asia half-reachers that END BELOW ZERO are the runners stopped at the lock below entry (AS-FADE, KO-RVWB, AS-PNF stops at -0.5 R of the book stop after the half), 19 trades with -2390 dollars over 69 nights: small (largest per trade about -515) compared with NY-NODE's -233.7k over 136 trades, because the Asia lock is at -0.5 R of a 45-60 point stop (-22 to -30 points) on 4-11 lots, while KO-FIB (lock above entry) and AS-RSI / KO-FADE / KO-V3B16 (at or above entry) cannot end a half-reacher below zero except through a late stop: see the per-book columns. WL05-style lock (stop to ENTRY at 0.5 T) would turn those below-zero lock exits into roughly zero: the exact WL05 rows for Asia are +1.9k over 6 weeks and -118.4k in history (all books ON) and the spec keeps Asia OFF: the half-reachers below zero are the cost the lock leaves.