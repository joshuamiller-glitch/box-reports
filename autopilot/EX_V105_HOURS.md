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


## 4. EXACT READS of the corrected HRT rows (PARTIAL: 13 of 16 cells landed at the time of writing; base here = v102c +4,308k / DD 27.8k / ww -19.2k; the v105 base +4,296k / DD 26.03k / ww -18.03k differs only by the v105 key changes: a v105 re-read follows)

LABELS: exact engine 1 lot (book MF1, fee in), 2023-09..2026-10 (2025-11 zeroed), IN-SAMPLE; added LINEARLY (k lots) to the exact v102c whole book (layers not re-run): v102c = +4308k / DD 27.8k / ww -19.2k. HRT2 = pre-open 08:30-09:30 ET, HRT5 = close 16:00-17:00 ET. Knock-out = P0, P1, P2 > 0 and P1, P2 >= 60% of P0 on the exact series.

| cell | exact P0..P4 $k | KO | five-of-five | corr with the whole book on its 60 worst days | best k | income % | DD | ww | luck DD / ww of 30 | held-out score / DD | WF(a) all |
|---|---|---|---|---|---|---|---|---|---|---|---|
| HRT2_01 | +6.0 / +8.4 / +10.2 / +4.0 / -0.4 | PASS | no | +0.05 | 1 | 100.7% | 27.3k (base 27.8k) | -20.5k (base -19.2k) | 17 / 7 | 4/10, 4/10 | 48% |
| HRT2_02 | +3.8 / +4.5 / +3.0 / +7.5 / -0.2 | PASS | no | -0.11 | 1 | 100.4% | 26.5k (base 27.8k) | -20.1k (base -19.2k) | 28 / 5 | 6/10, 6/10 | 63% |
| HRT2_03 | +8.5 / +2.6 / +4.7 / -1.4 / -1.0 | fail | no | +0.22 | 1 | 100.0% | 27.3k (base 27.8k) | -20.6k (base -19.2k) | 17 / 7 | 4/10, 4/10 | 48% |
| HRT2_04 | +1.1 / +5.1 / +12.3 / +6.1 / +1.0 | PASS | yes | +0.00 | 1 | 100.2% | 28.1k (base 27.8k) | -21.4k (base -19.2k) | 15 / 2 | 0/10, 0/10 | 36% |
| HRT2_05 | +5.3 / +3.7 / +13.6 / +2.6 / +3.7 | PASS | yes | +0.21 | 1 | 100.2% | 28.9k (base 27.8k) | -21.3k (base -19.2k) | 6 / 1 | 2/10, 2/10 | 25% |
| HRT2_06 | +2.5 / -3.6 / +12.2 / +5.2 / +0.7 | fail | no | +0.04 | 1 | 100.0% | 27.8k (base 27.8k) | -19.7k (base -19.2k) | 19 / 11 | 3/10, 5/10 | 42% |
| HRT2_07 | +7.2 / +1.7 / +19.2 / +2.8 / +3.2 | fail | yes | +0.08 | 1 | 100.5% | 27.7k (base 27.8k) | -20.2k (base -19.2k) | 18 / 9 | 5/10, 4/10 | 43% |
| HRT2_08 | +8.9 / +7.0 / +2.7 / +8.3 / +9.6 | fail | yes | +0.17 | 1 | 100.8% | 27.4k (base 27.8k) | -20.3k (base -19.2k) | 22 / 1 | 4/10, 4/10 | 45% |
| HRT5_01 | -0.7 / -2.5 / +11.8 / -4.1 / -7.2 | fail | no | -0.38 | 2 | 99.6% | 26.3k (base 27.8k) | -19.5k (base -19.2k) | 30 / 17 | 4/10, 4/10 | 43% |
| HRT5_02 | +1.3 / +3.3 / +3.9 / -5.5 / -4.0 | PASS | no | +0.02 | 4 | 98.6% | 27.6k (base 27.8k) | -19.3k (base -19.2k) | 30 / 22 | 3/10, 4/10 | 25% |
| HRT5_03 | -9.6 / -5.2 / +11.8 / -14.1 / -2.7 | fail | no | -0.18 | 1 | 99.5% | 27.0k (base 27.8k) | -19.0k (base -19.2k) | 27 / 23 | 6/10, 6/10 | 61% |
| HRT5_04 | -1.3 / +4.8 / -2.9 / -0.8 / +4.7 | fail | no | -0.06 | 2 | 100.2% | 26.2k (base 27.8k) | -20.1k (base -19.2k) | 30 / 8 | 6/10, 8/10 | 51% |
| HRT5_06 | -12.5 / -9.5 / -0.9 / -12.0 / -9.9 | fail | no | -0.22 | 1 | 98.8% | 27.5k (base 27.8k) | -20.1k (base -19.2k) | 26 / 8 | 1/10, 6/10 | 27% |

