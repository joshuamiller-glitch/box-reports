# IR_NY09_FORWARD (W-PLAN-AS, relay order 1036Z item 3, 29 Nov 2026; research only)

**BANNER: every engine net in this page is an UPPER BOUND (entry-timing bias of the event replay, IRX_ENGINE_VS_TAPE.md); causal +1 s re-run = IRX_Z* / IRZ_* sets, results in IR_CAUSAL_RERUN.md.**

**Label: EXACT ENGINE (alone, bare bracket target 4 / stop 150, 2 lots, engine fee basis $2.36 per 2-lot trade, run-merged-print bars with PER-DAY thresholds = set `TL3_DX_NY_IRR_NY09_A`, 42-month run 2023-04..2026-10, no refit inside). "FORWARD" = trades entered 2025-10-01 .. 2026-10-31 (13 months), "EARLIER" = 2023-04-01 .. 2025-09-30 (30 months), split by entry date (ET + 7 h). It is a split of ONE fixed-rule run, NOT a pre-registered forward test: the bracket 4/150, trigger and threshold rule were chosen on the full history (including these months) in the IR_ search, so the forward months are in-sample for the selection; they are only "later in time".** Weekly max DD = drawdown of cumulative weekly (Sunday) sums of daily P&L from 0 within each window. Full stop = exit named Stop.

| window | trades | net $ | weekly max DD $ | full stops (per 100) | worst day $ | worst trade $ | win % |
|---|---|---|---|---|---|---|---|
| EARLIER 2023-04..2025-09 | 469 | 26,948 | -9,057 | 4 (0.85) | -5,977 | -6,012 | 95.5 |
| FORWARD 2025-10..2026-10 | 175 | 11,997 | -5,805 | 2 (1.14) | -5,835 | -5,992 | 97.7 |
| ALL 42 months | 644 | 38,945 | -9,057 | 6 (0.93) | -5,977 | -6,012 | 96.1 |

**Forward months: 13 calendar months, 10 positive, 2 negative (Oct 2025 -2,479 with one full stop; Feb 2026 -2,031 with one full stop), 1 month with no trade (Nov 2025). Earlier: 30 months, 23 positive, 7 negative (Jul 2023 -11 (flat), Aug 2023, Jul 2024, Aug 2024, Nov 2024 with a full stop each, Feb 2025 -632, Jun 2025 -2,581 without a full stop).** Every negative month is one full stop (-5.9k to -6.0k) or a few late-bell losers; a typical win is about +153 and a full stop about -6,000, so one full stop erases about 39 wins; forward has 2 full stops in 175 trades (1.14 per 100) vs 4 in 469 earlier (0.85), so the forward net is very sensitive to one stop. Net per month: forward about 0.92k, earlier about 0.90k. Forward is about equal to earlier in dollars per month.

