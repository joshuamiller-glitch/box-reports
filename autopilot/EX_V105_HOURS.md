# EX_V105_HOURS: hours of the 23-hour day with no book, and the search in them (EX-LON, order 1545Z 3A; research only)

## 1. Which hours the live set never enters (answer first)
**Only TWO hours are empty: 08:30-09:30 ET (pre-open: the 08:30 data releases) and 16:00-17:00 ET (the last hour of the cash day after the NY PM books stop at 16:00). 17:00-18:00 ET is the CME halt (no trading at all).** Every other half-hour of 18:00-17:00 has entries: the lowest are 18:00-19:00 (132 / 145 entries in 37 months, the 15-minute-delay open), 00:30-01:00 (166), 23:30-00:00 (173), 00:00-00:30 (202); 11:30-12:00 has 440 entries and +57.6k (it is the tail of NY AM), late Asia 01:30-02:00 has 249; 15:30-16:00 has 316. The order's examples '11:30-12:00' and 'late Asia' are therefore covered by the live books, thin but not empty; 08:30-09:30 and 16:00-17:00 are the two real gaps.
LABELS: exact engine, TG, 2023-09..2026-10 (918 trading days), entry time ET from the exact trade files of the v102c session sets (Asia TL3_EXF_R182_AS_B16_EXG_TG, London TL3_EXS_SN1_LO_TG, NY AM TL3_EXF_R437_NY_FIBcorr_TG, NY PM TL3_EXF_R263_NP97F_NPA10_TG); v105 differs from v102c only by keys / dials on existing books (V3B16 key G50/75 + cut, NPA10 plain, chop cap 3, NP-BOND 15:00 skip, NP-DOW dial, NPA04 off), none of which adds an entry hour. Net $ = gross - $4.84 per lot at the real lots (all books together); code code/london_wd/hours_hist.py.

| ET half-hour | entries | net $k | books entering (session:tags) | median hold min | worst trade $ |
|---|---|---|---|---|---|
| 18:00-18:30 | 132 | +40.7 | AS:MF10/MF12/MF2(132) | 88 | -4790 |
| 18:30-19:00 | 145 | +48.7 | AS:MF10/MF12/MF2(145) | 83 | -4080 |
| 19:00-19:30 | 817 | +364.2 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(817) | 77 | -4879 |
| 19:30-20:00 | 511 | +131.4 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(511) | 68 | -4839 |
| 20:00-20:30 | 515 | +141.6 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(515) | 60 | -4790 |
| 20:30-21:00 | 413 | +126.7 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(413) | 97 | -5505 |
| 21:00-21:30 | 336 | +111.1 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(336) | 74 | -7170 |
| 21:30-22:00 | 279 | +41.7 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(279) | 134 | -4290 |
| 22:00-22:30 | 308 | +81.3 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(308) | 108 | -7230 |
| 22:30-23:00 | 243 | +41.3 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(243) | 118 | -4830 |
| 23:00-23:30 | 247 | +59.7 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(247) | 133 | -3689 |
| 23:30-00:00 | 173 | +42.0 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(173) | 122 | -3600 |
| 00:00-00:30 | 202 | +25.1 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(202) | 94 | -4799 |
| 00:30-01:00 | 166 | +32.5 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(166) | 63 | -3659 |
| 01:00-01:30 | 236 | +46.9 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(236) | 40 | -3770 |
| 01:30-02:00 | 249 | +17.9 | AS:MF1/MF10/MF11/MF12/MF2/MF3/MF4(249) | 16 | -4799 |
| 02:00-02:30 | 776 | +135.9 | LO:MF11/MF13/MF14/MF5/MF7/MF9(776) | 104 | -4830 |
| 02:30-03:00 | 432 | +98.5 | LO:MF11/MF13/MF14/MF5/MF7/MF9(432) | 98 | -4820 |
| 03:00-03:30 | 625 | +62.4 | LO:MF11/MF13/MF14/MF5/MF7/MF9(625) | 103 | -4780 |
| 03:30-04:00 | 405 | +10.1 | LO:MF11/MF13/MF14/MF5/MF7/MF9(405) | 84 | -5439 |
| 04:00-04:30 | 378 | +24.0 | LO:MF11/MF13/MF14/MF5/MF7/MF9(378) | 60 | -4820 |
| 04:30-05:00 | 304 | +33.9 | LO:MF11/MF13/MF14/MF5/MF7/MF9(304) | 60 | -4830 |
| 05:00-05:30 | 305 | +20.5 | LO:MF11/MF13/MF14/MF5/MF7/MF9(305) | 94 | -5519 |
| 05:30-06:00 | 241 | +63.6 | LO:MF11/MF13/MF14/MF5/MF7/MF9(241) | 77 | -3510 |
| 06:00-06:30 | 273 | -0.1 | LO:MF11/MF13/MF14/MF5/MF7/MF9(273) | 61 | -6999 |
| 06:30-07:00 | 263 | +39.6 | LO:MF11/MF13/MF14/MF5/MF7/MF9(263) | 60 | -3779 |
| 07:00-07:30 | 301 | +22.9 | LO:MF11/MF13/MF14/MF5/MF7/MF9(301) | 60 | -3770 |
| 07:30-08:00 | 271 | +14.0 | LO:MF11/MF13/MF14/MF5/MF7/MF9(271) | 38 | -7599 |
| 08:00-08:30 | 318 | +7.2 | LO:MF11/MF13/MF14/MF5/MF7/MF9(318) | 14 | -2440 |
| 08:30-09:00 | 0 | +0.0 | NONE |  |  |
| 09:00-09:30 | 0 | +0.0 | NONE |  |  |
| 09:30-10:00 | 2719 | +982.5 | NY:MF1/MF11/MF6/MF7/MF8(2719) | 8 | -9639 |
| 10:00-10:30 | 1065 | +372.9 | NY:MF1/MF11/MF6/MF7/MF8(1065) | 10 | -9579 |
| 10:30-11:00 | 697 | +183.9 | NY:MF1/MF11/MF6/MF7/MF8(697) | 13 | -9279 |
| 11:00-11:30 | 511 | +48.4 | NY:MF1/MF11/MF6/MF7/MF8(511) | 20 | -6049 |
| 11:30-12:00 | 440 | +57.6 | NY:MF1/MF11/MF6/MF7/MF8(440) | 9 | -6179 |
| 12:00-12:30 | 628 | +278.7 | NP:MF2/MF3/MF30/MF31(628) | 35 | -9659 |
| 12:30-13:00 | 543 | +202.1 | NP:MF2/MF3/MF30/MF31(543) | 28 | -9599 |
| 13:00-13:30 | 439 | +83.4 | NP:MF2/MF3/MF30/MF31(439) | 25 | -9569 |
| 13:30-14:00 | 445 | +113.3 | NP:MF2/MF3/MF30/MF31(445) | 28 | -9419 |
| 14:00-14:30 | 361 | +84.1 | NP:MF2/MF3/MF30/MF31(361) | 25 | -4860 |
| 14:30-15:00 | 322 | -23.8 | NP:MF2/MF3/MF30/MF31(322) | 27 | -9479 |
| 15:00-15:30 | 288 | +70.0 | NP:MF3/MF30/MF31(288) | 21 | -4830 |
| 15:30-16:00 | 316 | +22.4 | NP:MF3/MF30/MF31(316) | 10 | -4755 |
| 16:00-16:30 | 0 | +0.0 | NONE |  |  |
| 16:30-17:00 | 0 | +0.0 | NONE |  |  |