NESTED over the 13 cells x 4 lots (pick the lowest-DD add at income >= 97% inside 3 blocks, read on 2): DD <= base 4/10, income >= 97% 10/10, mean test DD change +2.2%; picks HRT2_02 x2, HRT5_04 x1, HRT2_02 x2, HRT2_06 x1, HRT2_02 x2, HRT2_02 x1, HRT5_04 x2, HRT2_02 x2, HRT5_04 x2, HRT5_04 x2

Not landed yet: HRT5_05, HRT5_07, HRT5_08

## 5. FINAL: ALL 16 CELLS LANDED, READ ON THE v105 BASE (+4,296k / DD 26.03k / ww -18.03k)

LABELS: exact engine 1 lot (book MF1, fee in), 2023-09..2026-10 (2025-11 zeroed), IN-SAMPLE; added LINEARLY (k lots) to the exact v105 PROXY whole book (EX-GATE definition: Asia R454_AS_B16k_G50_75_cut15_TG + London SN1_LO_TG + NY R437 + NP R263; reproduces v105 +4,296k / DD 26.03k / ww -18.03k; layers not re-run): v105 = +4296k / DD 26.0k / ww -18.0k. HRT2 = pre-open 08:30-09:30 ET, HRT5 = close 16:00-17:00 ET. Knock-out = P0, P1, P2 > 0 and P1, P2 >= 60% of P0 on the exact series.

