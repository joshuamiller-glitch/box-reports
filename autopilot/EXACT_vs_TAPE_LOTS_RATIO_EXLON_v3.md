# EXACT_vs_TAPE_LOTS_RATIO_EXLON_v3 (EX-LON, 12 Dec 2026; NEW VERSION: wording corrected: the exact cell's lots are the engine's lots after plan, cap, clip and sizers (EX-GATE, question 44), not 'box lots'; the tape's 'cap lots' lack the CLIP and use a LOW plan of 9 where the exact table has 8 / 4 / 4 / 6 / 4 (KO-FIB / KO-RVWB / AS-RSI / AS-PNF / KO-V3B16): see EXTRA_SIZING_LAYER_IDENTIFIED_EXLON.md; numbers unchanged)
# EXACT vs TAPE: LOTS AND PER-LOT RESULT (EX-LON, 12 Dec 2026; EXGATE_KC10_BASE_TRADES_69N_v1.csv (exact Sunday base KC10, no pair, 964 trades, 14 Sep - 9 Dec) matched to the engine tape trade of the same book and entry time (within 3 s): 903 of the exact trades match a tape trade (the tape covers 32 non-contiguous weeks, ends 4 Dec); exact pts = side x (exit_px_avg - entry_px); tape pts = actual_pts per lot (average)

| book | matched | exact lots median (min-max) | tape replay lots median | tape CAP lots median | median ratio exact lots / tape replay lots | median ratio exact lots / tape cap lots | per-lot points: median (exact - tape) | share within 1 pt | same exit word |
|---|---|---|---|---|---|---|---|---|---|
| AS-FADE | 320 | 2 (2-3) | 2 | 2 | 1.00 | 1.00 | +0.00 | 100% | 100% |
| AS-PNF | 115 | 6 (6-11) | 9 | 9 | 0.67 | 0.67 | +0.00 | 72% | 100% |
| AS-RSI | 66 | 4 (2-8) | 9 | 8 | 0.44 | 0.50 | +0.00 | 92% | 100% |
| KO-FADE | 41 | 3 (3-6) | 3 | 3 | 1.00 | 1.00 | +0.00 | 100% | 100% |
| KO-FIB | 151 | 4 (4-16) | 9 | 9 | 0.44 | 0.44 | +0.00 | 97% | 100% |
| KO-RVWB | 174 | 4 (4-8) | 9 | 8 | 0.44 | 0.50 | +0.00 | 52% | 100% |
| KO-V3B16 | 36 | 4 (4-8) | 5 | 5 | 0.80 | 0.80 | +0.08 | 94% | 100% |
| ALL | 903 | | | | 0.80 | 1.00 | +0.00 | 86% | 100% |

DOLLARS on the matched trades: exact +136876; tape at replay lots +193832; tape at the cap lots (result x cap lots / lots) +187660; exact / tape-cap = 0.73 (aggregate), per-trade median of exact usd / (tape usd x cap/lots) = 1.00.
PER-LOT RESULT CHECK: the exact per-lot points equal the tape per-lot points to within 1 point on 86% of matched trades (median difference +0.00); the exact net dollars include the 4.84 per lot fee; so the exact dollar of a trade = per-lot points x exact lots x 20 - fee x lots.
## RATIO TABLE FOR THE FIRST-NIGHT DOLLARS (EX-LON, appended)
LOTS: per-lot points are the same in the exact cell and in the tape (86 percent of 903 matched trades within 1 point, median difference 0.00, exit word identical on 100 percent); ONLY THE LOTS DIFFER: exact lots / tape cap lots (lots-weighted): AS-FADE 1.00, AS-PNF 0.74, AS-RSI 0.50, KO-FADE 1.00, KO-FIB 0.66, KO-RVWB 0.64, KO-V3B16 0.86; median per trade: AS-FADE 1.00, KO-FADE 1.00, KO-V3B16 0.80, AS-PNF 0.67, AS-RSI 0.50, KO-RVWB 0.50, KO-FIB 0.44. DOLLARS on the 903 matched trades: exact +136,876 vs tape at the cap lots +187,660: ratio 0.73 (aggregate), per-trade median 1.00. So exact dollar = tape dollar x (exact lots / tape cap lots).
WHAT THE RATIO MEANS FOR THE FIRST NIGHT: the exact cell trades at about 73 percent of the dollars of a book trading the tape's CAP lots (plan 9 / 18 capped at 16 / 8 / 11 / 8 / 3 / 6 / 8). IF the live Sunday lots are the cap-table lots (checklist row 3), live dollars are about 1.37 x the exact cell's dollars on the same trades; IF the live build carries an extra sizer (EX-GATE: the choppy-market sizer halves entries in the exact engine; relay question 44) the live lots are the exact lots and live = exact. BOTH BANDS (last 25 nights, exact KC10):
| EXACT CELL dollars | mean per night | median | p10 | p90 | worst | best | sum over 25 nights |
|---|---|---|---|---|---|---|---|
| base (no pair) | -396 | -2440 | -23865 | +23658 | -35878 | +27899 | -9894 |
| with the pair | +1198 | -2440 | -15201 | +24492 | -21960 | +27899 | +29958 |
| pair delta | +1594 | +134 | -5323 | +8724 | -23904 | +18448 | +39852 |

| scaled to LIVE PLAN (cap-table) LOTS, exact x 1.37 | mean per night | median | p10 | p90 | worst | best | sum over 25 nights |
|---|---|---|---|---|---|---|---|
| base (no pair) | -543 | -3345 | -32720 | +32435 | -49190 | +38250 | -13565 |
| with the pair | +1643 | -3345 | -20841 | +33579 | -30108 | +38250 | +41073 |
| pair delta | +2186 | +184 | -7298 | +11961 | -32773 | +25293 | +54638 |

READING: the pair delta of +39.9k over 25 nights is +1.59k per night in the exact cell and about +2.2k per night at live plan lots (x1.37): signs and shape (72 percent armed, 5 of 18 armed nights cost money) do not change with the lots; a first-night result of -10k to -30k at live lots on a trend night is inside the band (worst night -23.9k exact = about -33k at live lots). The first-night DOLLAR comparison needs the live lots base: relay question 44.
