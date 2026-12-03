# EX-GATE: books picked for steady offset to v84, not episodes (order 1300Z item 2)

Labels: exact engine 1-lot MF1 daily series (TL3_HF_* sets, 988 sets with >= 36 months, size-neutral base), base v84 = TL3_EXS_SN1_AS84 + SN1_LO + SN1_NY + SN1_NP (+3,925k, DD 38.2k, score 102.8, income / whole-book max DD), daily series 2023-09..2026-10, Nov 2025 zeroed, fee $4.84/lot included, in-sample. Periods P0 2026-05-13..11-13, P1 2025-11-13..2026-05-12, P2 2025-05-13..11-12, P3 2024-11-13..2025-05-12, P4 2024-05-13..11-12. Joint columns below are LINEAR adds (exact 1-lot series x k added to the exact base daily series; layers and caps NOT re-run): estimates, not exact joint rows.

## Stage 1: screen (all registry sets, correlation with v84 daily; weekly shown in the CSV)
Rule: daily correlation <= +0.05 in >= 4 of 5 periods AND own 1-lot net > 0 in >= 4 of 5 periods. 988 sets: 98 pass the correlation test, 805 the net test, 66 both. Correlation is scale-free so 1-6 lots share one row. CSV: session_proc/EX_STEADY_OFFSET_screen.csv (all 988, daily and weekly correlations whole + per period, nets per period).

## Stage 2: exact-series luck on v84 (decided rule: +-3..31 step 2, zero-fill, strict beat, 27 of 30), lots 1-6, score above base 102.8
66 sets x 6 lots; 14 sets pass at some lots (35 rows). CSV session_proc/EX_STEADY_OFFSET_luck.csv.

## Stage 3: nested held-out (lots picked on 3 of 5 periods, read on the other 2; 10 splits) and rolling walk-forward (lots 0-6 re-picked every 14 d on trailing 183 d; income per DD in the P4..P0 span, base same span 90.3 / DD 38.2k)
| Set | Best linear row (k: score / DD k / luck) | Corr whole / P0..P4 | Net P0..P4 (1 lot, k$) | Held-out score / DD (of 10) | WF score / DD k | Perturbation tiers on file |
|---|---|---|---|---|---|---|
| NFA (NY AM early-open) | x2: 110.3 / 37.3 / 28 (x3 110.2/38.1/29; x4 107.1/40.1/30) | -0.16 / -0.20 -0.20 -0.12 -0.12 -0.15 | +21 +2 +19 +31 +4 | 10 / 7 | 96.9 / 37.3 | FAILED gate A, plateau (EX_NY_NEWFAMILY) |
| NPB03 (NY PM) | x6: 117.3 / 35.5 / 29 (x3 114.0/35.5/28) | +0.02 / +0.05 +0.03 +0.04 -0.02 -0.10 | +5 +12 +10 +4 +3 | 8 / 7 | 94.7 / 38.2 | FULL-1 pass, one bracket neighbour fails (status FAIL literal) |
| OOS16_tick_300 | x4: 117.7 / 34.4 / 30 (x3 113.7/35.3/30) | +0.03 / +0.04 +0.15 +0.03 -0.10 0.00 | +8 +5 +7 +3 +5 | 6 / 5 | 102.3 / 35.0 | not on file |
| NPA10 (NY PM) | x3: 114.2 / 35.5 / 29 | -0.00 / +0.05 +0.14 -0.03 -0.07 -0.04 | +1 +9 +5 +15 +6 | 6 / 5 | 85.6 / 41.3 | PASS (all tiers) |
| LAD0_rv_12_20_4 | x2: 110.1 / 36.3 / 30 | -0.09 / -0.11 -0.11 +0.05 -0.20 -0.09 | +21 +6 -4 +7 +6 | 4 / 4 | 84.5 / 41.5 | not on file |
| LAD4_anch_PDN_B25_2 | x1-3: 107.3 / 37.1-38.1 / 30 | +0.06 / +0.01 +0.01 +0.03 +0.24 +0.04 | +11 -4 +17 +18 +16 | 5 / 5 | 99.6 / 36.8 | not on file |
| OOS7_kagi_20 | x3: 115.4 / 36.0 / 30 | +0.02 / +0.11 +0.04 -0.02 -0.10 -0.05 | +34 +20 +23 +1 +6 | 6 / 6 | 80.8 / 48.1 | not on file |
| NPC04 (NY PM) | x5: 107.5 / 39.2 / 30 | -0.04 / +0.03 +0.03 -0.01 -0.09 -0.11 | +16 +11 +12 +10 +2 | 6 / 0 | 89.4 / 40.5 | FAIL (1 bracket nb), FULL-1 pass |
| NPA04 / NPA04b1 | x1: 107.1-107.5 / 36.9 / 30 | -0.01 / +0.03 -0.04 0.00 -0.06 -0.04 | +7 +8 +5 +5 +8 | 5 / 4, 3 / 3 | 87.5 / 40.6 | PASS (all tiers) |
| NPA06 (NY PM) | x3: 105.8 / 39.3 / 30 | +0.00 / -0.09 +0.02 +0.19 -0.14 +0.04 | -2 +20 +14 +35 +22 | 5 / 3 | 75.6 / 49.0 | PASS |
| LNJ18 | x1: 104.1 / 37.8 / 28 | +0.06 / +0.14 +0.05 +0.04 -0.03 +0.03 | +4 +5 +8 +2 +1 | 6 / 5 | 85.1 / 40.9 | not on file |
| MX31 | x1: 104.5 / 38.0 / 28 | +0.01 / +0.03 -0.01 -0.03 0.00 +0.07 | +8 +7 +30 -4 +5 | 2 / 2 | 68.7 / 51.4 | FAIL (gate) |