| cell | exact P0..P4 $k | KO | five-of-five | corr with the whole book on its 60 worst days | best k | income % | DD | ww | luck DD / ww of 30 | held-out score / DD | WF(a) all |
|---|---|---|---|---|---|---|---|---|---|---|---|
| HRT2_01 | +6.0 / +8.4 / +10.2 / +4.0 / -0.4 | PASS | no | +0.02 | 1 | 100.7% | 26.8k (base 26.0k) | -19.3k (base -18.0k) | 5 / 8 | 2/10, 2/10 | 43% |
| HRT2_02 | +3.8 / +4.5 / +3.0 / +7.5 / -0.2 | PASS | no | -0.09 | 1 | 100.4% | 26.3k (base 26.0k) | -18.9k (base -18.0k) | 2 / 5 | 5/10, 5/10 | 60% |
| HRT2_03 | +8.5 / +2.6 / +4.7 / -1.4 / -1.0 | fail | no | +0.20 | 1 | 100.0% | 27.3k (base 26.0k) | -19.4k (base -18.0k) | 4 / 7 | 1/10, 0/10 | 42% |
| HRT2_04 | +1.1 / +5.1 / +12.3 / +6.1 / +1.0 | PASS | yes | -0.00 | 1 | 100.2% | 26.4k (base 26.0k) | -20.3k (base -18.0k) | 10 / 2 | 0/10, 0/10 | 36% |
| HRT2_05 | +5.3 / +3.7 / +13.6 / +2.6 / +3.7 | PASS | yes | +0.28 | 1 | 100.2% | 28.7k (base 26.0k) | -20.1k (base -18.0k) | 0 / 2 | 3/10, 1/10 | 28% |
| HRT2_06 | +2.5 / -3.6 / +12.2 / +5.2 / +0.7 | fail | no | +0.05 | 1 | 100.1% | 26.4k (base 26.0k) | -18.5k (base -18.0k) | 10 / 11 | 1/10, 3/10 | 40% |
| HRT2_07 | +7.2 / +1.7 / +19.2 / +2.8 / +3.2 | fail | yes | +0.12 | 1 | 100.5% | 26.9k (base 26.0k) | -19.0k (base -18.0k) | 6 / 10 | 4/10, 2/10 | 39% |
| HRT2_08 | +8.9 / +7.0 / +2.7 / +8.3 / +9.6 | fail | yes | +0.17 | 1 | 100.8% | 27.2k (base 26.0k) | -19.1k (base -18.0k) | 0 / 1 | 2/10, 2/10 | 39% |
| HRT5_01 | -0.7 / -2.5 / +11.8 / -4.1 / -7.2 | fail | no | -0.41 | 1 | 99.8% | 26.2k (base 26.0k) | -18.2k (base -18.0k) | 11 / 17 | 5/10, 5/10 | 55% |
| HRT5_02 | +1.3 / +3.3 / +3.9 / -5.5 / -4.0 | PASS | no | -0.02 | 1 | 99.6% | 25.4k (base 26.0k) | -18.1k (base -18.0k) | 25 / 16 | 5/10, 6/10 | 39% |
| HRT5_03 | -9.6 / -5.2 / +11.8 / -14.1 / -1.8 | fail | no | -0.22 | 1 | 99.6% | 27.0k (base 26.0k) | -17.9k (base -18.0k) | 7 / 23 | 5/10, 5/10 | 55% |
| HRT5_04 | -1.3 / +4.8 / -2.9 / -0.8 / +4.7 | fail | no | -0.08 | 1 | 100.1% | 26.0k (base 26.0k) | -18.5k (base -18.0k) | 9 / 8 | 6/10, 9/10 | 57% |
| HRT5_05 | -2.5 / +3.1 / +0.8 / -3.2 / -1.1 | fail | no | -0.29 | 1 | 99.8% | 26.0k (base 26.0k) | -18.2k (base -18.0k) | 11 / 13 | 7/10, 9/10 | 46% |
| HRT5_06 | -12.5 / -9.5 / +2.8 / -12.0 / -9.9 | fail | no | -0.29 | 1 | 98.9% | 26.8k (base 26.0k) | -19.0k (base -18.0k) | 6 / 8 | 0/10, 5/10 | 30% |
| HRT5_07 | +5.6 / -3.0 / -0.8 / -4.7 / -10.6 | fail | no | -0.11 | 1 | 99.1% | 25.7k (base 26.0k) | -18.1k (base -18.0k) | 29 / 19 | 2/10, 4/10 | 27% |
| HRT5_08 | -14.4 / -6.7 / +3.6 / -12.4 / -11.9 | fail | no | -0.27 | 2 | 98.2% | 25.4k (base 26.0k) | -17.4k (base -18.0k) | 30 / 26 | 7/10, 7/10 | 37% |

NESTED over the 16 cells x 4 lots (pick the lowest-DD add at income >= 97% inside 3 blocks, read on 2): DD <= base 2/10, income >= 97% 10/10, mean test DD change +3.1%; picks HRT2_02 x2, HRT2_07 x1, HRT2_02 x1, HRT2_02 x1, HRT2_02 x2, HRT5_01 x1, HRT5_04 x3, HRT2_02 x2, HRT5_02 x2, HRT5_02 x1

Not landed yet: 

ANSWER: no cell of either empty hour passes Josh's gates on v105 (knock-out, luck >= 27, held-out >= 8 / 8, WF above base). On the v105 base the pre-open cells RAISE whole-book DD (26.3k to 28.7k vs 26.03k) and worsen the worst week; only the close hour has cells that lower DD (HRT5_02 x1 -0.6k, HRT5_07 -0.3k, HRT5_08 x2 -0.6k with ww +0.6k) and those fail the knock-out on the exact series (P0 negative). Best three per window, ranked by how close they come: PRE-OPEN HRT2_02 (KO pass, income 100.4%, DD +0.3k, luck 2, held-out 5/5, WF 60%), HRT2_04 (KO pass, five-of-five, DD +0.4k, ww -2.3k worse), HRT2_05 (KO pass, five-of-five, DD +2.7k); CLOSE HRT5_02 (KO pass, DD 25.4k, ww -18.1k, luck 25 / 16, held-out 5/6, WF 39%), HRT5_08 x2 (DD 25.4k, ww -17.4k, luck 30 / 26, held-out 7/7, WF 37%, KO FAIL: exact P0 -14.4k), HRT5_07 (DD 25.7k, luck 29, KO fail). Nested over the 16 cells x 4 lots: DD <= base 2/10, mean test DD +3.1%. The tape edge found in 16:00-17:00 does not survive the exact fills (P0 negative for 11 of 16 cells at the exact engine); the pre-open cells keep their sign but add DD on v105.


