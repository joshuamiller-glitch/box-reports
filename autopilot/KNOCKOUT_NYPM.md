# KNOCKOUT_NYPM: NY PM (session code 4, 12:00-16:00 ET) whole-population table, shifted-signal null, perturbation gate, exact tranches, held-out add-on read against the live NY PM books (EX-NYPM, 2 Dec 2026; research only; tables first, caveats last)

Labels: TAPE = tape estimator 1 lot $4.84/trade; EXACT = exact engine 1 lot bare (MF1, 42 months, Nov 2025 zeroed, p484, day = ET exit + 7 h); all IN-SAMPLE unless marked HELD-OUT. Range rule = stored larger-UTC-piece rule (the NT8 build rule). Sessions per period 130 / 126 / 132 (assumed, same method as NY AM; C9 recount not wired).

## 1. Answer first
* NY PM has NO excess over the shifted-signal null (real is below null at every floor). The passers are what the null also produces; only the gate and the exact engine filter.
* Gate: 601 narrow cluster leads gated: 36 literal PASS, 74 FULL-1, 129 tier AB, 223 tier A; 9 anch_* leads not gateable.
* Exact (28 no-L2 gate cells, 42 months): 19 positive in all five periods; all have |daily correlation| < 0.08 with the live NY PM books (as built and bare).
* Against live NY PM AS BUILT (TL3_DX_NP_SBK2_F2: MF2 L8e0bf58c BRS8U + MF3 L4bdd521a BRF80_40, exact +847k / DD 54.6k / worst week -31.2k, 37 months): single add-ons that lower HELD-OUT DD: NPB05 (-7.2%, 9 of 10 splits DD <= base), NPB01 (-5.8%, 10 of 10), NPA04 (-3.5%, 10 of 10), small (NPB10 -1.6%, NPB08 -1.7%, NPB06 -1.1%). The trio NPB05 + NPB01 + NPA04 (pairwise correlation ~0), lots 0..4 each chosen on 3 periods and read on 2, 10 splits: picked 7 of 10, held-out income +131k per window, DD -18.6%, worst week -1.1k, DD <= live in 10 of 10, worst week >= live 4 of 10. Against live BARE: +153k, DD -11.7%, DD <= base 7 of 10.
* Re-picking a larger lineup at equal in-sample DD does NOT hold out (section 5): DD +16% to +29% worse held-out.
* Optimism: the 28 cells were chosen from 600 gate leads of a 104M-combo population with no null excess, and all five periods were used to choose them, so the "held-out" periods are not independent. Treat the trio as a candidate to code OFF and watch, not as proof. Not done: keys on give-back, SZW3 / DLC N=3 / STK -6R on the NY PM stack (no NY PM layer adapter), full-date range-rule robustness for the price rows NPB05 (urenko_28) and NPB01 (pnf_5), packs (see section 7).

## 2. STEP 1 whole population (TAPE, 163 rows / 412 triples, 104.3M combos; 77 price/B rows, 57 exact-split volume + run-merged print rows, 29 time rows on first-record bars; identity ladP vs bulk 0 mismatches on 12,585 / 12,399 / 11,688 cells)
| floor / session | cells meeting floor | net>0 in P0,P1,P2 | pass-60 | long | short | both | pass-80 | balanced 35-65% long | narrow | WIDE | balanced narrow | balanced + 5/5 positive |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| >= 1 | 39,176,010 | 585,488 | 244,634 | 12,966 | 75,436 | 156,232 | 197,629 | 138,873 | 121,404 | 123,230 | 66,971 | 24,481 |
| >= 2 | 21,615,550 | 167,719 | 65,258 | 2,259 | 18,974 | 44,025 | 52,502 | 41,778 | 25,655 | 39,603 | 14,796 | 5,396 |
| >= 4 | 9,139,543 | 24,874 | 9,717 | 288 | 2,109 | 7,320 | 7,748 | 7,147 | 1,994 | 7,723 | 1,369 | 555 |
| >= 0.5 | 58,746,689 | 1,270,420 | 558,915 | 43,310 | 152,291 | 363,314 | 456,272 | 285,815 | 293,959 | 264,956 | 146,941 | 59,232 |

