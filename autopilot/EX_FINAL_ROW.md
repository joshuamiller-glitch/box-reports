# EX_FINAL_ROW: the two final rows (EX-FIT, 2026-12-03; research only)

Exact engine, SIZE-NEUTRAL fills (EX-STOP sn.add), v84, 37 months 2023-09..2026-10 minus 2025-11, IN-SAMPLE row definitions; corrected NY stack caps (28,800 x lots / 22). Sessions are independent exact sets; the whole book is their daily sum. Score = income per unit of whole-book max DD. v84 base (TL3_EXS_SN1_AS84 + _LO + _NY + _NP): +3,925k / DD 38.2k / worst week -24.1k / worst day -29.2k / L26 +860k (DD 29.7k) / L13 +391k (DD 29.7k) / score 102.8. No month is negative in any row (worst month 0).

## Rows (set names)
- SCORE-FIRST: Asia TL3_EXF_V84_BOTH14_15_SN (v84 Asia + BOTH14_cusum_28, 15 min) + London d1 TL3_EXS_SN1_LO + NY AM TL3_EXF_R22_NY_joint_cap_SN + NY PM TL3_EXS_SN1_NP. NY AM = d1 NY lots (NY-FIB 4 / NMC01 4 / NMA04 1 / NMA06 5 / NMD03 8) + NME03 x2 (e_t120_s120_T60_cd5) + NMC10 x2 + NYC27 x3; stack cap 37,964; day caps NY-FIB + NMC01; stream caps [72,000, 21,600] as built.
- INCOME-AND-RECENT-DD-FIRST: same, but London = TL3_EXF_R28_LO_noG_SN (d1 London LNC08 2 / LNB09 2 / LNB07 3 / LNA03 4 / LNB04 2 / LNH07 1 + LNC10 1 + LNF09 3 + LND07 1, no LNG01; keys as v4-F1; layers SZW3 / DLC N=3 / builder stack cap; day caps LNC08 / LNA03 / LNB04).

## Table
| | v84 base | SCORE-FIRST | INCOME-FIRST |
|---|---|---|---|
| income | +3,925k | +4,635k | +4,872k |
| max DD | 38.2k | 33.6k | 36.5k |
| worst week / day | -24.1k / -29.2k | -24.0k / -28.4k | -21.6k / -27.5k |
| worst month | 0 | 0 | 0 |
| score | 102.8 | 138.1 | 133.4 |
| last 26 weeks | +860k (DD 29.7k) | +1,161k (DD 33.6k) | +1,246k (DD 36.5k) |
| last 13 weeks | +391k (DD 29.7k) | +507k (DD 30.5k) | +553k (DD 22.4k) |
| score with Mar 2025 + Apr 2024 episodes removed | 104.3 | 131.3 | about 126 (not recomputed on this exact pair) |
| held-out PLAIN (3 of 5 blocks picked, read on 2; fixed rows), score>base / DD<=base | | 10/10 / 8/10 | 10/10 / 6/10 |
| held-out NESTED (pick by score on 3 blocks between the row and base, read on 2), score>base / DD<=base | | 10/10 / 9/10 | 9/10 / 7/10 |
| NESTED over a 14-row candidate family (final rows, R22, R21, R26 a/b/c with and without BOTH14, BOTH14 alone), picked row read on test blocks | | 9/10 score>base, 7/10 DD<=base (family-level, picks vary: R26b x3, noG+R22 x2, R26b+B14 x2, NY R22+B14 x1, R26c x1, R26c+B14 x1) | |
| equal-DD walk-forward (a) L13 / L26 / all | | 100% / 88% / 76% | 92% / 85% / 72% |
| plain next-period (b) L13 / L26 / all | | 69% / 58% / 54% | 69% / 65% / 55% |
| old strict (period DD <= base and income) as label | | 25% | 33% |

Walk-forward = 67 fourteen-day periods 2024-04..2026-10 (EX-NYPM method code/nypm/adds_score_wf.py, table autopilot/ex_fit_work/r29_wf.md); (a) = row scaled so its trailing-183-day max DD equals the base's, win if it earns more next period; bar 58%.

