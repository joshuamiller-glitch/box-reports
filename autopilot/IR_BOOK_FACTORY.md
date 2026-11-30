# IR_BOOK_FACTORY (IRX_, running table, started 29 Nov 2026 17:25Z; research only)

**NOTE 19:40Z: engine nets are upper bounds (entry priced at the start of the signal second); see IRX_ENGINE_VS_TAPE.md. IRX_F019 and H011 are not accepted.**

Format for IRJ: a book is listed as ACCEPT only on its own line that contains the word "accept" and the set name TL3_DX_<S>_<name>_A. Lines below with status "pending" or "rejected" deliberately do not use that word.

## Rule set (orders 1658Z, 1702Z, 1708Z)
Clean pick through 2025-06 AND 2025-09 on the library pool with 3 shuffled replicates (chance charge); buildable on run-merged prints from a trades-with-side feed with CONTINUOUS indicators (no monthly restarts); exact engine, 2 lots, alone: earlier and later months both positive; plateau; at most 2 books per (session, bar family, trigger family).

## CAUSAL ACCEPT LINES are appended at the end of this file by code/irx/IRX_watch2.py (earlier AND later months positive on the +1 s causal exact rows); the engine-basis lines below are NOT accepts any more

## (old heading) ENGINE-BASIS list (one per line; set name in the TL3_DX_<S>_<name>_A form)
- ENGINE-BASIS ONLY, superseded by the causal rule (not an accept line) TL3_DX_AS_IRX_F005_A : Asia vol_1100 + Supertrend(10, 4.0) flip, with, 12/150. EXACT-ENGINE 762 trades, $115.7k, weekly DD $13.8k, 9 stops (all in the later window), 126 bell-exit losses; earlier (to 2025-06) +$67.5k DD $4.7k 0 stops, later +$48.2k; clean pick p 0.026 / 0.017; joint sleeve +$115.7k and weekly DD slightly better (-$11,456 vs -$12,116). Pack: IRX_F005_BUILD_PACK.md.

- ENGINE-BASIS ONLY, superseded by the causal rule (not an accept line) TL3_DX_AS_IRX_F006_A : Asia lbrk_3_40 + profile-nodes retest (PRF1/PRF5 HVN/LVN/single-print lines), with, 25/120. EXACT-ENGINE 500 trades, $127.7k, weekly DD $10.4k, 19 stops (15 later), 103 bell-exit losses; earlier +$64.8k DD $7.5k, later +$62.9k; joint sleeve +$127.7k with weekly DD slightly BETTER; clean pick on the run-merged re-score at both cuts but NOT chance-charged (library pool does not hold this cell at both cuts). Pack: IRX_F006_BUILD_PACK.md.

- ENGINE-BASIS ONLY, superseded by the causal rule (not an accept line) TL3_DX_AS_IRL_A6_20_120_A : Asia dlt_200 + ADX(10) cross>=25 (the AS06 / AS11 trigger, continuous events) with, 20/120 (addendum IRX_AS06_T20_ADDENDUM.md). EXACT-ENGINE 770 trades, $119.2k, weekly DD $13.5k, 36 stops, 137 bell-exit losses; picked on months to 2025-09 (2nd of the ladder), later +$56.6k; added to NY09 + N6D + AS02 + NP01 + F005 + F006 it cuts the sleeve weekly DD from $11.4k to $8.3k and the worst week from $11.4k to $5.8k.

(other lines below are not accepted)

Previous line: First exact rows (TL3_DX_<S>_IRX_F001..F033_A, IRX_G001_A, IRX_G002_A) are queued; the first read is expected about 18:00-18:30Z.

## PENDING exact rows (set names; quick-sim = 1-s run-merged re-score on CONTINUOUS D8 rows, TICK-TAPE-class estimate, see IRX_TEN_CANDIDATES.md)
33 library cells TL3_DX_<S>_IRX_F001_A .. IRX_F033_A (AS 15, LO 11, NY AM 5, NY PM 2); IRX_G001_A (Asia cusum_80 levels_opens retest 10/150 on the run-merged D8 row: the IRN_AS028 cell, run-merged events differ from the stored ones in 135 of 1,036); IRX_G002_A (London vol_2500 va_break fade 15/150, CONTINUOUS version of IRX_LO02).

## REJECTED / NOT BUILDABLE (reason)
| set / cell | reason |
|---|---|
| IRX_NP02 (tik_200 keltner break_native fade 25/150) | stored version is MONTH-CALIBRATED (L per month, 2,000 blank bars each month); the continuous version IRX_NP04 (EXACT-ENGINE, 2 lots): 380 trades, $24.0k, weekly DD $29.8k, 18 stops, EARLIER (to 2025-06) net about -$6k, only FORWARD $30.2k: fails "earlier positive" |
| IRN_AS008, IRN_AS036, IRN_AS038, IRN_LO004 (tsf_10_120 / tsf_5_1200 / tsf_10_30 rows) | tsf bars collapse when rebuilt on run-merged prints (IRR_AS01 / AS04 lesson; tsf not in bars_c) |
| IRN_NP017 (nbtop_NYPM drb_2000 confluence cci) | nbtop = L2 top-of-book message bars: not buildable from a trades feed |
| IRN_NP025 (time_m_15 ma_ema price_native fade 12/150, NY PM) | buildable (15-minute clock bars, 506 of 506 events identical on run-merged prints; EXACT-ENGINE 497 trades, $65.9k, weekly DD $8.5k, 10 stops, later months $27.1k) BUT NOT a clean pick: the cell fails the stage-1 screen at the 2025-09 cut and at 2025-06 only brackets 4/30, 4/45, 6/30, 15/30 pass. Listed as "buildable, exact-positive, not clean-picked": use only if the relay waives the clean-pick rule |
| IRN_AS028 (cusum_80 levels_opens retest 10/150) | stored events not identical on run-merged bars (901 of 1,035 match): superseded by IRX_G001 above (pending) |
| IRX_AS01 vol_150, AS03 tik_600, AS04 tik_4000 | exact: DD $11.1k / forward negative / forward $0.7k |
| IRX_AS06 (monthly-restart events) | superseded by the continuous IRX_AS11 (EXACT-ENGINE 830 trades, $48.4k, DD $9.5k, 4 stops, 4 pt target) |
| IRX_LO01, LO03, NP03 | forward negative / DD $27k |