## 3. SHIFTED-SIGNAL NULL (+7 days, 41 every-4th rows, real counts of the SAME rows)
| floor | pass-60 real / null / ratio | balanced real / null / ratio | balanced narrow real / null / ratio |
|---|---|---|---|
| >= 1 | 53,652 / 82,022 / 0.65x | 39,912 / 54,260 / 0.74x | 21,106 / 24,749 / 0.85x |
| >= 2 | 17,751 / 22,450 / 0.79x | 13,696 / 17,938 / 0.76x | 5,370 / 5,284 / 1.02x |
| >= 4 | 3,362 / 3,695 / 0.91x | 2,666 / 3,015 / 0.88x | 397 / 356 / 1.12x |
| >= 0.5 | 126,172 / 187,228 / 0.67x | 82,215 / 102,760 / 0.80x | 46,567 / 51,530 / 0.90x |
One shift only; no null for the all-five-positive table.

## 4. Passers, gate, exact
Passers (pass-60, balanced, positive in all five periods, floor >= 0.5): 14,738 (T1 price + exact-split volume 6,696; T2 time 4,799; T3 print-count NON-PORTABLE 3,243, lead only); narrow 8,708; 1,617 clusters; 3,570 use the L2 bit = NOT BUILDABLE on NT8 (trades and best bid/ask only), not run; no L2 cell was queued.
Gate (601 cells; per cell autopilot/session_proc/NYPM_GATE_V3.csv): time 200 cells / 32 PASS / 60 FULL-1; price 309 / 2 / 12; volume 84 / 2 / 2; delta 8 / 0 / 0. Exact tranches NPA (10 literal-PASS cells), NPB (10 FULL-1 by P0 R/DD, distinct clusters), NPC (8 more); cross-market-feed cells (xmarket ES/YM) skipped.
Exact event files needed the 2026-11-19 fake-fill cap (half-day closes): applied (code/nypm/fix_exit_cap.py).

