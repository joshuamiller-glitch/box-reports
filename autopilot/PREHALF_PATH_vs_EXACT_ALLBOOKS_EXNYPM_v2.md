# PRE-HALF CUT-HALF: PATH vs EXACT, FILLED (EX-NYPM, 12 Dec 2026; supersedes the skeleton PREHALF_PATH_vs_EXACT_ALLBOOKS_EXNYPM.md)
Exact: EXGATE_PW_NY_rows_v1.csv, EXGATE_PW_NP_rows_v1.csv (cells C30 / C60 / C120 s x T25 / T33 = quarter / third of the stop), exact-engine d_income vs base. Path: NYNP_PREHALF_PATH_EXNYPM_v2_CAPLOTS.md (cap lots, HIGH-size entries, 32 weeks; path (tape), NOT exact). Sign = same sign of the 32-week delta; path / exact = size ratio, usable if 0.5-2. DOW and konmc01 have no PW row (DOW only in the PQ C30 T25 cell, below; konmc01 none).

| book | cell | path 32 wk (HIGH size) | exact 32 wk | exact history 124 wk | exact last 13 wk | exact worst-day change (history) | sign | path / exact | verdict |
|---|---|---|---|---|---|---|---|---|---|
| NP-BOND | C120 quarter T25 | -4,015 | -4,005 | -14,876 | +0 | +0 | match | 1.00 | path reliable |
| NP-BOND | C120 third T33 | +0 | +0 | -7,771 | +0 | +0 | match | - | both zero |
| NP-BOND | C30 quarter T25 | +0 | +0 | -1,258 | +0 | +0 | match | - | both zero |
| NP-BOND | C30 third T33 | +0 | +0 | +1,917 | +0 | +0 | match | - | both zero |
| NP-BOND | C60 quarter T25 | -3,985 | -4,095 | +1,026 | +0 | +0 | match | 0.97 | path reliable |
| NP-BOND | C60 third T33 | +0 | +0 | +5,121 | +0 | +0 | match | - | both zero |
| NP-DELTA | C120 quarter T25 | +4,140 | +3,880 | +17,140 | +3,540 | +0 | match | 1.07 | path reliable |
| NP-DELTA | C120 third T33 | +2,680 | +2,420 | +9,760 | +0 | +0 | match | 1.11 | path reliable |
| NP-DELTA | C30 quarter T25 | +1,580 | -5,110 | -5,900 | +0 | +0 | MISS | -0.31 | path off |
| NP-DELTA | C30 third T33 | +0 | +0 | -4,090 | +0 | +0 | match | - | both zero |
| NP-DELTA | C60 quarter T25 | +3,780 | +3,520 | +4,460 | +0 | +0 | match | 1.07 | path reliable |
| NP-DELTA | C60 third T33 | -520 | -460 | -5,960 | +0 | +0 | match | 1.13 | path reliable |
| NY-NODE | C120 quarter T25 | -22,042 | -15,990 | -35,255 | -11,665 | +785 | match | 1.38 | path reliable |
| NY-NODE | C120 third T33 | -16,178 | -12,310 | -30,695 | -7,035 | +0 | match | 1.31 | path reliable |
| NY-NODE | C30 quarter T25 | -8,948 | -7,615 | -31,740 | -5,310 | +0 | match | 1.18 | path reliable |
| NY-NODE | C30 third T33 | -2,752 | -5,725 | -22,455 | -1,485 | +0 | match | 0.48 | path off |
| NY-NODE | C60 quarter T25 | -12,840 | -12,850 | -42,085 | -7,915 | +1,065 | match | 1.00 | path reliable |
| NY-NODE | C60 third T33 | -9,712 | -9,680 | -37,490 | -7,915 | +0 | match | 1.00 | path reliable |
## Session level and worst day (exact)
- NY AM session (NODE cut): history -22,455 to -42,085 in every cell, 13 weeks -1,485 to -11,665, 32 weeks -5,725 to -15,990; worst day unchanged (-29,826) or worse (C120 T25 -30,980, 13 weeks -23,924 vs -21,989).
- NY PM session (DELTA + BOND; no DOW row in PW): history -7,158 (C30 T25) to +5,486 (C60 T25), 32 weeks -5,110 to +2,420; worst day unchanged in every cell. The NP picture is "about zero", with books offsetting: C120 T25 DELTA +17,140 against BOND -14,876 (session +2,264).
- DOW (PQ cell, C30 T25 all sizes): history +1,385, 32 weeks +1,990, last 13 weeks -2,695; worst day -16,512 -> -13,707; path (HIGH size) +7,088: sign match, 3.6x too big.
- DELTA PQ cell (C30 T25, all sizes): history -32,680, 32 weeks -14,540. The PW cell for the same 30 s quarter on DELTA is -5,900 history / -5,110 32 weeks: the PQ cell cuts all lot sizes and the PW cell is the HIGH-size cell my path models, so the earlier "DELTA C30 missed" compared my HIGH-size path (+1,580) with the all-sizes PQ number (-14,540): a definition mismatch, with the like-for-like cell (PW, -5,110) still a sign miss (+1,580 vs -5,110).

## VERDICT PER CELL (sign / size)
1. 17 of 18 path cells give the exact sign on the 32 weeks (counting both-zero as a match; 5 are both-zero, 12 non-zero matches); one sign miss (DELTA C30 quarter). Ratios on the 12 non-zero cells that match: 0.48 to 1.38; eleven inside 0.5-2, one just outside at 0.48 (NODE C30 third). The path is therefore a good replica of the exact engine on the same 32 weeks for HIGH-size cut-half cells: NODE ratios 0.48-1.38, DELTA 1.07-1.13, BOND 0.97-1.00.
2. THE PROBLEM IS THE WINDOW, not the replay: BOND C60 T25 is -4,095 in the 32 weeks and +1,026 in history; BOND C60 T33 0 vs +5,121; DELTA C60 T33 -460 vs -5,960; DELTA C120 +3,880 vs +17,140. A path lead from 32 weeks cannot tell the history sign (flips on BOND, matches in sign on NODE and DELTA C120). 13 weeks are zero on most NP cells (the cut rarely fires).
3. Verdict, as the coordinator read: NY cut-half is a loss in every cell and window (no piece); NP is about zero with offsetting books and no worst-day change (no piece); DOW C30 T25 helps the DOW worst days only (+13.5k on the 15 worst days) with flat income and a negative last 13 weeks: not coded. The lead reading is right with two precisions: "NP about zero" ranges -7.2k to +5.5k on the session in history; "DELTA C30 T25 -32.7k" is the all-sizes PQ cell (HIGH-size PW cell: -5.9k).
