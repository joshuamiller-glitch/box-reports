# EX_V110_FADES (EX-NYPM, 4 Dec 2026, relay 23:40Z item B): new no-L2 books / fades on v110 (status page, partial)

Base v110 = Asia R454 B16k G50_75 cut15 + London R490 LNG03 ext15tr50 x2 + NY AM TL3_EXF_R800_NY_v110_TG (v108 + NK2 x1 tr50k50 + NMU10 x1, not counted by chop (a), not halved, not governed, inside the stack stop) + NY PM TL3_EXN_NP100_ADD_NPA04x2_TG: +4,592k / DD 23.25k / ww -16.21k / wd -22.2k. Candidates = exact 1-lot sets on EX-GATE's tape chain (clones of the NFA hooks): added linearly to v110 at 1 / 2 / 3 / 4 lots (income >= 97%, best DD + ww gain). For NY AM adds the as-coded layer spec is applied in the exact grafts (TL3_EXN_V110_*: outside the lots / governor / chop-count lists, inside the stack loss stop at 1,309.1 per lot; linear add = the same spec because the add carries no layer effect except the stack stop, which never fired).

## SELECTION COUNT (honest)
Tape-chain cells with >= 30 trades after filters (not the raw grid): FAM (NY AM windows W1 / NYAM / W3) 17,620; NFW (widened NFA family) 2,566; FAMP (NY PM windows NPW1 / NPW2 / NPW3 / NPALL) 21,946: 42,132 in all. Survivors on the chain's net: per window 42 to 85 pass the P0..P2 knock-out with P3, P4 > 0 (about 5% would pass by chance at this scale). Exact sets run: NY AM 24 cells (FAM_01..24), NY PM 13 cells (FAMP_01..13, landing). One cell per family and window was chosen by the chain's score: the gates below are on exact series but the pick is a small, partly chance-driven subset: treat the best rows as candidates, the forward weeks decide.