## 6. READ ON THE v108-MINUS-NPA04 BASE (relay order 20:05Z; base +4,358k / DD 24.2k / ww -18.2k, exact 1-lot series added linearly)

LABELS: exact engine 1 lot (book MF1, fee in), 2023-09..2026-10 (2025-11 zeroed), IN-SAMPLE; added LINEARLY (k lots) to the exact v108-MINUS-NPA04 proxy whole book (Asia R454_AS_B16k_G50_75_cut15_TG + London TL3_EXG_KG3_LNG03_ext15tr50_TG (LNG03 x2 ext15tr50) + NY TL3_EXG_KG6_NFAx1_gA50K90_TG (NFA x1 gA50K90) + NP R263_NP97F_NPA10_TG; the NPA04 x2 plain NP set of v108 was not found by name, so NPA04 is NOT in this base; layers not re-run): base = +4358k / DD 24.2k / ww -18.2k. HRT2 = pre-open 08:30-09:30 ET, HRT5 = close 16:00-17:00 ET. Knock-out = P0, P1, P2 > 0 and P1, P2 >= 60% of P0 on the exact series.

| cell | exact P0..P4 $k | KO | five-of-five | corr with the whole book on its 60 worst days | best k | income % | DD | ww | luck DD / ww of 30 | held-out score / DD | WF(a) all |
|---|---|---|---|---|---|---|---|---|---|---|---|
| HRT2_01 | +6.0 / +8.4 / +10.2 / +4.0 / -0.4 | PASS | no | +0.11 | 1 | 100.7% | 24.3k (base 24.2k) | -18.1k (base -18.2k) | 26 / 15 | 6/10, 4/10 | 54% |
| HRT2_02 | +3.8 / +4.5 / +3.0 / +7.5 / -0.2 | PASS | no | -0.06 | 1 | 100.3% | 24.0k (base 24.2k) | -17.1k (base -18.2k) | 25 / 28 | 4/10, 4/10 | 42% |
| HRT2_03 | +8.5 / +2.6 / +4.7 / -1.4 / -1.0 | fail | no | +0.31 | 1 | 100.0% | 25.1k (base 24.2k) | -20.5k (base -18.2k) | 21 / 2 | 0/10, 0/10 | 40% |
| HRT2_04 | +1.1 / +5.1 / +12.3 / +6.1 / +1.0 | PASS | yes | -0.00 | 1 | 100.2% | 24.0k (base 24.2k) | -17.9k (base -18.2k) | 28 / 19 | 4/10, 4/10 | 54% |
| HRT2_05 | +5.3 / +3.7 / +13.6 / +2.6 / +3.7 | PASS | yes | +0.26 | 1 | 100.2% | 24.8k (base 24.2k) | -17.5k (base -18.2k) | 22 / 25 | 3/10, 2/10 | 37% |
| HRT2_06 | +2.5 / -3.6 / +12.2 / +5.2 / +0.7 | fail | no | +0.06 | 1 | 100.1% | 23.9k (base 24.2k) | -18.7k (base -18.2k) | 30 / 11 | 4/10, 6/10 | 51% |
| HRT2_07 | +7.2 / +1.7 / +19.2 / +2.8 / +3.2 | fail | yes | +0.12 | 1 | 100.5% | 23.7k (base 24.2k) | -17.8k (base -18.2k) | 30 / 24 | 8/10, 5/10 | 54% |
| HRT2_08 | +8.9 / +7.0 / +2.7 / +8.3 / +9.6 | fail | yes | +0.07 | 1 | 100.8% | 24.7k (base 24.2k) | -16.2k (base -18.2k) | 12 / 30 | 6/10, 6/10 | 54% |
| HRT5_01 | -0.7 / -2.5 / +11.8 / -4.1 / -7.2 | fail | no | -0.32 | 1 | 99.8% | 24.7k (base 24.2k) | -18.3k (base -18.2k) | 9 / 13 | 4/10, 4/10 | 54% |
| HRT5_02 | +1.3 / +3.3 / +3.9 / -5.5 / -4.0 | PASS | no | +0.07 | 1 | 99.6% | 25.7k (base 24.2k) | -18.6k (base -18.2k) | 5 / 19 | 3/10, 3/10 | 37% |
| HRT5_03 | -9.6 / -5.2 / +11.8 / -14.1 / -1.8 | fail | no | -0.12 | 1 | 99.6% | 24.5k (base 24.2k) | -18.4k (base -18.2k) | 25 / 15 | 1/10, 3/10 | 39% |
| HRT5_04 | -1.3 / +4.8 / -2.9 / -0.8 / +4.7 | fail | no | -0.07 | 1 | 100.1% | 24.9k (base 24.2k) | -19.3k (base -18.2k) | 7 / 3 | 2/10, 3/10 | 40% |
| HRT5_05 | -2.5 / +3.1 / +0.8 / -3.2 / -1.1 | fail | no | -0.22 | 1 | 99.9% | 23.9k (base 24.2k) | -18.9k (base -18.2k) | 30 / 4 | 6/10, 7/10 | 46% |
| HRT5_06 | -12.5 / -9.5 / +2.8 / -12.0 / -9.9 | fail | no | -0.32 | 1 | 98.9% | 24.3k (base 24.2k) | -18.4k (base -18.2k) | 27 / 15 | 1/10, 3/10 | 31% |
| HRT5_07 | +5.6 / -3.0 / -0.8 / -4.7 / -10.6 | fail | no | -0.14 | 1 | 99.1% | 24.4k (base 24.2k) | -19.0k (base -18.2k) | 26 / 6 | 5/10, 4/10 | 40% |
| HRT5_08 | -14.4 / -6.7 / +3.6 / -12.4 / -11.9 | fail | no | -0.24 | 1 | 99.0% | 24.5k (base 24.2k) | -18.4k (base -18.2k) | 25 / 19 | 3/10, 6/10 | 39% |