Reading (linear, in-sample):
- None clears the requested bundle cleanly. Held-out >= 8 of 10 on both score and DD: NFA (10 / 7) and NPB03 (8 / 7) are the only two, and neither is clean: NFA failed gate A and its plateau test earlier (EX_NY_NEWFAMILY); NPB03 fails the literal bracket-neighbour tier.
- Best offset by whole-book DD: OOS16_tick_300 x3-4 (DD 35.3k / 34.4k at score 113.7 / 117.7, luck 30, WF score 102.3 with DD 35.0k, held-out 6 / 5), NPB03 x3-6 and NPA10 x1-3 (DD 35.5k). Equal-DD walk-forward score above the 90.3 span-base: NFA 96.9, OOS16 102.3, LAD4 99.6, NPB03 94.7.
- Correlation: the clearly negative ones are NFA (-0.16) and LAD0_rv (-0.09); the rest are near zero.
- v84's NY PM already carries NP books; NP cells (NPB03, NPA10, NPC04, NPA04, NPA06) as linear adds do not account for the NP stack cap. The exact joint row (caps scaled) is the open step.
- Not run for every cell: neighbour / drift tiers exist only for the NP cells (NYPM_cells_labels.csv) and the Asia/NYC families. For OOS16, OOS7, LAD0, LAD4, LNJ18 the cell definitions (row, trigger, variant) are not in a gate-ready table; neighbours, drift percentile and the exact joint row are OPEN for these.

## Next (open)
1. Exact joint rows on v84 with lots-scaled caps for NFA x2-3, NPB03 x3, NPA10 x2, OOS16 x3-4, then held-out, nested, equal-DD WF on those exact series.
2. Neighbour and drift gates for OOS16, OOS7, LAD0, LAD4.

## Update (LEAD target: earnings when v84 loses in the open hour)
Windows = the ten deepest episodes (autopilot/ex_fit_work/anatomy_episodes.json) + the ten worst Mon-Sun weeks of v84 = 20 windows, 129 trading days (union), v84 P&L in them -210k. "Bad days" = the worst 5% of v84 days (58 days). Per-set earnings are the exact 1-lot MF1 series (1 lot, $k = sum over windows). CSV (all 988 sets): session_proc/EX_STEADY_OFFSET_windows.csv.