## NY AM: exact 1-lot sets (FAM_01..24) on v110
| set | cell | months | own 1-lot H0..H4 ($k) | own KO 05-01 / 05-13 | best add (lots): income / DD / ww | held-out | luck | WF | KO of the add 05-01 / 05-13 |
|---|---|---|---|---|---|---|---|---|---|
| FAM_10 | time_m_30_barnative_absorb_absorb_len50dz1.5prog0.5_WIT_hma_turn_e_t60 | 42 | +9.3 / +8.0 / +9.6 / +7.6 / +9.3 | PASS / PASS | x3: +4726k / 23.2k / -15.4k | 7/10, 7/10 | 28/30 | 67 / 69 / 69% | PASS / PASS |
| FAM_24 | time_m_2_structure_breakout_fail_n20buf0.5_INV_dlt_e_t60_s60_T60_W1 | 42 | +2.5 / +4.9 / +8.4 / +14.3 / +15.2 | PASS / PASS | x1: +4645k / 23.0k / -16.1k | 10/10, 10/10 | 30/30 | 69 / 65 / 69% | PASS / PASS |
| FAM_04 | absorb m30 NYAM | 42 | +15.4 / +29.9 / +20.5 / +8.9 / +1.0 | PASS / PASS | x1: +4674k / 23.0k / -16.8k | 10/10, 10/10 | 28/30 | 81 / 81 / 69% | PASS / PASS |
| FAM_08 | pd_reject m15 W3 | 42 | +4.8 / -1.2 / +3.2 / +10.4 / +10.9 | FAIL / FAIL | x1: +4610k / 23.3k / -16.7k | 10/10, 9/10 | 19/30 | 51 / 38 / 31% | FAIL / FAIL |
| FAM_09 | bollinger n30 m15 W3 | 42 | +6.0 / +4.1 / +11.2 / +13.7 / -4.9 | PASS / PASS | x1: +4623k / 23.9k / -16.2k | 5/10, 4/10 | 13/30 | 49 / 65 / 69% | PASS / PASS |
| FAM_18 | time_m_2_manual_sesslevel_london_reject_buf0.25_INV_bare_e_t60_s60_T60 | 42 | +7.4 / -0.1 / +7.5 / +23.1 / -0.7 | FAIL / FAIL | x1: +4622k / 24.1k / -17.0k | 7/10, 6/10 | 13/30 | 48 / 42 / 46% | FAIL / FAIL |
| FAM_01 | round_reject m5 W1 | 42 | +23.4 / +7.9 / +10.5 / +5.2 / +21.4 | FAIL / FAIL | x1: +4666k / 24.6k / -17.2k | 1/10, 1/10 | 14/30 | 36 / 35 / 46% | FAIL / FAIL |
| FAM_17 | time_m_30_barnative_avwap_fade_anchordayk1.5_INV_bare_e_t120_s120_T0_N | 42 | +1.5 / +14.6 / +2.6 / +7.7 / -0.5 | PASS / PASS | x1: +4620k / 25.3k / -16.6k | 3/10, 3/10 | 14/30 | 30 / 23 / 31% | PASS / PASS |
| FAM_19 | time_m_5_structure_level_round_reject_grid100buf0.25_INV_hma_turn_e_t1 | 42 | +10.7 / +12.7 / -2.5 / +21.5 / +11.1 | FAIL / FAIL | x1: +4637k / 25.2k / -17.0k | 1/10, 1/10 | 16/30 | 34 / 50 / 62% | FAIL / FAIL |
| FAM_13 | time_m_5_bands_bollinger_fade_n10k2.5_INV_dlt_e_t120_s120_T0_NYAM | 42 | +11.8 / +17.7 / +7.5 / +25.9 / +17.6 | PASS / PASS | x1: +4660k / 24.0k / -18.9k | 7/10, 5/10 | 15/30 | 51 / 46 / 46% | PASS / PASS |
| FAM_22 | time_m_2_structure_breakout_fail2_n20buf0.25_INV_bare_e_t120_s120_T0_N | 42 | +5.3 / +25.9 / -0.6 / +30.5 / +45.2 | FAIL / PASS | x1: +4682k / 26.1k / -18.4k | 6/10, 1/10 | 13/30 | 45 / 31 / 38% | FAIL / PASS |
| FAM_23 | time_m_30_structure_libpattern_rangeexp_k3.0_WIT_bare_e_t120_s120_T0_W | 42 | +19.0 / +8.8 / +4.5 / +25.4 / -0.1 | FAIL / FAIL | x1: +4654k / 26.5k / -18.4k | 2/10, 2/10 | 8/30 | 34 / 46 / 46% | FAIL / FAIL |
| FAM_06 | gaps_reject m2 NYAM | 42 | +25.2 / +36.5 / +17.7 / +33.7 / +13.8 | PASS / PASS | x1: +4719k / 28.1k / -17.0k | 3/10, 2/10 | 2/30 | 43 / 54 / 38% | PASS / PASS |
| FAM_12 | time_m_2_levels_gaps_reject_tol0.5confclose_WIT_hma_turn_e_t120_s120_T | 42 | +17.6 / +34.0 / +18.0 / +34.7 / +19.5 | PASS / PASS | x1: +4714k / 28.1k / -17.0k | 2/10, 0/10 | 4/30 | 36 / 42 / 23% | PASS / PASS |
| FAM_05 | fail2 n80 m2 NYAM | 42 | +10.7 / +26.5 / +4.0 / +28.7 / +20.9 | FAIL / PASS | x1: +4675k / 27.1k / -18.6k | 1/10, 0/10 | 4/30 | 31 / 15 / 15% | FAIL / PASS |
| FAM_20 | time_m_2_structure_breakout_fail2_n80buf0.25_INV_bare_e_t120_s120_T0_W | 42 | +4.8 / +26.4 / +0.8 / +24.8 / +17.2 | FAIL / PASS | x1: +4659k / 27.1k / -18.6k | 1/10, 0/10 | 2/30 | 28 / 19 / 15% | FAIL / PASS |
| FAM_15 | time_m_2_structure_libpattern_nr_n7_WIT_hma_turn_e_t120_s120_T0_W1 | 42 | -4.2 / +24.1 / +10.8 / +35.7 / +17.1 | FAIL / FAIL | x1: +4639k / 27.8k / -18.2k | 0/10, 0/10 | 15/30 | 27 / 38 / 31% | FAIL / FAIL |
| FAM_02 | bollinger_fade_native m2 W1 | 42 | +28.9 / +33.8 / +21.5 / +57.6 / +18.1 | PASS / FAIL | x1: +4761k / 27.1k / -20.0k | 0/10, 0/10 | 11/30 | 28 / 8 / 15% | PASS / FAIL |
| FAM_14 | time_m_2_bands_bollinger_fade_n10k2.0_INV_hma_turn_e_t120_s120_T0_W1 | 42 | +28.9 / +33.8 / +21.5 / +57.6 / +18.1 | PASS / FAIL | x1: +4761k / 27.1k / -20.0k | 0/10, 0/10 | 11/30 | 28 / 8 / 15% | PASS / FAIL |
| FAM_03 | rangeexp m5 W1 | 42 | +16.3 / +52.7 / +6.5 / +15.6 / +15.7 | FAIL / PASS | x1: +4721k / 28.8k / -18.5k | 5/10, 0/10 | 4/30 | 39 / 54 / 54% | FAIL / PASS |
| FAM_11 | time_m_5_structure_libpattern_rangeexp_k2.0_INV_hma_turn_e_t120_s120_T | 42 | +19.4 / +47.6 / +8.8 / +14.8 / +15.4 | FAIL / PASS | x1: +4721k / 28.8k / -18.5k | 6/10, 0/10 | 4/30 | 40 / 54 / 54% | FAIL / PASS |
| FAM_16 | time_m_2_bands_bollinger_fade_native_clk40k2.5_INV_hma_turn_e_t120_s12 | 42 | +2.5 / +27.3 / +4.3 / +57.1 / +21.7 | PASS / FAIL | x1: +4698k / 27.6k / -20.4k | 1/10, 1/10 | 10/30 | 27 / 12 / 0% | PASS / FAIL |
| FAM_21 | time_m_2_bands_bollinger_fade_native_clk40k2.5_INV_hma_turn_e_t120_s12 | 42 | -3.9 / +19.7 / +2.5 / +55.0 / +9.5 | FAIL / FAIL | x1: +4667k / 28.3k / -20.4k | 1/10, 1/10 | 14/30 | 21 / 8 / 0% | FAIL / FAIL |

BEST 3 NY AM (all gates pass: held-out >= 7/10, luck >= 28/30, WF >= 58%, knock-out PASS at both boundaries on the add and on the own series):
1. FAM_04 = absorption, time_m_30, window 09:30-12:00, WITH, filter bare, e_t120_s120_T0, 1 lot: +4,674k (+82k) / DD 23.0k (-0.25k) / ww -16.8k / held-out 10/10 and 10/10 / luck 28/30 / WF 81 / 81 / 69% / own 1-lot H0..H4 +15.4 / +29.9 / +20.5 / +8.9 / +1.0k.
2. FAM_24 = failed breakout n20 buf0.5 INV, time_m_2, filter dlt, bracket e_t60_s60_T60, window 09:30-10:30, 1 lot: +4,645k (+53k) / DD 23.0k (-0.25k) / ww -16.1k (+0.1k) / held-out 10/10 and 10/10 / luck 30/30 / WF 69 / 65 / 69% / own +2.5 / +4.9 / +8.4 / +14.3 / +15.2k (a small book: 1-lot H0 +2.5k).
3. FAM_10 = absorption, time_m_30, window 09:30-12:00, WITH, filter hma_turn, e_t60_s60_T60, 3 lots: +4,726k (+134k) / DD 23.2k (-0.05k) / ww -15.4k (+0.8k) / held-out 7/10 and 7/10 / luck 28/30 / WF 67 / 69 / 69% / own +9.3 / +8.0 / +9.6 / +7.6 / +9.3k (flat across all five periods).
Others: FAM_09 (W3 bollinger) KO pass but luck 13; FAM_13 (bollinger fade n10 k2.5 INV dlt) KO pass, DD 24.0k, luck 15; FAM_02 / 14 / 06 / 12 / 03 / 11 income books (+4,698k to +4,761k) with DD 27.1k to 28.8k and held-out 0 to 3/10; FAM_08 / 01 / 18 / 19 / 22 / 23 / 15 / 20 / 05 / 21 fail the knock-out or luck. All three best rows are absorption / failed-breakout (exhaustion-type) cells: the gap-fill / reclaim / ORB / round-number families give income at DD cost, not DD relief.
Exact grafts of the three with the as-coded layer spec are queued: TL3_EXN_V110_FAM04_x1_TG, TL3_EXN_V110_FAM24_x1_TG, TL3_EXN_V110_FAM10_x3_TG (111 rows).