NESTED over the 16 cells x 4 lots (pick the lowest-DD add at income >= 97% inside 3 blocks, read on 2): DD <= base 3/10, income >= 97% 10/10, mean test DD change +2.2%; picks HRT2_07 x1, HRT2_07 x1, HRT2_08 x2, HRT2_07 x1, HRT2_08 x1, HRT5_01 x1, HRT2_07 x1, HRT2_08 x2, HRT2_07 x1, HRT2_07 x1

Not landed yet: 

BEST THREE PER WINDOW on this base: PRE-OPEN 08:30-09:30: HRT2_07 vol_750 avwap0830_break INV vr100_1.5 e_t60_s60 (KO FAIL: exact P2 big, P1 +1.7k < 60% of P0; five-of-five yes; DD 23.7k (-0.5k), ww -17.8k, luck 30 / 24, held-out 8 / 5, WF 54%); HRT2_04 vol_500 avwap0830_break INV e_t60_s60 (KO PASS, five-of-five; DD 24.0k, ww -17.9k, luck 28 / 19, held-out 4 / 4, WF 54%); HRT2_02 dlt_100 bollinger_break INV B_adx_di e_t20_s15 (KO PASS; DD 24.0k, ww -17.1k (+1.1k), luck 25 / 28, held-out 4 / 4, WF 42%). CLOSE 16:00-17:00: HRT5_05 rng_20 stoch_zone_break INV (KO FAIL: P0 -2.5k; DD 23.9k (-0.3k), luck 30 / 4, held-out 6 / 7, WF 46%); HRT5_03 rng_20 libpattern INV (KO fail; DD +0.3k); HRT5_02 (KO PASS but DD +1.5k). Nothing passes Josh's gates (KO, luck >= 27, held-out >= 8 / 8, WF above 58%): the best DD gain is 0.5k and held-out stays at 4-8 of 10. Nested over 16 cells x 4 lots: DD <= base 3/10, mean test +2.2%.


## 7. READ ON THE REAL v108 (relay 21:30Z; +4,403k / DD 23.7k / ww -16.8k)

