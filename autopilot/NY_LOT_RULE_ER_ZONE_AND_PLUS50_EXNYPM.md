# ER AND ZONE RULE FOR LOT SIZE: CONFUSION TABLES, DELTA AND NODE; PLUS50 PLAUSIBILITY (EX-NYPM, 12 Dec 2026)

ZONE DATA: searched the label files (v5 / v6 / runner v2: columns carry no zone state), the per-trade csv files in autopilot/ (no csv header with a zone column) and the engine trade files: NO FILE CARRIES THE ZONE-AT-ENTRY FLAG (the 7-line zone set at D20). So the zone half cannot be tested: the tables below test ER only.

## NP-DELTA (343 trades): lots by ER >= 0.30
| lots | ER < 0.30 | ER >= 0.30 | share with ER >= 0.30 |
|---|---|---|---|
| 9 | 227 | 61 | 21% |
| 18 | 1 | 54 | 98% |
Rule test "ER >= 0.30 -> 18 lots": precision 47% (of ER >= 0.30 trades, share at 18 lots), recall 98% (of 18-lot trades, share with ER >= 0.30); the remaining ER >= 0.30 trades at lower lots are the cases the zone half (x0.5) would explain: 61 trades, UNTESTED (no zone flag).

## NY-NODE (574 trades): lots by ER >= 0.30
| lots | ER < 0.30 | ER >= 0.30 | share with ER >= 0.30 |
|---|---|---|---|
| 9 | 335 | 51 | 13% |
| 18 | 26 | 162 | 86% |
Rule test "ER >= 0.30 -> 18 lots": precision 76% (of ER >= 0.30 trades, share at 18 lots), recall 86% (of 18-lot trades, share with ER >= 0.30); the remaining ER >= 0.30 trades at lower lots are the cases the zone half (x0.5) would explain: 51 trades, UNTESTED (no zone flag).

WHAT THE RELAY SHOULD LOG (to settle the zone half): at each entry the sizer inputs: ER(20) value, the last-closed-bar time, the zone flag (in / out of the 7-line zone set), the session-lot base, the multiplier and the final lots; one row per entry; with that the rule ER >= 0.30 and not in zone -> x1.5, in zone -> x0.5 can be verified exactly.

## PLUS50 (trades whose best reached 0.5 T and then ended in a strict full stop) in my legs (32 weeks)

          trades  reached_half  strict_stops_total  half_reachers_ending_in_full_stop  half_reachers_runner_loss_over_half_stop
book                                                                                                                           
KO-NK2       114            91                   2                                  0                                         0
KO-NPA04     194            91                  34                                  0                                         0
NP-BOND      115            65                   0                                  0                                         0
NP-DELTA     343           193                  43                                  0                                         3
NP-DOW       175           119                  20                                  0                                         0
NY-BOLL       85            57                   4                                  0                                         2
NY-EMA       113            88                   9                                  0                                         0
NY-FIB       487            43                  86                                  0                                         0
NY-NODE      574           469                  52                                  0                                        10
NY-OFI       306           172                  70                                  0                                         6
konma04      282           151                  28                                  0                                         2
konmc01      102            71                  12                                  0                                         1

PARAGRAPH: in the observed 32-week legs no trade that traded 0.5 T ends in a strict full stop (runner result at or below -0.9 stop) on any book: the engine sells the half at 0.5 T and the standing locks arm at 0.33 T (stop to -0.5 R) and 0.67 T (break-even), so after a trade has traded 0.5 T its stop is at -0.5 R at the latest (or at/above entry on FIB, BOND, KO-NPA04): a runner stop-out after the half costs at most 0.5 R (not the 1.0 R of a full stop), and the half already banked +0.5 T: a full stop (loss of 0.9 R or more at the exit word Stop) is therefore STRUCTURALLY unreachable after 0.5 T except through a gap past the -0.5 R lock or a fill failure. The zeros in EXGATE_R25_ladder_rows_v2_plus50.csv are the structural result, not a lucky sample; the column would only turn non-zero if the 0.33 T lock were switched off or the stop were hit by a gap.
CAVEAT (live vs engine): the structural zero holds for the ENGINE (exact rows and my legs). In the LIVE week the NY-NODE trades 141 (10 Dec, 9 lots) and 170 (18 lots) traded 15 pts in profit (0.5 T) and then closed at -91.7 and -44.0 pts per lot: a full stop after +50% of target: so the live NODE does NOT carry the engine's 0.33 T lock (-0.5 R) / half at 0.5 T, or they did not arm: the plus50 count on the live fills of last week is NONZERO (at least 2 NODE trades): if the live build lacks these locks, the exact zeros overstate the protection; WL05 on live NODE is then worth more than the exact cell shows (the 10 Dec string +20.5k path). Also in my legs: runner results at or below -0.5 stop after the half: NODE 10, OFI 6, DELTA 3, BOLL 2, konma04 2, konmc01 1 (the -0.5 R lock exits, not full stops).