## NY PM: tape screen done, exact sets landing (FAMP_01..13)
Chain screen (autopilot/session_proc/FAMP_family_summary_screen.csv): per window KO + P3, P4 > 0: NPW1 46, NPW2 65, NPW3 42, NPALL 73 of 21,946 cells. Best by chain score per window: NPW1 failed-breakout fail_native m15 60-min INV bare (n 373), anchored-VWAP fade m2 hma (n 358), absorption m2 (n 449); NPW2 opening-range (ORB) INV m15 / m30 (n 345 to 447), libpattern pin INV m2; NPW3 absorb exhaust m15 len20 / len50 INV (n 172 / 232), round reject; NPALL ORB or_min60 INV m30 (n 685), va_fade m2 (n 208), pin m15 k3 (n 151). Exact gates on v110 (NY PM adds go through the NY PM stack caps and day halts): pending the 546 FAMP rows.

## RECONCILIATION: FAM_04 on v102c (DD 29.6k) vs v110 (DD 23.0k) (4 Dec, EX-NYPM)
SAME CELL, SAME SERIES: TL3_HF_FAM_04 = absorb len50 dz2.0 prog0.5, WITH, bare, e_t120_s120_T0, time_m_30, window 09:30-12:00 (one exact 1-lot series, +81.7k income and its own DD 11.7k in both pages; the v102c page added +82k, the v110 page +82k). Same lots (1), same linear add, no layer difference (a linear add of the exact series has none; the exact graft is separate and queued). What changes is the BASE: v102c's deepest episode is 2026-03-23..03-30 (DD 27.82k) and FAM_04 lost 1.8k inside it, so the add made it 29.58k; v110's deepest episode is 2025-12-08..12-10 (DD 23.25k, v110 has NFA / NK2 / NMU10 / LNG03 / NPA04 so the March 2026 episode is no longer the worst) and FAM_04 made +1.6k inside it; with FAM_04 the book's worst drawdown becomes 2024-04-11..15 at 22.97k. Both numbers are right for their bases. The lesson: the DD effect of a 1-lot add of FAM_04 is -0.25k to +1.8k depending on which episode is the base's deepest one; it is not a stable DD book (the +82k income is). The held-out / luck columns also moved (5/4, luck 0 on v102c vs 10/10, luck 28 on v110) for the same reason (the base series differ: the date-shifted placebo and the half-year pick compare against a different drawdown profile).

## FORWARD 11-16..12-02 of the three NY AM grafts (EX-GATE, 23:42Z; exact forward sets TL3_FW2_V110_<FAM04_x1|FAM24_x1|FAM10_x3>_TG = v108 composition with NY AM = R800 v110 forward set + the new stream MF70; 13 days, one regime, net after fees)
| set | forward MF70 events | net | DD | delta vs v110 (+16,572 / DD 14,856 / worst day -11,915) |
|---|---|---|---|---|
| FAM04 x1 | 4 | +12,023 | 17,141 | -4,549 |
| FAM24 x1 | 7 | +15,463 | 14,771 | -1,109 |
| FAM10 x3 | 2 | +16,733 | 17,086 | +161 |
On the 13 forward days FAM04 and FAM24 LOSE against v110, and FAM10 x3 is flat on net and raises DD by 2.2k (2 events at 3 lots). Daily series /mnt/l2/l2vast/_fwd1116/fwd_v110_V110_<...>_daily.csv. 13 days is a short window; the in-sample gains (DD -0.05k to -0.25k) were marginal, and the forward does not support any of the three: label, not a gate.

## FULL STACK ON THE EXACT NY AM GRAFTS (23:47Z; TL3_EXN_V110_FAM04_x1 / FAM24_x1 / FAM10_x3, 37 of 37 months; layer spec as coded: outside lots / governor / chop-count lists, inside the stack stop; code/nypm/v110_stack.py; ladders partly landed)
| graft | months | income | DD | ww | wd | held-out | luck | WF | 60 worst days delta | KO 05-01 / 05-13 |
|---|---|---|---|---|---|---|---|---|---|---|
| FAM_04 x1 absorb m30 09:30-12:00 | 37 | +4683k | 22.97k | -16.79k | -21.9k | 7/10, 7/10 | 30/30 | 79 / 73 / 54% | +7.0k | PASS / PASS |
| FAM_24 x1 failed-breakout n20 INV m2 09:30-10:30 | 37 | +4644k | 22.97k | -16.08k | -22.2k | 10/10, 10/10 | 30/30 | 64 / 54 / 46% | +4.9k | FAIL / PASS |
| FAM_10 x3 absorb m30 hma t60 09:30-12:00 | 37 | +4714k | 23.18k | -15.70k | -21.7k | 7/10, 7/10 | 29/30 | 75 / 81 / 77% | +8.2k | PASS / PASS |

