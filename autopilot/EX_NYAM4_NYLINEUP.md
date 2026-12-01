# EX_NYAM4_NYLINEUP: NY AM lineup that keeps NY-FIB, new cells only if they pass the perturbation gate (EX-NYAM4, 2026-12-01; research only; tables first, caveats last)
Labels: NY-FIB / live stack = EXACT engine, p484, as-built lots (TL3_DX_NY_SBK4_K1T30 books MF1 NY-FIB, MF2 NY-VA, MF4 NY-NODE, MF5 NY-OFI), 37 months 2023-09..2026-10; BARE rows = TL3_ALN_NY_STKLIVE_BARE (same four books, 1 lot, scaled to 4/4/4/2 lots, bare vs bare); new cells = TAPE estimator 1 lot x 4 lots linear (NOT exact, capacity not checked), balanced, pass-60, positive in all five periods, floor >= 1 trade/session, NARROW (stop <= 2x target), no L2 variant, no tick / imbalance / cdr row, exact-split volume rows (V3b). Weekly basis for the mixes (Monday weeks 2024-05-13..2026-11-13, Nov 2025 zeroed on both sides): worst week and weekly max DD, not daily. In-sample unless marked walk-forward.

## 1. References: NY-FIB alone on the five periods and both worst quarters, live stack AS BUILT and BARE (exact, daily)
| row (exact engine, daily series, Nov 2025 zeroed, in-sample) | P0 / P1 / P2 / P3 / P4 | worst period | max DD (P0..P4 window) | worst week | Q Aug-Oct 2023 | Q Jan-Mar 2025 | total 2023-09..2026-10 |
|---|---|---|---|---|---|---|---|
| NY-FIB alone AS BUILT (MF1, as-built lots) | +296.8k / +222.2k / +137.7k / +310.9k / +137.3k | +137.3k | 89.6k | -48.5k | +6.4k (Sep-Oct only) | +177.4k | +1098.2k |
| NY AM live stack AS BUILT (MF1+MF2+MF4+MF5) | +831.5k / +158.2k / +295.0k / +509.8k / +308.8k | +158.2k | 113.0k | -53.9k | -3.7k (Sep-Oct only) | +282.5k | +2280.7k |
| NY-FIB alone BARE (TL3_ALN_NY_STKLIVE_BARE MF1, x4 lots) | +79.9k / -12.1k / -22.4k / +89.9k / -40.7k | -40.7k | 70.5k | -22.1k | +1.0k (Sep-Oct only) | +100.0k | +33.9k |
| NY AM live stack BARE (MF1,MF2,MF4,MF5 x 4/4/4/2 lots) | -80.9k / -129.3k / -1.2k / +253.1k / +247.5k | -129.3k | 378.6k | -72.7k | -37.0k (Sep-Oct only) | +233.2k | +325.9k |

Reading: NY-FIB as built is positive in 5 / 5 periods and in both worst quarters (Jan-Mar 2025 +177.4k; Aug-Oct 2023 only Sep-Oct available, +6.4k); it carries max DD 89.6k and worst week -48.5k at its live lots. Bare, the same books lose in 3 of 5 periods (live stack BARE worst period -129.3k, DD 378.6k): the layers are what make the live NY AM stack work, so any new BARE cell must be compared bare-vs-bare.