### 4.1 The 19 cells positive in all five exact periods (EXACT 1 lot, bare; all with no L2 filter; every one is a WITH-signal cell except NPC07 INV; both-sided, long share 41-63%)
| set | row | trigger | filter | bracket | gate | P0 / P1 / P2 / P3 / P4 (exact 1 lot, k) | QA / QB | DD | corr live as built / bare | held-out vs AS BUILT (income / DD / DD<=base) | held-out vs BARE (income / DD / DD<=base) |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TL3_HF_NPB04 | mom_28 | manual_macd_zero_60303_both WITH | K2of3[heikin,hma_turn,ma_kama] | e_t120_s120_T0_cd5 | FULL-1 (bracket) | 23.9 / 23.6 / 20.9 / 29.6 / 9.7 | -2k / +3k | 22.5k | 0.03 / 0.03 | +0k / +0.0% / 10 of 10 | +0k / +0.0% / 10 of 10 |
| TL3_HF_NPC06 | time_m_3 | manual_macd_zero_39612_both WITH | B_adx_di&B_hma_turn | e_t60_s120_T0_cd5 | PASS | 26.9 / 23.4 / 11.5 / 29.8 / 18.5 | +22k / +18k | 14.3k | 0.02 / 0.00 | +53k / +5.9% / 6 of 10 | +250k / -1.6% / 7 of 10 |
| TL3_HF_NPB08 | time_m_1 | structure_swing_choch_56622_both WITH | B_supertrend&B_adx_di | e_t120_s120_T0_cd5 | FULL-1 (bracket) | 21.0 / 18.4 / 21.3 / 6.9 / 7.8 | +2k / +3k | 14.9k | -0.00 / 0.00 | +52k / -1.7% / 6 of 10 | +91k / +5.3% / 7 of 10 |
| TL3_HF_NPB06 | time_m_7 | manual_macd_histturn_84949_both WITH | vr1000_1.3 | e_t60_s120_T0_cd5 | FULL-1 (bracket) | 25.1 / 7.3 / 8.6 / 14.7 / 24.0 | +2k / +2k | 12.5k | -0.03 / -0.02 | +114k / -1.1% / 7 of 10 | +201k / -14.1% / 8 of 10 |
| TL3_HF_NPB05 | urenko_28 | tape_div_div_fade_30336_both WITH | vr800_1+dlt+B_ma_ema | e_t60_s120_T0_cd5 | FULL-1 (bracket) | 11.2 / 12.1 / 12.0 / 5.9 / 16.3 | +6k / +6k | 12.4k | -0.03 / -0.01 | +72k / -7.2% / 9 of 10 | +91k / -10.5% / 8 of 10 |
| TL3_HF_NPA01 | tm180 | confluence_user_u3a_85324_both WITH | B_ma_ema | e_t60_s120_T60_cd5 | PASS | 17.4 / 6.4 / 14.5 / 8.6 / 7.3 | +4k / +15k | 15.1k | 0.02 / -0.02 | +5k / +1.3% / 9 of 10 | +32k / +2.1% / 7 of 10 |
| TL3_HF_NPC04 | time_s_15 | tape_div_div_fade_17259_both WITH | lb20+vr100_1.2+dlt+B_ma_kama | e_t60_s120_T60_cd5 | FULL-1 (bracket) | 15.8 / 11.0 / 12.2 / 9.8 / 2.5 | +0k / +2k | 10.1k | -0.03 / -0.07 | +9k / +0.6% / 9 of 10 | +66k / +2.6% / 7 of 10 |
| TL3_HF_NPB02 | tm180 | confluence_user_u3a_85324_both WITH | vr100_1.5+B_ma_ema | e_t60_s30_T60_cd5 | FULL-1 (bracket) | 11.8 / 7.6 / 5.8 / 9.6 / 7.1 | +3k / +10k | 6.4k | 0.01 / 0.02 | +29k / +11.1% / 7 of 10 | +53k / +3.5% / 5 of 10 |
| TL3_HF_NPC01 | kagi_28 | levels_fvg5_false_break_native_10586_both WITH | dlt+B_psar | e_t60_s30_T60_cd5 | FULL-1 (bracket) | 15.6 / 0.7 / 12.3 / 8.4 / 8.1 | -0k / +4k | 12.9k | 0.02 / -0.04 | +1k / +0.8% / 9 of 10 | +42k / +10.7% / 6 of 10 |
| TL3_HF_NPA10 | pasl_56 | barnative_absorb_exhaust_96739_both WITH | K3of5[psar,adx_di,heikin,hma_turn,ma_kama] | e_t60_s120_T60_cd5 | PASS | 1.5 / 9.1 / 4.7 / 15.4 / 6.1 | -2k / +3k | 12.7k | -0.02 / -0.01 | +30k / +9.6% / 6 of 10 | +4k / -0.9% / 10 of 10 |
| TL3_HF_NPB03 | time_m_10 | bands_avwap0930_fade_0930_91817_both WITH | dlt+B_macd | e_t40_s30_T0_cd5 | FULL-1 (bracket) | 5.0 / 11.9 / 10.4 / 4.3 / 2.7 | +0k / +4k | 5.9k | -0.01 / -0.05 | +33k / +3.3% / 6 of 10 | +95k / -21.3% / 10 of 10 |
| TL3_HF_NPC02 | time_m_5 | trend_adx_di_di_cross_64598_both WITH | vr800_1.3+dlt | e_t40_s60_T60_cd5 | PASS | 9.1 / 3.1 / 7.6 / 8.9 / 8.7 | -2k / +0k | 10.8k | -0.03 / 0.01 | +30k / +1.9% / 6 of 10 | +29k / -5.6% / 10 of 10 |
| TL3_HF_NPA04 | tm180 | confluence_user_u3a_85324_both WITH | dlt+B_hma_turn | d_x25_T35_cd1 | PASS | 7.2 / 8.1 / 4.8 / 5.5 / 7.7 | +3k / +6k | 8.3k | -0.00 / 0.02 | +24k / -3.5% / 10 of 10 | +25k / +1.4% / 7 of 10 |
| TL3_HF_NPA02 | time_m_10 | bands_avwap0930_fade_0930_native_86192_both WITH | dlt | d_x25_T35_cd1 | PASS | 6.6 / 8.8 / 10.7 / 4.9 / 5.7 | +2k / +4k | 6.4k | 0.00 / 0.01 | +40k / +1.1% / 7 of 10 | +103k / -11.3% / 10 of 10 |
| TL3_HF_NPC07 | tm45 | bands_regchan_fade_stderr_61329_both INV | vr1000_1.3+B_macd | e_t120_s120_T60_cd5 | FULL-1 (bracket) | 16.4 / 14.7 / 2.5 / 12.8 / 14.2 | -9k / +14k | 38.5k | -0.07 / -0.07 | +0k / +0.0% / 10 of 10 | +0k / +0.0% / 10 of 10 |
| TL3_HF_NPB01 | pnf_5 | levels_fvg5_retest_native_12339_both WITH | lb20+vr800_1+dlt+B_supertrend | d_x25_T60_cd1 | FULL-1 (bracket) | 5.0 / 8.8 / 7.2 / 5.4 / 4.0 | -6k / +1k | 9.0k | 0.05 / 0.01 | +59k / -5.8% / 10 of 10 | +46k / +2.3% / 6 of 10 |
| TL3_HF_NPB10 | vol_4000 | momentum_cci_zero_68667_both WITH | vwap+vr800_1+dlt+B_heikin | d_x25_T60_cd1 | PASS | 2.3 / 7.6 / 6.8 / 0.2 / 8.8 | +0k / +2k | 9.7k | -0.02 / 0.02 | +33k / -1.6% / 10 of 10 | +31k / -1.9% / 8 of 10 |
| TL3_HF_NPB09 | time_m_10 | bands_avwap0930_fade_0930_native_73401_both WITH | bare | e_t40_s15_T0_cd5 | FULL-1 (bracket) | 3.6 / 6.4 / 7.4 / 3.7 / 5.0 | +0k / +1k | 7.1k | 0.03 / 0.02 | +18k / +0.2% / 7 of 10 | +33k / +0.8% / 8 of 10 |
| TL3_HF_NPA03 | time_m_15 | tape_vpin_fade_native_19573_both WITH | vr800_1.5+B_heikin | e_t60_s120_T0_cd5 | PASS | 5.1 / 6.7 / 14.3 / 2.4 / 12.7 | -9k / -1k | 40.9k | 0.02 / 0.04 | +11k / +5.8% / 9 of 10 | +10k / +1.5% / 8 of 10 |
NOT positive in all five exact periods (9): NPA05, NPA06, NPA07, NPA08, NPA09, NPB07, NPC03, NPC05, NPC08. Tape-to-exact: NPA06 / NPA07 / NPA09 positive in the tape five-period list, one exact period negative.
Trend cells: NPB04, NPC06 (macd zero), NPB06 (macd hist turn), NPC02 (adx di cross); fade cells: NPB05 (tape divergence fade), NPC04 (tape divergence fade), NPA02 / NPB03 / NPB09 (avwap 09:30 fade), NPA03 (vpin fade), NPC07 (INV regression-channel fade).