| Set (luck-pass) | 1-lot net in the 20 windows | windows positive (of 20) | net on v84 worst-5% days | positive days of 58 |
|---|---|---|---|---|
| NFA | +45.5k | 14 | +30.0k | 29 |
| NPC04 | +19.4k | 14 | +11.8k | 21 |
| LNJ18 | +15.7k | 11 | +1.1k | 17 |
| LAD0_rv_12_20_4 | +12.5k | 12 | +13.4k | 11 |
| NPA06 | +11.9k | 10 | +3.6k | 21 |
| NPA10 | +11.8k | 11 | -3.3k | 10 |
| OOS7_kagi_20 | +10.7k | 12 | +4.8k | 28 |
| NPA04 / NPA04b1 | +9.0k / +5.7k | 13 / 12 | +4.1k / +3.7k | 17 / 16 |
| LAD4_anch_PDN_B25_2 | +7.7k | 10 | -1.1k | 11 |
| OOS16_tick_300 | +1.5k | 11 | +2.8k | 34 |
| NPB03 | -0.0k | 10 | +0.8k | 10 |
| MX31 | -3.8k | 9 | +8.4k | 29 |

Reading: ranked by what they earn when v84 fails, NFA (NY AM early-open cell, the open-hour fade family) is first by a wide margin (+45.5k at 1 lot, positive in 14 of 20 windows, +30k on the worst 5% of days, correlation -0.16, positive net in all 5 periods, held-out 10 / 7, WF 96.9 vs 90.3). The earlier verdict on NFA stands as the caveat: it failed gate A / plateau in EX_NY_NEWFAMILY, so it is the best offset by anatomy but an island by perturbation. OOS16 and NPB03, best by DD in the linear add, earn nothing special in the windows (+1.5k, -0.0k): their DD gain is not an open-hour offset. NPC04 (+19.4k, 14 of 20 windows, 21 of 58 bad days) is the best NP offset; it fails one bracket neighbour and has held-out DD 0 / 10 (lots 5-6 over-reach).
Outside the correlation rule (ranking by window earnings only, positive in >= 4 of 5 periods): the NY AM renko_14 L-sets (NYT4/NYT6 L3-L6, NYK6, NYQ4: +50k to +150k per lot in the windows) and RDO12/RDO21 L6, FD_M28N_L6 (+65k): these correlate +0.05..+0.13 with v84 (n_low 1-2 of 5) so they fail the "near-zero" rule; they are the strongest earners in the failure windows and the next ones to gate (luck, neighbours, drift, exact joint) if the correlation rule is relaxed to <= +0.15.

## SECONDARY tier (correlation <= +0.15), labelled; PRIMARY tier above is unchanged
Families named by LEAD: NY AM renko_14 L-sets (NYT4, NYT6, NYK6, NYQ4), RDO12 / RDO21 L6, FD_M28N_L6 (20 sets). Sets named _L<n> carry n lots, so the per-lot series (set / n) is used and k = 1..6 lots. Same method as above (exact series, v84 base, decided luck rule). CSV: session_proc/EX_STEADY_OFFSET_tier2.csv, _tier2_luck.csv.
Correlation rule status: only FD_M28N_L6 (4 of 5 periods <= +0.15, whole +0.05), RDO12_L6 and RDO21_L6 (4 of 5) satisfy the secondary tier; all 16 NY AM renko_14 sets sit at 2-3 of 5 (periods P1 and P2 at +0.20 to +0.27): they FAIL the +0.15 rule too and are shown for completeness.

| Set (tier) | per-lot net in 20 windows (k$) | per-lot net outside windows (k$) | windows positive | corr | best lots: score / DD k / luck of 30 |
|---|---|---|---|---|---|
| FD_M28N_L6 (SECONDARY) | +10.8 | +69.4 | 14 | +0.05 | x1: 103.4 / 38.7 / 18 |
| RDO12_L6 (SECONDARY) | +11.0 | +19.2 | 12 | +0.10 | x6: 103.2 / 39.8 / 25 |
| RDO21_L6 (SECONDARY) | +9.5 | +61.0 | 10 | +0.09 | x1: 100.7 / 39.7 / 11 |
| NYT6_L2..L6 (fails corr rule) | +25 to +32 | +126 to +158 | 10-11 | +0.11..0.13 | x1: 100.5-101.6 / 40.5 / 19-21 |
| NYT4_L1..L6 (fails corr rule) | +20 to +28 | +151 to +175 | 12-13 | +0.11..0.14 | x1: 94.1-96.8 / 42.6-43.8 / 7-12 |
| NYQ4_L2..L6 (fails corr rule) | +6 to +21 | +140 to +149 | 11-13 | +0.11..0.13 | x1: 95.0-96.0 / 42.6-43.0 / 8-9 |
| NYK6_L2..L6 (fails corr rule) | +6 to +17 | +47 to +101 | 10-12 | +0.09..0.14 | x1: 98.6-102.2 / 39.0-40.6 / 11-18 |