## Gates and variants (all exact, size-neutral)
- Without LNG01 (fails the 27-of-30 date-shift test): improves the row (London R21 + R22 NY 127.1 -> 129.9; ww -24.6k -> -21.9k). Without NYC27: DD 33.9k -> 45.2k, score 102.9: keep it. NME03 at T0 bracket: income +54k but DD +1.5k, score 123.4 vs 127.1: keep T60. Corrected stack cap: R22 unchanged.
- Asia exit key (EX-GATE TL3_EXG_AS_MF3_STK30_25 swapped for the v84 Asia part with the BOTH14 delta added back): score-first +4,614k / DD 33.6k / score 137.4 (key lowers income 21k, DD unchanged); income-first +4,850k / 36.5k / 132.8; STK60_25 worse (126.3 on score-first): NO key on this row. (Approximation: BOTH14 delta added linearly to the keyed Asia set.)
- R26 lighter weights (NME03 1 / NMC10 2 / NYC27 3 or 1 / 1 / 2 with London LNC10 1 / LNG01 1 / LNF09 1 / LND07 1 or LNG01 1 + LND07 1) score 134.5 to 138.9 but carry LNG01; the forms without LNG01 (R31 d = LNC10 1 + LNF09 1 + LND07 1, e = LNF09 1 + LND07 1) are queued, not read.

## Ladder
- EARLIER (R21 + R22 NY, with LNG01, no BOTH14, Asia and NY PM SN k, caps 28,800 x k): x1 score 127.1 / DD 38.2k; x2 113.4 / 81.6k; x3 101.3 / 137.7k; x5 96.2 / 237.8k: DD super-linear (+7% / +20% / +25% above linear).
- SCORE-FIRST ladder with corrected caps: NY AM sets TL3_EXF_R30_NY2_SN / NY3_SN / NY5_SN (caps 28,800 x 29 x k / 22) queued (111 rows); London d1 at x k = R5_LO20_SN / R11_LO3_SN / R11_LO5_SN; Asia = SN k Asia + the BOTH14 delta scaled linearly (label), NY PM SN k. NOT READ YET: pending rows.

