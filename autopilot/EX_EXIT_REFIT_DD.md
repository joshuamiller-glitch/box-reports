# EX_EXIT_REFIT_DD: exit-key re-fit for whole-book drawdown (EX-GATE, order 3 Dec 01:06Z item 3; research only; STATUS: RUNNING, tables fill as exact rows land)

LABELS: exact engine, size-neutral (SN) v84 whole book = TL3_EXS_SN1_AS84 + _LO + _NY + _NP exact daily, 2023-09..2026-10, in-sample; score = income per whole-book max DD (v84 base +3,925k / DD 38.2k / 102.8 per EX-NYPM). Keys are in fractions (give-back arm/keep of the range, trail as multiples of R, cut/stuck by minutes and fraction), so they scale with lots (no dollar thresholds). Held-out = 10 two-of-five block pairs; WF(a) = rolling pick on the trailing 183 days scaled so trailing max DD equals the base's, count the next 14 days a win if it earns more than the base; WF(b) = next-14-day income per DD above base; OLD = the old window count (DD <= base and worst week >= base), kept as a label.

## 1. What is queued (all class -3, queue_rows_safe + reorder dry/real, sorted-equal True)
| block | sets | rows | scope | lands |
|---|---|---|---|---|
| NY AM keys on NMA06 (MF8, x5) | 15 | 555 | profit G75_30, G90_30, G67_50, G75_50, G50_30, TR30_1, TR50_1, TR50_2, TR75_1; loss CUT15_50, CUT15_75, CUT30_50, CUT30_75, STK30_25, STK60_25; base has NO key on this stream | queued 2026-12-03 ~01:50Z; ~2-4 h after (queue length) |
| NY AM keys on NMD03 (MF11, x8) | 15 | 555 | same 15 keys | same |
| Asia keys (v84 MX16 + V3A02 + MX02 + V3A21 on TL3_EXS_SN1_AS84) | not yet | | needs the Asia SN set's per-book manager layout (EX-NYPM owns it) | after NY AM |
| NY PM keys (TL3_EXS_SN1_NP) | not yet | | same | after Asia |
Set names TL3_EXG_NY_<NMA06|NMD03>_<key>; builder code/exit_refit/build_ny_keys.py, scorer code/exit_refit/score_keys.py (whole-book metrics, held-out, WF a/b, OLD label).

## 2. NY AM keys on NMA06 and NMD03 (30 exact sets, 37 months each, DONE)
| set | income k | max DD k | score | worst week k | L26 k / DD k | L13 k / DD k | held-out of 10 | WF(a) % | WF(b) % | OLD % |
|---|---|---|---|---|---|---|---|---|---|---|
| BASE v84 (SN) | 3925 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 0 | 0 | 0 | 0 |
| NY_NMA06_G75_30 | 3748 | 49.2 | 76.2 | -27.1 | 783 / 33.9 | 350 / 25.9 | 2 | 33 | 33 | 33 |
| NY_NMA06_G90_30 | 3704 | 48.9 | 75.8 | -27.0 | 775 / 34.0 | 347 / 25.9 | 2 | 30 | 33 | 33 |
| NY_NMA06_G67_50 | 3813 | 44.4 | 86.0 | -26.6 | 800 / 30.8 | 357 / 29.7 | 1 | 33 | 38 | 20 |
| NY_NMA06_G75_50 | 3797 | 43.8 | 86.7 | -26.4 | 798 / 30.8 | 355 / 29.7 | 1 | 32 | 35 | 20 |
| NY_NMA06_G50_30 | 3766 | 50.4 | 74.7 | -26.8 | 795 / 31.2 | 356 / 25.7 | 2 | 32 | 35 | 35 |
| NY_NMA06_TR30_1 | 3864 | 45.3 | 85.3 | -31.1 | 848 / 33.6 | 389 / 28.7 | 0 | 23 | 38 | 22 |
| NY_NMA06_TR50_1 | 3872 | 46.0 | 84.1 | -31.9 | 854 / 33.6 | 388 / 29.7 | 0 | 30 | 33 | 7 |
| NY_NMA06_TR50_2 | 3925 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 0 | 10 | 9 | 0 |
| NY_NMA06_TR75_1 | 3925 | 38.7 | 101.3 | -29.3 | 863 / 29.7 | 387 / 29.7 | 5 | 35 | 29 | 7 |
| NY_NMA06_CUT15_50 | 3897 | 45.3 | 86.1 | -32.2 | 860 / 29.7 | 391 / 29.7 | 1 | 16 | 26 | 10 |
| NY_NMA06_CUT15_75 | 3916 | 38.2 | 102.6 | -27.8 | 860 / 29.7 | 391 / 29.7 | 2 | 16 | 14 | 3 |
| NY_NMA06_CUT30_50 | 3921 | 38.2 | 102.7 | -24.1 | 859 / 29.7 | 389 / 29.7 | 5 | 20 | 22 | 0 |
| NY_NMA06_CUT30_75 | 3926 | 38.2 | 102.8 | -24.1 | 859 / 29.7 | 389 / 29.7 | 6 | 14 | 13 | 0 |
| NY_NMA06_STK30_25 | 3919 | 38.2 | 102.6 | -25.3 | 859 / 29.5 | 390 / 28.6 | 6 | 36 | 22 | 6 |
| NY_NMA06_STK60_25 | 3925 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 0 | 10 | 9 | 0 |
| NY_NMD03_G75_30 | 3733 | 42.3 | 88.2 | -24.1 | 831 / 29.2 | 384 / 25.7 | 0 | 30 | 33 | 25 |
| NY_NMD03_G90_30 | 3710 | 42.8 | 86.8 | -24.1 | 819 / 29.4 | 379 / 25.5 | 0 | 29 | 33 | 25 |
| NY_NMD03_G67_50 | 3787 | 40.4 | 93.8 | -24.1 | 841 / 29.2 | 383 / 29.0 | 0 | 25 | 33 | 19 |
| NY_NMD03_G75_50 | 3782 | 40.1 | 94.3 | -24.1 | 841 / 29.2 | 386 / 28.6 | 0 | 32 | 32 | 19 |
| NY_NMD03_G50_30 | 3769 | 41.7 | 90.3 | -24.1 | 844 / 29.2 | 385 / 26.4 | 1 | 33 | 38 | 25 |
| NY_NMD03_TR30_1 | 3793 | 41.9 | 90.6 | -24.1 | 850 / 29.2 | 386 / 27.6 | 2 | 35 | 41 | 30 |
| NY_NMD03_TR50_1 | 3796 | 41.7 | 91.1 | -24.1 | 851 / 30.0 | 386 / 30.0 | 3 | 28 | 29 | 17 |
| NY_NMD03_TR50_2 | 3896 | 38.2 | 102.0 | -24.1 | 863 / 29.2 | 393 / 28.3 | 3 | 48 | 38 | 14 |
| NY_NMD03_TR75_1 | 3875 | 38.2 | 101.5 | -24.2 | 863 / 29.2 | 395 / 27.1 | 0 | 20 | 25 | 7 |
| NY_NMD03_CUT15_50 | 3926 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 7 | 12 | 10 | 0 |
| NY_NMD03_CUT15_75 | 3925 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 0 | 10 | 9 | 0 |
| NY_NMD03_CUT30_50 | 3925 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 0 | 10 | 9 | 0 |
| NY_NMD03_CUT30_75 | 3925 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 0 | 10 | 9 | 0 |
| NY_NMD03_STK30_25 | 3925 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 0 | 10 | 9 | 0 |
| NY_NMD03_STK60_25 | 3925 | 38.2 | 102.8 | -24.1 | 860 / 29.7 | 391 / 29.7 | 0 | 10 | 9 | 0 |