(entries and net per half-hour bucket; 'books entering' = session set : book tags (entries); the NY AM books enter 09:30-12:00, NP books 12:00-16:00 (NP-BOND 15:00 skip), London books 02:00-08:30, Asia books 18:00-02:00.)

## 2. TAPE SEARCH in the two empty hours (EX-LON, 4 Dec; tape estimator 1 lot, $4.84 per lot, corrected-scale bars, NO L2, IN-SAMPLE; periods as KNOCKOUT P0 2026-05-13.., P1 2025-11-13.., P2 2025-05-13..; P3 / P4 read-only)
Population = the EX-NYAM4 ladP population of the NY AM registry ladder (every trigger family and bar type: time, volume, delta, tick-count, dollar, renko family, P&F, range, kagi, cusum, swing, momentum rows; fades, VWAP / avwap0830 / profile / opening-range / session-HL / bollinger / tape / structure families; brackets varied inside the cell grid), run for session code 2 (PRE-OPEN 08:30-09:30 ET; 129 / 127 / 132 sessions in P0 / P1 / P2) and code 5 (CLOSE 16:00-17:00 ET; 126 / 121 / 127), exit at 09:30 / at the last print before the 17:00 halt. Counts are of variant x cell COMBOS (correlated cells), exact per period; floors = trades per session in each of P0..P2.
| bucket | combos scored | floor >= 1: pass-60 | balanced 35-65% long | narrow balanced | floor >= 2: pass-60 / balanced / narrow bal | floor >= 4 pass-60 | floor >= 0.5 pass-60 |
|---|---|---|---|---|---|---|---|
| 08:30-09:30 ET (code 2) | 445,391,208 | 92,949 | 44,291 | 14,162 | 4,805 / 3,471 / 706 | 89 (77 balanced) | 1,010,375 |
| 16:00-17:00 ET (code 5) | 282,121,272 | 166,590 | 134,049 | 86,213 | 3,256 / 3,122 / 902 | 1 | 1,290,683 |
SHIFTED-SIGNAL NULL (day shift +7, one shift, every 4th row of the same population; real counted on the same rows): pre-open floor >= 1 pass-60 25,342 / 13,691 (1.85x), balanced 1.72x, narrow balanced 1.17x; floor >= 2: 1.31x / 2.02x / narrow 3.31x; floor >= 4: 36 vs 2 (cells with >= 4 trades per session fail P3 / P4 on the all-five test). CLOSE hour: floor >= 1 pass-60 50,233 / 11,153 (4.50x), balanced 4.04x, narrow balanced 28,778 / 3,203 (8.98x); floor >= 2: 4.12x / 4.19x / narrow 16.8x. Read: the CLOSE hour has real structure (a clear excess over the null at every floor); the PRE-OPEN hour only at the floor >= 2 narrow level and the high-frequency cells there lose in 2024-25.
## 3. FIRST BEST-8 PER HOUR (tape, narrow = stop <= 2 x target, five-of-five positive, fixed brackets c / e, ranked by P0 return / DD; $k)
08:30-09:30 ET: HRS2_01 pnf_5 avwap0830_break INV vr800_1.3 e_t40_s60 (P0..P4 +14.5 / +17.8 / +8.7 / +0.1 / +1.3, DD 8.7); HRS2_02 dlt_100 bollinger_break INV B_adx_di e_t20_s15 (+4.6 / +4.1 / +4.4 / +4.5 / +1.0, DD 2.9); HRS2_03 vol_500 mvote_v3of5 INV vr1000_1.3 e_t40_s60 T60 (+10.1 / +11.1 / +6.1 / +1.8 / +0.4); HRS2_04 vol_500 avwap0830_break_31941 INV bare e_t60_s60 (+12.6 / +9.3 / +13.5 / +7.0 / +1.3); HRS2_05 vol_350 avwap0830_walk INV bare e_t60_s120 T60 (+13.6 / +17.4 / +11.3 / +9.8 / +4.9); HRS2_06 vol_350 avwap0830_break_52140 INV e_t40_s60 T60 (+14.8 / +16.2 / +15.7 / +6.4 / +1.4); HRS2_07 vol_750 avwap0830_break_58787 INV vr100_1.5 e_t60_s60 (+11.2 / +14.8 / +21.2 / +8.1 / +1.1); HRS2_08 pnf_7 levels_vwap_break INV vr1000_1.3 e_t20_s30 (+5.3 / +4.2 / +5.0 / +4.9 / +9.9, DD 4.7).
16:00-17:00 ET: HRS5_01 wrenko_10 barnative_avwap_break INV vwap+vr800_1.5 e_t120_s15 T60 (+14.1 / +9.0 / +11.8 / +6.5 / +6.2, DD 5.3, 144 trades in P0); HRS5_02 drb_700 bollinger_break_native INV bare e_t60_s30 T60 (+8.3 / +9.8 / +7.2 / +7.1 / +0.1); HRS5_03 rng_20 libpattern_threebar INV vwap+vr800_1.5 e_t60_s120 T60 (+13.9 / +10.0 / +18.3 / +4.3 / +8.8); HRS5_04 wrenko_14 stoch_zone_break INV B_macd&B_psar e_t120_s15 (+10.7 / +10.9 / +6.6 / +1.4 / +6.9); HRS5_05 rng_20 stoch_zone_break_30568 INV vr100_1.2+B_adx_di e_t120_s15 (+11.7 / +15.1 / +7.1 / +7.9 / +0.5); HRS5_06 vol_750 tape_delta_follow INV vwap+vr800_1.5 e_t120_s60 T60 (+10.8 / +11.0 / +8.9 / +5.1 / +2.3); HRS5_07 vol_350 vwap_break_native INV bare e_t40_s60 T60 (+14.1 / +11.7 / +11.1 / +1.2 / +4.3); HRS5_08 vsess_200 tape_div_conf_follow WITH B_supertrend&B_adx_di+vwap+vr800_1.3 e_t60_s60 T60 (+9.3 / +6.2 / +8.8 / +5.1 / +1.6). Most are INV cells (the module side flipped = trade through the break / continuation, not a fade); wide-stop scalp flag: HRS5_01 / 04 / 05 have stop 15 vs target 120 (reward : risk 8 : 1, narrow by the table rule but a low win rate) and e_t60_s120 is at the 2x limit.
STATUS: luck / held-out / equal-DD WF / nested are NOT yet run: they need the exact 1-lot series of these cells on v105 (events for the 16 cells above are being built on server C; sets TL3_HF_HRS2_xx / HRS5_xx; exact rows to be queued after that, names to EX-GATE). The tape numbers are the screen only.

## 3b. CORRECTION (EX-LON, 4 Dec): the first exact rows TL3_HF_HRS2_xx / HRS5_xx are VOID
They ran with a bug in MY event files: exit_ts was written as seconds-of-1970 (about 1.68 million) instead of the epoch time, so every trade was exited immediately by the time exit (all 952 / 717 exits 'UWTime') and only costs remained: every cell read negative in all five periods. The tape numbers were NOT contradicted by the exact engine; the exact rows tested nothing. Rebuilt events with exit_ts = session end (09:30 / 17:00 ET) or signal + T minutes, asserted > the entry time, as new sets TL3_HF_HRT2_01..08 (pre-open) and TL3_HF_HRT5_01..08 (close), same cells, 672 rows, queued at the head. The tape P0..P4 of all 16 reproduce the ladP screen to the dollar. The exact reads (luck, held-out, nested, WF) follow when the HRT rows land.