## single-day / episode breadth (with = graft, without = v110)
| rule (with vs without) | DD gain (+ = rule lowers DD) | ww change | income change | gain left after the 1 most important day | after the 3 most important days | the 3 days carrying the gain | episodes (10 deepest of the without book) changed by >= 0.2k | top-episode share of the gain |
|---|---|---|---|---|---|---|---|---|
| FAM_04 x1 absorb m30 09:30-12:00 | +0.28k | -0.58k | +2.0% | +0.28k | +0.28k | 2023-09-07 (-0.2k); 2023-09-15 (-0.1k); 2023-09-21 (+0.3k) | 6 of 10 (5 better, 1 worse) | 33% |
| FAM_24 x1 failed-breakout n20 INV m2 09:30-10:30 | +0.28k | +0.13k | +1.1% | +0.00k | +0.00k | 2025-12-09 (+0.7k); 2023-09-05 (+0.0k); 2023-09-06 (+0.9k) | 5 of 10 (5 better, 0 worse) | 53% |
| FAM_10 x3 absorb m30 hma t60 09:30-12:00 | +0.07k | +0.51k | +2.6% | +0.00k | +0.00k | 2025-12-10 (+2.4k); 2023-09-07 (-2.4k); 2023-09-14 (-2.4k) | 5 of 10 (4 better, 1 worse) | 35% |

NESTED among the grafts vs v110: picked 8/10; test DD <= v110 3; income >= 97% 8; mean test DD +1.6%; picks ['FAM_04', 'FAM_10', 'FAM_24']

## LADDER (v110 sessions at x k: Asia R490_AS_v105_L, London R490_LO_LNG03ext_L, NP R520_NP_NPA04_L; NY AM = R800L ladder for v110 and V110L ladders for the grafts)
  v110                                             x2 DD 47.5k ww -31.9k wd -47.5k | x3 DD 69.0k ww -48.3k wd -68.9k | x5 DD 116.4k ww -80.2k wd -116.4k
  FAM_04 x1 absorb m30 09:30-12:00                 x2 DD 47.5k ww -32.5k wd -47.5k | x3 not landed | x5 not landed
  FAM_24 x1 failed-breakout n20 INV m2 09:30-10:30 x2 not landed | x3 not landed | x5 not landed
  FAM_10 x3 absorb m30 hma t60 09:30-12:00         x2 not landed | x3 not landed | x5 not landed

Reading (exact grafts, v110 +4,592k / DD 23.25k / ww -16.21k / wd -22.2k): the linear screen holds closely (FAM_04 +4,683k / DD 22.97k; FAM_24 +4,644k / 22.97k; FAM_10 x3 +4,714k / 23.18k). The DD gain is +0.28k / +0.28k / +0.07k: marginal. Breadth: FAM_04's gain survives removing its three most important days (+0.28k left, 6 of the 10 deepest episodes changed, 5 better, 1 worse, top episode 33%) but its worst week gets 0.58k WORSE; FAM_24's and FAM_10's DD gains are single-day (0.00k left after the top day: 2025-12-09 +0.7k / 2025-12-10 +2.4k). Worst day: FAM_04 -21.9k (+0.3k), FAM_10 x3 -21.7k (+0.5k, the best), FAM_24 unchanged -22.2k; on v110's 60 worst days all three are positive (+7.0k / +4.9k / +8.2k). Held-out 7/7, 10/10, 7/7; luck 30 / 30 / 29; WF 79 / 73 / 54, 64 / 54 / 46, 75 / 81 / 77. Nested over the three grafts: picked in 8 of 10 splits, test DD <= v110 in only 3. Forward (EX-GATE, 13 days): -4.5k / -1.1k / +0.2k (DD +2.3k to +2.2k for FAM_04 / FAM_10). FAM_04 x2 ladder: DD 47.5k (v110 47.5k), ww -32.5k (v110 -31.9k): no change. x3 / x5 ladders and the NY PM exact grafts still landing.

## LADDERS x2 / x3 / x5 OF THE NY AM GRAFTS (EX-NYPM 00:34Z; all 333 V110L rows landed; the other sessions' pieces are EX-FIT's v110 ladder sets; base = v110 with the R800L NY AM ladder, whose worst day -47.5k / -68.9k / -116.4k differs from the lead's 'v110-with-NFA-fix' ladder -43.8k / -66.6k / -110.4k: grafts were built on R800 (NFA inside the chop lots list); the deltas below are against the same ladder)
## LADDER (v110 sessions at x k: Asia R490_AS_v105_L, London R490_LO_LNG03ext_L, NP R520_NP_NPA04_L; NY AM = R800L ladder for v110 and V110L ladders for the grafts)
  v110                                             x2 DD 47.5k ww -31.9k wd -47.5k | x3 DD 69.0k ww -48.3k wd -68.9k | x5 DD 116.4k ww -80.2k wd -116.4k
  FAM_04 x1 absorb m30 09:30-12:00                 x2 DD 47.5k ww -32.5k wd -47.5k | x3 DD 70.2k ww -49.5k wd -68.9k | x5 DD 116.5k ww -82.0k wd -116.4k
  FAM_24 x1 failed-breakout n20 INV m2 09:30-10:30 x2 DD 47.5k ww -30.7k wd -47.5k | x3 DD 68.9k ww -46.0k wd -68.9k | x5 DD 116.4k ww -76.7k wd -116.4k
  FAM_10 x3 absorb m30 hma t60 09:30-12:00         x2 DD 47.5k ww -31.1k wd -47.5k | x3 DD 69.6k ww -47.1k wd -68.9k | x5 DD 116.4k ww -78.2k wd -116.4k

WORST DAY AT x3 / x5: NO graft lowers it: -68.9k / -116.4k for v110 and for all three grafts (the worst day is not a NY AM day in the ladder). Worst week: FAM_24 is better (x3 -46.0k vs -48.3k, x5 -76.7k vs -80.2k: +2.3k / +3.5k), FAM_10 x3 better (+1.2k / +2.0k), FAM_04 worse (-1.2k / -1.8k). DD x3 / x5: FAM_24 68.9k / 116.4k (-0.1k / 0.0k), FAM_10 69.6k / 116.4k (+0.6k / 0.0k), FAM_04 70.2k / 116.5k (+1.2k / +0.1k).