## Monthly net series (exact engine, $, 2 lots)
| month | trades | net $ | full stops | worst trade $ |
|---|---|---|---|---|
| 2023-04 | 19 | +1175 | 0 | -1657 |
| 2023-05 | 19 | +725 | 0 | -2112 |
| 2023-06 | 17 | +2675 | 0 | 153 |
| 2023-07 | 13 | -11 | 0 | -1892 |
| 2023-08 | 15 | -3765 | 1 | -5977 |
| 2023-09 | 11 | +1744 | 0 | 158 |
| 2023-10 | 18 | +2858 | 0 | 158 |
| 2023-11 | 25 | +2011 | 0 | -702 |
| 2023-12 | 13 | +2044 | 0 | 153 |
| 2024-01 | 14 | +2207 | 0 | 153 |
| 2024-02 | 16 | +1822 | 0 | -542 |
| 2024-03 | 9 | +1409 | 0 | 153 |
| 2024-04 | 16 | +2107 | 0 | -247 |
| 2024-05 | 18 | +1578 | 0 | -892 |
| 2024-06 | 10 | +1576 | 0 | 158 |
| 2024-07 | 22 | -2802 | 1 | -5952 |
| 2024-08 | 20 | -2957 | 1 | -5942 |
| 2024-09 | 11 | +1714 | 0 | 153 |
| 2024-10 | 20 | +3123 | 0 | 153 |
| 2024-11 | 16 | -3653 | 1 | -6012 |
| 2024-12 | 18 | +2383 | 0 | -292 |
| 2025-01 | 11 | +1729 | 0 | 153 |
| 2025-02 | 18 | -632 | 0 | -1802 |
| 2025-03 | 6 | +941 | 0 | 153 |
| 2025-04 | 19 | +1690 | 0 | -1157 |
| 2025-05 | 18 | +1553 | 0 | -1117 |
| 2025-06 | 13 | -2581 | 0 | -4472 |
| 2025-07 | 14 | +2217 | 0 | 158 |
| 2025-08 | 18 | +2188 | 0 | -502 |
| 2025-09 | 12 | +1882 | 0 | 153 |
| 2025-10 | 23 | -2479 | 1 | -5957 |
| 2025-12 | 12 | +262 | 0 | -1477 |
| 2026-01 | 24 | +3783 | 0 | 153 |
| 2026-02 | 26 | -2031 | 1 | -5992 |
| 2026-03 | 11 | +1754 | 0 | 153 |
| 2026-04 | 10 | +1571 | 0 | 153 |
| 2026-05 | 13 | +2049 | 0 | 153 |
| 2026-06 | 9 | +1414 | 0 | 153 |
| 2026-07 | 7 | +1078 | 0 | 153 |
| 2026-08 | 11 | +39 | 0 | -1572 |
| 2026-09 | 12 | +1892 | 0 | 153 |
| 2026-10 | 17 | +2665 | 0 | 153 |
| 2025-11 | 0 | 0 | 0 | 0 |

## Fixed-threshold variants on the same split (exact engine, same basis; the IRR_NY09 per-day rule is the only one stable forward)
| variant | EARLIER net / DD / full stops | FORWARD net / DD / full stops | forward worst day |
|---|---|---|---|
| per-day rule (IRR_NY09) | 26,948 / -9,057 / 4 | 11,997 / -5,805 / 2 | -5,835 |
| fixed R 62 / D 106 | 15,373 / -10,134 / 3 | -19,315 / -29,729 / 7 | -6,097 |
| median pair 51 / 106 | 39,908 / -6,282 / 3 | 11,434 / -10,801 / 3 | -5,845 |
| 2-week refresh | 27,989 / -7,092 / 3 | 5,140 / -9,072 / 3 | -5,835 |

**Fixed 142 / 106 (landed, exact engine, same basis, run-merged bars with R 142 / D 106 on every day):** EARLIER 420 trades, net 21,514, weekly DD -7,713, 3 full stops, worst day -5,700; FORWARD 156 trades, net 10,027, DD -5,735, 2 full stops, worst day -5,735; ALL 576 trades, net 31,541, DD -7,713, 5 full stops (0.87 per 100). So at TODAY's activity a fixed 142 / 106 is close to the per-day rule forward (10.0k vs 12.0k), and 62 is not (-19.3k): the pick is a level of activity, and 142 is what the rule picks now. Over the full history a fixed 142 earns 81% of the per-day rule (31.5k vs 38.9k) with a lower DD (-7.7k): fewer trades (576 vs 644) because early months had far fewer than 200 bars at 142. It does not need a seed table for the thresholds but it has no reason to hold if activity falls back.

**Reading for the Sunday decision (honest):** over 13 forward months the per-day-threshold book kept the earlier shape (96-98% wins, 1-2 full stops of -6k, 10 of 12 trading months positive, weekly DD -5.8k vs -9.1k earlier, net per month about equal). The evidence is exact-engine only (tick tape gave about 55% of per-day income for the refresh variant and IR_NY09 on tick tape is a one-full-stop DD: see IR_RECORD_VS_RUNMERGED.md and IR_NY09_BUILD_PACK.md); the bracket was selected on these months, so treat forward as a stability check, not as out-of-sample proof; the threshold seed and trigger state (IR_NY09_SEED_TABLE.md) are what make the live bars match the tested ones, hence the bar check before switching on.