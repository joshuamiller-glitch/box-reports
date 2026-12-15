# BUNDLE_B64_ASIA_ENTRY_PARITY_EXGATE_v2b_top (README with raw caveats, CASES.csv, RAW_NOTES)
## README.md
```
# ASIA_ENTRY_PARITY_EXGATE_v2 (EX-GATE; parity folder for bundle_entry_AS_v1r (79 inputs, manifest order); 32 real Asia entries over the seven books; research only)
CASES.csv lists the cases (the keys are autopilot/ASIA_PARITY_KEYS_v2.csv). Each case folder: entry.json (book, entry_ns, sig_ns, side, risk, raw_files, input_sources: which raw file feeds which input group), inputs_at_entry_79.csv (the 79 inputs in manifest order; non-integers written with 17 significant digits in e-notation; blank = NaN) and the raw data:
- nq_seconds_sig-3700_to_sig.csv: the per-second NQ tables for the labels sig_s-3700 .. sig_s: mid, buy_vol, sell_vol, trd_vol, vol_ge5, vol_ge20, n_prints, swp_n_buy, swp_n_sell; the book sums B1, B3, B5, B10 (bid sizes of the top 1 / 3 / 5 / 10 levels, cumulative), A1, A3, A5, A10, bid_px, ask_px, rowlag, stateage; the cross series lp_nq / lp_es / lp_rty (log price), C1_ / C2_ (running sums of the one-second changes and their squares), age_nq / age_es / age_rty. TIME CONVENTION: the row labelled L is the state at the instant L; the tape, book, cross and mid-return inputs read the rows labelled <= sig_s-1; the trail, SMA200 and move-speed inputs read the mid at the label sig_s.
- nq_prints_1800s_before_sig.csv: NQ trade prints (ts ns, sz, side 66 = buyer aggressor / 83 = seller aggressor) with ts in [sig_ns - 1800 s, sig_ns): S6-S9.
- nq_1m_bars_sig-9000s_to_sig.csv: NQ 1-minute bars (sec = bar start, OHLC, volume) for S1_er20 and S2_range2R.
- mid_minute_bars_since_last_reset.csv: 1-minute bars of the per-second mid (O first, H max, L min, C last) from the last gap of >= 3 hours (at most 8 days) to the last bar before the signal minute: the trail inputs at 1 / 3 / 5 / 15 minutes (aggregate to UTC multiples of the bar length; finished bars only), avg_with, avg_side_with, atr_rel; the warm-up is inside the file.
- feed_levels_rows_at_or_before_sig-1.csv, feed_range_rows_at_or_before_sig-1.csv: the last three feed rows (the LAST row, sec <= sig_s-1, is the one used): lv_d_*, rg_*.
- desk_state_trades_same_day.csv: every bare-replay Asia trade of the same trading day (entry, signal, side, exit time, exit class, bare R): DS_*.
- EX-LON's raw files (raw_exlon/ if present: nq_prints_last_hour, nq_book_updates_last_minute_mbp10, nq_quotes_last_hour, es_last_hour, rty_last_hour, raw_sources.txt) are added by him; they are listed in raw_exlon/raw_sources.txt, not in entry.json.
The recipe: ASIA_ENTRY_RECIPE_EXGATE_v2.md (one row per input). Builder code: BUILDER_CODE_ASIA_ENTRY_EXGATE_v1_part01-03. W-OPS check wops_entry_recipe_parity_check.py: PASS (79 of 79 recipe rows, 32 cases) on this folder.

## RAW CAVEATS for raw_exlon/ (from EX-LON)
(a) Raw mbp-10 for Aug-Nov is not on the server: the book updates and quotes come from the replica 10-level grid (derived, event-compressed snapshots, sizes int8), NOT raw exchange updates. Book parity is to the replica grid, not the raw exchange feed.
(b) ES and RTY are 1-second table rows (bid, ask, mid, last trade price, trade count, volume, age_ns, lp = ln(mid)), not raw ticks.
(c) Tape side flags in this table: 66 = buyer aggressor, 65 = seller aggressor (not 83).
(d) Thin tape: c30 has 26 prints (last 1 s only); c03, c05, c07, c11, c12, c17 start between 20 s and about 55 min before the signal (quiet tape, not known gaps). All other cases cover the full hour; last print and last book update within 7 s of the signal.
```
## CASES.csv
```
case,book,entry_ns,sig_ns,side,risk0_pts,target_R,S3_sess_min,weekday,tape300_vol,agree_n
c01_AS-FADE,AS-FADE,1785984392000000000,1785984391000000000,1,45.0,1.0,286.53333333333336,2,1464.0,4.0
c02_AS-FADE,AS-FADE,1787885437000000000,1787885436000000000,-1,45.0,1.0,290.6166666666667,3,330.0,3.0
c03_AS-FADE,AS-FADE,1790200821000000000,1790200820000000000,1,45.0,1.0,0.35,2,249.0,1.0
c04_AS-FADE,AS-FADE,1792625095000000000,1792625094000000000,-1,45.0,1.0,84.91666666666667,2,1135.0,4.0
c05_AS-PNF,AS-PNF,1786055306000000000,1786055305000000000,1,45.0,,28.433333333333334,3,508.0,3.0
c06_AS-PNF,AS-PNF,1788218839000000000,1788218838000000000,-1,45.0,,87.31666666666666,0,203.0,2.0
c07_AS-PNF,AS-PNF,1790287352000000000,1790287351000000000,1,45.0,,2.533333333333333,3,787.0,2.0
c08_AS-PNF,AS-PNF,1792544528000000000,1792544527000000000,-1,45.0,,182.13333333333333,1,2787.0,3.0
c09_AS-RSI,AS-RSI,1785808387000000000,1785808386000000000,1,60.0,1.0,233.11666666666667,0,2290.0,4.0
c10_AS-RSI,AS-RSI,1787703962000000000,1787703961000000000,-1,60.0,1.0,146.03333333333333,1,708.0,3.0
c11_AS-RSI,AS-RSI,1790030093000000000,1790030092000000000,1,60.0,1.0,34.88333333333333,0,717.0,4.0
c12_AS-RSI,AS-RSI,1792104857000000000,1792104856000000000,-1,60.0,1.0,54.28333333333333,3,304.0,2.0
c13_KO-FADE,KO-FADE,1785890522000000000,1785890521000000000,1,60.0,2.0,162.03333333333333,1,842.0,2.0
c14_KO-FADE,KO-FADE,1788231002000000000,1788231001000000000,-1,60.0,2.0,290.03333333333336,0,591.0,3.0
c15_KO-FADE,KO-FADE,1789017002000000000,1789017001000000000,1,60.0,2.0,430.03333333333336,3,344.0,3.0
c16_KO-FADE,KO-FADE,1791253562000000000,1791253561000000000,-1,60.0,2.0,266.03333333333336,0,250.0,3.0
c17_KO-FIB,KO-FIB,1786055022000000000,1786055021000000000,1,30.0,4.0,23.7,3,391.0,3.0
c18_KO-FIB,KO-FIB,1788220996000000000,1788220995000000000,-1,30.0,4.0,123.26666666666668,0,1099.0,3.0
c19_KO-FIB,KO-FIB,1790637792000000000,1790637791000000000,1,30.0,4.0,83.2,0,172.0,3.0
c20_KO-FIB,KO-FIB,1792454771000000000,1792454770000000000,-1,30.0,4.0,126.18333333333334,0,2031.0,4.0
c21_KO-RVWB,KO-RVWB,1786410601000000000,1786410600000000000,1,60.0,1.0,190.01666666666668,0,520.0,3.0
c22_KO-RVWB,KO-RVWB,1788823006000000000,1788823005000000000,-1,60.0,1.0,76.76666666666667,0,249.0,3.0
c23_KO-RVWB,KO-RVWB,1790826872000000000,1790826871000000000,1,60.0,1.0,354.53333333333336,2,857.0,4.0
c24_KO-RVWB,KO-RVWB,1792628514000000000,1792628513000000000,-1,60.0,1.0,141.9,2,1947.0,3.0
c25_KO-V3B16,KO-V3B16,1785724157000000000,1785724156000000000,1,60.0,1.0,269.28333333333336,6,823.0,1.0
c26_KO-V3B16,KO-V3B16,1789096420000000000,1789096419000000000,-1,60.0,1.0,313.6666666666667,3,625.0,4.0
c27_KO-V3B16,KO-V3B16,1790822839000000000,1790822838000000000,1,60.0,1.0,287.31666666666666,2,351.0,4.0
c28_KO-V3B16,KO-V3B16,1792022118000000000,1792022117000000000,-1,60.0,1.0,115.3,2,1786.0,4.0
c29_AS-FADE,AS-FADE,1787199781000000000,1787199780000000000,1,45.0,1.0,383.01666666666665,3,225.0,4.0
c30_AS-FADE,AS-FADE,1789596002000000000,1789596001000000000,1,45.0,1.0,0.0333333333333333,2,0.0,4.0
c31_KO-V3B16,KO-V3B16,1788933580000000000,1788933579000000000,1,60.0,1.0,479.6666666666667,2,521.0,3.0
c32_KO-RVWB,KO-RVWB,1790557408000000000,1790557407000000000,-1,60.0,1.0,183.46666666666667,6,1581.0,2.0
```
## RAW_NOTES.txt
```
Raw note: book updates = replica 10-level event-compressed grid (raw mbp-10 not kept); tape side 66 buyer / 65 seller; ES/RTY = 1s table rows only (no ticks); thin tape in c30,c03,c07,c05,c17,c11,c12 (see EX-LON). See raw_exlon/raw_sources.txt per case.
```
