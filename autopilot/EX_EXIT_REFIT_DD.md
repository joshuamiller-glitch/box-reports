# EX_EXIT_REFIT_DD: exit-key re-fit for whole-book drawdown (EX-GATE, order 3 Dec 01:06Z item 3; research only; STATUS: RUNNING, tables fill as exact rows land)

LABELS: exact engine, size-neutral (SN) v84 whole book = TL3_EXS_SN1_AS84 + _LO + _NY + _NP exact daily, 2023-09..2026-10, in-sample; score = income per whole-book max DD (v84 base +3,925k / DD 38.2k / 102.8 per EX-NYPM). Keys are in fractions (give-back arm/keep of the range, trail as multiples of R, cut/stuck by minutes and fraction), so they scale with lots (no dollar thresholds). Held-out = 10 two-of-five block pairs; WF(a) = rolling pick on the trailing 183 days scaled so trailing max DD equals the base's, count the next 14 days a win if it earns more than the base; WF(b) = next-14-day income per DD above base; OLD = the old window count (DD <= base and worst week >= base), kept as a label.

## 1. What is queued (all class -3, queue_rows_safe + reorder dry/real, sorted-equal True)
| block | sets | rows | scope | lands |
|---|---|---|---|---|
| NY AM keys on NMA06 (MF8, x5) | 15 | 555 | profit G75_30, G90_30, G67_50, G75_50, G50_30, TR30_1, TR50_1, TR50_2, TR75_1; loss CUT15_50, CUT15_75, CUT30_50, CUT30_75, STK30_25, STK60_25; base has NO key on this stream | queued 2026-12-03 ~01:50Z; ~2-4 h after (queue length) |
| NY AM keys on NMD03 (MF11, x8) | 15 | 555 | same 15 keys | same |
| Asia keys (v84 MX16 + V3A02 + MX02 + V3A21 on TL3_EXS_SN1_AS84) | not yet | | needs the Asia SN set's per-book manager layout (EX-NYPM owns it) | after NY AM |
| NY PM keys (TL3_EXS_SN1_NP) | not yet | | same | after Asia |
Set names TL3_EXG_NY_<NMA06|NMD03>_<key>; builder code/exit_refit/build_ny_keys.py, scorer code/exit_refit/score_keys.py (whole-book metrics, held-out, WF a/b, OLD label).

## 2. Results
(not landed: the first exact rows of TL3_EXG_NY_* were queued minutes before this page was written; the table below is filled by score_keys.py when 36+ months are DONE for a set)
