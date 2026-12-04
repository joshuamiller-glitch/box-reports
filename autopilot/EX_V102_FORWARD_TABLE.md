# EX_V102_FORWARD_TABLE: forward net by variant, 2026-11-16..2026-12-02 (EX-GATE, 4 Dec 2026)

**CAVEAT: ONE REGIME, 13 TRADING DAYS.** These rows describe the weeks after the research cap; they are not a basis for choosing a rule (13 days, a handful of key events; every row shares the same days).

Exact engine on the extended store (day files / th_state / ATR rebuilt and verified bit-identical on the overlap with the old store; Asia / London / NY AM trades up to 11-14 identical to the old runs). Net after $4.84 per lot, entries from 11-16; forward DD = max drawdown of the daily series of that session in these 13 days. Streams: forward events rebuilt per book (EXACT, except LNA03 APPROXIMATE (88%), LNH07 and NMA04 near-exact (99%), LNB04 on the corrected scale). NOT in any row: V2_pnf_7_1 (no definition), NP-BOND and NP-DOW (no builder): the NP rows are PARTIAL (NPA02 + NPA10 [+ NPA04]) and are not the v102 NP session. 12-02 ends 12:00 ET; 11-26 is a half-day; the 11-27 afternoon is missing in the raw.

| session | variant | trades | forward net $ | change vs base $ | forward DD $ | worst day $ |
|---|---|---|---|---|---|---|
| AS | V3B16k_G70_90_cut15 | 127 | +18884 | +4950 | 16224 | -14639 |
| AS | V3B16 (R459)_l2_G50_75_cut15 | 127 | +18597 | +4663 | 15975 | -13410 |
| AS | V3B16_l1 | 127 | +18292 | +4358 | 14110 | -12180 |
| AS | V3B16_l2 | 127 | +17062 | +3128 | 15340 | -13410 |
| AS | V3B16k_G50_75_cut15 | 127 | +17004 | +3070 | 16644 | -14639 |
| AS | V3B16 (R459)_l2_plain | 127 | +16932 | +2998 | 15340 | -13410 |
| AS | base (v102c Asia, no V2_pnf_7_1) | 127 | +13934 | +0 | 15374 | -14639 |
| AS | V3B16k_cut15 | 127 | +13934 | +0 | 15374 | -14639 |
| AS | V3B16k_G90_70 | 127 | +13674 | -260 | 15374 | -14639 |
| AS | V3B16k_plain | 127 | +13674 | -260 | 15374 | -14639 |
| LO | base (v102c London) | 69 | -1950 | +0 | 8646 | -6349 |
| LO | London halt off | 69 | -1950 | +0 | 8646 | -6349 |
| NY | chop (a) off | 88 | -9957 | +2906 | 22782 | -6929 |
| NY | NY-FIB 1 lot | 88 | -11010 | +1853 | 20065 | -6871 |
| NY | NY AM sizer 0.40 | 88 | -11332 | +1531 | 17017 | -5850 |
| NY | R440 N97_FIB1_sz035 | 88 | -11852 | +1011 | 17696 | -5499 |
| NY | R440 N97_FIB1_NMD17 | 88 | -11860 | +1003 | 20915 | -7136 |
| NY | R440 PL_NMD15 | 88 | -12278 | +585 | 24308 | -7945 |
| NY | R440 N97_FIB1_NMD18 | 88 | -12445 | +418 | 21499 | -7136 |
| NY | R440 N97_FIB1_NMC5 | 88 | -12604 | +259 | 24459 | -8056 |
| NY | base (v102c NY AM, NY-FIB corrected) | 88 | -12863 | +0 | 24893 | -8245 |
| NY | R437_FWD3_NY_FIBcorr | 88 | -12863 | +0 | 24893 | -8245 |
| NY | R440 PL_NMA06_4 | 88 | -12994 | -131 | 25650 | -7090 |
| NY | R440 PL_NMC3 | 88 | -13284 | -421 | 23708 | -8245 |
| NY | NY-FIB 1 lot + NMA04 off | 66 | -14439 | -1576 | 22913 | -5726 |
| NY | R440 N97_FIB1_off04_NMD17 | 66 | -15288 | -2425 | 23763 | -6026 |
| NY | triple (NY-FIB 1, NMA04 off, NMD03 17) | 66 | -15288 | -2425 | 23763 | -6026 |
| NY | R440 N97_FIB1_off04_NMD18 | 66 | -15873 | -3010 | 24347 | -6325 |
| NY | R440 N97_FIB1_off04_NMC5 | 66 | -16032 | -3169 | 27307 | -7849 |
| NY | NMA04 off | 66 | -16291 | -3428 | 27380 | -9720 |
| NY | R440 N97_off04_NMD18 | 66 | -17726 | -4863 | 28814 | -10320 |
| NY | R454 TRIPLE_L2 | 66 | -36338 | -23475 | 53775 | -20891 |
| NY | R454 TRIPLE_L3 | 66 | -54056 | -41193 | 79968 | -30147 |
| NY | R454 TRIPLE_L5 | 66 | -90394 | -77531 | 133743 | -51038 |
| NP | NPA02 off | 5 | -1359 | +5237 | 3130 | -2390 |
| NP | NPA10 off | 11 | -5236 | +1360 | 5257 | -2049 |
| NP | base (NP partial: NPA02 + NPA10 only) | 16 | -6596 | +0 | 7191 | -3834 |
| NP | NPA04 x2 added (NP partial) | 29 | -7969 | -1373 | 8564 | -3834 |

Key names: Asia V3B16 rows are the V3B16 lots / key forms of EX-FIT (R454 / R459); NY AM R440 rows are the N97 / PL sets (NY-FIB 1 lot, NMA04 / NMC01 / NMD03 changes, sizer 0.35); TRIPLE L2 / L3 / L5 = NY-FIB + NMC01 + NMA06 + NMD03 at x2 / x3 / x5. Daily table: /mnt/l2/l2vast/_fwd1116/fwd_daily_v102c_FW2.csv. Results: /mnt/l2/l2vast/_th_tp/fwd1202/<set>/<month>.