## 5. Bare vs bare, resize, held-out
Live bare twin TL3_DX_NP_BARE_SBK2F2 (same two books, all keys and layers off, 6 + 6 lots): exact +1,034k / DD 150.1k / worst week -62.4k (P1 and P4 negative). As built (keys + layers, ~3 + 3.3 lots): +847k / 54.6k / -31.2k. Per lot the bare live books earn ~86k and draw ~12.5k each; the new cells earn 4k-147k and draw 4k-41k per lot.
Single add-on held-out (EX-FIT method): table 4.1 columns. Trio NPB05 + NPB01 + NPA04, HELD-OUT, vs AS BUILT: 7 of 10 picked, income +131k, DD -18.6%, worst week -1.1k, DD <= live 10 of 10; vs BARE: income +153k, DD -11.7%, DD <= 7 of 10.
Resize (steepest-ascent lots, <= 4 books, <= 8 lots each, bare 1-lot series scaled linearly: depth / impact untested; file NYPM_lineup_resize.csv):
| base | DD cap | worst week kept | income | max DD | lots | books | HELD-OUT lots | income | DD | worst week | DD<=base |
|---|---|---|---|---|---|---|---|---|---|---|---|
| LIVE AS BUILT + new | 1.0x base DD | True | +1980k | 53.3k | 12 | NPB05 x3; NPB06 x3; NPB08 x3; NPC06 x3 | 13.6 | +400k | +16.0% | -5.1k | 3 of 10 |
| LIVE AS BUILT + new | 1.0x base DD | False | +2058k | 54.5k | 12 | NPB05 x2; NPB06 x3; NPB08 x3; NPC06 x4 | 14.4 | +469k | +29.0% | -5.6k | 4 of 10 |
| LIVE AS BUILT + new | 1.5x base DD | False | +2404k | 80.2k | 12 | NPB04 x4; NPB06 x2; NPB08 x1; NPC06 x5 | 16.8 | +601k | +64.0% | -24.4k | 1 of 10 |
| LIVE AS BUILT + new | 2.0x base DD | False | +3222k | 108.7k | 19 | NPB04 x7; NPB06 x5; NPB08 x1; NPC06 x6 | 23.6 | +858k | +116.6% | -36.6k | 0 of 10 |
| LIVE BARE + new | 1.0x base DD | True | +3422k | 118.3k | 21 | NPB04 x4; NPB06 x3; NPB08 x8; NPC06 x6 | 19.9 | +722k | -10.0% | -16.9k | 9 of 10 |
| LIVE BARE + new | 1.0x base DD | False | +4436k | 147.2k | 29 | NPB04 x8; NPB06 x7; NPB08 x6; NPC06 x8 | 28.9 | +1028k | +14.9% | -35.8k | 5 of 10 |
| LIVE BARE + new | 1.5x base DD | False | +4686k | 162.6k | 32 | NPB04 x8; NPB06 x8; NPB08 x8; NPC06 x8 | 31.8 | +1109k | +22.8% | -38.2k | 4 of 10 |
| LIVE BARE + new | 2.0x base DD | False | +4686k | 162.6k | 32 | NPB04 x8; NPB06 x8; NPB08 x8; NPC06 x8 | 32.0 | +1114k | +23.2% | -38.5k | 4 of 10 |
Reading: at equal in-sample DD the lineups earn 2x to 4x the base, but the HELD-OUT DD is 16% to 29% worse than the base (3-4 of 10 splits at or below base DD) when the DD headroom is used: that does not hold out against live AS BUILT. Against live BARE with the worst-week constraint kept (row 1.0x, True) the held-out DD is -10.0% with DD <= base in 9 of 10 (+722k, worst week -16.9k): that row does hold. Against AS BUILT only the small, uncorrelated add-ons (section 1 trio at <= 4 lots each, constraint = DD and worst week not worse on the training periods) cut held-out DD. Keyed / layered rows: NOT DONE (no NY PM layer adapter; SZW3 / DLC N=3 / STK -6R and the give-back keys are owed).

## 6. Capacity note
Each cell trades about 0.4-3 per session (400-2,100 trades in 42 months); 4 lots on 3 cells = 12 extra NQ contracts, comparable to the live 6 + 6; linear scaling of 1-lot series, no impact model.

## 7. Caveats and what is owed
* Packs (KO_PACK format, signal tables for 20261106 and 20261110) NOT written: held-out first; the three trio cells are the candidates (NPB05 urenko_28 tape_div_div_fade, NPB01 pnf_5 levels_fvg5_retest_native, NPA04 tm180 confluence_user_u3a). NPB05 and NPB01 are price-built (range-rule re-score vs full-date rule owed); NPB05 and NPB01 are gate FULL-1 (one bracket neighbour fails), NPA04 literal PASS.
* The live set holds two books (sessions.json); the D8 NY PM spec lists four (BRP30, BRS8U, BRF80_40, BRP60): the comparison row is the two-book set.
* Selection: 28 cells from 601 gate leads from 104M combos with no null excess; the exact 5/5 filter used all periods. 3,570 L2 passers not tested. B-family and anch_* rows ungated. T3 print-count rows not gated.
* Bare 1-lot add-on series; the live side is as built (keys + layers) in one comparison and bare in the other; layers on the add-ons not applied.