| IRX_F001 (NY AM vsess_30 mvote v3of5 25/90), IRX_F030 (Asia vsess_30 mvote 12/60) | exact income large ($312k / $130k) but 14% / 10% full stops and weekly DD $25.6k / $19.0k: the joint sleeve DD doubles (22.9k) / rises 50% (17.2k); momentum-vote style, not inverted-R: rejected for the ten (pack removed) |
| IRX_F019 (NY dlt_70 mvote), F027 (NY vol_750 mvote), F004 (Asia vol_750 mvote) | thousands of trades, weekly DD $31k / $132k / $60k, later windows negative (F027, F004): rejected |
| IRX_F002 (Asia vol_750 keltner walk_native 25/150) | earlier +$91k / later +$9.9k with weekly DD $27.8k and all 17 stops later: rejected |
| IRX_F003 (Asia wrenko_10 prior_day break), F033 (vsess_80 momentum_er), F012 (NY PM vsess_80 ma_ema), F014 | later windows near zero ($17k / $0.3k / $5.3k / $3.6k) with weekly DD $57.6k / $59.7k / $41.0k / $47.7k: rejected |
| IRX_F018 (Asia cdr_160 roc break_native 25/60) | BORDERLINE, pack posted (IRX_F018_BUILD_PACK.md) but not accepted: EXACT-ENGINE 457 trades $66.5k, weekly DD $10.7k, 68 stops (14.9 per 100), later +$22.0k; the sleeve weekly DD rises $11.5k -> $13.4k. Reserve book |
| IRX_AS07 (Asia dib_70000 fib60 false_break_native 15/150) | BORDERLINE, pack posted (IRX_AS07_BUILD_PACK.md) but not accepted: buildable and exact-positive (440 trades $73.8k, weekly DD $9.0k, 8 stops, earlier +$42.0k, later +$31.8k) but NOT a chance-distinguished clean pick (cell passes gates at both cuts only at 6/60.. brackets with p 0.4-0.6 vs shuffled replicates); heaviest build (stateful dib bars + 60-minute zigzag lines); the sleeve worst week worsens $7.7k -> $13.6k |
| IRX_F020 (Asia vsess_30 roc zero 20/120) | later 13 months only +$4.7k with weekly DD $17.8k: rejected (pack removed) |
| IRX_F015 (Asia dlt_70 mvote native 15/60) | 2,755 trades, 334 stops (12 per 100), weekly DD $16.1k: momentum-vote style; no pack |
| IRX_F009 (Asia trend_20 wick-renko ma_ema cross_native 25/150) | exact $93.3k but weekly DD $18.8k and later only +$12.7k: no pack |
| ladders (IRJ IRL sets), pick-earlier by net/DD on months to 2025-09 | NY09 best 15/120 ($126k, DD $7.5k), NY06-D 25/150 ($76k, DD $10.8k), AS06 trigger 20/120 ($119k, DD $13.5k: ACCEPTED above), NP01 20/120 ($26.9k, DD $10.0k, ratio 2.7: weak), AS02 has no good 10-25 pt cell (25/150 $46.9k DD $13.8k, later $9.6k): AS02 stays at 6/150 |
| IRX_G001 (Asia cusum_80 levels_opens retest 10/150, run-merged D8 row = the IRN_AS028 cell) | EXACT-ENGINE 788 trades $76.5k, weekly DD $16.9k, 9 stops; earlier (to 2025-09) +$32.1k, later +$44.4k; but NOT a clean pick: library pool p 0.63-0.95 at both cuts (not distinguished from chance), ratio 4.5: rejected (tier C) |
| IRX_G002 (London vol_2500 va_break fade 15/150, CONTINUOUS rows) | EXACT-ENGINE 730 trades $86,562, weekly DD $11,253, 11 stops; earlier (to 2025-09) $49,048, later $37,514 (DD $11,253). London book: only if the relay wants one |
| TL3_DX_NY_IRX_Z01_A NY09 ladder 15/120 | REJECTED-CAUSAL: CAUSAL EXACT 586 trades $42,407, weekly DD $23,585; to 2025-06 $46,043, from 2025-07 $-3,636, from 2025-10 $-5,719 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Z02_A : NY06-D ladder 25/150 | CAUSAL EXACT (events +1 s, 2 lots): 306 trades $44,518, weekly DD $17,642, 11 stops; to 2025-06 $25,592, from 2025-07 $18,925 (DD $17,642), from 2025-10 $13,848
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z03_A : AS06 trigger 20/120 | CAUSAL EXACT (events +1 s, 2 lots): 765 trades $33,695, weekly DD $40,395, 46 stops; to 2025-06 $28,017, from 2025-07 $5,678 (DD $40,395), from 2025-10 $9,345
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z04_A : F005 vol_1100 supertrend 12/150 | CAUSAL EXACT (events +1 s, 2 lots): 759 trades $81,299, weekly DD $23,182, 12 stops; to 2025-06 $57,233, from 2025-07 $24,065 (DD $23,182), from 2025-10 $24,683
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z05_A : F006 lbrk profile nodes 25/120 | CAUSAL EXACT (events +1 s, 2 lots): 493 trades $87,382, weekly DD $13,482, 23 stops; to 2025-06 $54,425, from 2025-07 $32,957 (DD $13,482), from 2025-10 $28,110
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z06_A : AS02 6/150 | CAUSAL EXACT (events +1 s, 2 lots): 432 trades $38,745, weekly DD $5,542, 1 stops; to 2025-06 $20,612, from 2025-07 $18,134 (DD $5,254), from 2025-10 $15,749
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z07_A : H011 wrenko fib15 25/90 | CAUSAL EXACT (events +1 s, 2 lots): 2928 trades $224,615, weekly DD $26,285, 334 stops; to 2025-06 $121,468, from 2025-07 $103,147 (DD $26,285), from 2025-10 $92,780
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z08_A : H002 mom_20 vwap 25/150 | CAUSAL EXACT (events +1 s, 2 lots): 2091 trades $150,880, weekly DD $44,690, 102 stops; to 2025-06 $133,328, from 2025-07 $17,552 (DD $44,690), from 2025-10 $7,513
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Z09_A : NP01 ladder 20/120 | CAUSAL EXACT (events +1 s, 2 lots): 158 trades $32,917, weekly DD $10,304, 9 stops; to 2025-06 $19,590, from 2025-07 $13,328 (DD $6,887), from 2025-10 $16,711
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Z10_A : IRR_NY09 4/150 | CAUSAL EXACT (events +1 s, 2 lots): 643 trades $34,953, weekly DD $9,152, 6 stops; to 2025-06 $10,214, from 2025-07 $24,738 (DD $5,454), from 2025-10 $19,867
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z11_A : AS11 (AS06 trigger) 4/150 | CAUSAL EXACT (events +1 s, 2 lots): 828 trades $29,741, weekly DD $16,275, 6 stops; to 2025-06 $28,299, from 2025-07 $1,442 (DD $16,275), from 2025-10 $3,608
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Z12_A : NP01 4/150 | CAUSAL EXACT (events +1 s, 2 lots): 174 trades $22,959, weekly DD $2,827, 0 stops; to 2025-06 $14,941, from 2025-07 $8,018 (DD $907), from 2025-10 $7,675
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Z13_A : F001 vsess_30 mvote NY AM 25/90 | CAUSAL EXACT (events +1 s, 2 lots): 2356 trades $323,195, weekly DD $23,232, 325 stops; to 2025-06 $244,138, from 2025-07 $79,057 (DD $23,232), from 2025-10 $48,489
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Z14_A : F024 vsess_80 er NY AM 25/90 | CAUSAL EXACT (events +1 s, 2 lots): 1369 trades $181,329, weekly DD $25,102, 180 stops; to 2025-06 $90,744, from 2025-07 $90,585 (DD $19,881), from 2025-10 $55,410
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z15_A : H003 vsess_200 profile_va 25/150 | CAUSAL EXACT (events +1 s, 2 lots): 1625 trades $129,970, weekly DD $30,056, 74 stops; to 2025-06 $91,983, from 2025-07 $37,987 (DD $30,056), from 2025-10 $43,045
| TL3_DX_AS_IRX_Z16_A H016 cusum_28 zones 20/120 | REJECTED-CAUSAL: CAUSAL EXACT 861 trades $61,348, weekly DD $36,348; to 2025-06 $58,225, from 2025-07 $3,123, from 2025-10 $-12,083 |
| TL3_DX_AS_IRX_Z17_A H017 mom_20 vwap 15/90 | REJECTED-CAUSAL: CAUSAL EXACT 3104 trades $60,860, weekly DD $80,707; to 2025-06 $78,741, from 2025-07 $-17,882, from 2025-10 $-31,944 |
| TL3_DX_AS_IRX_Z18_A H019 cdr_160 ichimoku 20/90 | REJECTED-CAUSAL: CAUSAL EXACT 463 trades $24,217, weekly DD $26,152; to 2025-06 $41,317, from 2025-07 $-17,099, from 2025-10 $-16,777 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z19_A : AS07 dib_70000 fib60 15/150 | CAUSAL EXACT (events +1 s, 2 lots): 438 trades $50,826, weekly DD $9,256, 8 stops; to 2025-06 $24,105, from 2025-07 $26,721 (DD $9,256), from 2025-10 $31,107
| TL3_DX_AS_IRX_Z20_A F018 cdr_160 roc 25/60 | REJECTED-CAUSAL: CAUSAL EXACT 460 trades $27,334, weekly DD $23,376; to 2025-06 $31,822, from 2025-07 $-4,488, from 2025-10 $-8,614 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z21_A : AS02 ladder 25/150 | CAUSAL EXACT (events +1 s, 2 lots): 389 trades $43,782, weekly DD $13,502, 12 stops; to 2025-06 $34,949, from 2025-07 $8,833 (DD $13,502), from 2025-10 $8,107
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Z22_A : AS06 trigger 20/100 | CAUSAL EXACT (events +1 s, 2 lots): 771 trades $37,900, weekly DD $36,459, 58 stops; to 2025-06 $34,517, from 2025-07 $3,384 (DD $36,459), from 2025-10 $4,673
| TL3_DX_NY_IRX_Z23_A NY09 ladder 12/100 | REJECTED-CAUSAL: CAUSAL EXACT 604 trades $59,570, weekly DD $15,091; to 2025-06 $57,890, from 2025-07 $1,679, from 2025-10 $-2,396 |
| TL3_DX_NY_IRX_Z24_A NY06-D ladder 10/150 | REJECTED-CAUSAL: CAUSAL EXACT 326 trades $20,606, weekly DD $14,331; to 2025-06 $-1,543, from 2025-07 $22,149, from 2025-10 $11,216 |
| TL3_DX_LO_IRX_Y01_A round 3 | REJECTED-CAUSAL: $42,658, weekly DD $22,278; to 2025-06 $52,554, from 2025-07 $-9,895, from 2025-10 $-15,338 |
| TL3_DX_NP_IRX_Y02_A round 3 | REJECTED-CAUSAL: $41,019, weekly DD $16,623; to 2025-06 $42,502, from 2025-07 $-1,483, from 2025-10 $-10,842 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y03_A : round 3 ev_21 with 10 pt fixed 120 | CAUSAL EXACT 585 trades $54,989, weekly DD $8,149, 9 stops; to 2025-06 $37,891, from 2025-07 $17,098, from 2025-10 $12,796
| TL3_DX_AS_IRX_Y04_A round 3 | REJECTED-CAUSAL: $42,720, weekly DD $22,833; to 2025-06 $39,916, from 2025-07 $2,804, from 2025-10 $-574 |
| TL3_DX_AS_IRX_Y05_A round 3 | REJECTED-CAUSAL: $-42,399, weekly DD $67,970; to 2025-06 $22,952, from 2025-07 $-65,351, from 2025-10 $-60,006 |
| TL3_DX_NP_IRX_Y06_A round 3 | REJECTED-CAUSAL: $-19,052, weekly DD $67,822; to 2025-06 $4,843, from 2025-07 $-23,895, from 2025-10 $-41,822 |
| TL3_DX_AS_IRX_Y07_A round 3 | REJECTED-CAUSAL: $7,143, weekly DD $16,075; to 2025-06 $14,963, from 2025-07 $-7,820, from 2025-10 $-5,309 |
| TL3_DX_AS_IRX_Y10_A round 3 | REJECTED-CAUSAL: $4,343, weekly DD $37,364; to 2025-06 $27,461, from 2025-07 $-23,118, from 2025-10 $-26,508 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y12_A : round 3 ev_20 with 10 pt fixed 120 | CAUSAL EXACT 766 trades $66,082, weekly DD $23,815, 17 stops; to 2025-06 $51,521, from 2025-07 $14,561, from 2025-10 $9,884
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y13_A : round 3 ev_21 with 8 pt fixed 120 | CAUSAL EXACT 588 trades $48,612, weekly DD $8,704, 7 stops; to 2025-06 $31,596, from 2025-07 $17,016, from 2025-10 $14,874
| TL3_DX_LO_IRX_Y14_A round 3 | REJECTED-CAUSAL: $44,212, weekly DD $17,489; to 2025-06 $48,329, from 2025-07 $-4,117, from 2025-10 $-9,559 |
| TL3_DX_NY_IRX_Y08_A round 3 | REJECTED-CAUSAL: $-7,114, weekly DD $20,678; to 2025-06 $2,427, from 2025-07 $-9,540, from 2025-10 $-14,673 |
| TL3_DX_NP_IRX_Y09_A round 3 | REJECTED-CAUSAL: $106,620, weekly DD $42,006; to 2025-06 $112,515, from 2025-07 $-5,895, from 2025-10 $-7,347 |
| TL3_DX_NY_IRX_Y11_A round 3 | REJECTED-CAUSAL: $45,610, weekly DD $23,319; to 2025-06 $46,562, from 2025-07 $-952, from 2025-10 $-11,667 |
| TL3_DX_NP_IRX_Y15_A round 3 | REJECTED-CAUSAL: $70,359, weekly DD $26,981; to 2025-06 $62,370, from 2025-07 $7,989, from 2025-10 $-5,130 |
| TL3_DX_LO_IRX_Y16_A round 3 | REJECTED-CAUSAL: $5,162, weekly DD $19,925; to 2025-06 $20,976, from 2025-07 $-15,815, from 2025-10 $-14,615 |
| TL3_DX_LO_IRX_Y17_A round 3 | REJECTED-CAUSAL: $7,107, weekly DD $19,061; to 2025-06 $21,401, from 2025-07 $-14,295, from 2025-10 $-13,890 |
| TL3_DX_NP_IRX_Y18_A round 3 | REJECTED-CAUSAL: $6,498, weekly DD $28,431; to 2025-06 $24,399, from 2025-07 $-17,901, from 2025-10 $-20,260 |
| TL3_DX_NP_IRX_Y19_A round 3 | REJECTED-CAUSAL: $-6,893, weekly DD $31,116; to 2025-06 $13,928, from 2025-07 $-20,821, from 2025-10 $-22,731 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y20_A : round 3 ev_21 with 10 pt ATR3 x 4.0 | CAUSAL EXACT 592 trades $29,793, weekly DD $7,220, 92 stops; to 2025-06 $16,374, from 2025-07 $13,419, from 2025-10 $12,704
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y21_A : round 3 ev_21 with 10 pt ATR3 x 4.5 | CAUSAL EXACT 592 trades $40,948, weekly DD $7,423, 73 stops; to 2025-06 $23,729, from 2025-07 $17,219, from 2025-10 $15,619
| TL3_DX_AS_IRX_Y22_A round 3 | REJECTED-CAUSAL: $15,019, weekly DD $19,238; to 2025-06 $-1,496, from 2025-07 $16,516, from 2025-10 $11,475 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y23_A : round 3 ev_20 with 8 pt ATR3 x 4.5 | CAUSAL EXACT 799 trades $15,209, weekly DD $14,208, 114 stops; to 2025-06 $904, from 2025-07 $14,306, from 2025-10 $10,380
| TL3_DX_AS_IRX_Y24_A round 3 | REJECTED-CAUSAL: $-16,119, weekly DD $37,009; to 2025-06 $17,573, from 2025-07 $-33,692, from 2025-10 $-33,683 |
| TL3_DX_AS_IRX_Y25_A round 3 | REJECTED-CAUSAL: $-18,956, weekly DD $39,966; to 2025-06 $18,390, from 2025-07 $-37,347, from 2025-10 $-36,168 |
| TL3_DX_NY_IRX_Y26_A round 3 | REJECTED-CAUSAL: $-5,248, weekly DD $20,848; to 2025-06 $4,285, from 2025-07 $-9,533, from 2025-10 $-16,533 |
| TL3_DX_NY_IRX_Y27_A round 3 | REJECTED-CAUSAL: $-6,820, weekly DD $25,960; to 2025-06 $9,072, from 2025-07 $-15,893, from 2025-10 $-21,983 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y101_A : factory2 ev_fc01_3 fade 15 pt fixed 120 | CAUSAL EXACT 431 trades $48,978, weekly DD $22,068, 16 stops; to 2025-06 $42,991, from 2025-07 $5,987, from 2025-10 $4,634
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y7003_A : factory2 ev_nbr with 12 pt fixed 120 | CAUSAL EXACT 277 trades $49,801, weekly DD $11,048, 3 stops; to 2025-06 $24,230, from 2025-07 $25,571, from 2025-10 $24,074
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y7001_A : factory2 ev_nbr with 12 pt fixed 120 | CAUSAL EXACT 1025 trades $45,396, weekly DD $25,648, 33 stops; to 2025-06 $11,680, from 2025-07 $33,716, from 2025-10 $38,465
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y7002_A : factory2 ev_nbr with 10 pt fixed 120 | CAUSAL EXACT 278 trades $39,789, weekly DD $11,928, 3 stops; to 2025-06 $22,795, from 2025-07 $16,994, from 2025-10 $16,297
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y7004_A : factory2 ev_nbr with 12 pt fixed 120 | CAUSAL EXACT 1278 trades $34,759, weekly DD $33,270, 51 stops; to 2025-06 $14,760, from 2025-07 $19,999, from 2025-10 $15,399
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y7005_A : factory2 ev_nbr with 12 pt fixed 120 | CAUSAL EXACT 331 trades $32,294, weekly DD $10,031, 10 stops; to 2025-06 $12,174, from 2025-07 $20,120, from 2025-10 $17,878
| TL3_DX_AS_IRX_Y7006_A round 3 | REJECTED-CAUSAL: $18,976, weekly DD $43,518; to 2025-06 $39,599, from 2025-07 $-20,624, from 2025-10 $-852 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y7007_A : factory2 ev_nbr with 12 pt fixed 120 | CAUSAL EXACT 124 trades $13,667, weekly DD $10,994, 5 stops; to 2025-06 $12,009, from 2025-07 $1,658, from 2025-10 $8,660
| TL3_DX_AS_IRX_Y7008_A round 3 | REJECTED-CAUSAL: $-22,203, weekly DD $31,939; to 2025-06 $2,531, from 2025-07 $-24,734, from 2025-10 $-24,769 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y7009_A : factory2 ev_nbr with 10 pt fixed 120 | CAUSAL EXACT 2383 trades $116,191, weekly DD $45,098, 84 stops; to 2025-06 $62,546, from 2025-07 $53,645, from 2025-10 $57,251
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y7010_A : factory2 ev_nbr with 10 pt fixed 90 | CAUSAL EXACT 2429 trades $126,578, weekly DD $49,151, 131 stops; to 2025-06 $63,173, from 2025-07 $63,405, from 2025-10 $59,830
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y7011_A : factory2 ev_nbr with 12 pt fixed 120 | CAUSAL EXACT 1588 trades $93,037, weekly DD $21,329, 59 stops; to 2025-06 $67,258, from 2025-07 $25,779, from 2025-10 $23,510
| TL3_DX_NP_IRX_Y7012_A round 3 | REJECTED-CAUSAL: $59,785, weekly DD $22,406; to 2025-06 $50,388, from 2025-07 $9,397, from 2025-10 $-6,999 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y7013_A : factory2 ev_nbr with 12 pt fixed 120 | CAUSAL EXACT 2284 trades $87,485, weekly DD $59,153, 101 stops; to 2025-06 $44,359, from 2025-07 $43,126, from 2025-10 $42,450
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y7014_A : factory2 ev_nbr with 6 pt fixed 90 | CAUSAL EXACT 2618 trades $59,502, weekly DD $31,567, 113 stops; to 2025-06 $15,267, from 2025-07 $44,235, from 2025-10 $32,910
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y7015_A : factory2 ev_nbr with 6 pt fixed 120 | CAUSAL EXACT 2576 trades $42,141, weekly DD $31,658, 66 stops; to 2025-06 $16,587, from 2025-07 $25,554, from 2025-10 $15,605
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y203_A : factory2 ev_fc02_140 fade 20 pt fixed 120 | CAUSAL EXACT 497 trades $81,342, weekly DD $15,899, 23 stops; to 2025-06 $70,095, from 2025-07 $11,247, from 2025-10 $4,664
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y206_A : factory2 ev_fc02_112 with 8 pt fixed 150 | CAUSAL EXACT 872 trades $70,417, weekly DD $17,394, 12 stops; to 2025-06 $56,497, from 2025-07 $13,920, from 2025-10 $7,727
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y207_A : factory2 ev_fc02_204 with 8 pt fixed 120 | CAUSAL EXACT 486 trades $65,423, weekly DD $6,755, 10 stops; to 2025-06 $35,461, from 2025-07 $29,963, from 2025-10 $26,126
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y208_A : factory2 ev_fc02_182 with 8 pt fixed 120 | CAUSAL EXACT 1971 trades $95,553, weekly DD $15,534, 45 stops; to 2025-06 $65,346, from 2025-07 $30,208, from 2025-10 $20,481
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y211_A : factory2 ev_fc02_219 with 25 pt fixed 90 | CAUSAL EXACT 468 trades $75,971, weekly DD $23,682, 54 stops; to 2025-06 $41,711, from 2025-07 $34,260, from 2025-10 $25,053
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y212_A : factory2 ev_fc02_168 fade 15 pt fixed 90 | CAUSAL EXACT 862 trades $84,631, weekly DD $26,052, 71 stops; to 2025-06 $48,627, from 2025-07 $36,003, from 2025-10 $9,012
| TL3_DX_AS_IRX_Y214_A round 3 | REJECTED-CAUSAL: $41,949, weekly DD $10,078; to 2025-06 $38,627, from 2025-07 $3,322, from 2025-10 $-612 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y215_A : factory2 ev_fc02_147 with 25 pt fixed 120 | CAUSAL EXACT 755 trades $76,848, weekly DD $25,716, 43 stops; to 2025-06 $37,354, from 2025-07 $39,494, from 2025-10 $38,008
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y216_A : factory2 ev_fc02_173 with 8 pt fixed 150 | CAUSAL EXACT 1056 trades $58,618, weekly DD $23,771, 19 stops; to 2025-06 $43,136, from 2025-07 $15,482, from 2025-10 $5,461
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y217_A : factory2 ev_fc02_45 with 20 pt fixed 90 | CAUSAL EXACT 2067 trades $91,717, weekly DD $29,291, 252 stops; to 2025-06 $57,128, from 2025-07 $34,589, from 2025-10 $28,975
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_NP_IRX_Y218_A : factory2 ev_fc02_94 with 15 pt fixed 150 | CAUSAL EXACT 785 trades $62,417, weekly DD $25,505, 29 stops; to 2025-06 $22,162, from 2025-07 $40,255, from 2025-10 $15,871
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y219_A : factory2 ev_fc02_19 with 20 pt fixed 150 | CAUSAL EXACT 378 trades $63,018, weekly DD $13,514, 8 stops; to 2025-06 $41,370, from 2025-07 $21,648, from 2025-10 $10,851
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y221_A : factory2 ev_fc02_80 fade 6 pt fixed 120 | CAUSAL EXACT 445 trades $52,615, weekly DD $6,911, 6 stops; to 2025-06 $34,709, from 2025-07 $17,906, from 2025-10 $13,513
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y222_A : factory2 ev_fc02_170 with 6 pt fixed 150 | CAUSAL EXACT 428 trades $36,470, weekly DD $9,282, 1 stops; to 2025-06 $25,376, from 2025-07 $11,094, from 2025-10 $9,739
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y224_A : factory2 ev_fc02_34 fade 6 pt fixed 150 | CAUSAL EXACT 424 trades $26,909, weekly DD $7,433, 2 stops; to 2025-06 $16,664, from 2025-07 $10,246, from 2025-10 $8,509
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y225_A : factory2 ev_fc02_142 fade 6 pt fixed 150 | CAUSAL EXACT 727 trades $37,999, weekly DD $12,040, 7 stops; to 2025-06 $19,523, from 2025-07 $18,476, from 2025-10 $11,431
| TL3_DX_AS_IRX_Y228_A round 3 | REJECTED-CAUSAL: $-4,381, weekly DD $18,113; to 2025-06 $4,515, from 2025-07 $-8,896, from 2025-10 $-3,905 |
| TL3_DX_AS_IRX_Y229_A round 3 | REJECTED-CAUSAL: $-3,598, weekly DD $24,333; to 2025-06 $10,437, from 2025-07 $-14,035, from 2025-10 $-14,749 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y231_A : factory2 ev_fc02_153 fade 12 pt fixed 120 | CAUSAL EXACT 438 trades $30,166, weekly DD $17,097, 16 stops; to 2025-06 $21,386, from 2025-07 $8,780, from 2025-10 $5,639
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y201_A : factory2 ev_fc02_170 with 25 pt fixed 90 | CAUSAL EXACT 562 trades $104,524, weekly DD $20,037, 70 stops; to 2025-06 $76,319, from 2025-07 $28,205, from 2025-10 $19,151
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y202_A : factory2 ev_fc02_145 fade 25 pt fixed 90 | CAUSAL EXACT 520 trades $107,948, weekly DD $19,017, 77 stops; to 2025-06 $61,334, from 2025-07 $46,614, from 2025-10 $32,346
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y204_A : factory2 ev_fc02_201 with 12 pt fixed 150 | CAUSAL EXACT 2079 trades $92,829, weekly DD $30,675, 81 stops; to 2025-06 $43,743, from 2025-07 $49,085, from 2025-10 $20,758
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y205_A : factory2 ev_fc02_134 with 25 pt fixed 120 | CAUSAL EXACT 979 trades $103,220, weekly DD $20,821, 98 stops; to 2025-06 $79,345, from 2025-07 $23,875, from 2025-10 $8,906
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y209_A : factory2 ev_fc02_142 with 20 pt fixed 90 | CAUSAL EXACT 990 trades $78,299, weekly DD $26,365, 127 stops; to 2025-06 $59,933, from 2025-07 $18,365, from 2025-10 $3,297
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y210_A : factory2 ev_fc02_118 fade 15 pt fixed 90 | CAUSAL EXACT 1282 trades $99,239, weekly DD $19,885, 106 stops; to 2025-06 $66,167, from 2025-07 $33,072, from 2025-10 $16,875
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y213_A : factory2 ev_fc02_152 with 10 pt fixed 90 | CAUSAL EXACT 683 trades $59,528, weekly DD $12,045, 35 stops; to 2025-06 $31,014, from 2025-07 $28,514, from 2025-10 $26,752
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y220_A : factory2 ev_fc02_83 fade 10 pt fixed 120 | CAUSAL EXACT 1148 trades $69,186, weekly DD $20,458, 36 stops; to 2025-06 $38,878, from 2025-07 $30,308, from 2025-10 $24,261
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y223_A : factory2 ev_fc02_156 with 25 pt fixed 90 | CAUSAL EXACT 834 trades $49,927, weekly DD $26,301, 117 stops; to 2025-06 $31,012, from 2025-07 $18,915, from 2025-10 $12,116
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y226_A : factory2 ev_fc02_196 fade 20 pt fixed 120 | CAUSAL EXACT 416 trades $39,903, weekly DD $15,746, 14 stops; to 2025-06 $20,829, from 2025-07 $19,074, from 2025-10 $18,202
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y227_A : factory2 ev_fc02_88 with 4 pt fixed 120 | CAUSAL EXACT 398 trades $20,871, weekly DD $11,726, 7 stops; to 2025-06 $10,661, from 2025-07 $10,210, from 2025-10 $5,648
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y230_A : factory2 ev_fc02_106 fade 6 pt fixed 120 | CAUSAL EXACT 206 trades $23,854, weekly DD $5,740, 0 stops; to 2025-06 $11,968, from 2025-07 $11,886, from 2025-10 $9,513
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y232_A : factory2 ev_fc02_70 fade 6 pt fixed 150 | CAUSAL EXACT 301 trades $25,650, weekly DD $5,452, 0 stops; to 2025-06 $12,139, from 2025-07 $13,511, from 2025-10 $10,341
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y233_A : factory2 ev_fc02_120 with 10 pt fixed 120 | CAUSAL EXACT 154 trades $15,632, weekly DD $5,899, 4 stops; to 2025-06 $6,640, from 2025-07 $8,992, from 2025-10 $6,209
| TL3_DX_NY_IRX_Y234_A round 3 | REJECTED-CAUSAL: $39,135, weekly DD $24,195; to 2025-06 $39,259, from 2025-07 $-124, from 2025-10 $-3,696 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y235_A : factory2 ev_fc02_22 with 12 pt fixed 90 | CAUSAL EXACT 219 trades $13,323, weekly DD $8,338, 20 stops; to 2025-06 $9,884, from 2025-07 $3,439, from 2025-10 $1,458
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y301_A : factory2 ev_fc03_492 fade 10 pt fixed 150 | CAUSAL EXACT 1698 trades $204,198, weekly DD $8,951, 28 stops; to 2025-06 $117,541, from 2025-07 $86,657, from 2025-10 $67,579
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y302_A : factory2 ev_fc03_255 with 25 pt fixed 150 | CAUSAL EXACT 825 trades $121,753, weekly DD $19,461, 30 stops; to 2025-06 $39,294, from 2025-07 $82,459, from 2025-10 $67,171
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_NP_IRX_Y306_A : factory2 ev_fc03_379 with 10 pt fixed 90 | CAUSAL EXACT 608 trades $72,985, weekly DD $10,854, 22 stops; to 2025-06 $28,361, from 2025-07 $44,624, from 2025-10 $29,865
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y307_A : factory2 ev_fc03_387 fade 20 pt fixed 120 | CAUSAL EXACT 290 trades $77,111, weekly DD $12,483, 6 stops; to 2025-06 $37,189, from 2025-07 $39,922, from 2025-10 $35,703
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y308_A : factory2 ev_fc03_445 with 25 pt fixed 120 | CAUSAL EXACT 295 trades $64,444, weekly DD $11,285, 15 stops; to 2025-06 $31,787, from 2025-07 $32,656, from 2025-10 $28,021
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y310_A : factory2 ev_fc03_352 fade 20 pt fixed 150 | CAUSAL EXACT 354 trades $73,240, weekly DD $12,270, 16 stops; to 2025-06 $48,394, from 2025-07 $24,845, from 2025-10 $9,875
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y314_A : factory2 ev_fc03_17 with 20 pt fixed 90 | CAUSAL EXACT 316 trades $45,744, weekly DD $12,187, 22 stops; to 2025-06 $10,902, from 2025-07 $34,842, from 2025-10 $32,709
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y321_A : factory2 ev_fc03_562 with 25 pt fixed 150 | CAUSAL EXACT 188 trades $55,356, weekly DD $25,228, 5 stops; to 2025-06 $18,378, from 2025-07 $36,979, from 2025-10 $30,996
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y324_A : factory2 ev_fc03_118 with 25 pt fixed 150 | CAUSAL EXACT 455 trades $50,191, weekly DD $18,591, 11 stops; to 2025-06 $31,593, from 2025-07 $18,598, from 2025-10 $10,764
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y332_A : factory2 ev_fc03_239 with 25 pt fixed 120 | CAUSAL EXACT 180 trades $31,235, weekly DD $10,362, 6 stops; to 2025-06 $20,976, from 2025-07 $10,259, from 2025-10 $5,697
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y334_A : factory2 ev_fc03_554 with 8 pt fixed 150 | CAUSAL EXACT 463 trades $14,112, weekly DD $11,944, 7 stops; to 2025-06 $5,491, from 2025-07 $8,621, from 2025-10 $6,512
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y338_A : factory2 ev_fc03_228 with 12 pt fixed 150 | CAUSAL EXACT 708 trades $12,759, weekly DD $40,109, 25 stops; to 2025-06 $10,987, from 2025-07 $1,772, from 2025-10 $1,071
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y339_A : factory2 ev_fc03_113 fade 10 pt fixed 90 | CAUSAL EXACT 1889 trades $16,652, weekly DD $20,082, 100 stops; to 2025-06 $1,668, from 2025-07 $14,984, from 2025-10 $13,349
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y342_A : factory2 ev_fc03_493 with 25 pt fixed 150 | CAUSAL EXACT 481 trades $38,620, weekly DD $15,474, 13 stops; to 2025-06 $21,517, from 2025-07 $17,103, from 2025-10 $15,814
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y346_A : factory2 ev_fc03_36 with 25 pt fixed 120 | CAUSAL EXACT 715 trades $51,003, weekly DD $16,310, 32 stops; to 2025-06 $12,778, from 2025-07 $38,225, from 2025-10 $32,198
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y347_A : factory2 ev_fc03_231 with 15 pt fixed 90 | CAUSAL EXACT 298 trades $19,017, weekly DD $11,537, 19 stops; to 2025-06 $7,429, from 2025-07 $11,588, from 2025-10 $6,493
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y348_A : factory2 ev_fc03_219 with 25 pt fixed 120 | CAUSAL EXACT 300 trades $54,107, weekly DD $16,444, 13 stops; to 2025-06 $22,683, from 2025-07 $31,424, from 2025-10 $26,110
| TL3_DX_AS_IRX_Y349_A round 3 | REJECTED-CAUSAL: $15,637, weekly DD $19,956; to 2025-06 $17,831, from 2025-07 $-2,194, from 2025-10 $-9,791 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y350_A : factory2 ev_fc03_361 with 25 pt fixed 90 | CAUSAL EXACT 675 trades $44,392, weekly DD $24,852, 69 stops; to 2025-06 $29,527, from 2025-07 $14,865, from 2025-10 $16,031
| TL3_DX_AS_IRX_Y352_A round 3 | REJECTED-CAUSAL: $26,862, weekly DD $10,400; to 2025-06 $26,082, from 2025-07 $780, from 2025-10 $-19 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y353_A : factory2 ev_fc03_399 with 25 pt fixed 150 | CAUSAL EXACT 552 trades $52,062, weekly DD $25,755, 21 stops; to 2025-06 $28,761, from 2025-07 $23,301, from 2025-10 $21,433
| TL3_DX_AS_IRX_Y356_A round 3 | REJECTED-CAUSAL: $16,364, weekly DD $12,199; to 2025-06 $20,150, from 2025-07 $-3,786, from 2025-10 $-4,134 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y357_A : factory2 ev_fc03_271 with 20 pt fixed 150 | CAUSAL EXACT 499 trades $17,847, weekly DD $21,082, 19 stops; to 2025-06 $10,601, from 2025-07 $7,246, from 2025-10 $4,439
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y359_A : factory2 ev_fc03_320 fade 25 pt fixed 90 | CAUSAL EXACT 200 trades $20,718, weekly DD $8,691, 15 stops; to 2025-06 $16,389, from 2025-07 $4,329, from 2025-10 $1,685
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y360_A : factory2 ev_fc03_144 with 15 pt fixed 90 | CAUSAL EXACT 211 trades $25,372, weekly DD $6,549, 11 stops; to 2025-06 $14,842, from 2025-07 $10,530, from 2025-10 $11,770
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y303_A : factory2 ev_fc03_565 with 25 pt fixed 120 | CAUSAL EXACT 1451 trades $140,636, weekly DD $25,650, 120 stops; to 2025-06 $75,890, from 2025-07 $64,745, from 2025-10 $54,367
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y304_A : factory2 ev_fc03_117 with 15 pt fixed 120 | CAUSAL EXACT 1482 trades $76,572, weekly DD $35,302, 104 stops; to 2025-06 $58,611, from 2025-07 $17,962, from 2025-10 $16,095
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y305_A : factory2 ev_fc03_190 fade 15 pt fixed 90 | CAUSAL EXACT 2885 trades $124,106, weekly DD $24,696, 268 stops; to 2025-06 $84,040, from 2025-07 $40,067, from 2025-10 $33,998
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y309_A : factory2 ev_fc03_493 with 25 pt fixed 150 | CAUSAL EXACT 1030 trades $146,644, weekly DD $21,076, 67 stops; to 2025-06 $66,847, from 2025-07 $79,797, from 2025-10 $57,605
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_NY_IRX_Y311_A : factory2 ev_fc03_379 with 20 pt fixed 90 | CAUSAL EXACT 742 trades $87,209, weekly DD $17,627, 80 stops; to 2025-06 $46,177, from 2025-07 $41,032, from 2025-10 $35,328
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y312_A : factory2 ev_fc03_528 with 8 pt fixed 150 | CAUSAL EXACT 1366 trades $76,171, weekly DD $14,241, 23 stops; to 2025-06 $45,347, from 2025-07 $30,824, from 2025-10 $7,000
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_NY_IRX_Y313_A : factory2 ev_fc03_419 with 15 pt fixed 150 | CAUSAL EXACT 367 trades $73,969, weekly DD $15,556, 6 stops; to 2025-06 $41,382, from 2025-07 $32,587, from 2025-10 $25,942
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y315_A : factory2 ev_fc03_598 fade 25 pt fixed 150 | CAUSAL EXACT 538 trades $91,125, weekly DD $27,240, 31 stops; to 2025-06 $71,753, from 2025-07 $19,373, from 2025-10 $17,548
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y316_A : factory2 ev_fc03_51 with 10 pt fixed 150 | CAUSAL EXACT 1303 trades $69,075, weekly DD $27,908, 41 stops; to 2025-06 $30,846, from 2025-07 $38,229, from 2025-10 $26,930
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y317_A : factory2 ev_fc03_290 fade 20 pt fixed 120 | CAUSAL EXACT 291 trades $73,153, weekly DD $12,706, 26 stops; to 2025-06 $23,923, from 2025-07 $49,230, from 2025-10 $46,713
| TL3_DX_NY_IRX_Y318_A round 3 | REJECTED-CAUSAL: $84,359, weekly DD $30,228; to 2025-06 $92,522, from 2025-07 $-8,162, from 2025-10 $-13,270 |
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_NY_IRX_Y319_A : factory2 ev_fc03_436 with 15 pt fixed 150 | CAUSAL EXACT 383 trades $64,016, weekly DD $14,681, 7 stops; to 2025-06 $35,639, from 2025-07 $28,378, from 2025-10 $20,538
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y320_A : factory2 ev_fc03_301 with 15 pt fixed 150 | CAUSAL EXACT 261 trades $45,304, weekly DD $11,189, 7 stops; to 2025-06 $29,658, from 2025-07 $15,646, from 2025-10 $9,202
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y322_A : factory2 ev_fc03_297 with 25 pt fixed 150 | CAUSAL EXACT 647 trades $96,913, weekly DD $18,295, 32 stops; to 2025-06 $68,793, from 2025-07 $28,120, from 2025-10 $4,778
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y323_A : factory2 ev_fc03_88 with 8 pt fixed 90 | CAUSAL EXACT 1832 trades $77,126, weekly DD $30,955, 108 stops; to 2025-06 $60,255, from 2025-07 $16,872, from 2025-10 $2,768
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y325_A : factory2 ev_fc03_549 fade 25 pt fixed 150 | CAUSAL EXACT 186 trades $48,251, weekly DD $12,374, 2 stops; to 2025-06 $22,198, from 2025-07 $26,053, from 2025-10 $18,318
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y326_A : factory2 ev_fc03_93 with 15 pt fixed 150 | CAUSAL EXACT 807 trades $89,770, weekly DD $22,437, 21 stops; to 2025-06 $44,592, from 2025-07 $45,179, from 2025-10 $41,083
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y327_A : factory2 ev_fc03_577 with 25 pt fixed 150 | CAUSAL EXACT 365 trades $40,904, weekly DD $21,832, 13 stops; to 2025-06 $25,865, from 2025-07 $15,039, from 2025-10 $7,559
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y328_A : factory2 ev_fc03_593 with 10 pt fixed 150 | CAUSAL EXACT 620 trades $48,167, weekly DD $15,804, 7 stops; to 2025-06 $28,351, from 2025-07 $19,815, from 2025-10 $12,910
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y329_A : factory2 ev_fc03_564 fade 25 pt fixed 120 | CAUSAL EXACT 432 trades $54,380, weekly DD $17,075, 28 stops; to 2025-06 $33,860, from 2025-07 $20,520, from 2025-10 $11,898
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y330_A : factory2 ev_fc03_441 fade 25 pt fixed 120 | CAUSAL EXACT 197 trades $30,765, weekly DD $16,420, 18 stops; to 2025-06 $27,087, from 2025-07 $3,679, from 2025-10 $557
| TL3_DX_NP_IRX_Y331_A round 3 | REJECTED-CAUSAL: $46,562, weekly DD $14,681; to 2025-06 $45,588, from 2025-07 $974, from 2025-10 $-2,583 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y333_A : factory2 ev_fc03_294 with 8 pt fixed 150 | CAUSAL EXACT 2750 trades $81,340, weekly DD $22,059, 41 stops; to 2025-06 $51,692, from 2025-07 $29,648, from 2025-10 $16,398
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y335_A : factory2 ev_fc03_354 fade 15 pt fixed 120 | CAUSAL EXACT 273 trades $39,366, weekly DD $13,375, 12 stops; to 2025-06 $21,984, from 2025-07 $17,381, from 2025-10 $12,717
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y336_A : factory2 ev_fc03_123 with 20 pt fixed 150 | CAUSAL EXACT 317 trades $58,457, weekly DD $17,544, 14 stops; to 2025-06 $44,145, from 2025-07 $14,312, from 2025-10 $11,286
| TL3_DX_NY_IRX_Y337_A round 3 | REJECTED-CAUSAL: $51,841, weekly DD $36,538; to 2025-06 $52,956, from 2025-07 $-1,115, from 2025-10 $-14,462 |
| TL3_DX_NY_IRX_Y340_A round 3 | REJECTED-CAUSAL: $26,972, weekly DD $13,842; to 2025-06 $20,961, from 2025-07 $6,012, from 2025-10 $-1,156 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y341_A : factory2 ev_fc03_527 with 25 pt fixed 120 | CAUSAL EXACT 564 trades $43,249, weekly DD $20,048, 56 stops; to 2025-06 $21,879, from 2025-07 $21,370, from 2025-10 $19,027
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y343_A : factory2 ev_fc03_415 with 12 pt fixed 90 | CAUSAL EXACT 2427 trades $63,847, weekly DD $24,911, 233 stops; to 2025-06 $28,543, from 2025-07 $35,304, from 2025-10 $31,925
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y344_A : factory2 ev_fc03_76 fade 12 pt fixed 150 | CAUSAL EXACT 196 trades $21,752, weekly DD $11,278, 4 stops; to 2025-06 $12,130, from 2025-07 $9,622, from 2025-10 $3,890
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y345_A : factory2 ev_fc03_548 fade 8 pt fixed 120 | CAUSAL EXACT 423 trades $31,627, weekly DD $12,165, 7 stops; to 2025-06 $24,703, from 2025-07 $6,924, from 2025-10 $4,604
| TL3_DX_NY_IRX_Y351_A round 3 | REJECTED-CAUSAL: $29,611, weekly DD $12,426; to 2025-06 $21,281, from 2025-07 $8,330, from 2025-10 $-144 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y354_A : factory2 ev_fc03_57 with 6 pt fixed 90 | CAUSAL EXACT 401 trades $30,269, weekly DD $6,406, 11 stops; to 2025-06 $12,782, from 2025-07 $17,486, from 2025-10 $11,934
| TL3_DX_NP_IRX_Y355_A round 3 | REJECTED-CAUSAL: $17,035, weekly DD $14,182; to 2025-06 $20,296, from 2025-07 $-3,261, from 2025-10 $-6,031 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y358_A : factory2 ev_fc03_12 with 10 pt fixed 150 | CAUSAL EXACT 741 trades $27,046, weekly DD $20,544, 23 stops; to 2025-06 $15,952, from 2025-07 $11,094, from 2025-10 $6,527
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y501_A : factory2 ev_fc05_334 with 25 pt fixed 150 | CAUSAL EXACT 1513 trades $202,249, weekly DD $26,653, 53 stops; to 2025-06 $58,705, from 2025-07 $143,544, from 2025-10 $135,417
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y502_A : factory2 ev_fc05_376 with 12 pt fixed 120 | CAUSAL EXACT 2003 trades $192,778, weekly DD $15,212, 65 stops; to 2025-06 $129,804, from 2025-07 $62,974, from 2025-10 $45,078
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y504_A : factory2 ev_fc05_123 fade 20 pt fixed 120 | CAUSAL EXACT 1740 trades $180,089, weekly DD $28,115, 95 stops; to 2025-06 $106,379, from 2025-07 $73,710, from 2025-10 $40,268
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y507_A : factory2 ev_fc05_444 fade 15 pt fixed 150 | CAUSAL EXACT 839 trades $102,850, weekly DD $22,407, 30 stops; to 2025-06 $57,037, from 2025-07 $45,813, from 2025-10 $37,639
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y508_A : factory2 ev_fc05_356 with 20 pt fixed 90 | CAUSAL EXACT 714 trades $64,810, weekly DD $15,114, 51 stops; to 2025-06 $11,321, from 2025-07 $53,489, from 2025-10 $55,264
| TL3_DX_AS_IRX_Y509_A round 3 | REJECTED-CAUSAL: $81,521, weekly DD $45,768; to 2025-06 $85,671, from 2025-07 $-4,149, from 2025-10 $-3,152 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y511_A : factory2 ev_fc05_553 with 12 pt fixed 120 | CAUSAL EXACT 1305 trades $95,245, weekly DD $13,188, 49 stops; to 2025-06 $58,987, from 2025-07 $36,258, from 2025-10 $26,496
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y513_A : factory2 ev_fc05_572 fade 12 pt fixed 150 | CAUSAL EXACT 2773 trades $171,496, weekly DD $27,359, 66 stops; to 2025-06 $104,135, from 2025-07 $67,360, from 2025-10 $31,436
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y514_A : factory2 ev_fc05_138 with 15 pt fixed 90 | CAUSAL EXACT 969 trades $100,763, weekly DD $19,905, 65 stops; to 2025-06 $43,719, from 2025-07 $57,044, from 2025-10 $39,750
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y515_A : factory2 ev_fc05_512 fade 20 pt fixed 150 | CAUSAL EXACT 418 trades $60,644, weekly DD $18,056, 15 stops; to 2025-06 $43,444, from 2025-07 $17,199, from 2025-10 $8,099
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y516_A : factory2 ev_fc05_275 fade 20 pt fixed 90 | CAUSAL EXACT 740 trades $68,399, weekly DD $18,575, 57 stops; to 2025-06 $27,126, from 2025-07 $41,273, from 2025-10 $33,240
| TL3_DX_AS_IRX_Y517_A round 3 | REJECTED-CAUSAL: $11,189, weekly DD $59,945; to 2025-06 $44,813, from 2025-07 $-33,625, from 2025-10 $-33,597 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y519_A : factory2 ev_fc05_390 with 25 pt fixed 120 | CAUSAL EXACT 316 trades $45,504, weekly DD $17,560, 13 stops; to 2025-06 $22,347, from 2025-07 $23,157, from 2025-10 $22,509
| TL3_DX_NP_IRX_Y523_A round 3 | REJECTED-CAUSAL: $59,122, weekly DD $35,482; to 2025-06 $52,864, from 2025-07 $6,258, from 2025-10 $-16,514 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y532_A : factory2 ev_fc05_255 with 20 pt fixed 150 | CAUSAL EXACT 618 trades $40,062, weekly DD $20,352, 16 stops; to 2025-06 $8,547, from 2025-07 $31,515, from 2025-10 $31,241
| TL3_DX_AS_IRX_Y533_A round 3 | REJECTED-CAUSAL: $22,499, weekly DD $19,720; to 2025-06 $23,365, from 2025-07 $-866, from 2025-10 $-5,130 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y534_A : factory2 ev_fc05_37 with 10 pt fixed 150 | CAUSAL EXACT 759 trades $33,789, weekly DD $24,889, 12 stops; to 2025-06 $20,901, from 2025-07 $12,888, from 2025-10 $5,868
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y536_A : factory2 ev_fc05_79 with 10 pt fixed 150 | CAUSAL EXACT 348 trades $36,719, weekly DD $10,629, 4 stops; to 2025-06 $33,342, from 2025-07 $3,377, from 2025-10 $641
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y537_A : factory2 ev_fc05_332 with 25 pt fixed 150 | CAUSAL EXACT 530 trades $80,739, weekly DD $23,487, 18 stops; to 2025-06 $46,167, from 2025-07 $34,572, from 2025-10 $33,552
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y538_A : factory2 ev_fc05_195 fade 25 pt fixed 150 | CAUSAL EXACT 160 trades $46,132, weekly DD $9,884, 4 stops; to 2025-06 $35,547, from 2025-07 $10,585, from 2025-10 $6,759
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y539_A : factory2 ev_fc05_553 with 25 pt fixed 90 | CAUSAL EXACT 246 trades $46,809, weekly DD $20,550, 17 stops; to 2025-06 $32,654, from 2025-07 $14,156, from 2025-10 $14,853
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_AS_IRX_Y542_A : factory2 ev_fc05_494 fade 15 pt fixed 150 | CAUSAL EXACT 418 trades $45,549, weekly DD $11,297, 8 stops; to 2025-06 $25,433, from 2025-07 $20,116, from 2025-10 $16,469
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y552_A : factory2 ev_fc05_216 fade 25 pt fixed 150 | CAUSAL EXACT 241 trades $17,746, weekly DD $14,060, 5 stops; to 2025-06 $10,675, from 2025-07 $7,071, from 2025-10 $1,372
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y554_A : factory2 ev_fc05_450 fade 25 pt fixed 150 | CAUSAL EXACT 312 trades $20,434, weekly DD $27,293, 15 stops; to 2025-06 $11,411, from 2025-07 $9,023, from 2025-10 $5,251
| TL3_DX_AS_IRX_Y557_A round 3 | REJECTED-CAUSAL: $11,868, weekly DD $12,034; to 2025-06 $8,281, from 2025-07 $3,587, from 2025-10 $-1,198 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y558_A : factory2 ev_fc05_159 fade 4 pt fixed 120 | CAUSAL EXACT 168 trades $4,894, weekly DD $5,107, 3 stops; to 2025-06 $1,836, from 2025-07 $3,058, from 2025-10 $2,154
| TL3_DX_AS_IRX_Y560_A round 3 | REJECTED-CAUSAL: $19,865, weekly DD $26,552; to 2025-06 $23,547, from 2025-07 $-3,682, from 2025-10 $-4,377 |
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_NY_IRX_Y503_A : factory2 ev_fc05_443 with 25 pt fixed 120 | CAUSAL EXACT 547 trades $116,124, weekly DD $19,490, 39 stops; to 2025-06 $38,776, from 2025-07 $77,348, from 2025-10 $55,395
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y505_A : factory2 ev_fc05_15 with 12 pt fixed 90 | CAUSAL EXACT 1285 trades $121,782, weekly DD $16,797, 88 stops; to 2025-06 $79,973, from 2025-07 $41,809, from 2025-10 $30,452
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y506_A : factory2 ev_fc05_398 with 20 pt fixed 150 | CAUSAL EXACT 982 trades $136,502, weekly DD $31,192, 52 stops; to 2025-06 $89,948, from 2025-07 $46,555, from 2025-10 $30,113
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y510_A : factory2 ev_fc05_223 with 25 pt fixed 120 | CAUSAL EXACT 1233 trades $157,875, weekly DD $25,965, 103 stops; to 2025-06 $108,658, from 2025-07 $49,217, from 2025-10 $36,158
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y512_A : factory2 ev_fc05_526 with 20 pt fixed 150 | CAUSAL EXACT 897 trades $76,843, weekly DD $34,175, 39 stops; to 2025-06 $35,388, from 2025-07 $41,455, from 2025-10 $29,038
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y518_A : factory2 ev_fc05_316 fade 25 pt fixed 120 | CAUSAL EXACT 182 trades $70,530, weekly DD $6,587, 9 stops; to 2025-06 $46,242, from 2025-07 $24,288, from 2025-10 $12,568
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y520_A : factory2 ev_fc05_500 with 15 pt fixed 150 | CAUSAL EXACT 819 trades $94,972, weekly DD $16,349, 27 stops; to 2025-06 $71,223, from 2025-07 $23,749, from 2025-10 $10,732
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y521_A : factory2 ev_fc05_269 with 20 pt fixed 150 | CAUSAL EXACT 921 trades $98,821, weekly DD $26,395, 55 stops; to 2025-06 $70,422, from 2025-07 $28,400, from 2025-10 $27,318
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y522_A : factory2 ev_fc05_271 with 25 pt fixed 150 | CAUSAL EXACT 300 trades $62,307, weekly DD $18,173, 24 stops; to 2025-06 $32,566, from 2025-07 $29,741, from 2025-10 $13,674
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y524_A : factory2 ev_fc05_284 fade 15 pt fixed 90 | CAUSAL EXACT 2716 trades $96,120, weekly DD $24,500, 273 stops; to 2025-06 $57,184, from 2025-07 $38,936, from 2025-10 $21,406
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y525_A : factory2 ev_fc05_408 fade 6 pt fixed 120 | CAUSAL EXACT 1084 trades $48,912, weekly DD $16,401, 18 stops; to 2025-06 $38,990, from 2025-07 $9,921, from 2025-10 $8,300
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_NP_IRX_Y526_A : factory2 ev_fc05_443 fade 15 pt fixed 90 | CAUSAL EXACT 373 trades $64,520, weekly DD $10,412, 26 stops; to 2025-06 $27,076, from 2025-07 $37,444, from 2025-10 $26,556
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y527_A : factory2 ev_fc05_90 with 10 pt fixed 90 | CAUSAL EXACT 515 trades $38,520, weekly DD $14,300, 23 stops; to 2025-06 $24,379, from 2025-07 $14,141, from 2025-10 $16,435
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y528_A : factory2 ev_fc05_272 with 20 pt fixed 120 | CAUSAL EXACT 673 trades $68,757, weekly DD $20,832, 43 stops; to 2025-06 $37,538, from 2025-07 $31,219, from 2025-10 $19,748
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y529_A : factory2 ev_fc05_521 with 8 pt fixed 150 | CAUSAL EXACT 1191 trades $61,774, weekly DD $17,682, 28 stops; to 2025-06 $27,748, from 2025-07 $34,026, from 2025-10 $31,161
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y530_A : factory2 ev_fc05_237 with 25 pt fixed 150 | CAUSAL EXACT 982 trades $81,407, weekly DD $24,902, 70 stops; to 2025-06 $40,947, from 2025-07 $40,460, from 2025-10 $25,344
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y531_A : factory2 ev_fc05_324 with 20 pt fixed 120 | CAUSAL EXACT 1138 trades $75,554, weekly DD $28,348, 54 stops; to 2025-06 $42,659, from 2025-07 $32,896, from 2025-10 $31,683
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y535_A : factory2 ev_fc05_406 fade 10 pt fixed 120 | CAUSAL EXACT 1821 trades $54,997, weekly DD $30,229, 80 stops; to 2025-06 $33,449, from 2025-07 $21,549, from 2025-10 $8,675
| TL3_DX_NP_IRX_Y540_A round 3 | REJECTED-CAUSAL: $23,103, weekly DD $23,966; to 2025-06 $32,342, from 2025-07 $-9,239, from 2025-10 $-12,084 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y541_A : factory2 ev_fc05_94 fade 20 pt fixed 150 | CAUSAL EXACT 437 trades $63,499, weekly DD $24,545, 19 stops; to 2025-06 $40,812, from 2025-07 $22,687, from 2025-10 $15,049
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y543_A : factory2 ev_fc05_260 with 15 pt fixed 120 | CAUSAL EXACT 1035 trades $33,347, weekly DD $29,469, 65 stops; to 2025-06 $5,351, from 2025-07 $27,996, from 2025-10 $21,780
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y544_A : factory2 ev_fc05_23 fade 12 pt fixed 90 | CAUSAL EXACT 220 trades $37,241, weekly DD $7,414, 13 stops; to 2025-06 $23,005, from 2025-07 $14,236, from 2025-10 $10,491
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y545_A : factory2 ev_fc05_458 with 25 pt fixed 90 | CAUSAL EXACT 161 trades $45,405, weekly DD $6,529, 8 stops; to 2025-06 $29,170, from 2025-07 $16,235, from 2025-10 $14,801
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y546_A : factory2 ev_fc05_218 with 12 pt fixed 150 | CAUSAL EXACT 783 trades $41,572, weekly DD $24,048, 17 stops; to 2025-06 $26,258, from 2025-07 $15,315, from 2025-10 $4,211
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y547_A : factory2 ev_fc05_464 fade 8 pt fixed 120 | CAUSAL EXACT 190 trades $25,342, weekly DD $7,793, 5 stops; to 2025-06 $8,895, from 2025-07 $16,447, from 2025-10 $11,995
| TL3_DX_NY_IRX_Y548_A round 3 | REJECTED-CAUSAL: $34,415, weekly DD $16,799; to 2025-06 $30,498, from 2025-07 $3,917, from 2025-10 $-5,381 |
| TL3_DX_NP_IRX_Y549_A round 3 | REJECTED-CAUSAL: $16,621, weekly DD $9,727; to 2025-06 $17,499, from 2025-07 $-878, from 2025-10 $-5,874 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y550_A : factory2 ev_fc05_320 fade 4 pt fixed 120 | CAUSAL EXACT 839 trades $40,415, weekly DD $12,396, 5 stops; to 2025-06 $22,798, from 2025-07 $17,617, from 2025-10 $11,563
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y551_A : factory2 ev_fc05_128 with 25 pt fixed 150 | CAUSAL EXACT 317 trades $26,872, weekly DD $11,906, 5 stops; to 2025-06 $8,982, from 2025-07 $17,890, from 2025-10 $9,521
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y553_A : factory2 ev_fc05_537 with 8 pt fixed 120 | CAUSAL EXACT 614 trades $39,811, weekly DD $14,668, 14 stops; to 2025-06 $24,276, from 2025-07 $15,535, from 2025-10 $12,050
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y555_A : factory2 ev_fc05_542 with 4 pt fixed 150 | CAUSAL EXACT 537 trades $16,148, weekly DD $8,563, 1 stops; to 2025-06 $10,882, from 2025-07 $5,266, from 2025-10 $5,939
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y556_A : factory2 ev_fc05_65 with 12 pt fixed 120 | CAUSAL EXACT 236 trades $20,188, weekly DD $10,817, 12 stops; to 2025-06 $11,082, from 2025-07 $9,106, from 2025-10 $3,512
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y559_A : factory2 ev_fc05_499 fade 6 pt fixed 90 | CAUSAL EXACT 504 trades $19,826, weekly DD $9,540, 15 stops; to 2025-06 $12,897, from 2025-07 $6,929, from 2025-10 $3,865
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y717_A : factory2 ev_fc07_303 with 10 pt fixed 120 | CAUSAL EXACT 1196 trades $56,442, weekly DD $16,053, 30 stops; to 2025-06 $27,603, from 2025-07 $28,839, from 2025-10 $23,622
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y726_A : factory2 ev_fc07_200 with 20 pt fixed 90 | CAUSAL EXACT 337 trades $48,825, weekly DD $17,688, 24 stops; to 2025-06 $41,245, from 2025-07 $7,579, from 2025-10 $1,174
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y701_A : factory2 ev_fc07_354 fade 25 pt fixed 90 | CAUSAL EXACT 2998 trades $266,125, weekly DD $29,199, 402 stops; to 2025-06 $138,466, from 2025-07 $127,659, from 2025-10 $90,250
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y703_A : factory2 ev_fc07_578 with 20 pt fixed 150 | CAUSAL EXACT 2110 trades $126,145, weekly DD $44,543, 77 stops; to 2025-06 $72,065, from 2025-07 $54,080, from 2025-10 $43,800
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y704_A : factory2 ev_fc07_598 fade 25 pt fixed 90 | CAUSAL EXACT 1643 trades $168,513, weekly DD $24,230, 200 stops; to 2025-06 $84,856, from 2025-07 $83,657, from 2025-10 $79,757
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y705_A : factory2 ev_fc07_477 with 12 pt fixed 150 | CAUSAL EXACT 2629 trades $137,201, weekly DD $22,098, 56 stops; to 2025-06 $66,353, from 2025-07 $70,848, from 2025-10 $65,603
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y706_A : factory2 ev_fc07_356 with 15 pt fixed 120 | CAUSAL EXACT 1236 trades $67,023, weekly DD $13,673, 51 stops; to 2025-06 $47,223, from 2025-07 $19,801, from 2025-10 $12,785
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y707_A : factory2 ev_fc07_179 fade 25 pt fixed 150 | CAUSAL EXACT 701 trades $133,291, weekly DD $22,127, 31 stops; to 2025-06 $64,345, from 2025-07 $68,946, from 2025-10 $65,031
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y709_A : factory2 ev_fc07_352 with 10 pt fixed 150 | CAUSAL EXACT 1179 trades $72,773, weekly DD $18,740, 14 stops; to 2025-06 $23,024, from 2025-07 $49,749, from 2025-10 $42,639
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y710_A : factory2 ev_fc07_315 with 25 pt fixed 150 | CAUSAL EXACT 491 trades $59,091, weekly DD $11,498, 14 stops; to 2025-06 $21,772, from 2025-07 $37,319, from 2025-10 $37,069
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y711_A : factory2 ev_fc07_53 with 25 pt fixed 90 | CAUSAL EXACT 907 trades $81,714, weekly DD $20,942, 94 stops; to 2025-06 $34,611, from 2025-07 $47,104, from 2025-10 $38,098
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y712_A : factory2 ev_fc07_512 fade 25 pt fixed 150 | CAUSAL EXACT 565 trades $64,667, weekly DD $19,635, 16 stops; to 2025-06 $16,263, from 2025-07 $48,404, from 2025-10 $43,839
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y713_A : factory2 ev_fc07_385 fade 15 pt fixed 120 | CAUSAL EXACT 1788 trades $125,100, weekly DD $20,514, 89 stops; to 2025-06 $102,817, from 2025-07 $22,284, from 2025-10 $7,981
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y714_A : factory2 ev_fc07_529 with 15 pt fixed 150 | CAUSAL EXACT 1483 trades $111,290, weekly DD $24,503, 41 stops; to 2025-06 $33,207, from 2025-07 $78,083, from 2025-10 $74,038
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y715_A : factory2 ev_fc07_273 fade 12 pt fixed 120 | CAUSAL EXACT 3572 trades $179,790, weekly DD $36,900, 148 stops; to 2025-06 $82,296, from 2025-07 $97,494, from 2025-10 $73,473
| TL3_DX_AS_IRX_Y716_A round 3 | REJECTED-CAUSAL: $55,732, weekly DD $24,651; to 2025-06 $62,062, from 2025-07 $-6,330, from 2025-10 $-4,869 |
| TL3_DX_NP_IRX_Y718_A round 3 | REJECTED-CAUSAL: $56,213, weekly DD $20,135; to 2025-06 $50,211, from 2025-07 $6,002, from 2025-10 $-3,177 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y719_A : factory2 ev_fc07_14 fade 15 pt fixed 150 | CAUSAL EXACT 547 trades $45,569, weekly DD $26,276, 11 stops; to 2025-06 $27,197, from 2025-07 $18,372, from 2025-10 $10,319
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y721_A : factory2 ev_fc07_267 with 25 pt fixed 150 | CAUSAL EXACT 966 trades $89,255, weekly DD $22,820, 39 stops; to 2025-06 $43,546, from 2025-07 $45,710, from 2025-10 $37,333
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y723_A : factory2 ev_fc07_44 with 25 pt fixed 150 | CAUSAL EXACT 345 trades $82,946, weekly DD $19,494, 8 stops; to 2025-06 $45,959, from 2025-07 $36,987, from 2025-10 $29,281
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y724_A : factory2 ev_fc07_574 fade 20 pt fixed 150 | CAUSAL EXACT 451 trades $66,811, weekly DD $12,257, 9 stops; to 2025-06 $47,755, from 2025-07 $19,055, from 2025-10 $10,721
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y727_A : factory2 ev_fc07_520 fade 6 pt fixed 120 | CAUSAL EXACT 1301 trades $53,315, weekly DD $13,488, 16 stops; to 2025-06 $19,796, from 2025-07 $33,519, from 2025-10 $30,220
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y728_A : factory2 ev_fc07_126 fade 20 pt fixed 150 | CAUSAL EXACT 874 trades $86,697, weekly DD $24,479, 41 stops; to 2025-06 $40,432, from 2025-07 $46,265, from 2025-10 $40,790
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y729_A : factory2 ev_fc07_414 fade 20 pt fixed 150 | CAUSAL EXACT 533 trades $64,042, weekly DD $28,609, 18 stops; to 2025-06 $24,808, from 2025-07 $39,234, from 2025-10 $28,256
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y730_A : factory2 ev_fc07_76 with 25 pt fixed 120 | CAUSAL EXACT 629 trades $61,931, weekly DD $18,533, 30 stops; to 2025-06 $27,924, from 2025-07 $34,006, from 2025-10 $32,203
| TL3_DX_NP_IRX_Y731_A round 3 | REJECTED-CAUSAL: $47,395, weekly DD $13,830; to 2025-06 $44,140, from 2025-07 $3,255, from 2025-10 $-1,387 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y732_A : factory2 ev_fc07_295 fade 6 pt fixed 150 | CAUSAL EXACT 1005 trades $39,858, weekly DD $20,563, 17 stops; to 2025-06 $17,928, from 2025-07 $21,930, from 2025-10 $13,875
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y734_A : factory2 ev_fc07_6 with 25 pt fixed 90 | CAUSAL EXACT 704 trades $76,654, weekly DD $19,695, 78 stops; to 2025-06 $66,276, from 2025-07 $10,377, from 2025-10 $13,086
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y735_A : factory2 ev_fc07_12 fade 20 pt fixed 150 | CAUSAL EXACT 204 trades $52,389, weekly DD $7,462, 4 stops; to 2025-06 $21,545, from 2025-07 $30,844, from 2025-10 $21,514
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y736_A : factory2 ev_fc07_179 fade 20 pt fixed 90 | CAUSAL EXACT 332 trades $39,341, weekly DD $15,831, 37 stops; to 2025-06 $19,357, from 2025-07 $19,985, from 2025-10 $18,215
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y737_A : factory2 ev_fc07_200 fade 20 pt fixed 150 | CAUSAL EXACT 1509 trades $69,814, weekly DD $32,351, 59 stops; to 2025-06 $39,423, from 2025-07 $30,391, from 2025-10 $24,392
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y738_A : factory2 ev_fc07_48 fade 25 pt fixed 150 | CAUSAL EXACT 589 trades $54,745, weekly DD $26,758, 23 stops; to 2025-06 $37,282, from 2025-07 $17,463, from 2025-10 $1,743
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y739_A : factory2 ev_fc07_313 fade 25 pt fixed 150 | CAUSAL EXACT 779 trades $68,092, weekly DD $26,577, 44 stops; to 2025-06 $45,273, from 2025-07 $22,818, from 2025-10 $18,715
| TL3_DX_AS_IRX_Y741_A round 3 | REJECTED-CAUSAL: $25,572, weekly DD $17,119; to 2025-06 $34,163, from 2025-07 $-8,592, from 2025-10 $-9,684 |
- REJECTED-CAUSAL (LOOKAHEAD: trig_barnative_profile fails the trigger prefix test, roll back-adjustment of older bars by later roll gaps moves the 1-pt profile buckets; exact numbers for the record only) TL3_DX_NP_IRX_Y742_A : factory2 ev_fc07_283 fade 25 pt fixed 90 | CAUSAL EXACT 931 trades $61,048, weekly DD $33,075, 136 stops; to 2025-06 $50,250, from 2025-07 $10,798, from 2025-10 $5,077
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y743_A : factory2 ev_fc07_203 fade 12 pt fixed 150 | CAUSAL EXACT 347 trades $31,671, weekly DD $15,352, 3 stops; to 2025-06 $17,114, from 2025-07 $14,557, from 2025-10 $20,391
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y744_A : factory2 ev_fc07_252 fade 25 pt fixed 90 | CAUSAL EXACT 572 trades $20,090, weekly DD $24,926, 58 stops; to 2025-06 $12,147, from 2025-07 $7,943, from 2025-10 $7,828
| TL3_DX_NP_IRX_Y747_A round 3 | REJECTED-CAUSAL: $15,348, weekly DD $16,811; to 2025-06 $21,320, from 2025-07 $-5,971, from 2025-10 $-273 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y748_A : factory2 ev_fc07_310 with 15 pt fixed 90 | CAUSAL EXACT 790 trades $31,846, weekly DD $17,133, 73 stops; to 2025-06 $13,660, from 2025-07 $18,186, from 2025-10 $13,100
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y751_A : factory2 ev_fc07_443 with 25 pt fixed 90 | CAUSAL EXACT 509 trades $26,954, weekly DD $18,213, 47 stops; to 2025-06 $15,476, from 2025-07 $11,478, from 2025-10 $10,910
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y753_A : factory2 ev_fc07_524 with 20 pt fixed 150 | CAUSAL EXACT 500 trades $74,650, weekly DD $22,404, 15 stops; to 2025-06 $39,788, from 2025-07 $34,862, from 2025-10 $34,417
| TL3_DX_AS_IRX_Y756_A round 3 | REJECTED-CAUSAL: $7,934, weekly DD $27,266; to 2025-06 $14,583, from 2025-07 $-6,649, from 2025-10 $-8,706 |
| TL3_DX_AS_IRX_Y760_A round 3 | REJECTED-CAUSAL: $-4,055, weekly DD $21,988; to 2025-06 $4,818, from 2025-07 $-8,873, from 2025-10 $-10,769 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y702_A : factory2 ev_fc07_150 fade 15 pt fixed 90 | CAUSAL EXACT 1596 trades $136,333, weekly DD $19,253, 143 stops; to 2025-06 $70,459, from 2025-07 $65,875, from 2025-10 $47,342
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y708_A : factory2 ev_fc07_124 fade 12 pt fixed 150 | CAUSAL EXACT 1406 trades $117,142, weekly DD $21,465, 45 stops; to 2025-06 $46,028, from 2025-07 $71,114, from 2025-10 $48,364
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y720_A : factory2 ev_fc07_570 fade 25 pt fixed 150 | CAUSAL EXACT 321 trades $65,512, weekly DD $16,905, 20 stops; to 2025-06 $20,187, from 2025-07 $45,325, from 2025-10 $33,479
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y722_A : factory2 ev_fc07_319 with 25 pt fixed 90 | CAUSAL EXACT 1053 trades $101,815, weekly DD $23,993, 167 stops; to 2025-06 $43,310, from 2025-07 $58,505, from 2025-10 $50,005
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y725_A : factory2 ev_fc07_195 with 8 pt fixed 150 | CAUSAL EXACT 3278 trades $134,409, weekly DD $25,580, 76 stops; to 2025-06 $85,660, from 2025-07 $48,749, from 2025-10 $19,093
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y733_A : factory2 ev_fc07_571 with 20 pt fixed 150 | CAUSAL EXACT 344 trades $65,053, weekly DD $13,508, 13 stops; to 2025-06 $47,385, from 2025-07 $17,668, from 2025-10 $3,220
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y740_A : factory2 ev_fc07_242 with 12 pt fixed 150 | CAUSAL EXACT 443 trades $39,020, weekly DD $11,298, 12 stops; to 2025-06 $24,582, from 2025-07 $14,437, from 2025-10 $3,841
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y745_A : factory2 ev_fc07_249 with 25 pt fixed 90 | CAUSAL EXACT 295 trades $42,844, weekly DD $13,422, 25 stops; to 2025-06 $23,771, from 2025-07 $19,072, from 2025-10 $16,524
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y746_A : factory2 ev_fc07_61 with 6 pt fixed 120 | CAUSAL EXACT 497 trades $44,122, weekly DD $14,277, 10 stops; to 2025-06 $29,550, from 2025-07 $14,573, from 2025-10 $7,128
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y749_A : factory2 ev_fc07_60 fade 25 pt fixed 150 | CAUSAL EXACT 394 trades $45,680, weekly DD $17,598, 15 stops; to 2025-06 $36,392, from 2025-07 $9,288, from 2025-10 $1,966
| TL3_DX_NY_IRX_Y750_A round 3 | REJECTED-CAUSAL: $10,845, weekly DD $25,956; to 2025-06 $19,906, from 2025-07 $-9,062, from 2025-10 $-12,543 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y752_A : factory2 ev_fc07_57 with 25 pt fixed 120 | CAUSAL EXACT 663 trades $51,185, weekly DD $25,872, 58 stops; to 2025-06 $33,316, from 2025-07 $17,869, from 2025-10 $8,205
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y754_A : factory2 ev_fc07_571 fade 25 pt fixed 90 | CAUSAL EXACT 244 trades $25,464, weekly DD $15,145, 24 stops; to 2025-06 $18,030, from 2025-07 $7,434, from 2025-10 $1,236
| TL3_DX_NP_IRX_Y755_A round 3 | REJECTED-CAUSAL: $-4,684, weekly DD $32,514; to 2025-06 $11,500, from 2025-07 $-16,184, from 2025-10 $-19,557 |
| TL3_DX_NP_IRX_Y757_A round 3 | REJECTED-CAUSAL: $13,828, weekly DD $12,393; to 2025-06 $15,341, from 2025-07 $-1,513, from 2025-10 $-4,087 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y758_A : factory2 ev_fc07_343 with 8 pt fixed 150 | CAUSAL EXACT 1259 trades $23,744, weekly DD $19,368, 24 stops; to 2025-06 $14,513, from 2025-07 $9,231, from 2025-10 $4,122
| TL3_DX_NP_IRX_Y759_A round 3 | REJECTED-CAUSAL: $14,077, weekly DD $13,618; to 2025-06 $-915, from 2025-07 $14,992, from 2025-10 $3,874 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y237_A : factory2 ev_fc02_371 with 15 pt fixed 120 | CAUSAL EXACT 3330 trades $212,331, weekly DD $37,011, 198 stops; to 2025-06 $98,918, from 2025-07 $113,413, from 2025-10 $81,484
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y238_A : factory2 ev_fc02_224 with 20 pt fixed 150 | CAUSAL EXACT 655 trades $102,789, weekly DD $24,383, 28 stops; to 2025-06 $65,738, from 2025-07 $37,051, from 2025-10 $34,171
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y239_A : factory2 ev_fc02_378 with 20 pt fixed 90 | CAUSAL EXACT 889 trades $91,527, weekly DD $19,465, 84 stops; to 2025-06 $61,421, from 2025-07 $30,106, from 2025-10 $20,943
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y240_A : factory2 ev_fc02_233 with 20 pt fixed 150 | CAUSAL EXACT 1064 trades $75,919, weekly DD $28,264, 37 stops; to 2025-06 $46,975, from 2025-07 $28,943, from 2025-10 $19,043
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y241_A : factory2 ev_fc02_140 fade 12 pt fixed 120 | CAUSAL EXACT 504 trades $72,296, weekly DD $11,733, 15 stops; to 2025-06 $59,476, from 2025-07 $12,819, from 2025-10 $3,949
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y245_A : factory2 ev_fc02_294 with 25 pt fixed 90 | CAUSAL EXACT 240 trades $43,099, weekly DD $10,796, 28 stops; to 2025-06 $32,623, from 2025-07 $10,475, from 2025-10 $2,389
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y246_A : factory2 ev_fc02_330 fade 25 pt fixed 150 | CAUSAL EXACT 530 trades $66,654, weekly DD $19,508, 17 stops; to 2025-06 $54,567, from 2025-07 $12,087, from 2025-10 $3,527
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y247_A : factory2 ev_fc02_236 with 15 pt fixed 90 | CAUSAL EXACT 2072 trades $115,560, weekly DD $25,356, 174 stops; to 2025-06 $70,806, from 2025-07 $44,754, from 2025-10 $26,975
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y249_A : factory2 ev_fc02_364 with 25 pt fixed 120 | CAUSAL EXACT 664 trades $67,813, weekly DD $13,275, 33 stops; to 2025-06 $29,441, from 2025-07 $38,372, from 2025-10 $33,247
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y254_A : factory2 ev_fc02_425 with 8 pt fixed 120 | CAUSAL EXACT 664 trades $21,793, weekly DD $21,024, 17 stops; to 2025-06 $8,471, from 2025-07 $13,322, from 2025-10 $12,126
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y256_A : factory2 ev_fc02_235 with 25 pt fixed 120 | CAUSAL EXACT 248 trades $47,855, weekly DD $18,501, 12 stops; to 2025-06 $30,185, from 2025-07 $17,669, from 2025-10 $17,037
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y257_A : factory2 ev_fc02_67 with 8 pt fixed 150 | CAUSAL EXACT 405 trades $33,559, weekly DD $9,311, 3 stops; to 2025-06 $25,297, from 2025-07 $8,262, from 2025-10 $6,408
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y261_A : factory2 ev_fc02_281 with 25 pt fixed 150 | CAUSAL EXACT 275 trades $38,011, weekly DD $13,189, 9 stops; to 2025-06 $15,558, from 2025-07 $22,453, from 2025-10 $21,973
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y262_A : factory2 ev_fc02_583 with 20 pt fixed 90 | CAUSAL EXACT 269 trades $32,780, weekly DD $10,276, 24 stops; to 2025-06 $20,313, from 2025-07 $12,467, from 2025-10 $9,524
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y273_A : factory2 ev_fc02_236 with 8 pt fixed 150 | CAUSAL EXACT 501 trades $29,238, weekly DD $8,588, 4 stops; to 2025-06 $10,949, from 2025-07 $18,289, from 2025-10 $18,620
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y277_A : factory2 ev_fc02_592 with 20 pt fixed 90 | CAUSAL EXACT 334 trades $43,027, weekly DD $21,233, 29 stops; to 2025-06 $37,457, from 2025-07 $5,570, from 2025-10 $755
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y279_A : factory2 ev_fc02_242 fade 20 pt fixed 150 | CAUSAL EXACT 294 trades $38,516, weekly DD $23,451, 14 stops; to 2025-06 $34,876, from 2025-07 $3,640, from 2025-10 $2,412
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y280_A : factory2 ev_fc02_573 with 20 pt fixed 150 | CAUSAL EXACT 526 trades $42,554, weekly DD $19,706, 10 stops; to 2025-06 $10,048, from 2025-07 $32,506, from 2025-10 $25,235
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y286_A : factory2 ev_fc02_326 with 25 pt fixed 90 | CAUSAL EXACT 330 trades $30,951, weekly DD $20,842, 34 stops; to 2025-06 $21,413, from 2025-07 $9,538, from 2025-10 $7,808
| TL3_DX_AS_IRX_Y287_A round 3 | REJECTED-CAUSAL: $2,651, weekly DD $27,263; to 2025-06 $-136, from 2025-07 $2,788, from 2025-10 $-6,279 |
| TL3_DX_AS_IRX_Y289_A round 3 | REJECTED-CAUSAL: $6,796, weekly DD $23,475; to 2025-06 $14,916, from 2025-07 $-8,120, from 2025-10 $-8,946 |
| TL3_DX_AS_IRX_Y291_A round 3 | REJECTED-CAUSAL: $-37,593, weekly DD $41,356; to 2025-06 $-4,313, from 2025-07 $-33,280, from 2025-10 $-35,019 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y236_A : factory2 ev_fc02_386 with 20 pt fixed 150 | CAUSAL EXACT 759 trades $107,599, weekly DD $19,713, 31 stops; to 2025-06 $78,911, from 2025-07 $28,687, from 2025-10 $27,710
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y242_A : factory2 ev_fc02_591 with 12 pt fixed 90 | CAUSAL EXACT 935 trades $83,343, weekly DD $14,216, 60 stops; to 2025-06 $46,027, from 2025-07 $37,317, from 2025-10 $25,027
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y243_A : factory2 ev_fc02_145 fade 20 pt fixed 120 | CAUSAL EXACT 533 trades $89,437, weekly DD $17,530, 45 stops; to 2025-06 $47,263, from 2025-07 $42,174, from 2025-10 $22,759
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y244_A : factory2 ev_fc02_170 with 15 pt fixed 90 | CAUSAL EXACT 568 trades $64,160, weekly DD $19,956, 47 stops; to 2025-06 $38,522, from 2025-07 $25,637, from 2025-10 $18,831
| TL3_DX_NY_IRX_Y248_A round 3 | REJECTED-CAUSAL: $91,690, weekly DD $26,816; to 2025-06 $94,138, from 2025-07 $-2,448, from 2025-10 $-1,826 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y250_A : factory2 ev_fc02_302 with 20 pt fixed 120 | CAUSAL EXACT 496 trades $58,689, weekly DD $27,732, 32 stops; to 2025-06 $45,502, from 2025-07 $13,188, from 2025-10 $12,230
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y251_A : factory2 ev_fc02_112 with 12 pt fixed 90 | CAUSAL EXACT 728 trades $66,822, weekly DD $10,703, 46 stops; to 2025-06 $48,954, from 2025-07 $17,868, from 2025-10 $12,652
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y252_A : factory2 ev_fc02_142 with 8 pt fixed 150 | CAUSAL EXACT 1166 trades $77,518, weekly DD $32,045, 24 stops; to 2025-06 $46,722, from 2025-07 $30,796, from 2025-10 $18,135
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y253_A : factory2 ev_fc02_152 with 25 pt fixed 90 | CAUSAL EXACT 670 trades $58,054, weekly DD $24,989, 79 stops; to 2025-06 $21,308, from 2025-07 $36,746, from 2025-10 $20,744
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y255_A : factory2 ev_fc02_507 with 20 pt fixed 150 | CAUSAL EXACT 633 trades $88,661, weekly DD $23,838, 24 stops; to 2025-06 $59,212, from 2025-07 $29,449, from 2025-10 $24,811
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y258_A : factory2 ev_fc02_204 with 10 pt fixed 120 | CAUSAL EXACT 485 trades $56,825, weekly DD $9,464, 16 stops; to 2025-06 $30,098, from 2025-07 $26,728, from 2025-10 $20,891
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y259_A : factory2 ev_fc02_553 fade 12 pt fixed 90 | CAUSAL EXACT 395 trades $29,808, weekly DD $17,855, 31 stops; to 2025-06 $18,175, from 2025-07 $11,633, from 2025-10 $4,394
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y260_A : factory2 ev_fc02_394 fade 15 pt fixed 150 | CAUSAL EXACT 274 trades $48,103, weekly DD $11,500, 8 stops; to 2025-06 $29,557, from 2025-07 $18,546, from 2025-10 $12,546
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y263_A : factory2 ev_fc02_388 with 20 pt fixed 150 | CAUSAL EXACT 435 trades $59,593, weekly DD $20,685, 16 stops; to 2025-06 $18,250, from 2025-07 $41,344, from 2025-10 $34,821
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y264_A : factory2 ev_fc02_423 fade 8 pt fixed 150 | CAUSAL EXACT 286 trades $29,440, weekly DD $11,442, 5 stops; to 2025-06 $25,401, from 2025-07 $4,039, from 2025-10 $2,716
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y265_A : factory2 ev_fc02_118 fade 12 pt fixed 120 | CAUSAL EXACT 1289 trades $53,433, weekly DD $29,541, 59 stops; to 2025-06 $34,203, from 2025-07 $19,230, from 2025-10 $11,915
| TL3_DX_NP_IRX_Y266_A round 3 | REJECTED-CAUSAL: $25,598, weekly DD $9,527; to 2025-06 $22,151, from 2025-07 $3,447, from 2025-10 $-100 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y267_A : factory2 ev_fc02_80 fade 4 pt fixed 120 | CAUSAL EXACT 454 trades $39,964, weekly DD $8,885, 3 stops; to 2025-06 $22,640, from 2025-07 $17,324, from 2025-10 $14,293
| TL3_DX_NY_IRX_Y268_A round 3 | REJECTED-CAUSAL: $48,608, weekly DD $24,802; to 2025-06 $46,785, from 2025-07 $1,824, from 2025-10 $-5,634 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y269_A : factory2 ev_fc02_278 fade 12 pt fixed 120 | CAUSAL EXACT 1283 trades $59,822, weekly DD $22,472, 73 stops; to 2025-06 $34,989, from 2025-07 $24,833, from 2025-10 $17,475
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y270_A : factory2 ev_fc02_587 with 12 pt fixed 150 | CAUSAL EXACT 272 trades $40,468, weekly DD $9,586, 6 stops; to 2025-06 $24,307, from 2025-07 $16,161, from 2025-10 $15,377
| TL3_DX_NY_IRX_Y271_A round 3 | REJECTED-CAUSAL: $50,425, weekly DD $27,809; to 2025-06 $44,422, from 2025-07 $6,003, from 2025-10 $-4,716 |
| TL3_DX_NY_IRX_Y272_A round 3 | REJECTED-CAUSAL: $36,280, weekly DD $14,441; to 2025-06 $38,514, from 2025-07 $-2,235, from 2025-10 $-3,492 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y274_A : factory2 ev_fc02_505 fade 4 pt fixed 120 | CAUSAL EXACT 259 trades $25,509, weekly DD $4,787, 2 stops; to 2025-06 $12,389, from 2025-07 $13,120, from 2025-10 $12,427
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y275_A : factory2 ev_fc02_294 with 15 pt fixed 150 | CAUSAL EXACT 180 trades $28,970, weekly DD $6,288, 2 stops; to 2025-06 $16,222, from 2025-07 $12,749, from 2025-10 $12,011
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y276_A : factory2 ev_fc02_19 with 15 pt fixed 150 | CAUSAL EXACT 395 trades $40,248, weekly DD $14,257, 7 stops; to 2025-06 $24,585, from 2025-07 $15,663, from 2025-10 $9,267
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y278_A : factory2 ev_fc02_156 with 12 pt fixed 90 | CAUSAL EXACT 842 trades $20,818, weekly DD $18,871, 69 stops; to 2025-06 $18,943, from 2025-07 $1,875, from 2025-10 $141
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y281_A : factory2 ev_fc02_34 fade 8 pt fixed 120 | CAUSAL EXACT 425 trades $21,787, weekly DD $9,992, 6 stops; to 2025-06 $16,091, from 2025-07 $5,696, from 2025-10 $2,509
| TL3_DX_NY_IRX_Y282_A round 3 | REJECTED-CAUSAL: $24,426, weekly DD $11,882; to 2025-06 $21,217, from 2025-07 $3,209, from 2025-10 $-2,322 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y283_A : factory2 ev_fc02_170 with 4 pt fixed 120 | CAUSAL EXACT 429 trades $25,813, weekly DD $5,737, 3 stops; to 2025-06 $13,768, from 2025-07 $12,044, from 2025-10 $6,959
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y284_A : factory2 ev_fc02_553 with 4 pt fixed 150 | CAUSAL EXACT 307 trades $13,725, weekly DD $8,061, 4 stops; to 2025-06 $4,918, from 2025-07 $8,807, from 2025-10 $7,527
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y285_A : factory2 ev_fc02_196 fade 15 pt fixed 120 | CAUSAL EXACT 416 trades $26,493, weekly DD $12,142, 13 stops; to 2025-06 $7,804, from 2025-07 $18,689, from 2025-10 $15,582
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y288_A : factory2 ev_fc02_142 fade 4 pt fixed 150 | CAUSAL EXACT 737 trades $24,586, weekly DD $12,013, 4 stops; to 2025-06 $6,921, from 2025-07 $17,664, from 2025-10 $14,619
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y290_A : factory2 ev_fc02_106 fade 4 pt fixed 120 | CAUSAL EXACT 206 trades $16,364, weekly DD $5,883, 0 stops; to 2025-06 $8,868, from 2025-07 $7,496, from 2025-10 $6,643
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y801_A : factory2 ev_fc08_580 with 20 pt fixed 120 | CAUSAL EXACT 1574 trades $84,150, weekly DD $25,123, 90 stops; to 2025-06 $47,600, from 2025-07 $36,550, from 2025-10 $28,566
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y806_A : factory2 ev_fc08_423 with 20 pt fixed 150 | CAUSAL EXACT 638 trades $86,879, weekly DD $26,291, 14 stops; to 2025-06 $26,100, from 2025-07 $60,780, from 2025-10 $56,039
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y809_A : factory2 ev_fc08_564 with 25 pt fixed 120 | CAUSAL EXACT 927 trades $80,922, weekly DD $24,466, 66 stops; to 2025-06 $31,015, from 2025-07 $49,907, from 2025-10 $46,862
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y813_A : factory2 ev_fc08_58 with 20 pt fixed 150 | CAUSAL EXACT 264 trades $61,842, weekly DD $10,237, 3 stops; to 2025-06 $13,033, from 2025-07 $48,809, from 2025-10 $49,036
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y818_A : factory2 ev_fc08_158 with 25 pt fixed 120 | CAUSAL EXACT 327 trades $65,788, weekly DD $14,293, 16 stops; to 2025-06 $44,646, from 2025-07 $21,142, from 2025-10 $16,745
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y820_A : factory2 ev_fc08_386 fade 25 pt fixed 120 | CAUSAL EXACT 288 trades $53,080, weekly DD $9,796, 10 stops; to 2025-06 $27,377, from 2025-07 $25,703, from 2025-10 $22,518
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y839_A : factory2 ev_fc08_510 fade 25 pt fixed 120 | CAUSAL EXACT 334 trades $39,357, weekly DD $21,152, 16 stops; to 2025-06 $23,243, from 2025-07 $16,114, from 2025-10 $13,766
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y843_A : factory2 ev_fc08_361 with 25 pt fixed 120 | CAUSAL EXACT 179 trades $41,173, weekly DD $15,958, 14 stops; to 2025-06 $26,444, from 2025-07 $14,729, from 2025-10 $8,157
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y854_A : factory2 ev_fc08_53 with 15 pt fixed 150 | CAUSAL EXACT 375 trades $21,040, weekly DD $28,129, 18 stops; to 2025-06 $16,935, from 2025-07 $4,105, from 2025-10 $1,565
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y855_A : factory2 ev_fc08_569 with 25 pt fixed 150 | CAUSAL EXACT 603 trades $45,257, weekly DD $26,743, 22 stops; to 2025-06 $36,887, from 2025-07 $8,370, from 2025-10 $7,075
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y802_A : factory2 ev_fc08_594 with 25 pt fixed 90 | CAUSAL EXACT 974 trades $136,156, weekly DD $20,658, 112 stops; to 2025-06 $101,095, from 2025-07 $35,062, from 2025-10 $26,444
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y803_A : factory2 ev_fc08_178 fade 25 pt fixed 90 | CAUSAL EXACT 2470 trades $227,036, weekly DD $25,052, 353 stops; to 2025-06 $119,480, from 2025-07 $107,556, from 2025-10 $87,160
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y810_A : factory2 ev_fc08_76 fade 10 pt fixed 150 | CAUSAL EXACT 1564 trades $95,864, weekly DD $16,590, 29 stops; to 2025-06 $63,744, from 2025-07 $32,120, from 2025-10 $24,538
| TL3_DX_NP_IRX_Y814_A round 3 | REJECTED-CAUSAL: $48,518, weekly DD $20,773; to 2025-06 $52,152, from 2025-07 $-3,635, from 2025-10 $-2,421 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y815_A : factory2 ev_fc08_295 fade 25 pt fixed 90 | CAUSAL EXACT 1038 trades $122,475, weekly DD $24,586, 116 stops; to 2025-06 $85,641, from 2025-07 $36,834, from 2025-10 $21,117
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y819_A : factory2 ev_fc08_145 with 6 pt fixed 120 | CAUSAL EXACT 1135 trades $76,816, weekly DD $10,644, 19 stops; to 2025-06 $59,157, from 2025-07 $17,660, from 2025-10 $11,044
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y822_A : factory2 ev_fc08_457 with 8 pt fixed 150 | CAUSAL EXACT 1113 trades $72,933, weekly DD $16,140, 9 stops; to 2025-06 $61,840, from 2025-07 $11,093, from 2025-10 $4,783
| TL3_DX_NP_IRX_Y823_A round 3 | REJECTED-CAUSAL: $50,055, weekly DD $25,949; to 2025-06 $49,241, from 2025-07 $814, from 2025-10 $-8,146 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y824_A : factory2 ev_fc08_265 with 20 pt fixed 90 | CAUSAL EXACT 802 trades $71,037, weekly DD $31,056, 60 stops; to 2025-06 $56,655, from 2025-07 $14,382, from 2025-10 $6,751
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y825_A : factory2 ev_fc08_111 with 15 pt fixed 150 | CAUSAL EXACT 831 trades $53,809, weekly DD $18,352, 16 stops; to 2025-06 $20,736, from 2025-07 $33,073, from 2025-10 $25,934
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y828_A : factory2 ev_fc08_297 with 25 pt fixed 90 | CAUSAL EXACT 653 trades $79,304, weekly DD $32,366, 82 stops; to 2025-06 $63,376, from 2025-07 $15,928, from 2025-10 $15,465
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y829_A : factory2 ev_fc08_351 with 15 pt fixed 150 | CAUSAL EXACT 697 trades $68,800, weekly DD $20,953, 26 stops; to 2025-06 $46,038, from 2025-07 $22,762, from 2025-10 $21,035
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y830_A : factory2 ev_fc08_184 with 25 pt fixed 90 | CAUSAL EXACT 576 trades $61,681, weekly DD $17,081, 65 stops; to 2025-06 $44,774, from 2025-07 $16,907, from 2025-10 $15,237
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y831_A : factory2 ev_fc08_510 with 15 pt fixed 150 | CAUSAL EXACT 511 trades $55,569, weekly DD $20,381, 17 stops; to 2025-06 $39,403, from 2025-07 $16,166, from 2025-10 $13,478
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y836_A : factory2 ev_fc08_148 with 10 pt fixed 150 | CAUSAL EXACT 993 trades $63,792, weekly DD $18,517, 15 stops; to 2025-06 $47,807, from 2025-07 $15,984, from 2025-10 $8,836
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y837_A : factory2 ev_fc08_579 fade 25 pt fixed 150 | CAUSAL EXACT 142 trades $38,840, weekly DD $12,736, 5 stops; to 2025-06 $21,035, from 2025-07 $17,805, from 2025-10 $11,306
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y838_A : factory2 ev_fc08_245 with 20 pt fixed 150 | CAUSAL EXACT 839 trades $72,560, weekly DD $14,045, 39 stops; to 2025-06 $40,025, from 2025-07 $32,535, from 2025-10 $26,362
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y840_A : factory2 ev_fc08_47 fade 25 pt fixed 150 | CAUSAL EXACT 382 trades $46,153, weekly DD $12,595, 14 stops; to 2025-06 $20,781, from 2025-07 $25,373, from 2025-10 $15,749
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y845_A : factory2 ev_fc08_250 fade 25 pt fixed 120 | CAUSAL EXACT 1441 trades $73,274, weekly DD $23,805, 110 stops; to 2025-06 $64,865, from 2025-07 $8,409, from 2025-10 $7,580
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y847_A : factory2 ev_fc08_454 with 4 pt fixed 150 | CAUSAL EXACT 732 trades $22,612, weekly DD $16,164, 7 stops; to 2025-06 $12,059, from 2025-07 $10,553, from 2025-10 $7,678
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y848_A : factory2 ev_fc08_255 fade 25 pt fixed 150 | CAUSAL EXACT 288 trades $53,915, weekly DD $18,087, 6 stops; to 2025-06 $37,001, from 2025-07 $16,914, from 2025-10 $1,959
| TL3_DX_AS_IRX_Y849_A round 3 | REJECTED-CAUSAL: $15,301, weekly DD $13,408; to 2025-06 $16,246, from 2025-07 $-945, from 2025-10 $-2,637 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y850_A : factory2 ev_fc08_143 fade 12 pt fixed 150 | CAUSAL EXACT 306 trades $33,298, weekly DD $8,586, 10 stops; to 2025-06 $22,739, from 2025-07 $10,559, from 2025-10 $1,020
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y851_A : factory2 ev_fc08_218 fade 20 pt fixed 90 | CAUSAL EXACT 293 trades $39,839, weekly DD $17,918, 23 stops; to 2025-06 $26,388, from 2025-07 $13,450, from 2025-10 $13,423
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y852_A : factory2 ev_fc08_53 fade 25 pt fixed 150 | CAUSAL EXACT 705 trades $62,856, weekly DD $24,668, 39 stops; to 2025-06 $27,700, from 2025-07 $35,156, from 2025-10 $26,982
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y853_A : factory2 ev_fc08_446 with 10 pt fixed 120 | CAUSAL EXACT 449 trades $41,895, weekly DD $11,343, 11 stops; to 2025-06 $26,451, from 2025-07 $15,444, from 2025-10 $10,551
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y856_A : factory2 ev_fc08_524 with 25 pt fixed 120 | CAUSAL EXACT 332 trades $46,841, weekly DD $16,771, 20 stops; to 2025-06 $19,365, from 2025-07 $27,476, from 2025-10 $20,112
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y857_A : factory2 ev_fc08_267 fade 8 pt fixed 150 | CAUSAL EXACT 446 trades $28,402, weekly DD $14,497, 6 stops; to 2025-06 $23,356, from 2025-07 $5,046, from 2025-10 $1,825
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y858_A : factory2 ev_fc08_301 fade 20 pt fixed 120 | CAUSAL EXACT 201 trades $22,506, weekly DD $5,308, 5 stops; to 2025-06 $18,817, from 2025-07 $3,689, from 2025-10 $2,356
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y859_A : factory2 ev_fc08_188 with 25 pt fixed 120 | CAUSAL EXACT 333 trades $35,969, weekly DD $13,815, 23 stops; to 2025-06 $20,930, from 2025-07 $15,039, from 2025-10 $12,170
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y804_A : factory2 ev_fc08_130 with 25 pt fixed 150 | CAUSAL EXACT 961 trades $189,752, weekly DD $15,949, 52 stops; to 2025-06 $103,180, from 2025-07 $86,572, from 2025-10 $71,484
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y805_A : factory2 ev_fc08_420 with 25 pt fixed 90 | CAUSAL EXACT 884 trades $144,749, weekly DD $14,629, 115 stops; to 2025-06 $46,780, from 2025-07 $97,969, from 2025-10 $85,756
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y807_A : factory2 ev_fc08_545 with 15 pt fixed 120 | CAUSAL EXACT 829 trades $140,819, weekly DD $10,490, 29 stops; to 2025-06 $64,254, from 2025-07 $76,565, from 2025-10 $54,916
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y808_A : factory2 ev_fc08_477 with 25 pt fixed 120 | CAUSAL EXACT 424 trades $113,954, weekly DD $13,052, 21 stops; to 2025-06 $53,633, from 2025-07 $60,322, from 2025-10 $46,183
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y811_A : factory2 ev_fc08_382 with 15 pt fixed 150 | CAUSAL EXACT 383 trades $56,111, weekly DD $15,704, 11 stops; to 2025-06 $42,348, from 2025-07 $13,763, from 2025-10 $11,810
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y812_A : factory2 ev_fc08_497 fade 15 pt fixed 150 | CAUSAL EXACT 953 trades $79,971, weekly DD $19,703, 41 stops; to 2025-06 $50,749, from 2025-07 $29,222, from 2025-10 $25,735
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y816_A : factory2 ev_fc08_224 with 10 pt fixed 90 | CAUSAL EXACT 3644 trades $102,810, weekly DD $21,494, 272 stops; to 2025-06 $80,639, from 2025-07 $22,171, from 2025-10 $5,899
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y817_A : factory2 ev_fc08_134 with 12 pt fixed 90 | CAUSAL EXACT 640 trades $65,720, weekly DD $19,481, 43 stops; to 2025-06 $27,315, from 2025-07 $38,404, from 2025-10 $26,559
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y821_A : factory2 ev_fc08_25 with 25 pt fixed 150 | CAUSAL EXACT 428 trades $84,340, weekly DD $21,458, 19 stops; to 2025-06 $48,584, from 2025-07 $35,755, from 2025-10 $22,738
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y826_A : factory2 ev_fc08_596 with 25 pt fixed 90 | CAUSAL EXACT 718 trades $54,796, weekly DD $18,275, 96 stops; to 2025-06 $28,666, from 2025-07 $26,130, from 2025-10 $12,751
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y827_A : factory2 ev_fc08_131 fade 20 pt fixed 90 | CAUSAL EXACT 723 trades $77,244, weekly DD $22,464, 67 stops; to 2025-06 $42,332, from 2025-07 $34,912, from 2025-10 $36,881
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y832_A : factory2 ev_fc08_184 with 25 pt fixed 90 | CAUSAL EXACT 672 trades $84,649, weekly DD $24,177, 87 stops; to 2025-06 $64,687, from 2025-07 $19,962, from 2025-10 $1,026
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y833_A : factory2 ev_fc08_299 fade 20 pt fixed 120 | CAUSAL EXACT 230 trades $39,082, weekly DD $15,616, 16 stops; to 2025-06 $6,406, from 2025-07 $32,676, from 2025-10 $26,839
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y834_A : factory2 ev_fc08_514 with 6 pt fixed 150 | CAUSAL EXACT 2847 trades $103,081, weekly DD $26,703, 48 stops; to 2025-06 $60,823, from 2025-07 $42,258, from 2025-10 $24,520
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y835_A : factory2 ev_fc08_240 fade 8 pt fixed 90 | CAUSAL EXACT 369 trades $42,874, weekly DD $9,922, 13 stops; to 2025-06 $28,957, from 2025-07 $13,917, from 2025-10 $10,990
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y841_A : factory2 ev_fc08_403 with 10 pt fixed 90 | CAUSAL EXACT 949 trades $48,015, weekly DD $18,502, 59 stops; to 2025-06 $29,618, from 2025-07 $18,397, from 2025-10 $12,667
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y842_A : factory2 ev_fc08_172 fade 8 pt fixed 150 | CAUSAL EXACT 514 trades $36,567, weekly DD $15,004, 9 stops; to 2025-06 $22,628, from 2025-07 $13,939, from 2025-10 $4,414
| TL3_DX_NY_IRX_Y844_A round 3 | REJECTED-CAUSAL: $43,762, weekly DD $11,930; to 2025-06 $38,766, from 2025-07 $4,996, from 2025-10 $-5,292 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y846_A : factory2 ev_fc08_344 fade 12 pt fixed 90 | CAUSAL EXACT 412 trades $34,683, weekly DD $11,778, 34 stops; to 2025-06 $18,965, from 2025-07 $15,717, from 2025-10 $5,684
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y860_A : factory2 ev_fc08_326 fade 25 pt fixed 150 | CAUSAL EXACT 187 trades $31,399, weekly DD $9,264, 7 stops; to 2025-06 $17,364, from 2025-07 $14,035, from 2025-10 $6,506
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1003_A : factory2 ev_fc10_576 with 20 pt fixed 120 | CAUSAL EXACT 1709 trades $77,677, weekly DD $26,650, 102 stops; to 2025-06 $42,962, from 2025-07 $34,715, from 2025-10 $28,022
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1006_A : factory2 ev_fc10_144 with 25 pt fixed 120 | CAUSAL EXACT 651 trades $66,829, weekly DD $16,789, 39 stops; to 2025-06 $38,677, from 2025-07 $28,151, from 2025-10 $27,432
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1009_A : factory2 ev_fc10_100 with 12 pt fixed 90 | CAUSAL EXACT 1912 trades $91,838, weekly DD $26,212, 102 stops; to 2025-06 $37,461, from 2025-07 $54,377, from 2025-10 $49,316
| TL3_DX_AS_IRX_Y1021_A round 3 | REJECTED-CAUSAL: $61,792, weekly DD $27,689; to 2025-06 $67,776, from 2025-07 $-5,984, from 2025-10 $-8,562 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1035_A : factory2 ev_fc10_594 fade 25 pt fixed 90 | CAUSAL EXACT 179 trades $58,478, weekly DD $9,906, 19 stops; to 2025-06 $34,033, from 2025-07 $24,445, from 2025-10 $17,948
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1039_A : factory2 ev_fc10_372 fade 25 pt fixed 150 | CAUSAL EXACT 397 trades $48,683, weekly DD $17,328, 12 stops; to 2025-06 $26,838, from 2025-07 $21,845, from 2025-10 $16,699
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1041_A : factory2 ev_fc10_168 with 15 pt fixed 150 | CAUSAL EXACT 270 trades $51,578, weekly DD $11,280, 3 stops; to 2025-06 $19,210, from 2025-07 $32,368, from 2025-10 $31,035
| TL3_DX_AS_IRX_Y1045_A round 3 | REJECTED-CAUSAL: $46,203, weekly DD $35,772; to 2025-06 $57,864, from 2025-07 $-11,661, from 2025-10 $-11,749 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1052_A : factory2 ev_fc10_318 fade 25 pt fixed 150 | CAUSAL EXACT 178 trades $39,465, weekly DD $13,714, 4 stops; to 2025-06 $18,152, from 2025-07 $21,313, from 2025-10 $15,701
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1054_A : factory2 ev_fc10_249 with 15 pt fixed 150 | CAUSAL EXACT 601 trades $40,772, weekly DD $16,127, 17 stops; to 2025-06 $20,414, from 2025-07 $20,358, from 2025-10 $22,092
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1057_A : factory2 ev_fc10_50 fade 20 pt fixed 90 | CAUSAL EXACT 321 trades $44,097, weekly DD $13,484, 21 stops; to 2025-06 $19,708, from 2025-07 $24,390, from 2025-10 $19,571
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1058_A : factory2 ev_fc10_199 with 15 pt fixed 150 | CAUSAL EXACT 1119 trades $61,299, weekly DD $29,359, 23 stops; to 2025-06 $32,888, from 2025-07 $28,412, from 2025-10 $14,803
| TL3_DX_AS_IRX_Y1060_A round 3 | REJECTED-CAUSAL: $13,235, weekly DD $14,750; to 2025-06 $13,757, from 2025-07 $-522, from 2025-10 $-1,680 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1001_A : factory2 ev_fc10_203 with 25 pt fixed 150 | CAUSAL EXACT 1460 trades $184,984, weekly DD $22,362, 72 stops; to 2025-06 $140,151, from 2025-07 $44,834, from 2025-10 $23,570
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1002_A : factory2 ev_fc10_212 fade 25 pt fixed 90 | CAUSAL EXACT 1606 trades $184,085, weekly DD $26,188, 206 stops; to 2025-06 $91,560, from 2025-07 $92,525, from 2025-10 $59,451
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1004_A : factory2 ev_fc10_598 with 15 pt fixed 150 | CAUSAL EXACT 706 trades $72,844, weekly DD $16,937, 24 stops; to 2025-06 $30,521, from 2025-07 $42,323, from 2025-10 $35,701
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1005_A : factory2 ev_fc10_572 fade 8 pt fixed 90 | CAUSAL EXACT 1211 trades $89,932, weekly DD $16,961, 58 stops; to 2025-06 $56,776, from 2025-07 $33,156, from 2025-10 $27,924
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1007_A : factory2 ev_fc10_385 fade 20 pt fixed 150 | CAUSAL EXACT 1827 trades $175,668, weekly DD $36,042, 109 stops; to 2025-06 $97,616, from 2025-07 $78,052, from 2025-10 $52,447
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1008_A : factory2 ev_fc10_242 with 15 pt fixed 120 | CAUSAL EXACT 1816 trades $169,639, weekly DD $24,870, 94 stops; to 2025-06 $76,181, from 2025-07 $93,458, from 2025-10 $82,519
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1010_A : factory2 ev_fc10_270 fade 8 pt fixed 150 | CAUSAL EXACT 1971 trades $116,433, weekly DD $15,974, 41 stops; to 2025-06 $55,652, from 2025-07 $60,781, from 2025-10 $59,176
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1011_A : factory2 ev_fc10_329 fade 12 pt fixed 90 | CAUSAL EXACT 3810 trades $153,608, weekly DD $22,950, 269 stops; to 2025-06 $90,753, from 2025-07 $62,855, from 2025-10 $38,763
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1012_A : factory2 ev_fc10_321 with 20 pt fixed 120 | CAUSAL EXACT 470 trades $81,286, weekly DD $14,690, 30 stops; to 2025-06 $38,413, from 2025-07 $42,872, from 2025-10 $39,147
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1013_A : factory2 ev_fc10_405 with 25 pt fixed 150 | CAUSAL EXACT 682 trades $69,015, weekly DD $26,696, 12 stops; to 2025-06 $40,681, from 2025-07 $28,335, from 2025-10 $13,302
| TL3_DX_NP_IRX_Y1014_A round 3 | REJECTED-CAUSAL: $162,684, weekly DD $40,573; to 2025-06 $120,687, from 2025-07 $41,997, from 2025-10 $-6,356 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1015_A : factory2 ev_fc10_336 fade 12 pt fixed 150 | CAUSAL EXACT 1471 trades $100,588, weekly DD $15,736, 28 stops; to 2025-06 $70,072, from 2025-07 $30,516, from 2025-10 $3,081
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1016_A : factory2 ev_fc10_412 with 10 pt fixed 90 | CAUSAL EXACT 1160 trades $111,932, weekly DD $12,612, 66 stops; to 2025-06 $76,901, from 2025-07 $35,031, from 2025-10 $22,793
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1017_A : factory2 ev_fc10_482 with 25 pt fixed 90 | CAUSAL EXACT 541 trades $56,728, weekly DD $24,078, 75 stops; to 2025-06 $42,733, from 2025-07 $13,995, from 2025-10 $2,184
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1018_A : factory2 ev_fc10_159 fade 25 pt fixed 90 | CAUSAL EXACT 1159 trades $107,045, weekly DD $22,491, 165 stops; to 2025-06 $61,788, from 2025-07 $45,257, from 2025-10 $40,847
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1019_A : factory2 ev_fc10_258 with 25 pt fixed 120 | CAUSAL EXACT 625 trades $96,720, weekly DD $30,009, 46 stops; to 2025-06 $76,391, from 2025-07 $20,329, from 2025-10 $7,565
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1020_A : factory2 ev_fc10_80 with 25 pt fixed 90 | CAUSAL EXACT 451 trades $59,716, weekly DD $12,868, 56 stops; to 2025-06 $28,632, from 2025-07 $31,084, from 2025-10 $25,758
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1022_A : factory2 ev_fc10_65 with 10 pt fixed 150 | CAUSAL EXACT 1440 trades $89,492, weekly DD $23,240, 40 stops; to 2025-06 $31,170, from 2025-07 $58,321, from 2025-10 $43,067
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1023_A : factory2 ev_fc10_40 with 8 pt fixed 120 | CAUSAL EXACT 1906 trades $71,852, weekly DD $18,471, 56 stops; to 2025-06 $32,904, from 2025-07 $38,947, from 2025-10 $36,531
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1024_A : factory2 ev_fc10_166 with 25 pt fixed 90 | CAUSAL EXACT 915 trades $87,891, weekly DD $23,665, 115 stops; to 2025-06 $53,618, from 2025-07 $34,273, from 2025-10 $33,376
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1025_A : factory2 ev_fc10_90 fade 25 pt fixed 150 | CAUSAL EXACT 858 trades $88,325, weekly DD $24,450, 51 stops; to 2025-06 $61,313, from 2025-07 $27,012, from 2025-10 $13,854
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1026_A : factory2 ev_fc10_148 with 15 pt fixed 150 | CAUSAL EXACT 495 trades $71,812, weekly DD $16,292, 16 stops; to 2025-06 $39,189, from 2025-07 $32,623, from 2025-10 $32,219
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1027_A : factory2 ev_fc10_591 with 15 pt fixed 120 | CAUSAL EXACT 1112 trades $98,776, weekly DD $19,090, 63 stops; to 2025-06 $48,942, from 2025-07 $49,834, from 2025-10 $30,235
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1028_A : factory2 ev_fc10_311 fade 15 pt fixed 150 | CAUSAL EXACT 2824 trades $163,565, weekly DD $28,740, 79 stops; to 2025-06 $113,571, from 2025-07 $49,995, from 2025-10 $16,810
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1029_A : factory2 ev_fc10_407 with 25 pt fixed 150 | CAUSAL EXACT 923 trades $91,202, weekly DD $27,840, 64 stops; to 2025-06 $48,961, from 2025-07 $42,241, from 2025-10 $37,339
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1030_A : factory2 ev_fc10_3 fade 25 pt fixed 120 | CAUSAL EXACT 882 trades $91,098, weekly DD $27,721, 61 stops; to 2025-06 $70,771, from 2025-07 $20,327, from 2025-10 $8,676
| TL3_DX_NY_IRX_Y1031_A round 3 | REJECTED-CAUSAL: $96,001, weekly DD $30,136; to 2025-06 $102,157, from 2025-07 $-6,157, from 2025-10 $-8,632 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1032_A : factory2 ev_fc10_519 with 20 pt fixed 150 | CAUSAL EXACT 756 trades $64,811, weekly DD $18,403, 36 stops; to 2025-06 $56,143, from 2025-07 $8,668, from 2025-10 $7,119
| TL3_DX_NP_IRX_Y1033_A round 3 | REJECTED-CAUSAL: $49,524, weekly DD $42,016; to 2025-06 $56,001, from 2025-07 $-6,477, from 2025-10 $-15,033 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1034_A : factory2 ev_fc10_9 fade 8 pt fixed 90 | CAUSAL EXACT 2078 trades $97,131, weekly DD $14,324, 94 stops; to 2025-06 $41,631, from 2025-07 $55,500, from 2025-10 $45,892
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1036_A : factory2 ev_fc10_168 with 6 pt fixed 90 | CAUSAL EXACT 1545 trades $43,099, weekly DD $21,856, 45 stops; to 2025-06 $21,059, from 2025-07 $22,040, from 2025-10 $17,277
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1037_A : factory2 ev_fc10_384 fade 25 pt fixed 150 | CAUSAL EXACT 577 trades $69,673, weekly DD $18,494, 25 stops; to 2025-06 $25,769, from 2025-07 $43,904, from 2025-10 $40,348
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1038_A : factory2 ev_fc10_453 with 8 pt fixed 150 | CAUSAL EXACT 1102 trades $75,689, weekly DD $16,466, 15 stops; to 2025-06 $47,959, from 2025-07 $27,730, from 2025-10 $9,670
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1040_A : factory2 ev_fc10_157 fade 15 pt fixed 90 | CAUSAL EXACT 1163 trades $84,545, weekly DD $17,522, 112 stops; to 2025-06 $54,539, from 2025-07 $30,006, from 2025-10 $12,103
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1042_A : factory2 ev_fc10_296 with 25 pt fixed 90 | CAUSAL EXACT 551 trades $44,385, weekly DD $27,078, 78 stops; to 2025-06 $9,516, from 2025-07 $34,869, from 2025-10 $15,772
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1043_A : factory2 ev_fc10_451 fade 12 pt fixed 90 | CAUSAL EXACT 280 trades $46,234, weekly DD $9,645, 14 stops; to 2025-06 $28,548, from 2025-07 $17,686, from 2025-10 $8,278
| TL3_DX_NP_IRX_Y1044_A round 3 | REJECTED-CAUSAL: $35,640, weekly DD $23,183; to 2025-06 $29,376, from 2025-07 $6,264, from 2025-10 $-81 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1046_A : factory2 ev_fc10_437 with 20 pt fixed 120 | CAUSAL EXACT 271 trades $39,130, weekly DD $9,963, 12 stops; to 2025-06 $24,529, from 2025-07 $14,601, from 2025-10 $13,611
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1047_A : factory2 ev_fc10_437 with 10 pt fixed 150 | CAUSAL EXACT 394 trades $38,700, weekly DD $17,647, 3 stops; to 2025-06 $9,162, from 2025-07 $29,539, from 2025-10 $20,847
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1048_A : factory2 ev_fc10_471 fade 25 pt fixed 120 | CAUSAL EXACT 193 trades $54,315, weekly DD $7,872, 9 stops; to 2025-06 $36,252, from 2025-07 $18,063, from 2025-10 $14,246
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1049_A : factory2 ev_fc10_416 fade 25 pt fixed 120 | CAUSAL EXACT 1440 trades $73,037, weekly DD $23,805, 110 stops; to 2025-06 $64,628, from 2025-07 $8,409, from 2025-10 $7,580
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1050_A : factory2 ev_fc10_316 with 15 pt fixed 90 | CAUSAL EXACT 812 trades $65,744, weekly DD $19,880, 57 stops; to 2025-06 $53,092, from 2025-07 $12,652, from 2025-10 $7,603
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1051_A : factory2 ev_fc10_345 with 12 pt fixed 90 | CAUSAL EXACT 1256 trades $87,321, weekly DD $25,224, 96 stops; to 2025-06 $39,343, from 2025-07 $47,978, from 2025-10 $30,038
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1053_A : factory2 ev_fc10_83 with 20 pt fixed 90 | CAUSAL EXACT 1027 trades $76,366, weekly DD $32,643, 111 stops; to 2025-06 $52,625, from 2025-07 $23,741, from 2025-10 $7,773
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1056_A : factory2 ev_fc10_544 fade 15 pt fixed 90 | CAUSAL EXACT 310 trades $34,858, weekly DD $9,555, 34 stops; to 2025-06 $26,487, from 2025-07 $8,372, from 2025-10 $8,921
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1059_A : factory2 ev_fc10_390 with 6 pt fixed 90 | CAUSAL EXACT 191 trades $21,879, weekly DD $8,338, 6 stops; to 2025-06 $7,601, from 2025-07 $14,278, from 2025-10 $9,288
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1055_A : factory2 ev_fc10_146 fade 4 pt fixed 120 | CAUSAL EXACT 997 trades $27,222, weekly DD $11,055, 14 stops; to 2025-06 $9,374, from 2025-07 $17,848, from 2025-10 $13,783
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1219_A : factory2 ev_fc12_38 with 20 pt fixed 150 | CAUSAL EXACT 333 trades $64,309, weekly DD $18,482, 7 stops; to 2025-06 $16,369, from 2025-07 $47,940, from 2025-10 $40,015
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1224_A : factory2 ev_fc12_107 with 12 pt fixed 120 | CAUSAL EXACT 2318 trades $117,055, weekly DD $25,216, 71 stops; to 2025-06 $87,428, from 2025-07 $29,627, from 2025-10 $26,804
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1201_A : factory2 ev_fc12_205 with 25 pt fixed 120 | CAUSAL EXACT 2189 trades $224,384, weekly DD $27,044, 159 stops; to 2025-06 $112,121, from 2025-07 $112,262, from 2025-10 $83,013
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1202_A : factory2 ev_fc12_47 with 12 pt fixed 120 | CAUSAL EXACT 1367 trades $147,509, weekly DD $20,080, 54 stops; to 2025-06 $112,587, from 2025-07 $34,922, from 2025-10 $17,610
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1203_A : factory2 ev_fc12_353 with 25 pt fixed 120 | CAUSAL EXACT 1100 trades $173,924, weekly DD $20,155, 101 stops; to 2025-06 $77,912, from 2025-07 $96,012, from 2025-10 $72,060
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1205_A : factory2 ev_fc12_125 with 25 pt fixed 90 | CAUSAL EXACT 634 trades $77,104, weekly DD $14,421, 59 stops; to 2025-06 $38,194, from 2025-07 $38,910, from 2025-10 $31,767
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1206_A : factory2 ev_fc12_42 fade 15 pt fixed 150 | CAUSAL EXACT 2413 trades $181,355, weekly DD $20,719, 74 stops; to 2025-06 $92,286, from 2025-07 $89,070, from 2025-10 $82,776
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1207_A : factory2 ev_fc12_496 fade 25 pt fixed 150 | CAUSAL EXACT 369 trades $94,119, weekly DD $9,310, 4 stops; to 2025-06 $63,449, from 2025-07 $30,670, from 2025-10 $24,725
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1208_A : factory2 ev_fc12_344 with 25 pt fixed 90 | CAUSAL EXACT 455 trades $56,231, weekly DD $12,071, 36 stops; to 2025-06 $12,550, from 2025-07 $43,681, from 2025-10 $38,893
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1209_A : factory2 ev_fc12_330 with 25 pt fixed 90 | CAUSAL EXACT 437 trades $82,714, weekly DD $18,059, 51 stops; to 2025-06 $48,442, from 2025-07 $34,272, from 2025-10 $17,297
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1210_A : factory2 ev_fc12_209 with 20 pt fixed 120 | CAUSAL EXACT 893 trades $104,868, weekly DD $15,020, 41 stops; to 2025-06 $41,053, from 2025-07 $63,815, from 2025-10 $60,787
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1211_A : factory2 ev_fc12_330 with 20 pt fixed 90 | CAUSAL EXACT 408 trades $70,267, weekly DD $8,160, 31 stops; to 2025-06 $32,771, from 2025-07 $37,496, from 2025-10 $27,426
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1212_A : factory2 ev_fc12_354 with 25 pt fixed 150 | CAUSAL EXACT 858 trades $124,975, weekly DD $25,950, 49 stops; to 2025-06 $84,174, from 2025-07 $40,802, from 2025-10 $35,081
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1213_A : factory2 ev_fc12_90 fade 20 pt fixed 150 | CAUSAL EXACT 508 trades $63,156, weekly DD $17,477, 17 stops; to 2025-06 $34,431, from 2025-07 $28,725, from 2025-10 $23,153
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1214_A : factory2 ev_fc12_360 with 15 pt fixed 150 | CAUSAL EXACT 418 trades $40,399, weekly DD $24,615, 9 stops; to 2025-06 $20,931, from 2025-07 $19,467, from 2025-10 $17,302
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1217_A : factory2 ev_fc12_15 with 20 pt fixed 120 | CAUSAL EXACT 1266 trades $128,092, weekly DD $21,726, 110 stops; to 2025-06 $68,620, from 2025-07 $59,472, from 2025-10 $51,110
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1218_A : factory2 ev_fc12_448 fade 25 pt fixed 120 | CAUSAL EXACT 556 trades $88,743, weekly DD $18,802, 35 stops; to 2025-06 $50,738, from 2025-07 $38,005, from 2025-10 $29,495
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1220_A : factory2 ev_fc12_379 fade 25 pt fixed 150 | CAUSAL EXACT 766 trades $123,477, weekly DD $28,705, 18 stops; to 2025-06 $94,319, from 2025-07 $29,158, from 2025-10 $12,886
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1221_A : factory2 ev_fc12_57 with 20 pt fixed 90 | CAUSAL EXACT 621 trades $99,834, weekly DD $12,688, 50 stops; to 2025-06 $77,973, from 2025-07 $21,862, from 2025-10 $14,041
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1223_A : factory2 ev_fc12_32 with 8 pt fixed 120 | CAUSAL EXACT 2381 trades $54,401, weekly DD $24,608, 77 stops; to 2025-06 $28,398, from 2025-07 $26,003, from 2025-10 $22,954
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1225_A : factory2 ev_fc12_360 fade 15 pt fixed 120 | CAUSAL EXACT 462 trades $61,040, weekly DD $11,669, 19 stops; to 2025-06 $45,532, from 2025-07 $15,508, from 2025-10 $13,156
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1226_A : factory2 ev_fc12_59 fade 20 pt fixed 120 | CAUSAL EXACT 820 trades $82,505, weekly DD $26,876, 55 stops; to 2025-06 $48,862, from 2025-07 $33,643, from 2025-10 $20,009
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1228_A : factory2 ev_fc12_88 fade 12 pt fixed 90 | CAUSAL EXACT 653 trades $51,944, weekly DD $16,734, 46 stops; to 2025-06 $30,325, from 2025-07 $21,619, from 2025-10 $13,014
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1229_A : factory2 ev_fc12_88 fade 15 pt fixed 90 | CAUSAL EXACT 402 trades $56,336, weekly DD $7,918, 27 stops; to 2025-06 $42,924, from 2025-07 $13,413, from 2025-10 $11,671
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1232_A : factory2 ev_fc12_375 with 12 pt fixed 120 | CAUSAL EXACT 304 trades $57,568, weekly DD $10,957, 10 stops; to 2025-06 $32,230, from 2025-07 $25,338, from 2025-10 $22,926
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1234_A : factory2 ev_fc12_147 with 25 pt fixed 150 | CAUSAL EXACT 495 trades $71,912, weekly DD $22,332, 26 stops; to 2025-06 $37,492, from 2025-07 $34,420, from 2025-10 $29,815
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1236_A : factory2 ev_fc12_427 with 20 pt fixed 90 | CAUSAL EXACT 416 trades $55,848, weekly DD $25,613, 32 stops; to 2025-06 $38,080, from 2025-07 $17,768, from 2025-10 $13,647
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1237_A : factory2 ev_fc12_495 with 20 pt fixed 120 | CAUSAL EXACT 369 trades $44,739, weekly DD $9,075, 14 stops; to 2025-06 $34,029, from 2025-07 $10,710, from 2025-10 $11,636
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1238_A : factory2 ev_fc12_37 with 25 pt fixed 90 | CAUSAL EXACT 1265 trades $99,630, weekly DD $23,481, 160 stops; to 2025-06 $86,052, from 2025-07 $13,578, from 2025-10 $3,436
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1239_A : factory2 ev_fc12_515 fade 6 pt fixed 150 | CAUSAL EXACT 269 trades $31,950, weekly DD $9,523, 2 stops; to 2025-06 $15,149, from 2025-07 $16,801, from 2025-10 $13,712
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1240_A : factory2 ev_fc12_46 with 6 pt fixed 90 | CAUSAL EXACT 666 trades $24,488, weekly DD $10,503, 22 stops; to 2025-06 $16,150, from 2025-07 $8,338, from 2025-10 $1,687
| TL3_DX_NP_IRX_Y1242_A round 3 | REJECTED-CAUSAL: $40,855, weekly DD $22,801; to 2025-06 $37,225, from 2025-07 $3,631, from 2025-10 $-1,536 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1244_A : factory2 ev_fc12_402 with 25 pt fixed 90 | CAUSAL EXACT 513 trades $67,629, weekly DD $28,232, 54 stops; to 2025-06 $45,571, from 2025-07 $22,058, from 2025-10 $19,371
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1246_A : factory2 ev_fc12_278 with 10 pt fixed 90 | CAUSAL EXACT 473 trades $26,934, weekly DD $15,505, 29 stops; to 2025-06 $15,916, from 2025-07 $11,017, from 2025-10 $10,233
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1248_A : factory2 ev_fc12_299 fade 8 pt fixed 150 | CAUSAL EXACT 617 trades $34,689, weekly DD $8,695, 7 stops; to 2025-06 $15,908, from 2025-07 $18,781, from 2025-10 $10,813
| TL3_DX_NP_IRX_Y1249_A round 3 | REJECTED-CAUSAL: $53,418, weekly DD $26,037; to 2025-06 $45,881, from 2025-07 $7,537, from 2025-10 $-2,084 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1250_A : factory2 ev_fc12_55 fade 8 pt fixed 120 | CAUSAL EXACT 253 trades $32,518, weekly DD $5,024, 4 stops; to 2025-06 $19,292, from 2025-07 $13,226, from 2025-10 $10,039
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1251_A : factory2 ev_fc12_115 fade 6 pt fixed 150 | CAUSAL EXACT 254 trades $25,606, weekly DD $8,596, 1 stops; to 2025-06 $14,094, from 2025-07 $11,512, from 2025-10 $7,700
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1252_A : factory2 ev_fc12_89 with 20 pt fixed 150 | CAUSAL EXACT 1424 trades $57,674, weekly DD $24,788, 52 stops; to 2025-06 $12,965, from 2025-07 $44,709, from 2025-10 $34,992
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1254_A : factory2 ev_fc12_444 fade 20 pt fixed 150 | CAUSAL EXACT 378 trades $39,318, weekly DD $13,009, 13 stops; to 2025-06 $23,791, from 2025-07 $15,527, from 2025-10 $12,207
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1255_A : factory2 ev_fc12_131 fade 25 pt fixed 90 | CAUSAL EXACT 152 trades $28,141, weekly DD $7,637, 10 stops; to 2025-06 $23,719, from 2025-07 $4,422, from 2025-10 $2,100
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1256_A : factory2 ev_fc12_64 fade 20 pt fixed 90 | CAUSAL EXACT 235 trades $17,210, weekly DD $17,634, 16 stops; to 2025-06 $8,254, from 2025-07 $8,956, from 2025-10 $2,004
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1257_A : factory2 ev_fc12_197 with 10 pt fixed 90 | CAUSAL EXACT 402 trades $31,596, weekly DD $14,227, 21 stops; to 2025-06 $14,038, from 2025-07 $17,558, from 2025-10 $10,514
| TL3_DX_AS_IRX_Y1258_A round 3 | REJECTED-CAUSAL: $2,439, weekly DD $23,730; to 2025-06 $15,867, from 2025-07 $-13,427, from 2025-10 $-14,141 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1260_A : factory2 ev_fc12_436 with 4 pt fixed 120 | CAUSAL EXACT 1137 trades $21,792, weekly DD $17,341, 14 stops; to 2025-06 $13,416, from 2025-07 $8,376, from 2025-10 $5,973
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1204_A : factory2 ev_fc12_431 with 10 pt fixed 120 | CAUSAL EXACT 1114 trades $72,906, weekly DD $24,284, 38 stops; to 2025-06 $58,129, from 2025-07 $14,777, from 2025-10 $7,264
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1215_A : factory2 ev_fc12_489 with 10 pt fixed 120 | CAUSAL EXACT 758 trades $71,616, weekly DD $17,435, 21 stops; to 2025-06 $26,837, from 2025-07 $44,779, from 2025-10 $37,477
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1216_A : factory2 ev_fc12_98 with 15 pt fixed 120 | CAUSAL EXACT 804 trades $100,598, weekly DD $24,210, 32 stops; to 2025-06 $90,940, from 2025-07 $9,657, from 2025-10 $7,161
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1222_A : factory2 ev_fc12_487 fade 25 pt fixed 120 | CAUSAL EXACT 494 trades $76,579, weekly DD $14,253, 42 stops; to 2025-06 $47,691, from 2025-07 $28,888, from 2025-10 $25,520
| TL3_DX_NY_IRX_Y1227_A round 3 | REJECTED-CAUSAL: $43,670, weekly DD $24,451; to 2025-06 $35,471, from 2025-07 $8,199, from 2025-10 $-18,079 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1230_A : factory2 ev_fc12_572 fade 25 pt fixed 120 | CAUSAL EXACT 624 trades $55,987, weekly DD $26,537, 54 stops; to 2025-06 $35,243, from 2025-07 $20,744, from 2025-10 $15,319
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1231_A : factory2 ev_fc12_73 with 8 pt fixed 120 | CAUSAL EXACT 626 trades $49,403, weekly DD $16,041, 19 stops; to 2025-06 $25,914, from 2025-07 $23,489, from 2025-10 $20,865
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1233_A : factory2 ev_fc12_249 fade 20 pt fixed 90 | CAUSAL EXACT 907 trades $48,674, weekly DD $24,256, 111 stops; to 2025-06 $33,612, from 2025-07 $15,062, from 2025-10 $12,721
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1235_A : factory2 ev_fc12_197 with 15 pt fixed 120 | CAUSAL EXACT 551 trades $65,920, weekly DD $13,173, 31 stops; to 2025-06 $50,448, from 2025-07 $15,471, from 2025-10 $14,225
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1241_A : factory2 ev_fc12_113 fade 8 pt fixed 90 | CAUSAL EXACT 1054 trades $41,468, weekly DD $31,250, 52 stops; to 2025-06 $28,897, from 2025-07 $12,571, from 2025-10 $9,164
| TL3_DX_NY_IRX_Y1243_A round 3 | REJECTED-CAUSAL: $39,060, weekly DD $36,490; to 2025-06 $34,740, from 2025-07 $4,320, from 2025-10 $-4,290 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1245_A : factory2 ev_fc12_278 with 4 pt fixed 150 | CAUSAL EXACT 624 trades $32,297, weekly DD $6,923, 4 stops; to 2025-06 $18,943, from 2025-07 $13,354, from 2025-10 $12,602
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1247_A : factory2 ev_fc12_143 fade 20 pt fixed 90 | CAUSAL EXACT 982 trades $105,177, weekly DD $22,636, 133 stops; to 2025-06 $54,861, from 2025-07 $50,317, from 2025-10 $46,338
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1253_A : factory2 ev_fc12_496 fade 15 pt fixed 90 | CAUSAL EXACT 454 trades $32,439, weekly DD $17,751, 41 stops; to 2025-06 $25,204, from 2025-07 $7,235, from 2025-10 $105
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1259_A : factory2 ev_fc12_394 with 15 pt fixed 90 | CAUSAL EXACT 544 trades $34,451, weekly DD $13,738, 48 stops; to 2025-06 $14,877, from 2025-07 $19,574, from 2025-10 $17,914
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1422_A : factory2 ev_fc14_319 with 25 pt fixed 90 | CAUSAL EXACT 575 trades $48,118, weekly DD $23,031, 57 stops; to 2025-06 $26,713, from 2025-07 $21,405, from 2025-10 $17,863
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1444_A : factory2 ev_fc14_50 fade 12 pt fixed 150 | CAUSAL EXACT 419 trades $34,301, weekly DD $11,239, 11 stops; to 2025-06 $16,092, from 2025-07 $18,209, from 2025-10 $16,423
| TL3_DX_AS_IRX_Y1445_A round 3 | REJECTED-CAUSAL: $-11,898, weekly DD $50,409; to 2025-06 $15,853, from 2025-07 $-27,751, from 2025-10 $-29,988 |
| TL3_DX_AS_IRX_Y1449_A round 3 | REJECTED-CAUSAL: $8,686, weekly DD $24,548; to 2025-06 $16,001, from 2025-07 $-7,315, from 2025-10 $-11,337 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1401_A : factory2 ev_fc14_101 fade 25 pt fixed 90 | CAUSAL EXACT 2454 trades $212,309, weekly DD $31,872, 352 stops; to 2025-06 $126,620, from 2025-07 $85,688, from 2025-10 $73,568
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1402_A : factory2 ev_fc14_132 with 25 pt fixed 90 | CAUSAL EXACT 840 trades $94,173, weekly DD $21,873, 83 stops; to 2025-06 $46,651, from 2025-07 $47,522, from 2025-10 $45,619
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1403_A : factory2 ev_fc14_572 with 12 pt fixed 150 | CAUSAL EXACT 2161 trades $128,220, weekly DD $26,494, 45 stops; to 2025-06 $71,807, from 2025-07 $56,413, from 2025-10 $39,681
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1404_A : factory2 ev_fc14_425 fade 25 pt fixed 150 | CAUSAL EXACT 416 trades $78,623, weekly DD $16,475, 18 stops; to 2025-06 $30,265, from 2025-07 $48,359, from 2025-10 $40,174
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1405_A : factory2 ev_fc14_490 fade 15 pt fixed 90 | CAUSAL EXACT 2559 trades $161,906, weekly DD $24,516, 239 stops; to 2025-06 $80,957, from 2025-07 $80,948, from 2025-10 $69,723
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1406_A : factory2 ev_fc14_60 with 15 pt fixed 150 | CAUSAL EXACT 652 trades $104,121, weekly DD $20,262, 12 stops; to 2025-06 $67,968, from 2025-07 $36,154, from 2025-10 $25,990
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1407_A : factory2 ev_fc14_122 with 8 pt fixed 150 | CAUSAL EXACT 798 trades $89,982, weekly DD $15,036, 7 stops; to 2025-06 $57,939, from 2025-07 $32,042, from 2025-10 $23,305
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1408_A : factory2 ev_fc14_449 with 25 pt fixed 90 | CAUSAL EXACT 377 trades $69,730, weekly DD $13,616, 39 stops; to 2025-06 $35,878, from 2025-07 $33,853, from 2025-10 $19,358
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1409_A : factory2 ev_fc14_552 with 20 pt fixed 120 | CAUSAL EXACT 1002 trades $106,970, weekly DD $17,630, 79 stops; to 2025-06 $95,404, from 2025-07 $11,566, from 2025-10 $7,380
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1410_A : factory2 ev_fc14_570 with 25 pt fixed 150 | CAUSAL EXACT 1343 trades $96,051, weekly DD $24,870, 58 stops; to 2025-06 $39,375, from 2025-07 $56,676, from 2025-10 $54,440
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1411_A : factory2 ev_fc14_414 fade 15 pt fixed 150 | CAUSAL EXACT 953 trades $79,971, weekly DD $19,703, 41 stops; to 2025-06 $50,749, from 2025-07 $29,222, from 2025-10 $25,735
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1412_A : factory2 ev_fc14_583 with 25 pt fixed 90 | CAUSAL EXACT 323 trades $61,218, weekly DD $11,344, 34 stops; to 2025-06 $38,738, from 2025-07 $22,480, from 2025-10 $13,604
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1413_A : factory2 ev_fc14_180 with 25 pt fixed 150 | CAUSAL EXACT 831 trades $101,249, weekly DD $24,155, 50 stops; to 2025-06 $90,240, from 2025-07 $11,009, from 2025-10 $7,934
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1414_A : factory2 ev_fc14_542 with 25 pt fixed 90 | CAUSAL EXACT 908 trades $82,397, weekly DD $12,978, 79 stops; to 2025-06 $42,591, from 2025-07 $39,806, from 2025-10 $35,039
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1415_A : factory2 ev_fc14_324 fade 4 pt fixed 120 | CAUSAL EXACT 1564 trades $60,969, weekly DD $12,090, 22 stops; to 2025-06 $33,495, from 2025-07 $27,474, from 2025-10 $10,110
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1416_A : factory2 ev_fc14_240 fade 20 pt fixed 120 | CAUSAL EXACT 2304 trades $176,963, weekly DD $30,063, 186 stops; to 2025-06 $102,851, from 2025-07 $74,111, from 2025-10 $63,793
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1417_A : factory2 ev_fc14_374 with 12 pt fixed 150 | CAUSAL EXACT 402 trades $49,306, weekly DD $12,048, 15 stops; to 2025-06 $39,270, from 2025-07 $10,036, from 2025-10 $7,310
| TL3_DX_NY_IRX_Y1418_A round 3 | REJECTED-CAUSAL: $56,601, weekly DD $17,579; to 2025-06 $47,004, from 2025-07 $9,598, from 2025-10 $-895 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1419_A : factory2 ev_fc14_186 fade 25 pt fixed 90 | CAUSAL EXACT 269 trades $57,805, weekly DD $14,266, 20 stops; to 2025-06 $34,637, from 2025-07 $23,169, from 2025-10 $21,505
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1420_A : factory2 ev_fc14_219 with 12 pt fixed 120 | CAUSAL EXACT 782 trades $46,814, weekly DD $19,299, 35 stops; to 2025-06 $13,851, from 2025-07 $32,963, from 2025-10 $11,376
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1421_A : factory2 ev_fc14_569 with 25 pt fixed 120 | CAUSAL EXACT 251 trades $41,063, weekly DD $11,831, 15 stops; to 2025-06 $5,899, from 2025-07 $35,164, from 2025-10 $29,117
| TL3_DX_NY_IRX_Y1423_A round 3 | REJECTED-CAUSAL: $37,665, weekly DD $19,311; to 2025-06 $30,398, from 2025-07 $7,267, from 2025-10 $-960 |
| TL3_DX_NP_IRX_Y1424_A round 3 | REJECTED-CAUSAL: $50,632, weekly DD $17,156; to 2025-06 $52,064, from 2025-07 $-1,431, from 2025-10 $-5,885 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1425_A : factory2 ev_fc14_268 with 25 pt fixed 120 | CAUSAL EXACT 188 trades $63,861, weekly DD $10,558, 13 stops; to 2025-06 $39,307, from 2025-07 $24,555, from 2025-10 $23,150
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1426_A : factory2 ev_fc14_464 with 20 pt fixed 120 | CAUSAL EXACT 318 trades $34,355, weekly DD $19,193, 17 stops; to 2025-06 $24,502, from 2025-07 $9,852, from 2025-10 $4,082
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1427_A : factory2 ev_fc14_456 fade 25 pt fixed 150 | CAUSAL EXACT 155 trades $37,874, weekly DD $14,157, 5 stops; to 2025-06 $26,782, from 2025-07 $11,092, from 2025-10 $3,091
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1429_A : factory2 ev_fc14_281 fade 15 pt fixed 150 | CAUSAL EXACT 192 trades $33,717, weekly DD $10,150, 6 stops; to 2025-06 $29,232, from 2025-07 $4,485, from 2025-10 $7,458
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1430_A : factory2 ev_fc14_557 fade 6 pt fixed 150 | CAUSAL EXACT 523 trades $16,651, weekly DD $14,108, 12 stops; to 2025-06 $4,180, from 2025-07 $12,471, from 2025-10 $6,311
| TL3_DX_NP_IRX_Y1431_A round 3 | REJECTED-CAUSAL: $36,103, weekly DD $18,952; to 2025-06 $37,068, from 2025-07 $-965, from 2025-10 $-5,365 |
| TL3_DX_NP_IRX_Y1432_A round 3 | REJECTED-CAUSAL: $43,140, weekly DD $17,491; to 2025-06 $37,644, from 2025-07 $5,497, from 2025-10 $-2,734 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1435_A : factory2 ev_fc14_198 fade 6 pt fixed 150 | CAUSAL EXACT 2836 trades $83,492, weekly DD $31,259, 37 stops; to 2025-06 $46,206, from 2025-07 $37,286, from 2025-10 $21,031
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1436_A : factory2 ev_fc14_157 fade 8 pt fixed 120 | CAUSAL EXACT 258 trades $34,321, weekly DD $7,992, 1 stops; to 2025-06 $15,050, from 2025-07 $19,271, from 2025-10 $14,935
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1437_A : factory2 ev_fc14_69 with 25 pt fixed 120 | CAUSAL EXACT 470 trades $49,951, weekly DD $20,310, 25 stops; to 2025-06 $36,342, from 2025-07 $13,609, from 2025-10 $13,469
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1440_A : factory2 ev_fc14_225 fade 12 pt fixed 120 | CAUSAL EXACT 197 trades $35,975, weekly DD $8,249, 5 stops; to 2025-06 $32,361, from 2025-07 $3,614, from 2025-10 $2,540
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1441_A : factory2 ev_fc14_386 with 20 pt fixed 120 | CAUSAL EXACT 746 trades $34,604, weekly DD $27,079, 60 stops; to 2025-06 $17,627, from 2025-07 $16,977, from 2025-10 $11,692
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1442_A : factory2 ev_fc14_115 with 20 pt fixed 120 | CAUSAL EXACT 257 trades $36,328, weekly DD $7,852, 10 stops; to 2025-06 $19,885, from 2025-07 $16,443, from 2025-10 $9,331
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1443_A : factory2 ev_fc14_399 with 6 pt fixed 150 | CAUSAL EXACT 266 trades $24,467, weekly DD $6,069, 3 stops; to 2025-06 $8,543, from 2025-07 $15,924, from 2025-10 $12,602
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1447_A : factory2 ev_fc14_66 with 6 pt fixed 120 | CAUSAL EXACT 2132 trades $48,308, weekly DD $27,562, 48 stops; to 2025-06 $31,818, from 2025-07 $16,490, from 2025-10 $664
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1448_A : factory2 ev_fc14_63 with 10 pt fixed 90 | CAUSAL EXACT 1228 trades $60,977, weekly DD $23,178, 67 stops; to 2025-06 $53,822, from 2025-07 $7,155, from 2025-10 $7,389
| TL3_DX_AS_IRX_Y1450_A round 3 | REJECTED-CAUSAL: $18,215, weekly DD $31,930; to 2025-06 $17,632, from 2025-07 $583, from 2025-10 $-5,698 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1451_A : factory2 ev_fc14_56 with 20 pt fixed 90 | CAUSAL EXACT 648 trades $48,131, weekly DD $17,803, 77 stops; to 2025-06 $41,493, from 2025-07 $6,637, from 2025-10 $4,706
| TL3_DX_AS_IRX_Y1452_A round 3 | REJECTED-CAUSAL: $7,155, weekly DD $22,049; to 2025-06 $23,460, from 2025-07 $-16,305, from 2025-10 $-13,009 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1453_A : factory2 ev_fc14_10 with 25 pt fixed 120 | CAUSAL EXACT 559 trades $45,846, weekly DD $21,322, 43 stops; to 2025-06 $37,912, from 2025-07 $7,933, from 2025-10 $4,392
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1454_A : factory2 ev_fc14_305 fade 6 pt fixed 150 | CAUSAL EXACT 251 trades $20,313, weekly DD $8,429, 2 stops; to 2025-06 $9,442, from 2025-07 $10,870, from 2025-10 $9,768
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1455_A : factory2 ev_fc14_583 fade 6 pt fixed 150 | CAUSAL EXACT 217 trades $21,353, weekly DD $7,165, 0 stops; to 2025-06 $18,522, from 2025-07 $2,831, from 2025-10 $426
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1457_A : factory2 ev_fc14_245 fade 20 pt fixed 90 | CAUSAL EXACT 212 trades $26,495, weekly DD $13,356, 20 stops; to 2025-06 $24,826, from 2025-07 $1,669, from 2025-10 $254
| TL3_DX_AS_IRX_Y1459_A round 3 | REJECTED-CAUSAL: $13,805, weekly DD $17,963; to 2025-06 $7,052, from 2025-07 $6,753, from 2025-10 $-1,923 |
| TL3_DX_NP_IRX_Y1460_A round 3 | REJECTED-CAUSAL: $5,349, weekly DD $11,119; to 2025-06 $12,112, from 2025-07 $-6,763, from 2025-10 $-6,774 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1428_A : factory2 ev_fc14_384 with 6 pt fixed 120 | CAUSAL EXACT 617 trades $41,184, weekly DD $8,258, 10 stops; to 2025-06 $23,779, from 2025-07 $17,405, from 2025-10 $11,357
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1433_A : factory2 ev_fc14_461 with 25 pt fixed 90 | CAUSAL EXACT 1082 trades $75,136, weekly DD $28,591, 144 stops; to 2025-06 $48,566, from 2025-07 $26,570, from 2025-10 $20,524
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1434_A : factory2 ev_fc14_243 fade 6 pt fixed 150 | CAUSAL EXACT 414 trades $29,748, weekly DD $11,189, 5 stops; to 2025-06 $1,599, from 2025-07 $28,149, from 2025-10 $17,678
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1438_A : factory2 ev_fc14_399 with 12 pt fixed 90 | CAUSAL EXACT 330 trades $41,031, weekly DD $12,737, 24 stops; to 2025-06 $26,244, from 2025-07 $14,787, from 2025-10 $11,005
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1439_A : factory2 ev_fc14_132 fade 20 pt fixed 120 | CAUSAL EXACT 708 trades $22,439, weekly DD $27,635, 35 stops; to 2025-06 $7,125, from 2025-07 $15,314, from 2025-10 $11,377
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1446_A : factory2 ev_fc14_253 with 20 pt fixed 90 | CAUSAL EXACT 189 trades $19,819, weekly DD $12,692, 22 stops; to 2025-06 $14,344, from 2025-07 $5,475, from 2025-10 $4,739
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1456_A : factory2 ev_fc14_350 fade 4 pt fixed 150 | CAUSAL EXACT 288 trades $20,415, weekly DD $5,835, 1 stops; to 2025-06 $6,943, from 2025-07 $13,473, from 2025-10 $10,915
| TL3_DX_NY_IRX_Y1458_A round 3 | REJECTED-CAUSAL: $15,227, weekly DD $8,344; to 2025-06 $14,145, from 2025-07 $1,082, from 2025-10 $-2,219 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y9001_A : factory2 ev_lim with 14 pt zone ~7 (limit) | CAUSAL EXACT 229 trades $14,505, weekly DD $5,118, 157 stops; to 2025-06 $8,228, from 2025-07 $6,277, from 2025-10 $7,619
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y9002_A : factory2 ev_lim with 14 pt zone ~7 (limit) | CAUSAL EXACT 229 trades $15,960, weekly DD $4,562, 154 stops; to 2025-06 $9,618, from 2025-07 $6,342, from 2025-10 $7,384
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1103_A : factory2 ev_fc11_176 fade 20 pt fixed 90 | CAUSAL EXACT 3032 trades $230,419, weekly DD $24,371, 378 stops; to 2025-06 $123,191, from 2025-07 $107,228, from 2025-10 $90,046
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1104_A : factory2 ev_fc11_289 with 20 pt fixed 120 | CAUSAL EXACT 2322 trades $103,650, weekly DD $27,116, 101 stops; to 2025-06 $39,238, from 2025-07 $64,412, from 2025-10 $62,844
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1107_A : factory2 ev_fc11_585 with 25 pt fixed 150 | CAUSAL EXACT 589 trades $96,575, weekly DD $23,894, 26 stops; to 2025-06 $44,001, from 2025-07 $52,574, from 2025-10 $51,992
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1109_A : factory2 ev_fc11_349 with 25 pt fixed 90 | CAUSAL EXACT 1040 trades $96,086, weekly DD $17,339, 101 stops; to 2025-06 $40,009, from 2025-07 $56,077, from 2025-10 $52,888
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1110_A : factory2 ev_fc11_40 with 10 pt fixed 120 | CAUSAL EXACT 2076 trades $74,966, weekly DD $23,091, 58 stops; to 2025-06 $29,939, from 2025-07 $45,027, from 2025-10 $30,308
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1111_A : factory2 ev_fc11_437 with 25 pt fixed 150 | CAUSAL EXACT 799 trades $90,854, weekly DD $19,886, 28 stops; to 2025-06 $75,016, from 2025-07 $15,839, from 2025-10 $1,554
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1112_A : factory2 ev_fc11_85 with 15 pt fixed 150 | CAUSAL EXACT 1586 trades $152,997, weekly DD $25,274, 52 stops; to 2025-06 $92,474, from 2025-07 $60,523, from 2025-10 $44,026
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1113_A : factory2 ev_fc11_474 with 15 pt fixed 150 | CAUSAL EXACT 1864 trades $102,816, weekly DD $32,754, 65 stops; to 2025-06 $48,296, from 2025-07 $54,520, from 2025-10 $45,246
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1115_A : factory2 ev_fc11_479 with 15 pt fixed 150 | CAUSAL EXACT 673 trades $87,467, weekly DD $17,051, 16 stops; to 2025-06 $48,698, from 2025-07 $38,768, from 2025-10 $28,856
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1118_A : factory2 ev_fc11_361 fade 25 pt fixed 150 | CAUSAL EXACT 295 trades $57,014, weekly DD $14,266, 5 stops; to 2025-06 $44,165, from 2025-07 $12,849, from 2025-10 $12,854
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1119_A : factory2 ev_fc11_69 with 10 pt fixed 150 | CAUSAL EXACT 432 trades $51,120, weekly DD $13,041, 6 stops; to 2025-06 $25,044, from 2025-07 $26,077, from 2025-10 $15,850
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1120_A : factory2 ev_fc11_232 fade 25 pt fixed 150 | CAUSAL EXACT 285 trades $70,072, weekly DD $18,867, 12 stops; to 2025-06 $49,698, from 2025-07 $20,375, from 2025-10 $13,164
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1121_A : factory2 ev_fc11_19 with 25 pt fixed 90 | CAUSAL EXACT 1395 trades $105,478, weekly DD $28,896, 193 stops; to 2025-06 $75,485, from 2025-07 $29,993, from 2025-10 $27,746
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1126_A : factory2 ev_fc11_406 with 20 pt fixed 120 | CAUSAL EXACT 220 trades $62,581, weekly DD $10,607, 7 stops; to 2025-06 $43,602, from 2025-07 $18,978, from 2025-10 $16,565
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1127_A : factory2 ev_fc11_112 fade 20 pt fixed 150 | CAUSAL EXACT 211 trades $51,177, weekly DD $11,030, 4 stops; to 2025-06 $22,965, from 2025-07 $28,212, from 2025-10 $24,604
| TL3_DX_NP_IRX_Y1128_A round 3 | REJECTED-CAUSAL: $51,076, weekly DD $16,856; to 2025-06 $50,463, from 2025-07 $614, from 2025-10 $-5,376 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1131_A : factory2 ev_fc11_562 with 25 pt fixed 150 | CAUSAL EXACT 271 trades $45,180, weekly DD $25,179, 11 stops; to 2025-06 $11,456, from 2025-07 $33,725, from 2025-10 $27,575
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1133_A : factory2 ev_fc11_507 with 25 pt fixed 90 | CAUSAL EXACT 581 trades $61,999, weekly DD $21,950, 53 stops; to 2025-06 $44,969, from 2025-07 $17,029, from 2025-10 $16,562
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1134_A : factory2 ev_fc11_116 with 20 pt fixed 90 | CAUSAL EXACT 454 trades $56,544, weekly DD $23,363, 38 stops; to 2025-06 $23,841, from 2025-07 $32,703, from 2025-10 $29,954
| TL3_DX_NP_IRX_Y1138_A round 3 | REJECTED-CAUSAL: $50,476, weekly DD $23,222; to 2025-06 $47,908, from 2025-07 $2,567, from 2025-10 $-3,219 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1139_A : factory2 ev_fc11_481 fade 12 pt fixed 150 | CAUSAL EXACT 986 trades $55,118, weekly DD $20,123, 30 stops; to 2025-06 $45,257, from 2025-07 $9,861, from 2025-10 $6,346
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1140_A : factory2 ev_fc11_491 fade 25 pt fixed 150 | CAUSAL EXACT 355 trades $51,837, weekly DD $14,698, 15 stops; to 2025-06 $22,799, from 2025-07 $29,038, from 2025-10 $23,747
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1141_A : factory2 ev_fc11_572 with 10 pt fixed 90 | CAUSAL EXACT 1187 trades $15,284, weekly DD $38,361, 66 stops; to 2025-06 $2,868, from 2025-07 $12,416, from 2025-10 $9,778
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1142_A : factory2 ev_fc11_459 with 15 pt fixed 150 | CAUSAL EXACT 349 trades $17,286, weekly DD $23,111, 12 stops; to 2025-06 $9,043, from 2025-07 $8,244, from 2025-10 $2,604
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1148_A : factory2 ev_fc11_284 with 25 pt fixed 150 | CAUSAL EXACT 296 trades $34,326, weekly DD $17,301, 14 stops; to 2025-06 $22,719, from 2025-07 $11,607, from 2025-10 $9,106
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1151_A : factory2 ev_fc11_375 with 15 pt fixed 150 | CAUSAL EXACT 241 trades $28,536, weekly DD $11,861, 5 stops; to 2025-06 $9,235, from 2025-07 $19,301, from 2025-10 $17,742
| TL3_DX_AS_IRX_Y1156_A round 3 | REJECTED-CAUSAL: $-20,425, weekly DD $34,932; to 2025-06 $8,811, from 2025-07 $-29,236, from 2025-10 $-30,476 |
| TL3_DX_AS_IRX_Y1159_A round 3 | REJECTED-CAUSAL: $7,006, weekly DD $19,197; to 2025-06 $15,345, from 2025-07 $-8,339, from 2025-10 $-10,116 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1101_A : factory2 ev_fc11_117 with 25 pt fixed 150 | CAUSAL EXACT 829 trades $147,249, weekly DD $15,020, 43 stops; to 2025-06 $108,563, from 2025-07 $38,686, from 2025-10 $28,946
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1102_A : factory2 ev_fc11_216 with 20 pt fixed 120 | CAUSAL EXACT 1587 trades $126,935, weekly DD $28,414, 110 stops; to 2025-06 $84,658, from 2025-07 $42,277, from 2025-10 $19,980
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1105_A : factory2 ev_fc11_118 fade 15 pt fixed 90 | CAUSAL EXACT 1177 trades $121,057, weekly DD $27,403, 95 stops; to 2025-06 $61,948, from 2025-07 $59,110, from 2025-10 $40,882
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1106_A : factory2 ev_fc11_59 fade 15 pt fixed 120 | CAUSAL EXACT 881 trades $106,301, weekly DD $24,062, 51 stops; to 2025-06 $54,772, from 2025-07 $51,529, from 2025-10 $34,574
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1108_A : factory2 ev_fc11_489 with 12 pt fixed 150 | CAUSAL EXACT 1547 trades $153,869, weekly DD $28,380, 45 stops; to 2025-06 $89,411, from 2025-07 $64,458, from 2025-10 $52,294
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1114_A : factory2 ev_fc11_232 fade 25 pt fixed 150 | CAUSAL EXACT 408 trades $81,927, weekly DD $14,142, 27 stops; to 2025-06 $46,358, from 2025-07 $35,569, from 2025-10 $25,977
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1116_A : factory2 ev_fc11_519 with 20 pt fixed 120 | CAUSAL EXACT 865 trades $56,229, weekly DD $20,875, 56 stops; to 2025-06 $23,470, from 2025-07 $32,759, from 2025-10 $19,441
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1117_A : factory2 ev_fc11_567 fade 15 pt fixed 90 | CAUSAL EXACT 732 trades $71,232, weekly DD $12,588, 54 stops; to 2025-06 $52,309, from 2025-07 $18,924, from 2025-10 $14,768
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1122_A : factory2 ev_fc11_480 fade 20 pt fixed 150 | CAUSAL EXACT 386 trades $70,179, weekly DD $10,698, 23 stops; to 2025-06 $24,398, from 2025-07 $45,781, from 2025-10 $41,964
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1123_A : factory2 ev_fc11_479 with 15 pt fixed 150 | CAUSAL EXACT 1074 trades $99,185, weekly DD $18,187, 46 stops; to 2025-06 $57,243, from 2025-07 $41,943, from 2025-10 $24,996
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1124_A : factory2 ev_fc11_534 with 15 pt fixed 150 | CAUSAL EXACT 651 trades $58,954, weekly DD $21,319, 25 stops; to 2025-06 $54,674, from 2025-07 $4,279, from 2025-10 $26
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1125_A : factory2 ev_fc11_383 fade 6 pt fixed 150 | CAUSAL EXACT 2025 trades $86,456, weekly DD $22,263, 35 stops; to 2025-06 $26,660, from 2025-07 $59,796, from 2025-10 $49,304
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1129_A : factory2 ev_fc11_303 fade 25 pt fixed 120 | CAUSAL EXACT 540 trades $104,666, weekly DD $24,060, 20 stops; to 2025-06 $68,479, from 2025-07 $36,186, from 2025-10 $32,782
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1130_A : factory2 ev_fc11_477 with 25 pt fixed 90 | CAUSAL EXACT 565 trades $41,752, weekly DD $22,362, 53 stops; to 2025-06 $24,227, from 2025-07 $17,524, from 2025-10 $1,805
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1132_A : factory2 ev_fc11_158 fade 25 pt fixed 90 | CAUSAL EXACT 215 trades $49,158, weekly DD $10,306, 14 stops; to 2025-06 $41,344, from 2025-07 $7,813, from 2025-10 $5,539
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1135_A : factory2 ev_fc11_580 fade 15 pt fixed 150 | CAUSAL EXACT 424 trades $61,309, weekly DD $18,243, 9 stops; to 2025-06 $41,490, from 2025-07 $19,819, from 2025-10 $19,047
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1136_A : factory2 ev_fc11_412 with 25 pt fixed 90 | CAUSAL EXACT 446 trades $57,502, weekly DD $16,534, 54 stops; to 2025-06 $29,499, from 2025-07 $28,003, from 2025-10 $13,410
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1137_A : factory2 ev_fc11_403 fade 20 pt fixed 90 | CAUSAL EXACT 386 trades $54,114, weekly DD $19,191, 35 stops; to 2025-06 $39,112, from 2025-07 $15,002, from 2025-10 $4,026
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1143_A : factory2 ev_fc11_591 fade 15 pt fixed 90 | CAUSAL EXACT 797 trades $71,629, weekly DD $17,996, 62 stops; to 2025-06 $46,277, from 2025-07 $25,352, from 2025-10 $13,317
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1144_A : factory2 ev_fc11_218 fade 20 pt fixed 90 | CAUSAL EXACT 1621 trades $97,409, weekly DD $24,754, 160 stops; to 2025-06 $68,812, from 2025-07 $28,598, from 2025-10 $25,846
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1145_A : factory2 ev_fc11_205 fade 6 pt fixed 150 | CAUSAL EXACT 365 trades $41,644, weekly DD $5,492, 2 stops; to 2025-06 $30,921, from 2025-07 $10,723, from 2025-10 $10,343
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1146_A : factory2 ev_fc11_477 fade 12 pt fixed 120 | CAUSAL EXACT 436 trades $44,101, weekly DD $8,177, 7 stops; to 2025-06 $30,097, from 2025-07 $14,004, from 2025-10 $4,654
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1147_A : factory2 ev_fc11_32 with 10 pt fixed 150 | CAUSAL EXACT 506 trades $40,216, weekly DD $10,656, 5 stops; to 2025-06 $31,097, from 2025-07 $9,118, from 2025-10 $8,507
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1149_A : factory2 ev_fc11_475 fade 12 pt fixed 150 | CAUSAL EXACT 471 trades $41,868, weekly DD $17,153, 10 stops; to 2025-06 $29,130, from 2025-07 $12,738, from 2025-10 $7,445
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1150_A : factory2 ev_fc11_102 fade 10 pt fixed 150 | CAUSAL EXACT 305 trades $32,090, weekly DD $12,798, 8 stops; to 2025-06 $28,600, from 2025-07 $3,490, from 2025-10 $5,185
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1152_A : factory2 ev_fc11_228 with 20 pt fixed 150 | CAUSAL EXACT 739 trades $48,986, weekly DD $18,820, 32 stops; to 2025-06 $13,741, from 2025-07 $35,245, from 2025-10 $18,420
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1153_A : factory2 ev_fc11_588 with 8 pt fixed 150 | CAUSAL EXACT 351 trades $35,372, weekly DD $7,755, 3 stops; to 2025-06 $21,599, from 2025-07 $13,772, from 2025-10 $9,132
| TL3_DX_NY_IRX_Y1154_A round 3 | REJECTED-CAUSAL: $19,949, weekly DD $29,677; to 2025-06 $21,998, from 2025-07 $-2,049, from 2025-10 $-3,217 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1155_A : factory2 ev_fc11_28 with 20 pt fixed 90 | CAUSAL EXACT 293 trades $41,174, weekly DD $16,598, 33 stops; to 2025-06 $32,766, from 2025-07 $8,408, from 2025-10 $6,365
| TL3_DX_NP_IRX_Y1157_A round 3 | REJECTED-CAUSAL: $46,774, weekly DD $26,152; to 2025-06 $41,093, from 2025-07 $5,681, from 2025-10 $-3,559 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1158_A : factory2 ev_fc11_329 fade 8 pt fixed 120 | CAUSAL EXACT 272 trades $24,353, weekly DD $8,537, 4 stops; to 2025-06 $11,001, from 2025-07 $13,352, from 2025-10 $11,059
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1160_A : factory2 ev_fc11_428 with 8 pt fixed 150 | CAUSAL EXACT 2139 trades $46,932, weekly DD $28,927, 51 stops; to 2025-06 $31,758, from 2025-07 $15,174, from 2025-10 $8,377
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y401_A : factory2 ev_fc04_397 with 15 pt fixed 90 | CAUSAL EXACT 828 trades $74,481, weekly DD $11,924, 41 stops; to 2025-06 $21,495, from 2025-07 $52,986, from 2025-10 $46,184
| TL3_DX_AS_IRX_Y402_A round 3 | REJECTED-CAUSAL: $36,696, weekly DD $23,863; to 2025-06 $-47, from 2025-07 $36,743, from 2025-10 $23,504 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y403_A : factory2 ev_fc04_298 fade 25 pt fixed 150 | CAUSAL EXACT 431 trades $71,568, weekly DD $14,349, 21 stops; to 2025-06 $50,538, from 2025-07 $21,030, from 2025-10 $14,285
| TL3_DX_NY_IRX_Y404_A round 3 | REJECTED-CAUSAL: $60,446, weekly DD $26,101; to 2025-06 $61,216, from 2025-07 $-769, from 2025-10 $-6,993 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y405_A : factory2 ev_fc04_137 with 20 pt fixed 90 | CAUSAL EXACT 323 trades $29,433, weekly DD $16,105, 27 stops; to 2025-06 $19,884, from 2025-07 $9,549, from 2025-10 $5,099
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y406_A : factory2 ev_fc04_130 with 8 pt fixed 150 | CAUSAL EXACT 302 trades $41,962, weekly DD $10,034, 6 stops; to 2025-06 $30,138, from 2025-07 $11,824, from 2025-10 $9,056
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y407_A : factory2 ev_fc04_83 with 6 pt fixed 90 | CAUSAL EXACT 725 trades $52,844, weekly DD $4,948, 15 stops; to 2025-06 $17,193, from 2025-07 $35,651, from 2025-10 $31,798
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y408_A : factory2 ev_fc04_347 with 20 pt fixed 150 | CAUSAL EXACT 1032 trades $32,029, weekly DD $42,852, 27 stops; to 2025-06 $27,317, from 2025-07 $4,713, from 2025-10 $6,263
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y409_A : factory2 ev_fc04_436 with 10 pt fixed 90 | CAUSAL EXACT 621 trades $38,754, weekly DD $11,483, 42 stops; to 2025-06 $29,529, from 2025-07 $9,225, from 2025-10 $6,478
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y410_A : factory2 ev_fc04_598 fade 4 pt fixed 150 | CAUSAL EXACT 943 trades $19,880, weekly DD $17,600, 10 stops; to 2025-06 $18,386, from 2025-07 $1,493, from 2025-10 $2,489
| TL3_DX_NP_IRX_Y411_A round 3 | REJECTED-CAUSAL: $31,817, weekly DD $12,296; to 2025-06 $29,004, from 2025-07 $2,813, from 2025-10 $-421 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y412_A : factory2 ev_fc04_117 with 25 pt fixed 90 | CAUSAL EXACT 151 trades $46,274, weekly DD $5,124, 18 stops; to 2025-06 $28,844, from 2025-07 $17,429, from 2025-10 $15,041
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y413_A : factory2 ev_fc04_202 with 12 pt fixed 120 | CAUSAL EXACT 253 trades $25,163, weekly DD $11,654, 7 stops; to 2025-06 $8,958, from 2025-07 $16,205, from 2025-10 $15,751
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y414_A : factory2 ev_fc04_362 with 20 pt fixed 120 | CAUSAL EXACT 299 trades $36,354, weekly DD $21,377, 16 stops; to 2025-06 $11,703, from 2025-07 $24,652, from 2025-10 $21,127
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y415_A : factory2 ev_fc04_351 fade 15 pt fixed 90 | CAUSAL EXACT 745 trades $38,297, weekly DD $20,209, 68 stops; to 2025-06 $17,480, from 2025-07 $20,817, from 2025-10 $10,668
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y416_A : factory2 ev_fc04_3 with 4 pt fixed 120 | CAUSAL EXACT 401 trades $29,024, weekly DD $10,057, 2 stops; to 2025-06 $11,671, from 2025-07 $17,352, from 2025-10 $12,150
| TL3_DX_AS_IRX_Y417_A round 3 | REJECTED-CAUSAL: $19,663, weekly DD $24,588; to 2025-06 $23,947, from 2025-07 $-4,284, from 2025-10 $-5,294 |
| TL3_DX_NY_IRX_Y418_A round 3 | REJECTED-CAUSAL: $28,051, weekly DD $28,769; to 2025-06 $34,409, from 2025-07 $-6,358, from 2025-10 $-8,539 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y419_A : factory2 ev_fc04_598 fade 6 pt fixed 90 | CAUSAL EXACT 711 trades $17,282, weekly DD $15,554, 32 stops; to 2025-06 $8,011, from 2025-07 $9,271, from 2025-10 $6,316
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y420_A : factory2 ev_fc04_331 fade 15 pt fixed 120 | CAUSAL EXACT 211 trades $27,182, weekly DD $9,164, 3 stops; to 2025-06 $8,617, from 2025-07 $18,565, from 2025-10 $18,035
| TL3_DX_AS_IRX_Y421_A round 3 | REJECTED-CAUSAL: $9,199, weekly DD $18,490; to 2025-06 $17,456, from 2025-07 $-8,257, from 2025-10 $-6,681 |
| TL3_DX_AS_IRX_Y425_A round 3 | REJECTED-CAUSAL: $7,162, weekly DD $28,245; to 2025-06 $11,315, from 2025-07 $-4,153, from 2025-10 $-7,300 |
| TL3_DX_AS_IRX_Y426_A round 3 | REJECTED-CAUSAL: $-9,816, weekly DD $18,618; to 2025-06 $-5,891, from 2025-07 $-3,925, from 2025-10 $-4,111 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y427_A : factory2 ev_fc04_584 with 10 pt fixed 120 | CAUSAL EXACT 166 trades $10,238, weekly DD $8,338, 3 stops; to 2025-06 $7,319, from 2025-07 $2,919, from 2025-10 $890
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y422_A : factory2 ev_fc04_266 with 4 pt fixed 150 | CAUSAL EXACT 198 trades $18,898, weekly DD $5,502, 1 stops; to 2025-06 $15,007, from 2025-07 $3,890, from 2025-10 $1,841
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y423_A : factory2 ev_fc04_216 fade 8 pt fixed 150 | CAUSAL EXACT 174 trades $19,084, weekly DD $8,916, 2 stops; to 2025-06 $5,599, from 2025-07 $13,485, from 2025-10 $12,313
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y424_A : factory2 ev_fc04_568 fade 4 pt fixed 150 | CAUSAL EXACT 237 trades $5,846, weekly DD $6,508, 1 stops; to 2025-06 $544, from 2025-07 $5,301, from 2025-10 $1,813
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y601_A : factory2 ev_fc06_9 with 20 pt fixed 150 | CAUSAL EXACT 1884 trades $118,429, weekly DD $26,897, 77 stops; to 2025-06 $65,154, from 2025-07 $53,274, from 2025-10 $45,589
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y602_A : factory2 ev_fc06_251 with 25 pt fixed 90 | CAUSAL EXACT 291 trades $63,478, weekly DD $11,069, 37 stops; to 2025-06 $40,514, from 2025-07 $22,964, from 2025-10 $20,757
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y603_A : factory2 ev_fc06_122 with 15 pt fixed 150 | CAUSAL EXACT 1082 trades $58,591, weekly DD $22,014, 40 stops; to 2025-06 $37,940, from 2025-07 $20,652, from 2025-10 $8,556
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y604_A : factory2 ev_fc06_331 fade 10 pt fixed 90 | CAUSAL EXACT 1793 trades $71,434, weekly DD $14,916, 83 stops; to 2025-06 $30,220, from 2025-07 $41,213, from 2025-10 $33,511
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y605_A : factory2 ev_fc06_303 with 20 pt fixed 150 | CAUSAL EXACT 368 trades $45,772, weekly DD $15,929, 15 stops; to 2025-06 $11,892, from 2025-07 $33,880, from 2025-10 $32,056
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y606_A : factory2 ev_fc06_544 with 20 pt fixed 150 | CAUSAL EXACT 543 trades $83,149, weekly DD $21,988, 18 stops; to 2025-06 $52,571, from 2025-07 $30,577, from 2025-10 $26,930
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y607_A : factory2 ev_fc06_329 fade 12 pt fixed 120 | CAUSAL EXACT 305 trades $38,395, weekly DD $13,008, 9 stops; to 2025-06 $36,109, from 2025-07 $2,286, from 2025-10 $609
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y608_A : factory2 ev_fc06_432 fade 25 pt fixed 150 | CAUSAL EXACT 259 trades $45,839, weekly DD $10,826, 13 stops; to 2025-06 $26,782, from 2025-07 $19,057, from 2025-10 $17,674
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y609_A : factory2 ev_fc06_590 with 10 pt fixed 90 | CAUSAL EXACT 1476 trades $59,872, weekly DD $21,774, 109 stops; to 2025-06 $33,687, from 2025-07 $26,185, from 2025-10 $23,757
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y610_A : factory2 ev_fc06_544 fade 12 pt fixed 150 | CAUSAL EXACT 471 trades $46,643, weekly DD $9,769, 5 stops; to 2025-06 $34,732, from 2025-07 $11,911, from 2025-10 $8,822
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y611_A : factory2 ev_fc06_8 with 25 pt fixed 90 | CAUSAL EXACT 694 trades $48,052, weekly DD $23,590, 88 stops; to 2025-06 $32,641, from 2025-07 $15,411, from 2025-10 $5,393
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y612_A : factory2 ev_fc06_166 with 12 pt fixed 150 | CAUSAL EXACT 232 trades $29,362, weekly DD $14,304, 4 stops; to 2025-06 $13,590, from 2025-07 $15,772, from 2025-10 $15,270
| TL3_DX_AS_IRX_Y613_A round 3 | REJECTED-CAUSAL: $17,326, weekly DD $16,768; to 2025-06 $8,461, from 2025-07 $8,865, from 2025-10 $-1,074 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y614_A : factory2 ev_fc06_109 fade 10 pt fixed 90 | CAUSAL EXACT 186 trades $30,011, weekly DD $6,317, 5 stops; to 2025-06 $15,919, from 2025-07 $14,092, from 2025-10 $14,305
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y615_A : factory2 ev_fc06_166 fade 15 pt fixed 150 | CAUSAL EXACT 171 trades $31,626, weekly DD $7,639, 4 stops; to 2025-06 $23,647, from 2025-07 $7,980, from 2025-10 $6,091
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y616_A : factory2 ev_fc06_245 fade 10 pt fixed 150 | CAUSAL EXACT 1182 trades $12,805, weekly DD $36,615, 24 stops; to 2025-06 $3,472, from 2025-07 $9,334, from 2025-10 $7,366
| TL3_DX_AS_IRX_Y617_A round 3 | REJECTED-CAUSAL: $10,376, weekly DD $38,498; to 2025-06 $18,654, from 2025-07 $-8,278, from 2025-10 $-10,565 |
| TL3_DX_NY_IRX_Y618_A round 3 | REJECTED-CAUSAL: $3,403, weekly DD $12,363; to 2025-06 $3,796, from 2025-07 $-393, from 2025-10 $-2,976 |
| TL3_DX_NP_IRX_Y619_A round 3 | REJECTED-CAUSAL: $4,976, weekly DD $35,514; to 2025-06 $16,891, from 2025-07 $-11,915, from 2025-10 $-12,451 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y620_A : factory2 ev_fc06_235 with 6 pt fixed 90 | CAUSAL EXACT 906 trades $41,337, weekly DD $7,895, 21 stops; to 2025-06 $12,774, from 2025-07 $28,563, from 2025-10 $27,145
| TL3_DX_NY_IRX_Y901_A round 3 | REJECTED-CAUSAL: $146,335, weekly DD $30,121; to 2025-06 $157,814, from 2025-07 $-11,479, from 2025-10 $-22,794 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y902_A : factory2 ev_fc09_561 with 25 pt fixed 90 | CAUSAL EXACT 1006 trades $108,436, weekly DD $19,086, 81 stops; to 2025-06 $56,145, from 2025-07 $52,291, from 2025-10 $56,256
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y903_A : factory2 ev_fc09_545 fade 10 pt fixed 150 | CAUSAL EXACT 3337 trades $184,190, weekly DD $34,225, 72 stops; to 2025-06 $124,912, from 2025-07 $59,278, from 2025-10 $31,866
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y904_A : factory2 ev_fc09_416 with 25 pt fixed 150 | CAUSAL EXACT 587 trades $100,350, weekly DD $19,178, 19 stops; to 2025-06 $53,934, from 2025-07 $46,416, from 2025-10 $44,404
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y905_A : factory2 ev_fc09_488 with 25 pt fixed 150 | CAUSAL EXACT 1403 trades $112,844, weekly DD $21,613, 73 stops; to 2025-06 $76,062, from 2025-07 $36,782, from 2025-10 $32,255
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y906_A : factory2 ev_fc09_306 with 15 pt fixed 120 | CAUSAL EXACT 2401 trades $121,594, weekly DD $23,810, 128 stops; to 2025-06 $67,731, from 2025-07 $53,862, from 2025-10 $46,422
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y907_A : factory2 ev_fc09_525 with 20 pt fixed 150 | CAUSAL EXACT 586 trades $78,882, weekly DD $26,362, 28 stops; to 2025-06 $36,777, from 2025-07 $42,105, from 2025-10 $38,413
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y908_A : factory2 ev_fc09_503 with 20 pt fixed 150 | CAUSAL EXACT 1521 trades $59,640, weekly DD $44,832, 81 stops; to 2025-06 $31,506, from 2025-07 $28,135, from 2025-10 $23,015
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y909_A : factory2 ev_fc09_420 with 20 pt fixed 120 | CAUSAL EXACT 276 trades $51,209, weekly DD $14,517, 20 stops; to 2025-06 $45,002, from 2025-07 $6,207, from 2025-10 $3,994
| TL3_DX_NP_IRX_Y910_A round 3 | REJECTED-CAUSAL: $57,215, weekly DD $25,269; to 2025-06 $48,447, from 2025-07 $8,767, from 2025-10 $-847 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y911_A : factory2 ev_fc09_538 with 25 pt fixed 150 | CAUSAL EXACT 608 trades $65,440, weekly DD $25,139, 16 stops; to 2025-06 $22,025, from 2025-07 $43,415, from 2025-10 $37,008
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y912_A : factory2 ev_fc09_328 fade 25 pt fixed 120 | CAUSAL EXACT 272 trades $52,543, weekly DD $12,014, 8 stops; to 2025-06 $37,529, from 2025-07 $15,014, from 2025-10 $8,262
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y913_A : factory2 ev_fc09_496 with 15 pt fixed 150 | CAUSAL EXACT 1239 trades $100,641, weekly DD $21,418, 48 stops; to 2025-06 $59,230, from 2025-07 $41,411, from 2025-10 $38,085
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y914_A : factory2 ev_fc09_524 with 25 pt fixed 150 | CAUSAL EXACT 482 trades $66,697, weekly DD $22,156, 29 stops; to 2025-06 $61,118, from 2025-07 $5,580, from 2025-10 $2,447
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y915_A : factory2 ev_fc09_164 with 8 pt fixed 90 | CAUSAL EXACT 1581 trades $70,774, weekly DD $30,544, 78 stops; to 2025-06 $54,345, from 2025-07 $16,429, from 2025-10 $11,795
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y916_A : factory2 ev_fc09_313 fade 10 pt fixed 150 | CAUSAL EXACT 1279 trades $57,612, weekly DD $16,539, 11 stops; to 2025-06 $35,344, from 2025-07 $22,267, from 2025-10 $8,480
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y917_A : factory2 ev_fc09_538 with 8 pt fixed 120 | CAUSAL EXACT 868 trades $36,707, weekly DD $17,540, 26 stops; to 2025-06 $28,355, from 2025-07 $8,352, from 2025-10 $6,967
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y918_A : factory2 ev_fc09_424 with 25 pt fixed 150 | CAUSAL EXACT 335 trades $46,224, weekly DD $21,356, 15 stops; to 2025-06 $34,809, from 2025-07 $11,415, from 2025-10 $5,863
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y919_A : factory2 ev_fc09_422 with 20 pt fixed 120 | CAUSAL EXACT 633 trades $48,036, weekly DD $22,960, 32 stops; to 2025-06 $25,700, from 2025-07 $22,336, from 2025-10 $24,065
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y920_A : factory2 ev_fc09_485 with 15 pt fixed 90 | CAUSAL EXACT 679 trades $53,098, weekly DD $11,636, 44 stops; to 2025-06 $20,049, from 2025-07 $33,049, from 2025-10 $29,820
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y921_A : factory2 ev_fc09_426 fade 25 pt fixed 120 | CAUSAL EXACT 322 trades $41,035, weekly DD $21,102, 19 stops; to 2025-06 $22,230, from 2025-07 $18,805, from 2025-10 $8,477
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y922_A : factory2 ev_fc09_159 with 6 pt fixed 120 | CAUSAL EXACT 1585 trades $34,999, weekly DD $32,316, 34 stops; to 2025-06 $25,919, from 2025-07 $9,081, from 2025-10 $154
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y923_A : factory2 ev_fc09_263 fade 20 pt fixed 150 | CAUSAL EXACT 260 trades $36,621, weekly DD $8,450, 6 stops; to 2025-06 $15,863, from 2025-07 $20,758, from 2025-10 $17,778
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y924_A : factory2 ev_fc09_164 fade 20 pt fixed 150 | CAUSAL EXACT 356 trades $30,220, weekly DD $11,835, 16 stops; to 2025-06 $26,548, from 2025-07 $3,672, from 2025-10 $2,107
| TL3_DX_NY_IRX_Y925_A round 3 | REJECTED-CAUSAL: $45,814, weekly DD $10,518; to 2025-06 $36,344, from 2025-07 $9,469, from 2025-10 $-312 |
| TL3_DX_AS_IRX_Y926_A round 3 | REJECTED-CAUSAL: $-8,379, weekly DD $33,336; to 2025-06 $3,688, from 2025-07 $-12,067, from 2025-10 $-18,306 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y927_A : factory2 ev_fc09_522 with 20 pt fixed 90 | CAUSAL EXACT 1193 trades $48,095, weekly DD $25,903, 115 stops; to 2025-06 $30,127, from 2025-07 $17,968, from 2025-10 $15,227
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y928_A : factory2 ev_fc09_547 fade 8 pt fixed 150 | CAUSAL EXACT 189 trades $37,584, weekly DD $8,582, 1 stops; to 2025-06 $23,921, from 2025-07 $13,663, from 2025-10 $10,491
| TL3_DX_NY_IRX_Y929_A round 3 | REJECTED-CAUSAL: $19,036, weekly DD $13,884; to 2025-06 $19,379, from 2025-07 $-343, from 2025-10 $-6,415 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y930_A : factory2 ev_fc09_510 fade 20 pt fixed 90 | CAUSAL EXACT 280 trades $27,259, weekly DD $13,810, 38 stops; to 2025-06 $16,735, from 2025-07 $10,524, from 2025-10 $8,321
| TL3_DX_AS_IRX_Y931_A round 3 | REJECTED-CAUSAL: $13,054, weekly DD $17,604; to 2025-06 $-483, from 2025-07 $13,538, from 2025-10 $8,378 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y932_A : factory2 ev_fc09_543 with 4 pt fixed 90 | CAUSAL EXACT 487 trades $19,976, weekly DD $6,232, 12 stops; to 2025-06 $10,307, from 2025-07 $9,669, from 2025-10 $7,706
| TL3_DX_NY_IRX_Y933_A round 3 | REJECTED-CAUSAL: $26,892, weekly DD $19,071; to 2025-06 $25,166, from 2025-07 $1,726, from 2025-10 $-565 |
| TL3_DX_AS_IRX_Y934_A round 3 | REJECTED-CAUSAL: $6,248, weekly DD $23,972; to 2025-06 $8,924, from 2025-07 $-2,676, from 2025-10 $-2,833 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y935_A : factory2 ev_fc09_424 with 8 pt fixed 90 | CAUSAL EXACT 287 trades $24,458, weekly DD $6,573, 10 stops; to 2025-06 $15,382, from 2025-07 $9,075, from 2025-10 $5,092
| TL3_DX_AS_IRX_Y936_A round 3 | REJECTED-CAUSAL: $9,048, weekly DD $13,116; to 2025-06 $14,666, from 2025-07 $-5,618, from 2025-10 $-6,888 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y937_A : factory2 ev_fc09_416 with 10 pt fixed 150 | CAUSAL EXACT 687 trades $37,899, weekly DD $18,784, 21 stops; to 2025-06 $20,975, from 2025-07 $16,924, from 2025-10 $11,547
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y938_A : factory2 ev_fc09_373 fade 10 pt fixed 90 | CAUSAL EXACT 184 trades $18,291, weekly DD $6,737, 6 stops; to 2025-06 $7,965, from 2025-07 $10,325, from 2025-10 $9,241
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y939_A : factory2 ev_fc09_16 fade 6 pt fixed 150 | CAUSAL EXACT 261 trades $14,839, weekly DD $14,649, 2 stops; to 2025-06 $11,312, from 2025-07 $3,527, from 2025-10 $2,180
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y940_A : factory2 ev_fc09_80 with 6 pt fixed 90 | CAUSAL EXACT 201 trades $11,851, weekly DD $9,574, 7 stops; to 2025-06 $4,283, from 2025-07 $7,567, from 2025-10 $2,561
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y941_A : factory2 ev_fc09_383 with 4 pt fixed 150 | CAUSAL EXACT 128 trades $9,563, weekly DD $3,587, 0 stops; to 2025-06 $5,790, from 2025-07 $3,773, from 2025-10 $2,202
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1301_A : factory2 ev_fc13_495 fade 20 pt fixed 90 | CAUSAL EXACT 1282 trades $110,469, weekly DD $22,450, 80 stops; to 2025-06 $38,491, from 2025-07 $71,979, from 2025-10 $69,894
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1302_A : factory2 ev_fc13_522 with 15 pt fixed 120 | CAUSAL EXACT 3309 trades $183,311, weekly DD $30,092, 176 stops; to 2025-06 $130,972, from 2025-07 $52,339, from 2025-10 $48,911
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1303_A : factory2 ev_fc13_321 fade 15 pt fixed 120 | CAUSAL EXACT 726 trades $115,097, weekly DD $18,066, 28 stops; to 2025-06 $80,658, from 2025-07 $34,439, from 2025-10 $30,384
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1304_A : factory2 ev_fc13_60 with 12 pt fixed 150 | CAUSAL EXACT 1138 trades $99,824, weekly DD $15,546, 19 stops; to 2025-06 $43,282, from 2025-07 $56,542, from 2025-10 $56,826
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1305_A : factory2 ev_fc13_266 with 25 pt fixed 90 | CAUSAL EXACT 754 trades $111,276, weekly DD $18,334, 86 stops; to 2025-06 $64,659, from 2025-07 $46,617, from 2025-10 $42,434
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1306_A : factory2 ev_fc13_183 with 15 pt fixed 150 | CAUSAL EXACT 1246 trades $140,494, weekly DD $20,807, 36 stops; to 2025-06 $92,090, from 2025-07 $48,404, from 2025-10 $22,360
| TL3_DX_AS_IRX_Y1307_A round 3 | REJECTED-CAUSAL: $40,852, weekly DD $37,600; to 2025-06 $51,137, from 2025-07 $-10,285, from 2025-10 $-12,463 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1308_A : factory2 ev_fc13_208 with 25 pt fixed 90 | CAUSAL EXACT 1107 trades $123,027, weekly DD $23,882, 137 stops; to 2025-06 $97,155, from 2025-07 $25,873, from 2025-10 $21,749
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1309_A : factory2 ev_fc13_169 fade 25 pt fixed 120 | CAUSAL EXACT 855 trades $96,467, weekly DD $25,028, 72 stops; to 2025-06 $23,039, from 2025-07 $73,428, from 2025-10 $69,558
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1310_A : factory2 ev_fc13_388 with 25 pt fixed 150 | CAUSAL EXACT 1076 trades $142,146, weekly DD $20,696, 59 stops; to 2025-06 $92,824, from 2025-07 $49,321, from 2025-10 $44,527
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1312_A : factory2 ev_fc13_185 with 25 pt fixed 120 | CAUSAL EXACT 1022 trades $150,778, weekly DD $26,555, 100 stops; to 2025-06 $85,654, from 2025-07 $65,124, from 2025-10 $46,012
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1313_A : factory2 ev_fc13_101 fade 25 pt fixed 120 | CAUSAL EXACT 1786 trades $137,035, weekly DD $21,831, 157 stops; to 2025-06 $105,547, from 2025-07 $31,488, from 2025-10 $20,650
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1315_A : factory2 ev_fc13_427 fade 20 pt fixed 90 | CAUSAL EXACT 2997 trades $200,172, weekly DD $22,666, 376 stops; to 2025-06 $96,438, from 2025-07 $103,734, from 2025-10 $91,940
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1316_A : factory2 ev_fc13_545 fade 25 pt fixed 120 | CAUSAL EXACT 910 trades $89,592, weekly DD $22,353, 70 stops; to 2025-06 $59,182, from 2025-07 $30,410, from 2025-10 $24,644
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1320_A : factory2 ev_fc13_503 with 25 pt fixed 150 | CAUSAL EXACT 1488 trades $125,808, weekly DD $27,408, 59 stops; to 2025-06 $51,576, from 2025-07 $74,233, from 2025-10 $71,199
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1321_A : factory2 ev_fc13_587 with 15 pt fixed 90 | CAUSAL EXACT 784 trades $62,890, weekly DD $18,365, 52 stops; to 2025-06 $30,716, from 2025-07 $32,174, from 2025-10 $30,044
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1324_A : factory2 ev_fc13_591 with 20 pt fixed 90 | CAUSAL EXACT 262 trades $59,292, weekly DD $8,509, 19 stops; to 2025-06 $29,566, from 2025-07 $29,726, from 2025-10 $20,358
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1325_A : factory2 ev_fc13_122 with 12 pt fixed 150 | CAUSAL EXACT 334 trades $62,212, weekly DD $8,723, 7 stops; to 2025-06 $34,302, from 2025-07 $27,910, from 2025-10 $24,022
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1326_A : factory2 ev_fc13_362 with 15 pt fixed 120 | CAUSAL EXACT 657 trades $69,529, weekly DD $22,109, 22 stops; to 2025-06 $23,010, from 2025-07 $46,519, from 2025-10 $38,790
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1328_A : factory2 ev_fc13_73 with 15 pt fixed 150 | CAUSAL EXACT 865 trades $56,639, weekly DD $21,720, 32 stops; to 2025-06 $30,293, from 2025-07 $26,346, from 2025-10 $19,935
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1330_A : factory2 ev_fc13_169 fade 15 pt fixed 120 | CAUSAL EXACT 649 trades $69,113, weekly DD $17,985, 30 stops; to 2025-06 $55,633, from 2025-07 $13,481, from 2025-10 $9,447
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1332_A : factory2 ev_fc13_161 with 20 pt fixed 120 | CAUSAL EXACT 315 trades $44,092, weekly DD $13,921, 10 stops; to 2025-06 $31,269, from 2025-07 $12,823, from 2025-10 $10,153
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1333_A : factory2 ev_fc13_93 fade 20 pt fixed 150 | CAUSAL EXACT 879 trades $91,696, weekly DD $29,735, 36 stops; to 2025-06 $64,238, from 2025-07 $27,457, from 2025-10 $9,086
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1334_A : factory2 ev_fc13_358 with 15 pt fixed 90 | CAUSAL EXACT 1521 trades $47,945, weekly DD $29,247, 125 stops; to 2025-06 $10,998, from 2025-07 $36,948, from 2025-10 $29,010
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1335_A : factory2 ev_fc13_88 fade 25 pt fixed 90 | CAUSAL EXACT 736 trades $89,198, weekly DD $26,365, 93 stops; to 2025-06 $56,665, from 2025-07 $32,533, from 2025-10 $22,159
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1336_A : factory2 ev_fc13_300 with 12 pt fixed 150 | CAUSAL EXACT 1328 trades $63,196, weekly DD $28,552, 41 stops; to 2025-06 $52,368, from 2025-07 $10,828, from 2025-10 $3,562
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1337_A : factory2 ev_fc13_185 with 25 pt fixed 120 | CAUSAL EXACT 460 trades $38,559, weekly DD $19,666, 27 stops; to 2025-06 $14,048, from 2025-07 $24,511, from 2025-10 $23,375
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1338_A : factory2 ev_fc13_307 fade 12 pt fixed 150 | CAUSAL EXACT 421 trades $46,276, weekly DD $10,923, 10 stops; to 2025-06 $26,569, from 2025-07 $19,708, from 2025-10 $12,645
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1339_A : factory2 ev_fc13_368 with 15 pt fixed 150 | CAUSAL EXACT 245 trades $50,732, weekly DD $16,915, 4 stops; to 2025-06 $35,760, from 2025-07 $14,972, from 2025-10 $9,057
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1340_A : factory2 ev_fc13_27 fade 15 pt fixed 150 | CAUSAL EXACT 308 trades $30,873, weekly DD $15,551, 5 stops; to 2025-06 $23,554, from 2025-07 $7,319, from 2025-10 $3,881
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1341_A : factory2 ev_fc13_468 fade 15 pt fixed 120 | CAUSAL EXACT 1753 trades $63,768, weekly DD $18,476, 84 stops; to 2025-06 $46,290, from 2025-07 $17,478, from 2025-10 $9,448
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1342_A : factory2 ev_fc13_585 with 15 pt fixed 120 | CAUSAL EXACT 239 trades $48,666, weekly DD $10,506, 5 stops; to 2025-06 $28,521, from 2025-07 $20,145, from 2025-10 $19,403
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1344_A : factory2 ev_fc13_10 with 4 pt fixed 120 | CAUSAL EXACT 941 trades $41,204, weekly DD $11,817, 10 stops; to 2025-06 $16,347, from 2025-07 $24,857, from 2025-10 $16,562
| TL3_DX_AS_IRX_Y1345_A round 3 | REJECTED-CAUSAL: $-284, weekly DD $18,558; to 2025-06 $10,171, from 2025-07 $-10,455, from 2025-10 $-8,226 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1346_A : factory2 ev_fc13_345 with 20 pt fixed 90 | CAUSAL EXACT 358 trades $35,825, weekly DD $19,714, 30 stops; to 2025-06 $27,606, from 2025-07 $8,219, from 2025-10 $2,854
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1347_A : factory2 ev_fc13_75 fade 20 pt fixed 90 | CAUSAL EXACT 428 trades $55,330, weekly DD $12,860, 23 stops; to 2025-06 $29,650, from 2025-07 $25,680, from 2025-10 $23,025
| TL3_DX_AS_IRX_Y1348_A round 3 | REJECTED-CAUSAL: $36,929, weekly DD $44,444; to 2025-06 $39,136, from 2025-07 $-2,207, from 2025-10 $-16,600 |
| TL3_DX_NP_IRX_Y1352_A round 3 | REJECTED-CAUSAL: $42,618, weekly DD $22,832; to 2025-06 $34,846, from 2025-07 $7,771, from 2025-10 $-1,149 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1353_A : factory2 ev_fc13_96 fade 15 pt fixed 90 | CAUSAL EXACT 747 trades $59,897, weekly DD $20,269, 65 stops; to 2025-06 $39,834, from 2025-07 $20,063, from 2025-10 $11,726
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1354_A : factory2 ev_fc13_248 with 12 pt fixed 90 | CAUSAL EXACT 991 trades $49,276, weekly DD $17,528, 46 stops; to 2025-06 $22,484, from 2025-07 $26,792, from 2025-10 $23,900
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1355_A : factory2 ev_fc13_420 with 25 pt fixed 120 | CAUSAL EXACT 439 trades $35,409, weekly DD $24,834, 23 stops; to 2025-06 $29,074, from 2025-07 $6,335, from 2025-10 $6,189
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1356_A : factory2 ev_fc13_200 with 25 pt fixed 150 | CAUSAL EXACT 234 trades $21,293, weekly DD $9,435, 8 stops; to 2025-06 $11,254, from 2025-07 $10,039, from 2025-10 $8,489
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1357_A : factory2 ev_fc13_492 with 15 pt fixed 120 | CAUSAL EXACT 808 trades $33,378, weekly DD $24,409, 45 stops; to 2025-06 $17,653, from 2025-07 $15,725, from 2025-10 $9,114
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1358_A : factory2 ev_fc13_234 with 8 pt fixed 120 | CAUSAL EXACT 895 trades $37,033, weekly DD $32,842, 19 stops; to 2025-06 $18,528, from 2025-07 $18,505, from 2025-10 $11,304
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1359_A : factory2 ev_fc13_264 with 15 pt fixed 90 | CAUSAL EXACT 421 trades $33,191, weekly DD $8,300, 9 stops; to 2025-06 $9,231, from 2025-07 $23,960, from 2025-10 $16,856
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1360_A : factory2 ev_fc13_78 with 25 pt fixed 150 | CAUSAL EXACT 490 trades $17,544, weekly DD $37,636, 25 stops; to 2025-06 $11,926, from 2025-07 $5,618, from 2025-10 $1,498
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1311_A : factory2 ev_fc13_308 with 12 pt fixed 120 | CAUSAL EXACT 835 trades $101,259, weekly DD $13,624, 32 stops; to 2025-06 $56,319, from 2025-07 $44,941, from 2025-10 $27,990
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1314_A : factory2 ev_fc13_566 with 25 pt fixed 150 | CAUSAL EXACT 1013 trades $146,469, weekly DD $23,994, 66 stops; to 2025-06 $89,057, from 2025-07 $57,412, from 2025-10 $32,741
| TL3_DX_NY_IRX_Y1317_A round 3 | REJECTED-CAUSAL: $46,869, weekly DD $25,833; to 2025-06 $57,261, from 2025-07 $-10,391, from 2025-10 $-16,923 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1318_A : factory2 ev_fc13_371 with 10 pt fixed 90 | CAUSAL EXACT 820 trades $77,340, weekly DD $19,101, 40 stops; to 2025-06 $64,003, from 2025-07 $13,337, from 2025-10 $2,975
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1319_A : factory2 ev_fc13_66 with 20 pt fixed 150 | CAUSAL EXACT 460 trades $66,274, weekly DD $14,175, 12 stops; to 2025-06 $38,074, from 2025-07 $28,200, from 2025-10 $24,828
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1322_A : factory2 ev_fc13_515 with 20 pt fixed 120 | CAUSAL EXACT 1194 trades $89,237, weekly DD $29,270, 101 stops; to 2025-06 $64,930, from 2025-07 $24,307, from 2025-10 $21,911
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1323_A : factory2 ev_fc13_133 with 10 pt fixed 120 | CAUSAL EXACT 1682 trades $75,145, weekly DD $17,984, 65 stops; to 2025-06 $65,485, from 2025-07 $9,661, from 2025-10 $3,187
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1327_A : factory2 ev_fc13_404 with 8 pt fixed 150 | CAUSAL EXACT 1470 trades $111,161, weekly DD $26,091, 27 stops; to 2025-06 $79,138, from 2025-07 $32,023, from 2025-10 $19,482
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1329_A : factory2 ev_fc13_572 with 6 pt fixed 150 | CAUSAL EXACT 1115 trades $66,529, weekly DD $22,464, 17 stops; to 2025-06 $33,945, from 2025-07 $32,584, from 2025-10 $19,240
| TL3_DX_NY_IRX_Y1331_A round 3 | REJECTED-CAUSAL: $48,809, weekly DD $13,835; to 2025-06 $35,535, from 2025-07 $13,274, from 2025-10 $-419 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1343_A : factory2 ev_fc13_366 with 25 pt fixed 120 | CAUSAL EXACT 206 trades $37,054, weekly DD $12,246, 16 stops; to 2025-06 $12,379, from 2025-07 $24,675, from 2025-10 $21,664
| TL3_DX_NY_IRX_Y1349_A round 3 | REJECTED-CAUSAL: $32,323, weekly DD $11,571; to 2025-06 $27,852, from 2025-07 $4,472, from 2025-10 $-3,777 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1350_A : factory2 ev_fc13_585 with 8 pt fixed 150 | CAUSAL EXACT 401 trades $25,219, weekly DD $11,585, 6 stops; to 2025-06 $21,795, from 2025-07 $3,423, from 2025-10 $7,714
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1351_A : factory2 ev_fc13_25 with 6 pt fixed 90 | CAUSAL EXACT 1010 trades $28,251, weekly DD $19,769, 48 stops; to 2025-06 $24,885, from 2025-07 $3,367, from 2025-10 $4,468
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1501_A : factory2 ev_fc15_342 with 25 pt fixed 90 | CAUSAL EXACT 1094 trades $125,233, weekly DD $20,793, 120 stops; to 2025-06 $61,436, from 2025-07 $63,797, from 2025-10 $64,126
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1505_A : factory2 ev_fc15_124 with 25 pt fixed 90 | CAUSAL EXACT 1631 trades $153,791, weekly DD $24,901, 189 stops; to 2025-06 $77,157, from 2025-07 $76,633, from 2025-10 $67,825
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1506_A : factory2 ev_fc15_354 fade 4 pt fixed 120 | CAUSAL EXACT 2944 trades $112,682, weekly DD $12,362, 36 stops; to 2025-06 $77,979, from 2025-07 $34,704, from 2025-10 $23,829
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1508_A : factory2 ev_fc15_266 with 25 pt fixed 150 | CAUSAL EXACT 775 trades $91,636, weekly DD $23,357, 24 stops; to 2025-06 $33,702, from 2025-07 $57,934, from 2025-10 $51,280
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1510_A : factory2 ev_fc15_279 fade 25 pt fixed 150 | CAUSAL EXACT 345 trades $69,966, weekly DD $12,455, 10 stops; to 2025-06 $32,989, from 2025-07 $36,977, from 2025-10 $19,758
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1511_A : factory2 ev_fc15_254 fade 25 pt fixed 90 | CAUSAL EXACT 367 trades $74,659, weekly DD $12,044, 24 stops; to 2025-06 $27,572, from 2025-07 $47,087, from 2025-10 $38,753
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1512_A : factory2 ev_fc15_393 fade 25 pt fixed 90 | CAUSAL EXACT 977 trades $93,179, weekly DD $29,146, 111 stops; to 2025-06 $86,905, from 2025-07 $6,274, from 2025-10 $4,452
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1519_A : factory2 ev_fc15_149 with 20 pt fixed 90 | CAUSAL EXACT 733 trades $57,705, weekly DD $13,967, 52 stops; to 2025-06 $26,455, from 2025-07 $31,250, from 2025-10 $26,906
| TL3_DX_NP_IRX_Y1521_A round 3 | REJECTED-CAUSAL: $106,721, weekly DD $29,325; to 2025-06 $104,677, from 2025-07 $2,045, from 2025-10 $-6,485 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1523_A : factory2 ev_fc15_186 fade 15 pt fixed 120 | CAUSAL EXACT 3042 trades $143,646, weekly DD $29,276, 164 stops; to 2025-06 $66,088, from 2025-07 $77,558, from 2025-10 $76,315
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1524_A : factory2 ev_fc15_328 fade 10 pt fixed 120 | CAUSAL EXACT 3995 trades $157,922, weekly DD $32,682, 149 stops; to 2025-06 $107,112, from 2025-07 $50,809, from 2025-10 $42,193
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1525_A : factory2 ev_fc15_468 with 6 pt fixed 150 | CAUSAL EXACT 483 trades $45,055, weekly DD $7,194, 3 stops; to 2025-06 $26,771, from 2025-07 $18,284, from 2025-10 $10,422
| TL3_DX_AS_IRX_Y1526_A round 3 | REJECTED-CAUSAL: $22,723, weekly DD $16,110; to 2025-06 $-1,732, from 2025-07 $24,455, from 2025-10 $15,093 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1527_A : factory2 ev_fc15_516 with 12 pt fixed 120 | CAUSAL EXACT 906 trades $62,387, weekly DD $23,332, 34 stops; to 2025-06 $22,163, from 2025-07 $40,224, from 2025-10 $34,654
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1538_A : factory2 ev_fc15_263 with 20 pt fixed 150 | CAUSAL EXACT 570 trades $62,595, weekly DD $11,546, 17 stops; to 2025-06 $16,580, from 2025-07 $46,014, from 2025-10 $39,426
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1542_A : factory2 ev_fc15_393 with 8 pt fixed 90 | CAUSAL EXACT 425 trades $35,877, weekly DD $9,860, 14 stops; to 2025-06 $17,659, from 2025-07 $18,218, from 2025-10 $9,023
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1543_A : factory2 ev_fc15_335 with 25 pt fixed 90 | CAUSAL EXACT 385 trades $68,231, weekly DD $14,380, 35 stops; to 2025-06 $33,307, from 2025-07 $34,924, from 2025-10 $33,486
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1548_A : factory2 ev_fc15_438 with 6 pt fixed 150 | CAUSAL EXACT 412 trades $26,803, weekly DD $13,011, 3 stops; to 2025-06 $20,666, from 2025-07 $6,136, from 2025-10 $4,572
| TL3_DX_AS_IRX_Y1550_A round 3 | REJECTED-CAUSAL: $22,761, weekly DD $22,863; to 2025-06 $19,789, from 2025-07 $2,972, from 2025-10 $-2,547 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1553_A : factory2 ev_fc15_180 fade 6 pt fixed 150 | CAUSAL EXACT 429 trades $14,998, weekly DD $15,226, 4 stops; to 2025-06 $4,348, from 2025-07 $10,649, from 2025-10 $9,128
| TL3_DX_AS_IRX_Y1554_A round 3 | REJECTED-CAUSAL: $7,050, weekly DD $20,384; to 2025-06 $9,041, from 2025-07 $-1,991, from 2025-10 $-10,623 |
- ACCEPT-CAUSAL TL3_DX_AS_IRX_Y1557_A : factory2 ev_fc15_58 with 6 pt fixed 150 | CAUSAL EXACT 519 trades $25,565, weekly DD $10,590, 4 stops; to 2025-06 $9,667, from 2025-07 $15,898, from 2025-10 $14,071
| TL3_DX_AS_IRX_Y1559_A round 3 | REJECTED-CAUSAL: $25,783, weekly DD $39,889; to 2025-06 $32,101, from 2025-07 $-6,318, from 2025-10 $-8,943 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1502_A : factory2 ev_fc15_363 with 15 pt fixed 150 | CAUSAL EXACT 412 trades $85,993, weekly DD $14,576, 18 stops; to 2025-06 $38,012, from 2025-07 $47,980, from 2025-10 $42,946
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1503_A : factory2 ev_fc15_531 fade 20 pt fixed 120 | CAUSAL EXACT 1495 trades $178,677, weekly DD $24,590, 99 stops; to 2025-06 $87,737, from 2025-07 $90,940, from 2025-10 $75,083
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1504_A : factory2 ev_fc15_286 with 12 pt fixed 150 | CAUSAL EXACT 1100 trades $90,804, weekly DD $21,054, 28 stops; to 2025-06 $50,545, from 2025-07 $40,259, from 2025-10 $25,438
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1507_A : factory2 ev_fc15_464 fade 12 pt fixed 150 | CAUSAL EXACT 2940 trades $180,942, weekly DD $28,490, 114 stops; to 2025-06 $144,350, from 2025-07 $36,592, from 2025-10 $25,005
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1509_A : factory2 ev_fc15_362 with 12 pt fixed 120 | CAUSAL EXACT 1033 trades $86,982, weekly DD $18,326, 42 stops; to 2025-06 $55,392, from 2025-07 $31,590, from 2025-10 $27,538
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1513_A : factory2 ev_fc15_462 with 15 pt fixed 150 | CAUSAL EXACT 877 trades $71,660, weekly DD $25,872, 23 stops; to 2025-06 $28,407, from 2025-07 $43,253, from 2025-10 $41,415
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1514_A : factory2 ev_fc15_158 fade 15 pt fixed 150 | CAUSAL EXACT 292 trades $56,956, weekly DD $11,334, 7 stops; to 2025-06 $41,219, from 2025-07 $15,737, from 2025-10 $10,887
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1515_A : factory2 ev_fc15_127 fade 25 pt fixed 120 | CAUSAL EXACT 1808 trades $86,738, weekly DD $26,852, 145 stops; to 2025-06 $47,280, from 2025-07 $39,458, from 2025-10 $38,775
| TL3_DX_NP_IRX_Y1516_A round 3 | REJECTED-CAUSAL: $24,580, weekly DD $27,347; to 2025-06 $18,536, from 2025-07 $6,044, from 2025-10 $-24 |
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1517_A : factory2 ev_fc15_246 with 6 pt fixed 90 | CAUSAL EXACT 1876 trades $97,008, weekly DD $14,391, 67 stops; to 2025-06 $60,218, from 2025-07 $36,790, from 2025-10 $26,787
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1518_A : factory2 ev_fc15_221 fade 15 pt fixed 120 | CAUSAL EXACT 722 trades $81,701, weekly DD $18,029, 25 stops; to 2025-06 $52,464, from 2025-07 $29,237, from 2025-10 $26,450
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1520_A : factory2 ev_fc15_275 fade 6 pt fixed 150 | CAUSAL EXACT 377 trades $41,610, weekly DD $9,563, 4 stops; to 2025-06 $8,367, from 2025-07 $33,243, from 2025-10 $27,657
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1522_A : factory2 ev_fc15_185 with 25 pt fixed 120 | CAUSAL EXACT 417 trades $87,281, weekly DD $21,584, 24 stops; to 2025-06 $55,420, from 2025-07 $31,861, from 2025-10 $30,335
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1528_A : factory2 ev_fc15_158 fade 25 pt fixed 150 | CAUSAL EXACT 180 trades $52,600, weekly DD $5,997, 2 stops; to 2025-06 $32,883, from 2025-07 $19,717, from 2025-10 $16,780
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1529_A : factory2 ev_fc15_403 with 12 pt fixed 150 | CAUSAL EXACT 309 trades $56,246, weekly DD $10,922, 8 stops; to 2025-06 $31,122, from 2025-07 $25,123, from 2025-10 $20,181
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1530_A : factory2 ev_fc15_107 with 8 pt fixed 120 | CAUSAL EXACT 1939 trades $70,459, weekly DD $24,700, 57 stops; to 2025-06 $33,419, from 2025-07 $37,040, from 2025-10 $31,172
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1531_A : factory2 ev_fc15_408 fade 25 pt fixed 120 | CAUSAL EXACT 321 trades $62,302, weekly DD $16,042, 31 stops; to 2025-06 $31,012, from 2025-07 $31,290, from 2025-10 $27,786
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1532_A : factory2 ev_fc15_579 with 25 pt fixed 150 | CAUSAL EXACT 985 trades $87,910, weekly DD $24,902, 70 stops; to 2025-06 $37,537, from 2025-07 $50,373, from 2025-10 $35,257
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1533_A : factory2 ev_fc15_58 with 8 pt fixed 90 | CAUSAL EXACT 1318 trades $70,315, weekly DD $13,800, 53 stops; to 2025-06 $37,013, from 2025-07 $33,302, from 2025-10 $30,998
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1534_A : factory2 ev_fc15_507 fade 10 pt fixed 90 | CAUSAL EXACT 1415 trades $66,741, weekly DD $20,867, 79 stops; to 2025-06 $42,674, from 2025-07 $24,067, from 2025-10 $21,396
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1535_A : factory2 ev_fc15_264 fade 25 pt fixed 90 | CAUSAL EXACT 786 trades $60,945, weekly DD $26,447, 108 stops; to 2025-06 $57,454, from 2025-07 $3,491, from 2025-10 $263
| TL3_DX_NY_IRX_Y1536_A round 3 | REJECTED-CAUSAL: $30,728, weekly DD $13,745; to 2025-06 $34,119, from 2025-07 $-3,391, from 2025-10 $-5,040 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1537_A : factory2 ev_fc15_25 fade 20 pt fixed 150 | CAUSAL EXACT 184 trades $34,931, weekly DD $11,108, 2 stops; to 2025-06 $22,153, from 2025-07 $12,778, from 2025-10 $4,587
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1539_A : factory2 ev_fc15_288 fade 15 pt fixed 90 | CAUSAL EXACT 345 trades $42,976, weekly DD $19,056, 27 stops; to 2025-06 $30,953, from 2025-07 $12,023, from 2025-10 $11,393
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1540_A : factory2 ev_fc15_5 with 25 pt fixed 90 | CAUSAL EXACT 655 trades $54,104, weekly DD $23,290, 88 stops; to 2025-06 $37,343, from 2025-07 $16,762, from 2025-10 $9,604
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1541_A : factory2 ev_fc15_558 fade 20 pt fixed 150 | CAUSAL EXACT 163 trades $32,760, weekly DD $11,109, 2 stops; to 2025-06 $16,413, from 2025-07 $16,348, from 2025-10 $11,891
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1544_A : factory2 ev_fc15_25 fade 15 pt fixed 120 | CAUSAL EXACT 274 trades $50,753, weekly DD $13,730, 8 stops; to 2025-06 $19,280, from 2025-07 $31,474, from 2025-10 $23,836
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1545_A : factory2 ev_fc15_307 fade 25 pt fixed 150 | CAUSAL EXACT 263 trades $62,374, weekly DD $27,008, 10 stops; to 2025-06 $48,416, from 2025-07 $13,959, from 2025-10 $5,711
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1546_A : factory2 ev_fc15_535 with 20 pt fixed 90 | CAUSAL EXACT 312 trades $38,754, weekly DD $11,951, 29 stops; to 2025-06 $20,298, from 2025-07 $18,456, from 2025-10 $5,992
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1547_A : factory2 ev_fc15_491 fade 20 pt fixed 120 | CAUSAL EXACT 627 trades $44,070, weekly DD $18,680, 43 stops; to 2025-06 $12,124, from 2025-07 $31,947, from 2025-10 $23,502
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1549_A : factory2 ev_fc15_460 with 20 pt fixed 120 | CAUSAL EXACT 746 trades $34,604, weekly DD $27,079, 60 stops; to 2025-06 $17,627, from 2025-07 $16,977, from 2025-10 $11,692
| TL3_DX_NY_IRX_Y1551_A round 3 | REJECTED-CAUSAL: $34,782, weekly DD $27,707; to 2025-06 $35,808, from 2025-07 $-1,026, from 2025-10 $-2,602 |
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1552_A : factory2 ev_fc15_547 fade 10 pt fixed 120 | CAUSAL EXACT 226 trades $21,977, weekly DD $14,291, 6 stops; to 2025-06 $3,709, from 2025-07 $18,268, from 2025-10 $17,486
- ACCEPT-CAUSAL TL3_DX_NP_IRX_Y1555_A : factory2 ev_fc15_245 fade 25 pt fixed 120 | CAUSAL EXACT 170 trades $33,014, weekly DD $18,854, 16 stops; to 2025-06 $17,848, from 2025-07 $15,166, from 2025-10 $9,267
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1556_A : factory2 ev_fc15_55 fade 15 pt fixed 150 | CAUSAL EXACT 164 trades $30,753, weekly DD $8,907, 4 stops; to 2025-06 $17,299, from 2025-07 $13,454, from 2025-10 $11,467
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1558_A : factory2 ev_fc15_46 fade 15 pt fixed 120 | CAUSAL EXACT 796 trades $60,016, weekly DD $20,626, 42 stops; to 2025-06 $25,397, from 2025-07 $34,619, from 2025-10 $25,607
- ACCEPT-CAUSAL TL3_DX_NY_IRX_Y1560_A : factory2 ev_fc15_485 with 15 pt fixed 150 | CAUSAL EXACT 196 trades $28,122, weekly DD $16,159, 6 stops; to 2025-06 $20,150, from 2025-07 $7,973, from 2025-10 $4,640