## NY PM EXACT GRAFTS ON v110 (TL3_EXN_V110P_<FAMP07|08|06>_x1_TG: the NP set + the new 1-lot stream MF70 inside the NY PM stack caps AND the day-halt hooks, as the NP set runs them)
| NY PM exact graft | months | income | DD | ww | wd | held-out | luck | WF | 60 worst days | KO 05-01 / 05-13 |
|---|---|---|---|---|---|---|---|---|---|---|
| FAMP_07 exhaust m15 len20 INV 15:00-16:00 x1 | 37 | +4552k | 24.83k | -16.23k | -23.1k | 3/10, 3/10 | 12/30 | 54 / 58 / 31% | +1.7k | FAIL / FAIL |
| FAMP_08 exhaust m15 len50 INV 15:00-16:00 x1 | 37 | +4557k | 24.83k | -15.61k | -23.1k | 3/10, 3/10 | 14/30 | 46 / 58 / 31% | +1.1k | FAIL / FAIL |
| FAMP_06 fail_native m5 30 buf.5 INV 13:30-15:00 x1 | 37 | +4584k | 24.83k | -15.33k | -23.1k | 3/10, 3/10 | 13/30 | 51 / 54 / 23% | -0.1k | FAIL / FAIL |
| rule (with vs without) | DD gain (+ = rule lowers DD) | ww change | income change | gain left after the 1 most important day | after the 3 most important days | the 3 days carrying the gain | episodes (10 deepest of the without book) changed by >= 0.2k | top-episode share of the gain |
|---|---|---|---|---|---|---|---|---|
| FAMP_07 exhaust m15 len20 INV 15:00-16:00 x1 | -1.58k | -0.02k | -0.9% | -1.58k | -1.58k | 2023-09-05 (-0.2k); 2023-09-14 (+0.3k); 2023-09-15 (+0.3k) | 8 of 10 (4 better, 4 worse) | 56% |
| FAMP_08 exhaust m15 len50 INV 15:00-16:00 x1 | -1.58k | +0.60k | -0.8% | -1.58k | -1.58k | 2023-09-05 (-0.2k); 2023-09-14 (+0.3k); 2023-09-15 (+0.3k) | 8 of 10 (4 better, 4 worse) | 59% |
| FAMP_06 fail_native m5 30 buf.5 INV 13:30-15:00 x1 | -1.58k | +0.88k | -0.2% | -1.58k | -1.58k | 2023-09-15 (-0.3k); 2023-09-20 (-2.3k); 2023-09-22 (+0.2k) | 9 of 10 (4 better, 5 worse) | 67% |

NY PM exact result: all three add 1-lot books to the NY PM day-halt stack and ALL THREE show the same DD 24.83k (+1.58k) and income -35k to -40k (vs +12k to +43k linear): the mechanism found earlier: the stack halt compares the governed day P&L with -Y x the CHECKING book's lots, so a 1-lot book in the stack list makes the shared halt fire at -6,000 and blocks the 4 to 6 lot books (BOND, DOW, NPA02, NPA04) for the day: the add costs the host book far more than it earns. The linear screen cannot see this. A variant with the new book OUTSIDE the day-halt hooks (TL3_EXN_V110Q_<FAMP07|08|06>_x1_TG, 111 rows) is queued: it measures the cells themselves. Verdict until it lands: no NY PM fade add can sit inside the NY PM day-halt stack at 1 lot.

## FIX BASE (EX-FIT R830_A: NFA out of the chop lots list) LADDERS AND THE NY PM GRAFTS OUTSIDE THE DAY-HALT HOOKS (00:54Z; sets TL3_EXN_V830_<F04|F24|F10>_TG and _L2 / _L3 / _L5 (444 rows) and TL3_EXN_V110Q_<FAMP07|08|06>_x1_TG (111 rows), all landed)

### NY AM grafts on the fix base: ladders (v110-fix reproduces the lead's -43.8k / -66.6k / -110.4k worst day at x2 / x3 / x5 and DD 46.5k / 69.0k / 114.8k)
  v110                                             x2 DD 46.5k ww -31.9k wd -43.8k | x3 DD 69.0k ww -48.3k wd -66.6k | x5 DD 114.8k ww -80.2k wd -110.4k
  FAM_04 x1 absorb m30 09:30-12:00                 x2 DD 47.1k ww -32.5k wd -43.4k | x3 DD 70.2k ww -49.5k wd -65.9k | x5 DD 116.5k ww -82.0k wd -109.3k
  FAM_24 x1 failed-breakout n20 INV m2 09:30-10:30 x2 DD 46.5k ww -30.7k wd -43.8k | x3 DD 68.9k ww -46.0k wd -66.6k | x5 DD 114.6k ww -76.7k wd -110.4k
  FAM_10 x3 absorb m30 hma t60 09:30-12:00         x2 DD 46.5k ww -31.1k wd -42.8k | x3 DD 69.6k ww -47.1k wd -64.1k | x5 DD 115.6k ww -78.2k wd -106.9k

WORST DAY ON THE FIX BASE: FAM_10 x3 lowers it at every scale: x2 -42.8k (+1.0k), x3 -64.1k (+2.5k), x5 -106.9k (+3.5k), with worst week x3 -47.1k (+1.2k), x5 -78.2k (+2.0k) but DD x3 69.6k (+0.6k), x5 115.6k (+0.8k): the one graft that cuts the worst day at x3 / x5. FAM_04 x1: worst day x3 -65.9k (+0.7k), x5 -109.3k (+1.1k) but DD +1.2k / +1.7k and worst week worse (-1.2k / -1.8k). FAM_24 x1: worst day unchanged (-66.6k / -110.4k), worst week better (+2.3k / +3.5k), DD x3 68.9k (-0.1k), x5 114.6k (-0.2k): neutral. All three keep the new book outside lots / governor / count lists, inside the stack stop. The x1 rows are unchanged by the fix (NFA is inert at 1 lot).