Reading (plainly):
* NO KEY BEATS THE BASE on the score. Every NMA06 profit key (G, TR30/50/75) raises whole-book DD (43.8k to 50.4k vs 38.2k; score 74.7 to 86.7 vs 102.8) except the sets that do not bind; NMD03 profit keys also raise DD (40.1k to 42.8k; score 86.8 to 94.3). TR50_2 on NMD03 is the best profit key: +3,896k / 38.2k / 102.0 (-0.8%), L13 +393k with L13 DD 28.3k (base 29.7k): a small recent-window DD gain at -0.7% income, WF(a) 48%, held-out 3 of 10: it does not pass (needs >= 58% and >= 8 of 10).
* Loss-side keys: NMA06 CUT30_75 +3,926k / 38.2k / 102.8 and NMD03 CUT15_50 +3,926k / 38.2k / 102.8 are the base within +-1k: they change almost nothing (the cut rarely fires), held-out 6 and 7 of 10 only because a +1k income edge with the same DD wins some splits; WF(a) 14% and 12%: no.
* Rows identical to the base (NMA06 STK60_25 and TR50_2 as a no-key copy, NMD03 CUT15_75, CUT30_50, CUT30_75, STK30_25, STK60_25): the key never binds on this set (same 3,925k / 38.2k / 102.8); the 9-10% WF figure of an identical series is the tie floor, not a result.
* NMA06 TR75_1: +3,925k / 38.7k / 101.3, held-out 5 of 10, WF(a) 35%: no.
* worst week: no key lowers the -24.1k week; NMA06 trails and cuts make it -26k to -32k.
* So on size-neutral v84 the exit keys on NMA06 / NMD03 are already at the whole-book optimum: the existing no-key setting stays; the earlier lot / key grids of EX-FIT agree. Label: exact, size-neutral, in-sample, 37 months (2023-09..2026-10).

## 3. Asia and NY PM keys (queued, class -3, 3,482 rows)
Asia: 60 sets TL3_EXG_AS_<MF1|MF2|MF3|MF4>_<key> on TL3_EXS_SN1_AS84 (15 keys per stream; MF1 has cutat 30/0.5, MF2 gb 0.5/0.85 + cutat 15/0.5, MF3 tr 0.5/1.0 + cutat 15/0.5, MF4 no key; profit-side keys replace gb / tr / xi, loss-side replace cutat / stuck), 2,520 rows. NY PM: 26 sets TL3_EXG_NP_<MF2|MF3>_<key> on TL3_EXS_SN1_NP (gb / tr top-level, cutat in the ir dict; no stuck), 962 rows. Scoring: python code/exit_refit/score_keys.py NAMES.json OUT.csv AS|NP (same table as section 2). Expected landing ~2-5 h after queue (3 Dec ~03:00Z).
