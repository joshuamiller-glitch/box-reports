# EX_STATE_DIALS (EX-LON, 5 Dec; research only): state dials from other markets on the existing Asia and London books of v111

Data on the box only (no purchase): 1-minute xmkt store (closes and 1 / 5 / 15 / 60-minute returns of NQ ES RTY YM ZN ZB 6E 6J NKD CL GC; NKD present for about 44% of the trades only), DISCOVER_CALENDAR.csv. Per-trade exact P&L of the 14 Asia / London books (10,472 trades, 37 months, 1x, exact engine trades.parquet of TL3_EXF_R454_AS_B16k_G50_75_cut15_TG and TL3_EXF_R490_LO_LNG03_ext15tr50_x2_TG) with pre-entry state at the signal minute (only earlier minutes). Features: esnq30, esnq_on, zn30, zn60, j30 / j60 (6J), rtyes30, nkd60, e60 (6E), cl60, gc60, nq_rng (NQ range so far in the session / median of the same elapsed range over the previous 20 sessions, closes), prng_pct (previous RTH session range percentile over 60 sessions), dow, cal (NFP / CPI / FOMC decision / PCE / GDP / PPI inside the next 24 h). Dials: skip or halve when a feature is in its bottom / top 20% or 33% (thresholds from the training trades), day-of-week skip / halve, calendar skip / halve: 104 + 12 = 116 dials per book, 14 books = 1,624 dials (SELECTION COUNT). Choice per book on 3 of 5 time blocks by the book's OWN P&L change in the 10 deepest whole-book episodes (episodes: 2025-12, 2024-04, 2025-01, 2024-09, 2024-06 and five shallower ones) at income >= 97%; reading on the 2 other blocks (10 splits). First-order per-trade model (skip = P&L removed, halve = P&L x lots_new / lots). Day-shift null = the whole family re-run with the state rolled by 20, 40 ... 240 trades (12 shifts).

| session | book | trades | income $k | best dial on the whole history (chosen by the book own losses in the 10 deepest episodes, income >= 97%) | d P&L in the deep episodes $k | own DD $k before -> after | held-out: splits with d P&L > 0 / own DD lower (of 10) | held-out mean d P&L $k | day-shift null: shifts (of 12) that score >= the real one |
|---|---|---|---|---|---|---|---|---|---|
| AS | MX02 | 1109 | 146 | dow 4 skip | +1.4 | 10.6 -> 10.6 | 3 / 6 | -0.1 | 12 |
| AS | MX16 | 1154 | 406 | zn60 lo33 halve | +6.1 | 36.1 -> 31.5 | 7 / 4 | +2.2 | 7 |
| AS | N0083 | 738 | 322 | nkd60 lo20 halve | +1.4 | 20.7 -> 20.7 | 0 / 4 | -0.9 | 8 |
| AS | N0122 | 429 | 96 | nkd60 hi33 skip | +4.9 | 9.4 -> 7.8 | 5 / 7 | -0.1 | 1 |
| AS | V2_pnf_7_1 | 182 | 113 | dow 0 halve | +0.8 | 10.6 -> 8.9 | 3 / 6 | -0.6 | 12 |
| AS | V3B16 | 504 | 124 | j60 hi20 halve | +2.9 | 8.9 -> 7.6 | 4 / 7 | +0.4 | 8 |
| AS | V3C18d15 | 793 | 178 | zn30 lo20 halve | +0.5 | 9.9 -> 8.9 | 8 / 8 | +0.4 | 9 |
| LO | LNA03 | 773 | 118 | dow 2 skip | +2.1 | 21.2 -> 15.9 | 5 / 5 | +0.3 | 12 |
| LO | LNB04 | 592 | 76 | nq_rng lo20 skip | +4.9 | 11.2 -> 12.4 | 7 / 6 | +1.9 | 1 |
| LO | LNB07 | 1102 | 114 | zn60 lo33 skip | +7.2 | 24.3 -> 23.1 | 6 / 7 | +0.4 | 8 |
| LO | LNB09 | 901 | 100 | rtyes30 lo20 skip | +2.7 | 15.6 -> 15.8 | 8 / 8 | +0.8 | 8 |
| LO | LNC08 | 473 | 107 | esnq30 lo20 skip | +1.5 | 16.7 -> 14.3 | 1 / 6 | -1.2 | 8 |
| LO | LNG03 | 709 | 56 | esnq30 lo20 skip | +4.5 | 7.1 -> 7.0 | 7 / 6 | +0.9 | 3 |
| LO | LNH07 | 1013 | 47 | e60 lo33 skip | +5.1 | 19.5 -> 11.1 | 7 / 6 | +0.9 | 5 |


Reading (first order). (1) The choice is unstable: the dial picked on each of the 10 training sets differs (picks list in screen.csv: 4 to 8 different dials per book), which is what a family with no stable member looks like. (2) Against the placebo, only two books beat almost every day-shifted family: N0122 with nkd60 hi33 skip (1 of 12 shifts as good) and LNB04 with nq_rng lo20 skip (1 of 12); LNG03 esnq30 lo20 skip 3 of 12; LNH07 e60 lo33 skip 5 of 12; the other ten books score no better than the placebo (7-12 of 12 shifts as good or better; MX16 zn60 lo33 halve: best-of-family 6.1k against a null max of 26.4k). (3) Held-out is positive more often than not for the dial selection (d P&L > 0 in 7-8 of 10 splits for MX16, V3C18d15, LNB04, LNB09, LNG03, LNH07) but the splits pick different dials, so this is the selection procedure not one dial. (4) NKD is only present for the second part of the history (4,648 of 10,472 trades): nkd60 dials act on those trades only. Exact rows of the five best dials (LNB04 nq_rng lo20 skip, N0122 nkd60 hi33 skip, LNG03 esnq30 lo20 skip, LNB09 rtyes30 lo20 skip, MX16 zn60 lo33 halve) at x1 / x2 / x3 / x5 follow (R950 sets).
