## CORRECTION (3 Dec, after EX-LON): LNJ18 = cell LJ090, not LJ018. Definition verification against the event files the exact sets were built from is in the section 'Definition check' at the end.

# EX-GATE: exact-series gates on EX-FIT's v96 rows (TL3_EXF_R170_*), knock-out, L2 / class / definitions, labels (order of 3 Dec)

Labels: exact engine, TG size-neutral, 37 months, in-sample. Base v96 = TL3_EXF_R116_AS_A4_TG + TL3_EXS_SN1_LO_TG + TL3_EXF_R90_NY_f2d16n0_SN_TG + TL3_EXF_R99_NP_NPA02_x4_TG: +4,367k / DD 28.5k / ww -17.4k / score 153.2. Each row = base with one session set replaced by EX-FIT's R170 set; luck = decided rule (+-3..31 step 2, zero-fill, strict, bar 27) on the row's exact whole-book delta vs the base; held-out = 10 splits (score / DD); delta by half-year = the row's delta P&L (H0 2026-04-30..10-30, H1 2025-10-30..2026-04-29, H2 2025-04-30..10-29). Code code/exit_refit/v96_finalgates.py; CSV session_proc/EX_V96_FINALGATES_rows.csv.

## (1) Exact-series luck, held-out and (2) knock-out on the exact series
| Row | Income % / DD / worst week / score | Luck | Held-out s / d | Row delta H0 / H1 / H2 (k$) | Knock-out on the row delta | Exact 1-lot cell H0 / H1 / H2 (k$) | Knock-out on the 1-lot series |
|---|---|---|---|---|---|---|---|
| LNC07 x1 | 100.8 / 27.5k / -18.8k / 159.9 | 30 | 8 / 8 | 9.8 / 13.7 / 12.3 | PASS | 6.8 / 10.3 / 12.3 | PASS |
| LND01 x4 | 101.6 / 27.1k / -18.7k / 163.8 | 30 | 10 / 9 | 14.4 / 7.9 / 14.1 | FAIL (H1 = 55% of H0) | 0.2 / 6.2 / 6.5 | PASS on paper (H0 only +0.2k at 1 lot) |
| LNJ18 x1 | 100.2 / 27.3k / -17.4k / 160.1 | 29 | 10 / 10 | 4.3 / 3.1 / 9.5 | PASS | 3.6 / 4.4 / 9.5 | PASS |
| NPA10 x2 | 101.1 / 27.1k / -18.0k / 163.0 | 30 | 8 / 8 | 7.1 / 9.7 / 8.5 | PASS | 4.4 / 5.4 / 8.9 | PASS |
| NMU10 x1 | 103.1 / 27.7k / -19.0k / 162.8 | 30 | 9 / 7 | 16.7 / 21.0 / 23.6 | PASS | 24.5 / 23.2 / 19.0 | PASS |
| NYC12 x3 | 101.9 / 27.6k / -17.9k / 161.4 | 30 | 7 / 7 | 30.2 / 22.5 / 25.3 | PASS | 9.6 / 6.4 / 7.5 | PASS |
| OOS17_tick_300 x2 | 101.7 / 27.8k / -17.3k / 159.7 | 24 | 8 / 8 | 15.0 / 9.3 / 18.8 | PASS | 9.9 / 6.2 / 15.0 | PASS |
| NYB27_rng_40 x1 | 100.8 / 28.1k / -17.3k / 157.0 | 28 | 7 / 7 | 16.8 / 10.7 / 11.5 | PASS | 9.7 / 15.1 / 11.5 | PASS |
| NYB27_rng_40 x2 | 101.4 / 28.1k / -16.8k / 157.3 | 28 | 6 / 6 | 28.6 / 15.6 / 13.5 | FAIL (H2 and H1 above 100% of H0 are fine, H1 = 55% of H0: FAIL) | 9.7 / 15.1 / 11.5 | PASS |
Combinations (additive across sessions: separate session sets):
| Stack | Income % / DD / worst week / score | Luck | Held-out s / d | Delta H0 / H1 / H2 (k$) |
|---|---|---|---|---|
| LNC07 x1 + NPA10 x2 | 101.9 / 26.3k / -18.3k / 169.4 | 30 | 8 / 8 | 16.9 / 23.4 / 20.8 |
| LNC07 x1 + NPA10 x2 + OOS17 x2 | 103.6 / 26.3k / -18.0k / 172.3 | 30 | 8 / 8 | 32.0 / 32.8 / 39.6 |
| LNC07 x1 + NPA10 x2 + NYB27 x1 | 102.7 / 26.6k / -18.7k / 168.7 | 29 | 8 / 7 | 33.8 / 34.2 / 32.2 |
| LNJ18 x1 + NPA10 x2 (NO L2 needed) | 101.2 / 27.1k / -17.4k / 163.2 | 30 | 10 / 10 | 11.5 / 12.8 / 18.0 |
| LNJ18 x1 + NPA10 x2 + NMU10 x1 | 104.3 / 27.9k / -18.3k / 163.1 | 28 | 10 / 8 | 28.2 / 33.8 / 41.6 |
| LND01 x4 + NPA10 x2 | 102.7 / 27.1k / -19.3k / 165.6 | 29 | 9 / 7 | 21.6 / 17.6 / 22.6 |
OOS17 x2 alone has luck 24 (below 27, EX-FIT's 24 too) but joins the stack at luck 30. LND01 x4 passes luck and held-out but its recent half-years are weak (1-lot H0 +0.2k; row delta H1 = 55% of H0).

## (3) L2 dependence, class, trigger definitions (from the cell files)
| Book | L2 / depth data? | Class | Bar row | Trigger | Filters | Bracket | Manager (exact add) |
|---|---|---|---|---|---|---|---|
| LNC07 | YES: filter L2_ofi5 (L2 order-flow imbalance, needs the depth feed) | FADE (level reject) | time_m_7 (7-minute bars), London | LAD_levels_fib5_reject_20990 WITH (sibling of LNA10) | L2_ofi5 + ema200 + vr800_1.3 + B_macd | e_t120_s60_T60_cd5 (target 120 / stop 60, 60-min time exit) | plain LS bracket stream MF30 (EX-FIT) |
| LND01 | YES: filter L2_ofi5 | FADE (cross-market against crude) | rng_28 (range bars), London | LAD_xmarket_commod_against_CL_78666 WITH | B_supertrend & B_ma_ema + L2_ofi5 | e_t120_s30_T60_cd5 | plain LS bracket stream |
| LNJ18 (CORRECTED: cell LJ090, verified by EX-LON 613 of 613 events; the earlier name-match to LJ018 was WRONG, 0 of 613 events) | NO L2 (K2of3 indicator filter + VWAP; no dlt) | lonopen_or_fade INV = trade the opposite side of the London-open-range poke fade (continuation / break side): class to be confirmed by EX-LON; shown as TREND-leaning | tm60 (60-minute time bars), London | lonopen_or_fade_27084 INV {orm 30, poke 0.1} | K2of3 [supertrend, macd, ma_ema] + vwap | e_t60_s60_T60_cd5 (events: stop 60, target 60, 60-min time exit) | plain LS bracket stream |
| NPA10 | NO L2 depth: barnative = bar-native aggressor-delta features | FADE (absorption / exhaustion reversal) | pasl_56 (bars), NY PM | LAD_barnative_absorb_exhaust_96739 WITH | K3of5 [psar, adx_di, heikin, hma_turn, ma_kama] (3 of 5 must agree) | e_t60_s120_T60_cd5 | plain LS bracket stream MF31 on the NP set (stack profit cap 11,200 x (14 + lots) / 10) |
| NMU10 | not on file | not on file | | | | | |
| NYC12, NYB27_rng_40 | not on file | not on file | | | | | |
| OOS17_tick_300 | no L2 in the name | TREND (VWAP-band break native) | tick_300 (300-tick bars), NY AM | LAD_bands_vwap_break_native_86192 WITH | stored filter variant (OOS30 file) | c_t12_s60_cd1 (cent bracket: trail / stop 60) | plain LS bracket stream |
For the packs the NMU10 / NYC12 / NYB27 definitions are not in any gate table; their event files (HF_<cell>.parquet) and exact add sets (TL3_EXF_R170_NY_*) are the only definition on file. LNC07 and LND01 need the L2 depth feed in the live path (like LNA10).

## (4) Island / plateau labels (tape gates; neighbours are only a label now)
- LNC07: PLATEAU by family (fib5-reject, time_m_7, same trigger as LNA10 whose gate gave grid rank 4 / 72, bracket neighbours 4 / 4, trigger / row 2 / 2, drift 99 / 100); LNC07's own tape gate not run; needs L2.
- LND01: PLATEAU by family (xmarket against CL: LND03 tier FULL-1; bracket neighbours 1 failure in 2); weak recent half-years.
- LNJ18 (= LJ090): own tape gate NOT run (the K2of3 deep filter is not supported by the gate tool; ko_eval supports the chain but not the neighbour tests); label = proxy only; exact 1-lot standalone is small (+10.3k, DD 13.5k per EX-LON), tape reads higher than exact (P0 +10.9k vs +3.9k).
- NPA10: PLATEAU: NYPM gate tiers all PASS (tier A / AB / FULL-1 True; trigger, bracket and bar failures 0 / 0 / 0); the cell had no L2 and is a tape-delta fade.
- NMU10, NYC12, NYB27: proxy plateau (11 / 16 / 19 passing sibling sets); no own tape gate (definitions not on file).
- OOS17_tick_300: ISLAND by the proxy (few passing siblings), luck 24 alone.

## Definition check against the event files of the exact sets (order of the LEAD correction)
Method: re-run the tape chain of the matched definition and compare its entry timestamps (bar close + 1 s) with the events file the R170 add was built from (ADD_R170_*.parquet or HF_*.parquet); also compare the bracket (median stop / target) of the events with the cell's bracket. Code code/gate/v96_verify.py, v96_verify2.py.
| Book | Matched definition | Tape trades / events | Events matched by timestamp | Bracket in the events vs the definition | Verdict |
|---|---|---|---|---|---|
| LNC07 | time_m_7, levels_fib5_reject_20990 WITH, L2_ofi5 + ema200 + vr800_1.3 + B_macd, e_t120_s60_T60 | 1,733 / 1,732 | 1,725 (100%) | stop 60 / target 120 = e_t120_s60 | CONFIRMED |
| LND01 | rng_28, xmarket_commod_against_CL_78666 WITH, B_supertrend & B_ma_ema + L2_ofi5, e_t120_s30_T60 | 548 / 535 | 441 (82%) | stop 30 / target 120 = e_t120_s30 | MOSTLY CONFIRMED (82%: the bar row scale or the L2 data differs for 18% of events; the cell is the right one but not exact) |
| NPA10 | pasl_56, barnative_absorb_exhaust_96739 WITH, K3of5 [psar, adx_di, heikin, hma_turn, ma_kama], e_t60_s120_T60 (ko_eval chain, session 4) | 629 / 614 | 564 (92%) | stop 120 / target 60 = e_t60_s120 | CONFIRMED (92%) |
| LNJ18 | as LJ018 (vsess_200, or_break_372, e_t60_s120_T0): 0 of 613 events match, bracket stop 120 vs the events' stop 60 | 614 / 613 | 0 (0%) | events stop 60 / target 60 = e_t60_s60 | WRONG: replaced by LJ090 (tm60, lonopen_or_fade_27084 INV orm 30 poke 0.1, K2of3 [supertrend, macd, ma_ema] + vwap, e_t60_s60_T60; EX-LON 613 / 613) |
| OOS17_tick_300 | tick_300, bands_vwap_break_native_86192 WITH, c_t12_s60_cd1 (from the OOS30 file name) | not re-run | n/a | events stop 60 / target 12 = c_t12_s60 (target 12 = the trail form) | bracket CONFIRMED; trigger from the file name only. NOTE: its event file is ALL-SESSION (entries at every hour 00:00-23:59 ET), but the exact add sits in the NY AM set: the engine run includes its out-of-session entries, so its row is not a pure NY AM add |
| NMU10 | no definition on any gate table (never name-matched) | | | events stop 60 / target 120, entries 09:30-11:51 ET, 552 events | NOT VERIFIABLE: only the event file defines it (bracket e_t120_s60, NY AM) |
| NYC12 | no definition on any gate table | | | events stop 150 / target 12 (cent / trail bracket c_t12_s150), entries 09:30-11:59 ET, 958 events | NOT VERIFIABLE |
| NYB27_rng_40 | no definition on any gate table | | | events stop 100 / target 12 (c_t12_s100), entries 09:30-11:59 ET, 1,720 events | NOT VERIFIABLE |
The only wrong match was LNJ18. The tape gates I ran earlier on 'LNJ18' were not tape gates: LNJ18 had only the exact-series luck / held-out / knock-out (all exact, so unaffected by the definition error) and the family-proxy label; no tape gate ran on the wrong cell. The exact-series knock-out row for LNJ18 (1-lot H0 / H1 / H2 3.6 / 4.4 / 9.5k; row delta 4.3 / 3.1 / 9.5k) is on the right set. LNJ18's class stays open: or_fade INV = continuation side of the open-range poke, so closer to a break than to a fade; EX-LON should confirm.