### NY PM grafts OUTSIDE the day-halt hooks (the new 1-lot book out of the stack-halt list so the smallest-book trigger does not fire)
| NY PM exact graft | months | income | DD | ww | wd | held-out | luck | WF | 60 worst days | KO 05-01 / 05-13 |
|---|---|---|---|---|---|---|---|---|---|---|
| FAMP_07 exhaust m15 len20 INV 15:00-16:00 x1 | 37 | +4611k | 22.97k | -16.23k | -22.2k | 7/10, 7/10 | 30/30 | 60 / 73 / 69% | +5.6k | PASS / PASS |
| FAMP_08 exhaust m15 len50 INV 15:00-16:00 x1 | 37 | +4619k | 23.21k | -15.61k | -22.2k | 7/10, 7/10 | 29/30 | 66 / 73 / 69% | +4.7k | PASS / PASS |
| FAMP_06 fail_native m5 30 buf.5 INV 13:30-15:00 x1 | 37 | +4643k | 23.02k | -16.59k | -22.2k | 10/10, 10/10 | 29/30 | 55 / 54 / 38% | -0.9k | PASS / PASS |
| rule (with vs without) | DD gain (+ = rule lowers DD) | ww change | income change | gain left after the 1 most important day | after the 3 most important days | the 3 days carrying the gain | episodes (10 deepest of the without book) changed by >= 0.2k | top-episode share of the gain |
|---|---|---|---|---|---|---|---|---|
| FAMP_07 exhaust m15 len20 INV 15:00-16:00 x1 | +0.28k | -0.02k | +0.4% | +0.00k | +0.00k | 2025-12-10 (+0.7k); 2023-09-05 (-0.2k); 2023-09-14 (+0.3k) | 4 of 10 (3 better, 1 worse) | 37% |
| FAMP_08 exhaust m15 len50 INV 15:00-16:00 x1 | +0.05k | +0.60k | +0.6% | -0.12k | -0.12k | 2024-06-25 (+0.2k); 2023-09-05 (-0.2k); 2023-09-14 (+0.3k) | 5 of 10 (3 better, 2 worse) | 39% |
| FAMP_06 fail_native m5 30 buf.5 INV 13:30-15:00 x1 | +0.24k | -0.38k | +1.1% | +0.00k | +0.00k | 2025-12-09 (+0.2k); 2023-09-15 (-0.3k); 2023-09-20 (-2.3k) | 5 of 10 (3 better, 2 worse) | 54% |

NY PM best 3 (exact, new book outside the day-halt hooks, inside the NY PM stack caps): (1) FAMP_07 exhaustion m15 len20 INV 15:00-16:00 x1: +4,611k (+19k), DD 22.97k (-0.28k), ww -16.23k, wd -22.2k, held-out 7/10 and 7/10, luck 30/30, WF 60 / 73 / 69%, knock-out PASS both, 60 worst days +5.6k; the DD gain is single-day (2025-12-10 +0.7k, 0.00k left). (2) FAMP_08 exhaustion m15 len50 INV 15:00-16:00 x1: +4,619k (+27k), DD 23.21k (-0.04k), ww -15.61k (+0.6k), held-out 7/10, 7/10, luck 29/30, WF 66 / 73 / 69%, KO PASS both, 60 worst days +4.7k. (3) FAMP_06 failed breakout (native 30 min) m5 INV 13:30-15:00 x1: +4,643k (+51k), DD 23.02k (-0.23k), ww -16.59k (worse 0.4k), held-out 10/10, 10/10, luck 29/30, WF 55 / 54 / 38%, KO PASS both. NY PM selection count: 21,946 chain cells, 13 built exact (FAMP_01..13, 515 of 546 months landed; the three above are complete). Inside the NY PM day-halt stack the same three cost +1.58k DD and 35 to 40k income (the smallest-book trigger): to use them the new book must be held OUTSIDE the stack-halt hooks (layer spec for the relay).
Verdicts: NY AM: FAM_10 x3 is the only graft that cuts the worst day at x3 / x5 on the fix base (-2.5k / -3.5k) at a DD cost of +0.6k / +0.8k; FAM_24 helps the worst week only; FAM_04 not recommended (DD and worst week worse). NY PM: all three are small positive books outside the halt hooks; none lowers DD beyond a single day.

## FORWARD 11-16..12-02 of the fix-base NY AM grafts and the NY PM grafts outside the day-halt hooks (EX-GATE, 01:04Z; v110 composition, 13 days, one regime; v110 +16,572 / DD 14,856 / worst day -11,915)
| set | net | DD | worst day | delta vs v110 |
|---|---|---|---|---|
| V830 F10 (NY AM, FAM_10 x3) | +16,733 | 17,086 | -11,915 | +161 |
| V830 F24 (NY AM, FAM_24 x1) | +15,463 | 14,771 | -11,915 | -1,109 |
| V110Q FAMP07 x1 (NY PM) | +17,767 | 14,856 | -11,915 | +1,195 |
| V110Q FAMP08 x1 (NY PM) | +17,767 | 14,856 | -11,915 | +1,195 |
| V110Q FAMP06 x1 (NY PM) | +14,232 | 17,196 | -12,564 | -2,340 |
Reading: the fix base changes nothing in these 13 days (F10 / F24 equal the earlier V110 graft runs); FAM_10 x3 forward is flat on net and raises DD by 2.2k (2 events at 3 lots), so the worst-day gain at x3 / x5 in history has no forward support; FAMP_07 / FAMP_08 each add one forward trade (+1.2k, DD unchanged, worst day unchanged); FAMP_06 loses. Forward MF70 streams hold 1 to 7 events: label, not a gate.

