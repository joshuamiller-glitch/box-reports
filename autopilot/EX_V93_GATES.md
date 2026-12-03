# EX-GATE: gates on EX-FIT's exact v93 TG rows (order of 3 Dec evening; research only)

Labels: exact engine, size-neutral with the TG (size-neutral target) switch, 37 months, in-sample. Base v93 TG = AS84_F2_TG + LO_TG + R90_NY_f2d16n0_SN_TG + NP_TG: +3,832k / DD 30.9k / ww -22.8k / score 124.1. Rows = EX-FIT's TL3_EXF_R98_AS_* (Asia adds), R99_LO_*, R99_NP_*. Luck = decided rule on the exact whole-book delta of the row vs the base ('cell x k on base: n of 30', rule +-3..31 step 2, zero-fill, strict, bar 27). Held-out = 10 splits (score / DD). Code code/exit_refit/v93_gates.py; CSVs session_proc/EX_V93_GATES_rows.csv, _corr.csv.

## (1) Exact rows: luck and held-out
| Row | Income | DD | Worst week | Score | Luck | Held-out s / d | L13 | delta by period P4..P0 (k$) |
|---|---|---|---|---|---|---|---|---|
| v93 TG base | +3,832k | 30.9k | -22.8k | 124.1 | | | +424k | |
| Asia V2_pnf_7_1 x3 | +3,954k (103.2%) | 28.3k | -20.3k | 139.6 | 30 | 10 / 10 | +440k | +8 +18 +20 +33 +38 |
| Asia BOTH7_vol_500 x6 | +3,888k | 28.9k | -25.7k | 134.8 | 29 | 10 / 10 | +425k | 0 +1 +12 +23 +9 |
| Asia RDO10 x5 (same trades as BOTH7) | +3,867k | 28.9k | -19.5k | 133.7 | 29 | 10 / 10 | +424k | +1 0 +11 +16 -1 |
| Asia V3C18d15 x4 | +4,010k (104.6%) | 29.4k | -20.7k | 136.5 | 29 | 8 / 8 | +425k | +21 +15 +16 +69 +31 |
| Asia V3B16 x3 | +3,969k | 29.7k | -18.7k | 133.6 | 30 | 10 / 8 | +444k | +14 +19 +29 +39 +17 |
| Asia MX25 x3 | +3,848k | 29.2k | -22.4k | 131.7 | 28 | 8 / 8 | +425k | -1 -9 +10 +7 +2 |
| Asia V3C21 x6 | +3,994k | 30.6k | -26.5k | 130.5 | 23 | 8 / 6 | +437k | +40 -7 +42 +39 +32 |
| London LNA10 x1 (needs L2 depth) | +3,908k | 29.4k | -20.9k | 132.8 | 28 | 10 / 10 | +434k | +6 +16 +9 +13 +19 |
| London LNB10 x2 | +3,898k | 31.5k | -24.5k | 123.8 | 18 | 7 / 6 | +442k | |
| London LND03 x5 | +4,129k | 36.9k | -21.1k | 111.8 | 18 | 6 / 6 | +481k | |
| London LNG07 x1 | +3,937k | 32.1k | -22.7k | 122.5 | 19 | 7 / 6 | +449k | |
| NY PM NPA02 x4 | +3,948k | 29.2k | -20.8k | 135.2 | 29 | 8 / 8 | +444k | +7 +13 +28 +41 +24 |
| NY PM NPC04 x3 | +3,930k | 36.4k | -22.4k | 107.8 | 12 | 5 / 5 | +425k | |
Rows that pass luck >= 27 and held-out >= 8 / 8: V2_pnf_7_1 x3, BOTH7 x6, RDO10 x5, V3C18d15 x4, V3B16 x3 (10 / 8), MX25 x3, LNA10 x1, NPA02 x4 (8 of the 13).

## (3) Nested over the adds (pick inside 3 training periods, read on the other 2; 10 splits)
- Pick ONE add from all 13 rows or none: score above base in 7 of 10, DD at or below base in 6 of 10 (picks: V2_pnf_7_1 x3 three times, V3C18d15 x4 three times, LNG07 x1 four times).
- Pick one add PER session (Asia / London / NY PM) inside training and stack them: score 7 / DD 5 of 10 (picks vary: V2_pnf_7_1 / LNA10 / NPA02 in 5 splits, V3C18d15 / LND03 / NPC04 in 3, mixed in 2). EX-FIT's nested over its 17 adds is 8 / 10 on DD, income 10 / 10; my 13-row version reads weaker (6 and 5 of 10 on DD) because it includes the weak London and NP adds.