## 2. GATE result (code/gate/gate.py, GATE_SESS=3, tape, 1 lot, corrected scale, P0..P4; 60 cluster leads of the V3b pool, 20 fades)
PASS 6 of 60, FAIL 43, not testable (ERR_BASE) 11 (rows swing_pct_5, lbrk_3_40, renko_10, vol_2600/vol_4000 bare-base, kagi_14: the gate's base evaluation failed on these rows). FADE cells passing the gate: NONE (all 20 fade leads failed or were untestable; the three best-mix cells of the ungated search, incl. the INV fade pasl_20 e_t120_s30_T60, all FAIL on a one-step bracket neighbour). Passers: pasl_14 e_t120_s30_T60 (WITH), rng_14 e_t120_s120_T60, pnf_5 e_t120_s120_T0, lbrk_3_10 e_t120_s120_T60 (3 near-identical variants; lbrk has no trigger neighbour: n/a, not a clean pass). All six passers are 120-point-target cells with about 1 trade per session. Full table: session_proc/nyam4/X/gate_ny60_summary.csv.

## 3. Mixes (weekly basis; new cells = gate PASS only)
| lineup (weekly basis, P0..P4 weeks 2024-05-13..2026-11-13, Nov 2025 zeroed; exact engine for live books, tape x4 lots for new cells; in-sample) | P0 / P1 / P2 / P3 / P4 | worst period | worst week | weekly max DD | total |
|---|---|---|---|---|---|
| NY-FIB alone (exact, as built lots, TL3_DX_NY_SBK4_K1T30 MF1) | +306.0k / +213.0k / +140.7k / +300.4k / +144.8k | 140.7k | -48.5k | 63.2k | +1104.9k |
| NY AM live stack AS BUILT (MF1+MF2+MF4+MF5, exact) | +869.0k / +120.7k / +297.9k / +501.4k / +314.3k | 120.7k | -53.9k | 76.2k | +2103.3k |
| NY AM live stack BARE (TL3_ALN_NY_STKLIVE_BARE books MF1,MF2,MF4,MF5 x as-built lots 4/4/4/2, exact) | -103.3k / -106.9k / -14.5k / +249.0k / +265.0k | -106.9k | -72.7k | 355.8k | +289.2k |
| NY-FIB BARE alone (x4 lots) | +84.3k / -16.4k / -27.3k / +94.8k / -40.7k | -40.7k | -22.1k | 67.5k | +94.7k |
| NY-FIB + 3 new cells (free): pasl_14 e_t120_s30_T60_cd5 WITH; pnf_5 e_t120_s120_T0_cd5 WITH; lbrk_3_10 e_t120_s120_T60_cd5 WITH | +929.0k / +574.7k / +463.8k / +661.0k / +426.4k | 426.4k | -105.0k | 118.4k | +3054.9k |
|    cell alone x4: pasl_14 | bands_avwap0830_walk_0830_native_34558_both_WITH | ema100+vr100_1.2+B_adx_di | e_t120_s30_T60_cd5 | +147.3k / +39.7k / +61.2k / +77.3k / +91.0k | 39.7k | -19.6k | 46.4k | +416.5k |
|    cell alone x4: pnf_5 | levels_fibr_dev_retest_50272_both_WITH | ema200+vr800_1+dlt+B_hma_turn | e_t120_s120_T0_cd5 | +203.3k / +169.3k / +149.2k / +143.0k / +58.7k | 58.7k | -54.7k | 142.2k | +723.5k |
|    cell alone x4: lbrk_3_10 | levels_fibr_on_break_native_63797_both_WITH | vwap+lb20+vr100_1.5+dlt+B_macd | e_t120_s120_T60_cd5 | +272.4k / +152.6k / +112.7k / +140.4k / +131.9k | 112.7k | -79.3k | 98.1k | +810.1k |
| NY-FIB + 3 new cells (fade_forced): pasl_14 e_t120_s30_T60_cd5 WITH; pnf_5 e_t120_s120_T0_cd5 WITH | +656.6k / +422.0k / +351.1k / +520.7k / +294.5k | 294.5k | -67.1k | 103.9k | +2244.9k |
|    cell alone x4: pasl_14 | bands_avwap0830_walk_0830_native_34558_both_WITH | ema100+vr100_1.2+B_adx_di | e_t120_s30_T60_cd5 | +147.3k / +39.7k / +61.2k / +77.3k / +91.0k | 39.7k | -19.6k | 46.4k | +416.5k |
|    cell alone x4: pnf_5 | levels_fibr_dev_retest_50272_both_WITH | ema200+vr800_1+dlt+B_hma_turn | e_t120_s120_T0_cd5 | +203.3k / +169.3k / +149.2k / +143.0k / +58.7k | 58.7k | -54.7k | 142.2k | +723.5k |

| walk-forward (causal, pick on earlier periods only) | test period | FIB alone net / DD | FIB + picked cells net / DD | picked cells |
|---|---|---|---|---|
| P4+P3 | P2 | +140.7k / 63.2k | +432.5k / 168.2k | pasl_14 e_t120_s30_T60_cd5; rng_14 e_t120_s120_T60_cd5; lbrk_3_10 e_t120_s120_T60_cd5 |
| P4+P3+P2 | P1 | +213.0k / 61.6k | +574.7k / 114.9k | pasl_14 e_t120_s30_T60_cd5; pnf_5 e_t120_s120_T0_cd5; lbrk_3_10 e_t120_s120_T60_cd5 |
| P4+P3+P2+P1 | P0 | +306.0k / 53.3k | +929.0k / 67.9k | pasl_14 e_t120_s30_T60_cd5; pnf_5 e_t120_s120_T0_cd5; lbrk_3_10 e_t120_s120_T60_cd5 |

## 4. Plain answer
* Nothing beats the live NY AM books beside NY-FIB on DRAWDOWN: adding the gated cells at 4 tape lots raises income and worst-period net (worst period +426k vs NY-FIB alone +141k) but DEEPENS the worst week (-105.0k vs -48.5k) and the weekly max DD (118.4k vs 63.2k); in the causal walk-forward the picked cells raised net in 3 of 3 test periods but the DD was worse in 2 of 3 (P2 168.2k vs 63.2k, P1 114.9k vs 61.6k; P0 67.9k vs 53.3k). Smaller lots would scale both, so the ratio, not the level, is what matters: the gated cells do not offset NY-FIB's drawdown.
* The live NY AM stack AS BUILT (4 books) is the reference: +869k / +121k / +298k / +501k / +314k, weekly DD 76.2k; a lineup that keeps NY-FIB and replaces the other three books must beat that on the same basis: none of the gated mixes was compared at equal lots (needs exact-engine twins) and none was built on the exact engine.
* No fade passes the gate; no fade is forced.
* Every number for the new cells is tape x 4 lots linear; the 120-point-target cells have one trade per session and a few large winners: capacity / real fills at 4 lots are unchecked. Exact-engine twins (class -5 queue) were NOT built: Asia fit rows keep priority.

## 5. Caveats
Tape not exact; in-sample selection over about 1.05 billion combos with a null ratio of ~1.0x for balanced passes at floor 1 (KNOCKOUT_NYAM_V3b): the gate and the walk-forward are the only guards; 11 of 60 leads could not be gated; the pool excludes L2-filter cells (the gate's tape path stubs L2) and imbalance / cdr / tick rows; NY-FIB weekly series use trading-day = ET exit + 7 h and the tape cells use the session trading date; the BARE live rows use book numbers MF1/2/4/5 of TL3_ALN_NY_STKLIVE_BARE (book mapping checked only by trade counts).