## NY PM TABLE WITH THE CLEANED SETS (03:08Z; EX-GATE replaced FAMP_01 / 02 / 03 / 11 / 13 by TL3_HF_FAMPC_<nn> because the originals hit the FAKE FILL guard (UWTime exits in holiday tape gaps; the offending events dropped); FAMP_04..10 and 12 unchanged; linear add on v110, code/nypm/v110_famp2.py)
| set | cell | months | own 1-lot H0..H4 ($k) | own KO 05-01 / 05-13 | best add (lots): income / DD / ww | held-out | luck | WF | KO of the add 05-01 / 05-13 |
|---|---|---|---|---|---|---|---|---|---|
| FAMP_08 | time_m_15_barnative_absorb_exhaust_len50dz2.0_INV_bare_e_t60_s60_T60_NPW3 | 42 | +5.5 / +3.2 / +7.5 / -2.5 / +1.7 | FAIL / FAIL | x1: +4607k / 23.2k / -15.6k | 7/10, 7/10 | 29/30 | 61 / 73 / 69% | FAIL / FAIL |
| FAMP_07 | time_m_15_barnative_absorb_exhaust_len20dz2.0_INV_bare_e_t60_s60_T60_NPW3 | 42 | +5.5 / +3.3 / +4.9 / -2.1 / +2.3 | PASS / PASS | x1: +4604k / 23.0k / -16.2k | 7/10, 7/10 | 30/30 | 60 / 73 / 69% | PASS / PASS |
| FAMP_06 | time_m_5_structure_breakout_fail_native_minutes30buf0.5_INV_bare_e_t120_s120_T0_ | 42 | +0.7 / +14.9 / +4.1 / +0.1 / +1.5 | PASS / FAIL | x1: +4622k / 23.0k / -16.6k | 10/10, 10/10 | 30/30 | 52 / 50 / 38% | PASS / FAIL |
| FAMP_11 | time_m_2_barnative_profile_va_fade_va0.7buf0.25_INV_hma_turn_e_t60_s60_T60_NPALL | 42 | +0.0 / +4.9 / +9.7 / +6.5 / +3.9 | PASS / PASS | x1: +4616k / 24.4k / -15.5k | 6/10, 5/10 | 1/30 | 45 / 19 / 23% | PASS / PASS | [holiday-gap fills dropped; holiday-gap fills dropped; sound for gates]
| FAMP_01 | time_m_15_structure_breakout_fail_native_minutes60buf0.25_INV_bare_e_t120_s120_T | 42 | +1.0 / +19.1 / +16.1 / +8.3 / +9.8 | PASS / PASS | x1: +4635k / 23.8k / -16.2k | 6/10, 6/10 | 27/30 | 63 / 62 / 46% | PASS / PASS | [holiday-gap fills dropped; FRAGILE (H0 knock-out: one dropped event +-2.4k vs H0 +1.0k; engine value of the 8 dropped events is -2.3k net, one is -1.5k on 2024-12-24)]
| FAMP_05 | time_m_2_structure_libpattern_pin_k3.0filt50_INV_hma_turn_e_t60_s60_T60_NPW2 | 42 | -1.5 / +3.0 / +4.3 / +2.6 / +1.9 | FAIL / FAIL | x1: +4605k / 24.1k / -16.1k | 6/10, 6/10 | 2/30 | 39 / 50 / 54% | FAIL / FAIL |
| FAMP_03 | time_m_2_barnative_absorb_absorb_len50dz2.0prog0.5_WIT_bare_e_t60_s60_T60_NPW1 | 42 | +9.5 / +8.8 / +8.7 / +1.0 / -5.7 | PASS / PASS | x1: +4610k / 23.4k / -17.4k | 6/10, 6/10 | 28/30 | 43 / 65 / 62% | PASS / PASS | [holiday-gap fills dropped; sign holds only if the 16 dropped time exits are not all winners; not engine-evaluated in the FAMPC series (capped-exit engine value +0.8k net, see FAMPD section)]
| FAMP_12 | time_m_15_structure_libpattern_pin_k3.0filt20_INV_dlt_e_t60_s60_T60_NPALL | 42 | +5.9 / +7.2 / +8.6 / -0.7 / +5.3 | PASS / PASS | x1: +4620k / 24.7k / -16.2k | 7/10, 7/10 | 0/30 | 37 / 50 / 54% | PASS / PASS |
| FAMP_09 | time_m_2_structure_level_round_reject_grid100buf0.0_INV_bare_e_t120_s120_T0_NPW3 | 42 | -3.6 / +12.1 / +9.9 / +13.8 / +6.6 | FAIL / FAIL | x1: +4632k / 24.1k / -17.2k | 6/10, 6/10 | 28/30 | 52 / 42 / 23% | FAIL / FAIL |
| FAMP_04 | time_m_15_structure_orb_orb_or_min30buf0.1_INV_bare_e_t60_s60_T60_NPW2 | 42 | -0.0 / +5.4 / +9.7 / +6.9 / +4.8 | FAIL / PASS | x1: +4619k / 24.2k / -17.4k | 2/10, 2/10 | 1/30 | 45 / 65 / 38% | FAIL / PASS |
| FAMP_10 | time_m_30_structure_orb_orb_or_min60buf0.1_INV_bare_e_t60_s60_T60_NPALL | 42 | +2.5 / +5.0 / +8.8 / +17.7 / +5.1 | PASS / FAIL | x1: +4616k / 25.7k / -16.4k | 3/10, 2/10 | 0/30 | 43 / 65 / 54% | PASS / FAIL |
| FAMP_13 | time_m_5_barnative_avwap_fade_anchordayk1.5_INV_hma_turn_e_t120_s120_T0_NPALL | 42 | +13.4 / +18.7 / +10.5 / +8.6 / +4.0 | PASS / PASS | x1: +4639k / 24.1k / -18.1k | 6/10, 6/10 | 21/30 | 69 / 77 / 69% | PASS / PASS | [holiday-gap fills dropped; holiday-gap fills dropped; sound for gates (4 events net 0)]
| FAMP_02 | time_m_2_barnative_avwap_fade_anchordayk1.5_INV_hma_turn_e_t120_s120_T0_NPW1 | 42 | +19.3 / +7.9 / +21.8 / +18.7 / +3.4 | FAIL / PASS | x1: +4643k / 23.6k / -18.6k | 5/10, 3/10 | 22/30 | 52 / 50 / 62% | FAIL / PASS | [holiday-gap fills dropped; holiday-gap fills dropped; sound for gates (5 events, capped-exit -0.8k vs own +50.7k)]