LABELS: exact engine 1 lot (book MF1, fee in), 2023-09..2026-10 (2025-11 zeroed), IN-SAMPLE; added LINEARLY (k lots) to the exact v108 whole book (REAL v108 = Asia R454_AS_B16k_G50_75_cut15_TG + London R490_LO_LNG03_ext15tr50_x2_TG + NY AM R542_NFA_haltedNotCounting_gov_TG + NP R620_NP_NPA04x2_TG; reproduces EX-FIT +4,402k / DD 23.75k / ww -16.80k; layers not re-run): v108 = +4403k / DD 23.7k / ww -16.8k. HRT2 = pre-open 08:30-09:30 ET, HRT5 = close 16:00-17:00 ET. Knock-out = P0, P1, P2 > 0 and P1, P2 >= 60% of P0 on the exact series.

| cell | exact P0..P4 $k | KO | five-of-five | corr with the whole book on its 60 worst days | best k | income % | DD | ww | luck DD / ww of 30 | held-out score / DD | WF(a) all |
|---|---|---|---|---|---|---|---|---|---|---|---|
| HRT2_01 | +6.0 / +8.4 / +10.2 / +4.0 / -0.4 | PASS | no | +0.11 | 1 | 100.7% | 24.2k (base 23.7k) | -16.7k (base -16.8k) | 18 / 15 | 4/10, 3/10 | 54% |
| HRT2_02 | +3.8 / +4.5 / +3.0 / +7.5 / -0.2 | PASS | no | -0.07 | 1 | 100.3% | 23.7k (base 23.7k) | -15.7k (base -16.8k) | 20 / 28 | 4/10, 4/10 | 42% |
| HRT2_03 | +8.5 / +2.6 / +4.7 / -1.4 / -1.0 | fail | no | +0.27 | 1 | 100.0% | 25.1k (base 23.7k) | -19.1k (base -16.8k) | 9 / 2 | 0/10, 0/10 | 39% |
| HRT2_04 | +1.1 / +5.1 / +12.3 / +6.1 / +1.0 | PASS | yes | -0.00 | 1 | 100.2% | 27.5k (base 23.7k) | -16.6k (base -16.8k) | 1 / 19 | 3/10, 2/10 | 52% |
| HRT2_05 | +5.3 / +3.7 / +13.6 / +2.6 / +3.7 | PASS | yes | +0.26 | 1 | 100.2% | 28.2k (base 23.7k) | -16.2k (base -16.8k) | 0 / 25 | 3/10, 2/10 | 40% |
| HRT2_06 | +2.5 / -3.6 / +12.2 / +5.2 / +0.7 | fail | no | +0.06 | 1 | 100.1% | 25.2k (base 23.7k) | -17.3k (base -16.8k) | 6 / 11 | 3/10, 2/10 | 40% |
| HRT2_07 | +7.2 / +1.7 / +19.2 / +2.8 / +3.2 | fail | yes | +0.12 | 1 | 100.5% | 23.7k (base 23.7k) | -16.4k (base -16.8k) | 30 / 24 | 5/10, 4/10 | 49% |
| HRT2_08 | +8.9 / +7.0 / +2.7 / +8.3 / +9.6 | fail | yes | +0.09 | 1 | 100.8% | 24.6k (base 23.7k) | -15.2k (base -16.8k) | 4 / 30 | 6/10, 6/10 | 54% |
| HRT5_01 | -0.7 / -2.5 / +11.8 / -4.1 / -7.2 | fail | no | -0.20 | 1 | 99.8% | 23.7k (base 23.7k) | -16.9k (base -16.8k) | 29 / 13 | 4/10, 5/10 | 55% |
| HRT5_02 | +1.3 / +3.3 / +3.9 / -5.5 / -4.0 | PASS | no | +0.09 | 1 | 99.6% | 24.4k (base 23.7k) | -17.2k (base -16.8k) | 11 / 19 | 3/10, 3/10 | 36% |
| HRT5_03 | -9.6 / -5.2 / +11.8 / -14.1 / -1.8 | fail | no | -0.05 | 1 | 99.6% | 24.4k (base 23.7k) | -17.0k (base -16.8k) | 18 / 15 | 1/10, 3/10 | 37% |
| HRT5_04 | -1.3 / +4.8 / -2.9 / -0.8 / +4.7 | fail | no | -0.04 | 1 | 100.1% | 24.4k (base 23.7k) | -17.9k (base -16.8k) | 7 / 3 | 2/10, 4/10 | 37% |
| HRT5_05 | -2.5 / +3.1 / +0.8 / -3.2 / -1.1 | fail | no | -0.26 | 1 | 99.9% | 23.4k (base 23.7k) | -17.5k (base -16.8k) | 29 / 4 | 7/10, 7/10 | 43% |
| HRT5_06 | -12.5 / -9.5 / +2.8 / -12.0 / -9.9 | fail | no | -0.20 | 1 | 98.9% | 24.2k (base 23.7k) | -17.0k (base -16.8k) | 16 / 15 | 1/10, 1/10 | 28% |
| HRT5_07 | +5.6 / -3.0 / -0.8 / -4.7 / -10.6 | fail | no | -0.17 | 1 | 99.1% | 23.9k (base 23.7k) | -17.6k (base -16.8k) | 26 / 7 | 5/10, 6/10 | 42% |
| HRT5_08 | -14.4 / -6.7 / +3.6 / -12.4 / -11.9 | fail | no | -0.19 | 1 | 99.0% | 24.0k (base 23.7k) | -17.0k (base -16.8k) | 25 / 19 | 3/10, 6/10 | 42% |