## (2) Class and the full-gate status per survivor (trigger definitions from the base files)
| Survivor | Trigger (class) | Own 72-bracket grid / bracket neighbours | Trigger / row neighbours (periods positive) | Drift pct (A / B / C) | Exit keys |
|---|---|---|---|---|---|
| V2_pnf_7_1 | Donchian band break, inverted = FADE of the breakout (counter-trend), base 'bands_donchian_INV' + ema100 + vr100 1.2 + supertrend, e_t120_s120_T0 | NOT RUN: the base trigger parameters are not recoverable (no lad_map key matched the stored tape result; 10 donchian keys tried) | not run | not run | none run |
| BOTH7_vol_500 / RDO10 (same trades) | RSI momentum (rsi_mom len 21 lvl 60, WITH) = TREND; c_t4_s100 bracket | rank 20 of 72 (22% of the best bracket); 18 brackets positive in >= 4 periods; tape P0..P4 = +2.8 / +4.8 / +1.6 / -6.2 / +3.1k (P3 negative) | trigger neighbour (len/lvl step) 2 of 5 and net negative; row neighbours not available | 99 / 100 / 97 | none run |
| V3C18d15 | ATR-channel breakout extension WITH = TREND; e_t120_s15_T0, 15-min delay | rank 10 of 72 (70% of best); 61 brackets positive in >= 4; bracket neighbours 5 / 5 and 5 / 5 | trigger 5 / 5 and 4 / 5; rows time_m_3 5 / 5, time_m_5 2 / 5 | 100 / 100 / 100 | V3C18 K keys done earlier (EX_ASIA_JOINT); not on v93 |
| V3B16 | vsess_30 row (base trigger not recoverable) e_t60_s60_T0 | not run | not run | not run | none |
| MX25 | structure breakout INVERTED = FADE (counter-trend), d_x15_T35 | listed FAIL on 1 neighbour in Asia_GATE_PASS | | | |
| LNA10 x1 | fib-5 level reject WITH = level fade (counter-trend); needs L2 depth (L2_ofi5) | rank 4 of 72 (74% of best); bracket neighbours 4 / 4 | trigger / row 2 / 2 | 99 / 100 | LNA10 key sets built (TL3_EXG_LO_LNA10_*) but not read |
| NPA02 x4 | anchored-VWAP fade (counter-trend); uses bar delta (aggressor), not L2 | rank 14 of 72 (44% of best) | trigger 1 / 3 | 100 / 100 | NP key sets by EX-NYPM, not on v93 |
So: V3C18d15 is the only survivor with a full plateau, neighbour and drift pass; V2_pnf_7_1 (the best row, a fade) and V3B16 cannot be gated here because their trigger parameters cannot be recovered from the registry names; BOTH7 / RDO10 look like an island (trigger neighbour negative, rank 20 of 72, P3 negative); LNA10 and NPA02 passed earlier gates (LNA10 solid, NPA02 weak on triggers).

## (4) Stack test: correlation first, then stacks (exact row deltas; cross-session stacks are additive in the exact engine because sessions are separate sets)
Correlation of the exact row deltas: V2_pnf_7_1 with V3C18d15 +0.05, V3B16 +0.09, BOTH7 +0.07, LNA10 -0.07, NPA02 +0.04; BOTH7 with RDO10 +0.83 (same trades); V3C18d15 with V3B16 +0.17; LNA10 with NPA02 -0.01. All the cross-session pairs are near zero.
| Stack (exact, v93 TG base) | Income | DD | Worst week | Score | Luck | Held-out s / d |
|---|---|---|---|---|---|---|
| V2_pnf_7_1 x3 + LNA10 x1 | +4,029k (105.1%) | 28.4k | -18.3k | 141.7 | 29 | 10 / 10 |
| V2_pnf_7_1 x3 + NPA02 x4 | +4,069k (106.2%) | 28.1k | -20.8k | 144.8 | 30 | 9 / 8 |
| LNA10 x1 + NPA02 x4 | +4,023k (105.0%) | 27.7k | -19.4k | 145.0 | 30 | 9 / 8 |
| V2_pnf_7_1 + LNA10 + NPA02 | +4,144k (108.2%) | 27.6k | -18.3k | 150.3 | 30 | 10 / 8 |
| V3B16 x3 + LNA10 + NPA02 | +4,160k (108.6%) | 27.6k | -19.0k | 151.0 | 30 | 10 / 8 |
| V3C18d15 x4 + LNA10 + NPA02 | +4,200k (109.6%) | 27.6k | -21.1k | 152.3 | 30 | 10 / 7 |
| BOTH7 x6 + LNA10 + NPA02 | +4,079k (106.4%) | 27.6k | -18.8k | 147.9 | 30 | 9 / 8 |
| Asia pair V2_pnf_7_1 + V3B16 (LINEAR, same Asia stack: needs a joint exact row) | +4,090k | 27.8k | -17.5k | 147.1 | 30 | 9 / 7 |
| V2_pnf_7_1 + V3B16 + LNA10 + NPA02 (Asia pair LINEAR) | +4,281k (111.7%) | 27.1k | -19.2k | 157.8 | 30 | 10 / 7 |
Reading: the best non-overlapping three, one per session, take DD from 30.9k to 27.6k (-10.7%) and the worst week from -22.8k to -18.3k to -21.1k at income +8% to +10% (exact, additive). The DD gain from stacking is about 3.3k, i.e. the three together give the 1.5k + 1.5k + 1.7k of singles in nearly full. The Asia two-add pair is a linear estimate; EX-FIT should build a joint Asia row (V2_pnf_7_1 x3 + V3B16 x3, shared cap 18,000 x (18 + 6) / 18) before it is believed.
Caveats: in-sample throughout; V2_pnf_7_1 and V3B16 (the two strongest Asia adds, together with V3C18d15) are not fully gated; LNA10 needs L2 depth in the live path; the nested reads (7 / 6 and 7 / 5 of 10) are weaker than the held-out reads because the pick across 13 rows is not stable (V2_pnf_7_1 and V3C18d15 trade places).