Reading: the best-3 NY PM rows above are not affected (FAMP_06 / 07 / 08 use the original sets, unchanged). The cleaned cells do not change the verdict: FAMPC_01 (failed breakout fail_native m15 60-min INV, 12:00-13:30) own KO pass at both boundaries, but its add costs DD (23.8k, +0.55k), luck 27/30; FAMPC_03 (absorption m2, 12:00-13:30) KO pass, DD 23.4k, ww -17.4k (worse), luck 28/30; FAMPC_13 / 02 (avwap fades) income adds (+4,639k / +4,643k) at DD 24.1k / 23.6k and ww -18.1k / -18.6k. None lowers DD more than FAMP_07 (-0.28k, single-day). These are linear adds; adding any of them to the NY PM set inside the day-halt stack carries the 1-lot-book trigger cost found above.

## FAMPD: THE DROPPED EVENTS EVALUATED (replaces the envelope table that stood here; EX-NYPM, from EX-GATE's TL3_HF_FAMPD_01 / 02 / 03 / 11 / 13 = the original FAMP events with the 34 dropped holiday-gap events re-added, exits capped at the last tape print; engine-evaluated, guard clean, all months DONE). Label: 'holiday-gap fills capped at last print'.
| cell | own 1-lot H0 / H1 / H2 / H3 / H4 ($k) | KO 05-01 / 05-13 | cleaned FAMPC H0 / H1 / H2 | H0 sign | add on v110 x1 (income / DD / ww) |
|---|---|---|---|---|---|
| FAMPD_01 (failed breakout fail_native m15 60-min INV, 12:00-13:30) | +0.2 / +19.1 / +16.2 / +6.6 / +10.0 | PASS / PASS | +1.0 / +19.1 / +16.1 | holds, barely (+0.2k: effectively zero in the last six months) | +4,633k / 23.77k / -16.22k |
| FAMPD_02 (avwap fade m2, 12:00-13:30) | +19.3 / +7.7 / +21.8 / +18.9 / +3.3 | FAIL / PASS | +19.3 / +7.9 / +21.8 | holds | +4,643k / 23.62k / -18.60k |
| FAMPD_03 (absorption m2, 12:00-13:30) | +10.5 / +8.8 / +8.4 / +1.0 / -5.6 | PASS / PASS | +9.5 / +8.8 / +8.7 | holds | +4,611k / 23.44k / -17.45k |
| FAMPD_11 (va_fade m2, 12:00-16:00) | +0.0 / +4.9 / +9.7 / +6.5 / +3.9 | PASS / PASS | +0.0 / +4.9 / +9.7 | holds (0.0) | +4,616k / 24.40k / -15.47k |
| FAMPD_13 (avwap fade m5, 12:00-16:00) | +13.4 / +18.4 / +10.5 / +8.9 / +4.0 | PASS / PASS | +13.4 / +18.7 / +10.5 | holds | +4,639k / 24.06k / -18.09k |
Reading: FAMP_01's H0 sign does NOT flip (+0.2k after the dropped events, was +1.0k cleaned), but H0 is now essentially zero: its knock-out pass at both boundaries is a formal pass on a zero H0 (H1 / H2 are +19.1k / +16.2k, so the ratios are meaningless) - FAMP_01 stays FRAGILE and out of any recommendation. The other four cells' H0 / H1 / H2 move by 0.0 to 0.2k; knock-out and add rows unchanged except FAMPD_02 (H1 +7.7k vs +7.9k, same verdicts). The net effect of the 34 dropped events is small (EX-GATE: 01 -2,289, 02 -766, 03 +796, 11 -6, 13 0 USD), far inside the earlier outer envelope. The best-3 NY PM rows (FAMP_06 / 07 / 08) are unaffected.

## FAMPD: the dropped FAMPC events run through the engine (03:22Z; EX-GATE; label 'holiday-gap fills dropped', capped-exit treatment; one regime, 13 days not applicable (history rows))
Treatment: the dropped event is re-added with exit_ts capped at the last tape print before the gap (the DECISIONS FAKE-FILL CONVENTION; the engine then fills at that print, so the guard passes). This is the early-close market-close value, not a next-print exit after the halt; it is one engine-evaluated number per event. Sets TL3_HF_FAMPD_01/02/03/11/13 (events /mnt/l2/l2vast/_fwd1116/ev_FAMPD/; the 31 months holding a dropped event rerun, all others are symlinks to FAMPC); all 31 months DONE, guard clean.
MF1 net of the dropped events (1 lot, fee included): FAMPD_01 8 events -2,289 (individual: +24, +134, -161, -21, -1,501 on 2024-12-24, +444, -346, -861); FAMPD_02 5 events -766; FAMPD_03 16 events +796 (largest +889 and -426); FAMPD_11 1 event -6; FAMPD_13 4 events 0. Whole-book trade deltas equal the MF1 sums (the dropped events move no other book).
Reading: the envelope collapses to these values. 02 / 11 / 13 sound. 03: total moves +0.8k on +17.8k own net (4%): the 'all 16 stops' flip is excluded; keep the label (capped value, not a next-print exit). 01: -2.3k on +42.5k own net; the 2024-12-24 event (-1.5k) is large against the H0 +1.0k: if it sits in H0 the H0 sign flips (EX-NYPM: recompute H0 / H1 / H2 from TL3_HF_FAMPD_01 and confirm). Until then FAMPC_01 stays FRAGILE and goes in no recommendation.