NESTED over the 16 cells x 4 lots (pick the lowest-DD add at income >= 97% inside 3 blocks, read on 2): DD <= base 2/10, income >= 97% 10/10, mean test DD change +3.2%; picks HRT2_08 x1, HRT2_07 x1, HRT2_08 x1, HRT2_07 x1, HRT2_08 x1, HRT5_01 x1, HRT2_07 x1, HRT2_08 x1, HRT5_04 x1, HRT5_01 x1

Not landed yet: 

On the real v108 none of the three requested cells helps: HRT2_04 (KO pass, five-of-five): DD 27.5k (+3.8k), luck 1 / 19, held-out 3 / 2; HRT2_07 (KO fail): DD 23.7k (flat), ww -16.4k (+0.4k), luck 30 / 24, held-out 5 / 4, WF 49%; HRT5_05 (KO fail, exact P0 -2.5k): DD 23.4k (-0.3k), luck 29 / 4, held-out 7 / 7, WF 43%. Nested over 16 x 4 lots DD <= base 2/10. v108 ENTRY-TIME TABLE (910 days, 21,173 entries, 15-minute ET blocks): ZERO-ENTRY blocks = 18:00-18:15 (the Asia 15-minute open delay), 08:30-09:30, 16:00-17:00 (17:00-18:00 = CME halt); thin: 18:45-19:00 (54 entries); every other 15-minute block has >= 90 entries; negative-net blocks (covered but losing): 01:45, 06:15, 07:15, 14:15, 14:30, 14:45. So the only NEW empty window beyond pre-open / close is 18:00-18:15 ET: searched now (session code 0 with an entry-time window 18:00-18:15, same no-L2 ladP population, fades included).

## 8. Window 18:00-18:15 ET (Asia 15-minute open delay), exact read on the real v108

Base: v108 (+4,403k / DD 23.7k / ww -16.8k). All 126 rows landed. Exact 1-lot series added linearly, in-sample, layers not re-run.

| cell | exact P0..P4 $k | KO | five-of-five | best k | DD | ww | luck DD / ww of 30 | held-out score / DD | WF |
|---|---|---|---|---|---|---|---|---|---|
| HRW_01 | -0.6 / +7.7 / -1.2 / +10.4 / +7.2 | fail | no | 1 | 24.9k | -15.6k | 6 / 25 | 3/10, 3/10 | 45% |
| HRW_02 | -6.7 / +6.2 / -3.0 / +10.4 / -1.1 | fail | no | 1 | 24.0k | -17.4k | 24 / 7 | 3/10, 3/10 | 43% |
| HRW_03 | +2.6 / +4.1 / -3.5 / -1.2 / +4.0 | fail | no | 1 | 23.7k | -15.4k | 26 / 26 | 5/10, 7/10 | 42% |

Nested over 3 cells x 4 lots: DD <= base in 2/10 splits, mean test DD change +2.1%. No cell passes the gates. Tape P0 for HRW_01 was +13.7k; exact P0 is -0.6k.