## Not done
Perturbation gate (handed to EX-NYPM), BOTH14 at the better-net bracket (needs the grid's event generator), nested held-out over the weight grid itself (only over the listed candidate rows), ladder read.

---
## Update 3 Dec 05:10Z (order 0458Z): without BOTH14, LND07 test, corrected-cap ladder
Same method and base as above (exact, size-neutral, v84; income / DD / worst week / worst day / L26 / L13 / score).
(a) FINAL ROW WITHOUT BOTH14 = d1 London + NY AM R22 cap (TL3_EXF_R22_NY_joint_cap_SN) + Asia v84 + NY PM SN1: +4,587k / DD 33.9k / ww -24.3k / wd -25.4k / L26 +1,134k (DD 31.6k) / L13 +494k (DD 29.1k) / score 135.5; held-out plain score>base 10/10, DD<=base 9/10; NESTED (pick row vs base on 3 blocks, read on 2) 9/10 and 9/10; equal-DD WF (a) 100% / 81% / 72%, (b) 69% / 58% / 52%; strict 24%. BOTH14 adds +48k income, -0.3k DD, score +2.6 (138.1): small.
(b) LND07: London variants on R22 NY cap, with and without BOTH14 (score; held-out score>base / DD<=base):
| London | no BOTH14 | + BOTH14 |
|---|---|---|
| d1 London, no adds | +4,587k / 33.9k / ww -24.3k: 135.5; 9/10, 9/10 | +4,635k / 33.6k / -24.0k: 138.1; 10/10, 9/10 |
| LNC10 1 + LNF09 3 + LND07 1 (R28 noG) | +4,823k / 37.1k / -21.9k: 129.9; 9/10, 7/10 | +4,872k / 36.5k / -21.6k: 133.4; 9/10, 7/10 |
| LNC10 1 + LNF09 3 (NO LND07, TL3_EXF_R32_LO_nGnD_SN) | +4,752k / 38.2k / -23.3k: 124.4; 9/10, 6/10 | +4,800k / 34.6k / -23.0k: 138.7; 9/10, 9/10 |
| LNF09 3 only (R32_LO_F09only) | +4,688k / 36.9k / -23.7k: 127.2; 9/10, 7/10 | +4,737k / 34.8k / -23.4k: 136.2; 10/10, 9/10 |
| LNC10 1 + LNF09 1 + LND07 1 (R31_LO_d, light weights) | +4,770k / 34.0k / -22.2k: 140.4; 9/10, 9/10 | +4,818k / 35.9k / -21.9k: 134.2; 10/10, 7/10 |
| LNF09 1 + LND07 1 (R31_LO_e) | +4,705k / 34.2k / -24.1k: 137.4; 10/10, 9/10 | +4,753k / 36.2k / -22.3k: 131.4; 10/10, 7/10 |
READ: LND07 x1 adds income (+71k with, +72k without BOTH14 at the R28 weights) but its effect on DD flips sign with BOTH14 (without B14 it lowers DD 38.2k -> 37.1k; with B14 it raises 34.6k -> 36.5k): it is inside the 2-3k noise of the base's DD episodes, so no evidence LND07 earns its place; the score-best forms are d1 London + BOTH14 (138.1) and LNC10 1 + LNF09 3 + BOTH14 (138.7, +165k income, DD +1.0k, held-out 9/10 and 9/10), or without BOTH14 the light-weight R31_LO_d (140.4). London adds raise income at an equal score; they do not lower DD.
(c) CORRECTED-CAP LADDER of the final row (NY AM R30 sets with cap 28,800 x 29 x k / 22; London d1 x k = R5_LO20_SN / R11_LO3_SN / R11_LO5_SN; Asia and NY PM SN k; BOTH14 delta scaled linearly x k, label), DD ratio to x1:
| k | without BOTH14: income / DD / ww / score / DD ratio | with BOTH14: income / DD / ww / score / DD ratio |
|---|---|---|
| 1 | +4,587k / 33.9k / -24.3k / 135.5 / 1.00 | +4,635k / 33.6k / -24.0k / 138.1 / 1.00 |
| 2 | +8,830k / 70.1k / -50.8k / 126.0 / 2.07 | +8,927k / 64.8k / -49.5k / 137.8 / 1.93 |
| 3 | +13,300k / 130.0k / -74.6k / 102.3 / 3.84 | +13,447k / 135.8k / -72.7k / 99.0 / 4.04 |
| 5 | +21,858k / 226.3k / -125.4k / 96.6 / 6.68 | +22,102k / 236.0k / -122.3k / 93.7 / 7.03 |
DD is proportional to lots at x2 (2.07 / 1.93) and super-linear from x3 (3.8-4.0 for 3x) and x5 (6.7-7.0 for 5x); worst week stays roughly proportional (x5: 5.2x / 5.1x). The x3 and x5 DD is the last-26-week DD (the recent period sets the max), so the recent months scale worse than the full history. (d) managed-exit BOTH14 re-score: waiting for EX-GATE's sets.

---
## Update 4 Dec 3 05:40Z: ladder re-issued with the NY per-stream cap scaled (EX-GATE finding), stream caps in lots-scaled form
Cause (EX-GATE): the NY AM per-stream cap [72,000, 21,600] was not scaled with lots in my R30 sets; with the caps x k (TL3_EXF_R30x_NY2 / NY3 / NY5_SN) the ladder is near-linear. This supersedes the 'super-linear from x3' reading in Update 3 (and the earlier note that EX-STOP found the stream cap harmless at x4/x5: it is not harmless at the final row's 29 NY lots x k).
KEYS TO CARRY (lots-scaled): NY AM stream cap = [72,000 x L / 29, 21,600 x L / 29] where L = total NY AM lots of the row (29 for the final row: FIB 4 + NMC01 4 + NMA04 1 + NMA06 5 + NMD03 8 + NME03 2 + NMC10 2 + NYC27 3), i.e. [2,483 x L, 745 x L] per lot; stack cap 28,800 x L / 22 (37,964 at L = 29); day caps NY-FIB + NMC01 (count, not scaled). At x1 (L = 29) these are the as-built 72,000 / 21,600 / 37,964, so every x1 number in this file is UNCHANGED (score-first 138.1, without BOTH14 135.5, income-first 133.4).
LADDER (exact, size-neutral; NY AM = R30x_NY k; London d1 x k = R5_LO20_SN / R11_LO3_SN / R11_LO5_SN; Asia SN k + BOTH14 delta x k linear, label; NY PM SN k; DD ratio to x1):
| k | WITHOUT BOTH14: income / DD / ww / score / ratio | BOTH14 c_t8_s150 | MANAGED BOTH14 (TL3_EXG_B14K_et40s60_Tm90) |
|---|---|---|---|
| 1 | +4,587k / 33.9k / -24.3k / 135.5 / 1.00 | +4,635k / 33.6k / -24.0k / 138.1 / 1.00 | +4,676k / 33.4k / -22.7k / 140.2 / 1.00 |
| 2 | +8,806k / 70.1k / -50.8k / 125.7 / 2.07 | +8,903k / 64.8k / -49.5k / 137.4 / 1.93 | +8,984k / 69.3k / -48.5k / 129.7 / 2.08 |
| 3 | +13,228k / 104.6k / -74.6k / 126.4 / 3.09 | +13,374k / 103.5k / -72.7k / 129.2 / 3.08 | +13,496k / 103.1k / -71.1k / 130.9 / 3.09 |
| 5 | +21,672k / 175.4k / -125.4k / 123.6 / 5.18 | +21,916k / 172.5k / -122.3k / 127.0 / 5.14 | +22,118k / 172.9k / -119.6k / 127.9 / 5.18 |
DD is now about proportional to lots (3.09x at x3, 5.18x at x5; x2 2.07x), worst week about proportional (x5: 5.2x), and the score decays 7-9 % from x1 to x5 (135.5 -> 123.6 without BOTH14). The x2 DD (70.1k without BOTH14) is the x2 London R5_LO20_SN set, whose own caps were not re-derived. At x1 the managed BOTH14 row is +4,676k / DD 33.4k / ww -22.7k / wd -26.6k / L26 +1,174k (DD 31.2k) / L13 +522k (DD 31.2k) / score 140.2 (vs 138.1 for c_t8_s150): held-out and walk-forward on this exact managed row are EX-GATE's; I did not run them.

---
## CANDIDATE TABLE (EX-FIT, 3 Dec 06:05Z; exact, size-neutral, v84, in-sample; base columns: v84 = +3,925k / 38.2k / score 102.8; v87 = the relay's held final row = d1 London + NY R22 cap + Asia v84 + NY PM, +4,587k / 33.9k / ww -24.3k / score 135.5)
Held-out and equal-DD walk-forward are against v84 (EX-NYPM method; the v87-based reads for the London adds follow in the next update). nested = pick the row vs v84 on 3 blocks, read on 2. Lots rows: NY R22 = NME03 x2 + NMC10 x2 + NYC27 x3; stack caps lots-scaled.
| row | income | max DD | ww | wd | worst month | L26 (DD) | L13 (DD) | score | vs v87 score | held-out plain score / DD | WF (a) L13 / L26 / all | WF (b) L13 / L26 / all |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| v87 (no BOTH14, d1 London) | +4,587k | 33.9k | -24.3k | -25.4k | 0 | +1,134k (31.6k) | +494k (29.1k) | 135.5 | 0 | 10/10, 9/10 (nested 9/10, 9/10) | 100 / 81 / 72% | 69 / 58 / 52% |
| score-first (v87 + BOTH14 c_t8_s150) | +4,635k | 33.6k | -24.0k | -28.4k | 0 | +1,161k (33.6k) | +507k (30.5k) | 138.1 | +2.6 | 10/10, 8/10 (nested 10/10, 9/10) | 100 / 88 / 76% | 69 / 58 / 54% |
| v87 + managed BOTH14 (B14K et40s60 Tm90) | +4,676k | 33.4k | -22.7k | -26.6k | 0 | +1,174k (31.2k) | +522k (31.2k) | 140.2 | +4.7 | 10/10, 9/10 | 100 / 88 / 78% | 69 / 62 / 54% |
| v87 + V3C18 60 (Asia) | +4,739k | 32.9k | -24.6k | -25.7k | 0 | +1,167k (32.9k) | +497k (32.9k) | 144.1 | +8.6 | 10/10, 8/10 | 100 / 88 / 79% | 62 / 58 / 57% |
| v87 + V3C18 15 (Asia) | +4,763k | 33.5k | -24.6k | -25.7k | 0 | +1,164k (33.5k) | +495k (33.5k) | 142.3 | +6.8 | 10/10, 8/10 | 100 / 85 / 78% | 62 / 62 / 58% |
| v87 + MX22 15 (Asia) | +4,591k | 35.0k | -25.8k | -25.4k | 0 | +1,138k (31.5k) | +499k (29.0k) | 131.3 | -4.2 | 10/10, 9/10 | 100 / 81 / 69% | 69 / 62 / 55% |
| light London d (LNC10 1 + LNF09 1 + LND07 1) | +4,770k | 34.0k | -22.2k | -24.6k | 0 | +1,202k (34.0k) | +531k (24.5k) | 140.4 | +4.9 | 10/10, 7/10 | 92 / 85 / 75% | 69 / 69 / 65% |
| light London nD (LNC10 1 + LNF09 1, NO LND07) | +4,696k | 33.6k | -23.6k | -25.4k | 0 | +1,164k (32.0k) | +509k (26.7k) | 139.8 | +4.3 | 10/10, 8/10 | 92 / 85 / 75% | 77 / 73 / 55% |
| light London e (LNF09 1 + LND07 1) | +4,705k | 34.2k | -24.1k | -24.5k | 0 | +1,186k (34.2k) | +523k (27.4k) | 137.4 | +1.9 | 10/10, 8/10 | 92 / 85 / 72% | 62 / 62 / 52% |
| income-first (R28 noG + BOTH14 c_t8_s150) | +4,872k | 36.5k | -21.6k | -27.5k | 0 | +1,246k (36.5k) | +553k (22.4k) | 133.4 | -2.1 | 10/10, 6/10 (nested 9/10, 7/10) | 92 / 85 / 72% | 69 / 65 / 55% |
| light London d + V3C18 60 | +4,922k | 33.8k | -23.3k | -24.8k | 0 | +1,235k (29.2k) | +534k (28.3k) | 145.6 | +10.1 | 10/10, 8/10 | 100 / 88 / 79% | 62 / 62 / 57% |
| light London d + managed BOTH14 | +4,859k | 33.1k | -20.6k | -26.1k | 0 | +1,242k (33.1k) | +559k (26.7k) | 147.0 | +11.5 | 10/10, 7/10 | 100 / 88 / 75% | 62 / 62 / 52% |
Ladder (corrected-cap R30x, London d1 x k, Asia SN k + Asia delta x k linear, NY PM SN k; score at x1 / x2 / x3 / x5 and DD ratio): v87 135.5 / 125.7 / 126.4 / 123.6 (1.00 / 2.07 / 3.09 / 5.18); + BOTH14 c_t8_s150 138.1 / 137.4 / 129.2 / 127.0; + managed BOTH14 140.2 / 129.7 / 130.9 / 127.9. Ladders of the other rows not run.
LIGHT LONDON PERTURBATION (lots +/-1 around LNC10 1 / LNF09 1 / LND07 1, no BOTH14, score): LNC10 2 134.3; LNF09 2 137.8; LND07 2 140.1; LNC10 0 (= e) 137.4; LNF09 0 141.7; LND07 0 (= nD) 139.8: range 134.3-141.7 on the v87 135.5; five of six at or above v87. Held-out 10/10 score in every variant, DD 5-8/10.
Asia adds on the NY trio (v87 Asia + London d1): V3C18 60 is the best (score +8.6 over v87, held-out 10/10 and 8/10, WF (a) 79%); MX22 15 hurts (-4.2).
Note on (b) (plain next-period income per DD above base): over all periods it is 52-58% for every row (v87 52%, V3C18 15 58%); only the equal-DD form (a) is clearly above the 58% bar (69-79%). The (b) cells for the Asia and London-add rows in this table were corrected 06:15Z from the full-column table (autopilot/ex_fit_work/r34_wf.md).

---
## Update 5 (3 Dec 06:55Z): NME03 lot cliff and EX-LONB's R37 London sets, on v87 (v87 = +4,587k / DD 33.9k / ww -24.3k / score 135.5; L26 +1,134k (31.6k); L13 +494k (29.1k))
NME03 lots in the NY trio (exact, size-neutral, caps lots-scaled; whole book = Asia v84 + d1 London + NY variant + NY PM):
| NY variant | income | DD | ww | wd | L26 (DD) | L13 (DD) | score |
|---|---|---|---|---|---|---|---|
| NME03 x1 | +4,538k | 33.0k | -24.4k | -25.4k | +1,114k (31.6k) | +489k (30.3k) | 137.3 |
| NME03 x2 (= v87) | +4,587k | 33.9k | -24.3k | -25.4k | +1,134k (31.6k) | +494k (29.1k) | 135.5 |
| NME03 x3 | +4,806k | 40.2k | -26.6k | -25.2k | +1,224k (40.2k) | +529k (31.9k) | 119.4 |
| NME03 x4 | +4,863k | 41.4k | -29.2k | -25.5k | +1,248k (40.2k) | +534k (30.7k) | 117.4 |
| x2 + day cap on NME03 | +4,541k | 35.6k | -24.3k | -25.4k | +1,129k (29.0k) | +498k (28.7k) | 127.5 |
| x3 + day cap on NME03 | +4,722k | 42.5k | -27.8k | -25.2k | +1,216k (34.9k) | +536k (31.3k) | 111.0 |
| x3, no entries 11:00-11:30 ET | +4,858k | 41.4k | -30.0k | -27.9k | +1,234k (40.2k) | +530k (28.4k) | 117.3 |
| x3, entries only before 10:30 | +4,801k | 39.6k | -27.5k | -27.9k | +1,215k (37.8k) | +528k (27.8k) | 121.3 |
| x3, entries only before 10:00 | +4,728k | 41.7k | -27.8k | -27.9k | +1,180k (41.7k) | +506k (27.8k) | 113.4 |
THE CLIFF: at x2 the whole-book max DD is the 3-day episode 2026-02-16..02-19 (33.9k); at x3 the max DD moves to a 6-day episode 2026-06-30..07-06 (40.2k), which is where NME03's extra lot lands on top of the book's own loss. The weeks that cost the most when NME03 goes x2 -> x3 are 2024-12-30 week (-9.2k), 2023-10-09 (-8.9k), 2025-06-09 (-7.5k), 2026-05-18 (-7.3k), 2025-09-01 (these are also NME03's worst 1-lot weeks). NO FIX WORKS: a day cap on NME03 lowers x2 income 46k and raises its DD (35.6k), and at x3 it lowers income and raises DD (42.5k); time-of-day benches (no 11:00-11:30; before 10:30; before 10:00) leave x3 DD at 39.6-41.7k; the T0 bracket (see 05:10Z note) at x2 gave DD +1.5k. NME03 x1 has the best score (137.3) and the lowest DD (33.0k) for 49k less income: lots x1 or x2, never x3-x4.
R37 London sets (EX-LONB), whole book on v87 (held-out and WF against v87; plain / equal-DD):
| London | income | DD | ww | wd | L26 (DD) | L13 (DD) | score | held-out score / DD (of 10) | WF (a) L13 / L26 / all | WF (b) L13 / L26 / all |
|---|---|---|---|---|---|---|---|---|---|---|
| R37 a = d1 London + LNA10 x2 + LNC10 x1 | +4,733k | 33.0k | -26.4k | -24.2k | +1,173k (29.9k) | +518k (21.1k) | 143.4 | 8 / 8 | 77 / 77 / 64% | 62 / 65 / 57% |
| R37 b = a + LNH01 x3 + LNC06 x1 | +4,868k | 34.1k | -24.8k | -26.6k | +1,210k (29.7k) | +539k (20.9k) | 142.9 | 10 / 4 | 69 / 54 / 61% | 62 / 62 / 57% |
| R37 c = d1 London + LNA10 x2 + LNB02 x2 + LNC07 x2 | +4,761k | 33.4k | -32.3k | -23.9k | +1,175k (32.7k) | +511k (22.5k) | 142.3 | 8 / 5 | 62 / 65 / 60% | 62 / 50 / 52% |
| light d (LNC10 1 + LNF09 1 + LND07 1) | +4,770k | 34.0k | -22.2k | -24.6k | +1,202k (34.0k) | +531k (24.5k) | 140.4 | 5 / 3 | 69 / 73 / 66% | 54 / 54 / 57% |
| light nD (LNC10 1 + LNF09 1) | +4,696k | 33.6k | -23.6k | -25.4k | +1,164k (32.0k) | +509k (26.7k) | 139.8 | 8 / 5 | 69 / 65 / 64% | 62 / 65 / 60% |
READ: against v87 the best London add is R37 a (score 143.4, +146k income, DD -0.9k, last-13-week DD 21.1k vs 29.1k; held-out 8/10 and 8/10; equal-DD (a) 64% over all periods) but its worst week is 2.1k worse than v87; R37 b adds income at an equal score but its DD held-out is 4/10; R37 c has a -32.3k worst week. The light London rows lose their held-out strength once the NY trio is in the base (5/10 and 3/10 for light d; 8/10 and 5/10 for light nD). Ladder of R37 a: TL3_EXF_R40_LOa2 / LOa3 / LOa5_SN queued (111 rows); light d: R38 queued.

V3C18 60 PERTURBATION (EX-NYPM, autopilot/EX_NYPM_NEW_BOOKS_V87.md section C; exact, size-neutral, vs v87; Asia swapped in): as set +4,739k / DD 32.9k / ww -24.6k / score 144.1 (held-out plain score 7/10, DD 5/10, WF 64%); delay 45 +4,754k / 32.9k / 144.6; delay 75 +4,744k / 32.9k / -24.0k / 144.3; lots 3 +4,719k / 32.3k / -24.9k / 146.1 (9/10, 5/10, WF 69%); lots 5 +4,795k / 34.2k / 140.3 (6/10, 4/10, WF 66%); delay 15 142.3. Score is flat (140.3-146.1) across delay and lots, so the perturbation passes on score; but plain held-out DD is only 4-5 of 10 on every row, i.e. the V3C18 gain is income at about equal DD (my nested held-out, which picks between the row and the base, read 10/10 and 9/10: the two definitions differ and the plain one is the stricter on DD). The date-shift luck test and bracket search for V3C18 are not yet run (EX-GATE).

## Update 6 (3 Dec 11:10Z): London-add ladders on v87 (NY R30x, Asia / NY PM size-neutral k sets, all caps scaled; no BOTH14)
| London | x1 | x2 | x3 | x5 |
|---|---|---|---|---|
| v87 d1 London | +4,587k / 33.9k / 135.5 | +8,806k / 70.1k / 125.7 | +13,228k / 104.6k / 126.4 | +21,672k / 175.4k / 123.6 |
| light d (LNC10 1 + LNF09 1 + LND07 1) | +4,770k / 34.0k / 140.4 | +9,055k / 73.2k / 123.7 | +13,630k / 100.5k / 135.6 | +22,293k / 166.0k / 134.3 |
| R37 a (LNA10 2 + LNC10 1) | +4,733k / 33.0k / 143.4 | +9,065k / 68.8k / 131.7 | +13,606k / 101.8k / 133.6 | +22,247k / 170.7k / 130.3 |
DD ratios to x1: v87 2.07 / 3.09 / 5.18; light d 2.15 / 2.96 / 4.89; R37 a 2.09 / 3.09 / 5.17: DD proportional to lots in all three. At x5 the London adds add +575k to +620k income and lower DD by 4.7k to 9.4k against the v87 London, i.e. the add holds at scale (light d score 134.3 and R37 a 130.3 vs 123.6). Worst weeks at x5: v87 -125.4k, light d -109.6k, R37 a -122.4k.