Result: NONE of the 20 raises the whole-book score with luck >= 27 of 30. Best are FD_M28N_L6 x1 (103.4 vs base 102.8, luck 18) and RDO12_L6 x6 (103.2, luck 25); every NY AM renko_14 set RAISES v84 DD (to 39-44k from 38.2k) and scores below the base (94-102). They earn in the failure windows (+10 to +32k per lot) but earn 5-15x more outside the windows: they are the same drift family as NYC27 (profit from broad up-drift), not an offset. Because every set fails the luck-plus-score step, the later steps for this tier (neighbours, drift percentile, own bracket / exits, nested, exact joint row with caps scaled) are NOT run: they would be wasted (no row survives the first exact-series gate). The drift percentile is not computed for the NY AM renko_14 sets for the same reason; ask if wanted.

## Exact joint rows queued (PRIMARY tier)
Exact engine rows on v84 (one session set replaced, other three unchanged), queued class -4: TL3_EXG_SO_NFA_x2, _x3 (NY AM: TL3_EXS_SN1_NY + NFA events as new stream MF30, clone of the plain NY LS manager MF8, rr = target/stop; NY stack loss cap 28,800 x (22 + w)/22; dl_joint stack Y scaled the same), TL3_EXG_SO_NPC04_x3, _x5 and TL3_EXG_SO_NPB03_x3, _x6 (NY PM: TL3_EXS_SN1_NP + new stream MF30 with the NY LS template and sess NP, profit stack cap 11,200 and dl_joint stack Y scaled by (10 + w)/10). 222 rows (37 months each). Caveats: the NP set is a dynamic-exit (IR) session whose lots total is taken as 10 for the cap scale; the new stream uses a plain bracket manager, not the NP IR manager. To read when done: whole-book = AS84 + LO + NY' + NP' sessions, then held-out / nested / WF on the exact daily series.

## Exact joint rows on v84 (PRIMARY tier), read 3 Dec 13:20Z
Exact engine, whole book = AS84 + LO + NY + NP with one session set replaced (size-neutral, 37 months, in-sample). Luck = decided rule on the exact whole-book delta series (27 of 30). Held-out = 10 splits, score above / DD at or below base on the 2 test periods. CSV session_proc/EX_STEADY_OFFSET_exact.csv.
| Row | Score | Income | DD | Worst week | Luck | Held-out score / DD |
|---|---|---|---|---|---|---|
| v84 base | 102.8 | +3,925k | 38.2k | -24.1k | - | - |
| NFA x2 (NY AM) | 105.0 | +4,054k | 38.6k | -27.7k | 26 | 5 / 4 |
| NFA x3 | 96.1 | +4,155k | 43.2k | -29.4k | 27 | 4 / 4 |
| NPC04 x3 (NY PM) | 95.4 | +4,025k | 42.2k | -22.1k | 20 | 3 / 0 |
| NPC04 x5 | 90.6 | +4,067k | 44.9k | -22.8k | 22 | 3 / 0 |
| NPB03 x3 | 107.0 | +4,023k | 37.6k | -27.7k | 23 | 10 / 5 |
| NPB03 x6 | 108.0 | +4,068k | 37.7k | -29.4k | 24 | 9 / 4 |
Reading: the exact rows do not confirm the linear adds (NFA x2 110.3 linear vs 105.0 exact; NPC04 x3 worse than base). No row passes luck (27) with held-out >= 8 / 10 on both score and DD and a DD below 36k. NPB03 x3/x6 hold score held-out (10 / 9 of 10) but DD held-out 5 / 4 and luck 23-24; NFA x2 is the only row with a score gain and luck near the bar (26), held-out 5 / 4. Worst week is deeper for NFA and NPB03 (-27.7k to -29.4k vs -24.1k). Caveat: NP rows use a plain bracket manager for the new stream and an estimated lot total (10) for the cap scale. Nested held-out and WF on these exact series not run. Verdict: no steady-offset book found in the primary tier that passes the full gate; NFA x2 and NPB03 x3 are the nearest.
