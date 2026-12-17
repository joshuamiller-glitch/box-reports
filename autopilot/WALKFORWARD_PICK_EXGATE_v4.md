# WALKFORWARD_PICK_EXGATE_v4 (EX-GATE; adds the NO-HALT (NH) Asia reruns to v3; v1 to v3 stay; same rule and definitions as v1: 183-day window, loser = negative R against no gate in ANY earlier calendar half-year, sensitivity = previous half-year only, 14-day decisions 2025-07-03 to 2026-11-19, 37 periods, no gate / no rule never a pick; fixed before any result was looked at)
Data: EX-LON's runs, no-halt copies (no 3-consecutive-stops halt on KO-FIB, KO-FADE, KO-V3B16), 29 months 2024-07..2026-12 without 2025-11; R = gross / (lots x 20 x stop) with EX-LON's stops. Run on box 1 from the mirror (sync_runs.sh); the same script reproduces the serverC results exactly. Halted and no-halt sets are never mixed inside one pick. Reference no gate = S1B-COMB_ASIA_NHLLHIST_EXLON; live gate = S1B-COMB_ASIA_NHGAMAIN_ST70_3m_EXLON.
## Asia gates, no-halt copy: 10 gate sets (live ST70 3m, ST70 15m RR, ST10x2 30m RR, MACD 30m RR, ZLEMA8 30m RR, GASLOW MACD 30m RR, GR2 ATRX30m / RSI7 30m / STOCH60m after ST70, GR2 ST70 plus L10 flow)
| row | trades | total R | worst drawdown R | worst week R | switches | fallback periods |
|---|---|---|---|---|---|---|
| CHAIN, main definition | 4,062 | +235.03 | 40.32 | -18.48 | 1 | 24 of 37 (no gate held) |
| CHAIN, sensitivity (previous half-year only) | 3,684 | +216.81 | 31.06 | -11.74 | 2 | 14 of 37 |
| NO GATE, same periods | 4,398 | +224.84 | 40.32 | -18.48 | | |
| LIVE gate (ST70 3m) fixed | 3,222 | +188.86 | 31.06 | -11.74 | | |
Hindsight-fixed, for scale: ST70 15m +179.76 / 20.45, RSI7 30m after ST70 +168.24 / 25.58, GASLOW MACD 30m +166.56 / 26.11, ZLEMA8 30m +156.56 / 23.91. With only the 5 sets that existed first (live ST70 3m + the four round-2 sets) the chain equals no gate in all 37 periods (+224.84 R) on the no-halt copy and (+227.72 R) on the halted copy: the gain comes entirely from the ST70 15m gate.
## Asia near-target rules, no-halt copy: all 15 rule sets (XG1..XG9, XK1, XL1..XL3, XW1, XW2)
| row | trades | total R | worst drawdown R | worst week R | switches | fallback periods |
|---|---|---|---|---|---|---|
| CHAIN, main definition | 4,451 | +237.21 | 40.32 | -18.48 | 7 | 10 of 37 |
| CHAIN, sensitivity | 4,449 | +235.26 | 40.32 | -18.48 | 8 | 10 of 37 |
| NO RULE, same periods | 4,398 | +224.84 | 40.32 | -18.48 | | |
Hindsight-fixed: XL2 +245.14 / 40.10, XL3 +241.23 / 36.85, XG1 +235.23 / 37.87, XG2 +233.02 / 38.84, XG3 +232.99 / 39.27. With the first 5 sets only (XG1, XG9, XL2, XL3, XW2): chain +235.96 R (halted copy, same 5 sets: +238.83 R against +227.72 R).
READING (what is measured; not a recommendation): on the no-halt copy the Asia gate chain earns +10.19 R more than no gate at the same worst drawdown and worst week by following the 15-minute Supertrend gate in 13 of 37 periods; under the previous-half-year-only definition the same chain earns 8.03 R LESS than no gate (with a lower drawdown), so the sign of the gate gain depends on the loser definition. The near-target chain earns +12.37 R (main) and +10.42 R (sensitivity) more than no rule at the same worst drawdown: the sign is the same under both definitions. Both gains rest on 37 two-week periods in one history. Files (relay_export): PICKWF_ASIA_NH10_*, PICKWF_NEARTARGET_ASIA_NH15_*, PICKWF_ASIA_NH_*, PICKWF_ASIA_H5_*, PICKWF_NT_ASIA_NH_*, PICKWF_NT_ASIA_H5_* (periods, summary, fixed_top8). Not run yet: London on the no-halt copy (EX-LON), NY PM (gates have fewer than 30 months), NY AM near-target (running).
