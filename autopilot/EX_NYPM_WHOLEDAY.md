# EX_NYPM_WHOLEDAY: the whole strategy as ONE book (EX-NYPM, 2 Dec 2026; exact engine daily series; PLACEHOLDER London and NY AM rows until EX-FIT's final sets land; research only)

FIRST PARTIAL TABLE. Method: each session's exact set as built (own layers) run separately, daily series summed on the common 37 months; no day-level layer interaction yet (section: whole-day layers follows with a trade-level day adapter). Peak-to-trough DD of the sum is path-exact for the sum of the series.

## 1. Whole-day ONE-BOOK table (exact daily series summed, window 2023-09-01..2026-10-31 = 37 common months, Nov 2025 zeroed; lots as built per session set)

Sessions: ASIA = TL3_EXF_M6_W18b (Asia v1 MX02 x5, MX16 x3, N0122 x3, N0083 x7, keys + SZW3 + DLC N=3 + STK -6R (EX-FIT sec 13 baseline)); LONDON = TL3_EXF_LN3_full_3_3 (PLACEHOLDER live London + LNB06 x3 + LNC08 x3, keys + layers (EX-FIT sec 16.1 row)); NYAM = TL3_EXF_NY9_four_A_keyed (PLACEHOLDER NY AM FIB + new cells keyed (EX-FIT sec 19 family); the 1750Z trailed row set name to be confirmed); NYPM = TL3_DX_NP_SBK2_F2 (NY PM live as built)

| book | income | max DD | worst week | worst day | worst month | L6M net / DD | L3M net / DD | give-back total (MFE) | share of income |
|---|---|---|---|---|---|---|---|---|---|
| ASIA | +1031k | 50.6k | -44.2k | -15.0k | -17.6k | +184k / 25.6k | +64k / 25.6k | $4974k | 20% |
| LONDON | +496k | 69.1k | -24.6k | -30.1k | -40.1k | +163k / 24.2k | +61k / 17.3k | $7474k | 9% |
| NYAM | +2899k | 111.8k | -58.1k | -42.8k | -85.7k | +983k / 59.4k | +274k / 59.4k | $30222k | 55% |
| NYPM | +847k | 54.6k | -31.2k | -28.6k | -37.3k | +198k / 51.7k | +146k / 11.0k | $4037k | 16% |
| WHOLE DAY | +5273k | 97.1k | -58.1k | -49.9k | -38.0k | +1527k / 64.8k | +544k / 33.6k | $46707k | 100% |

### By calendar year and by period (net / max DD / worst week, k)
| book | 2023 (Sep-Dec) | 2024 | 2025 | 2026 (to Oct) | P0 | P1 | P2 | P3 | P4 |
|---|---|---|---|---|---|---|---|---|---|
| ASIA | +83 / 14.7 / -5.4 | +209 / 33.8 / -19.6 | +359 / 36.0 / -24.8 | +379 / 50.6 / -44.2 | +190 / 25.6 / -18.3 | +204 / 50.6 / -44.2 | +146 / 36.0 / -24.8 | +202 / 23.1 / -9.8 | +126 / 33.8 / -19.6 |
| LONDON | +20 / 17.2 / -8.2 | +57 / 56.1 / -23.3 | +148 / 57.7 / -24.6 | +272 / 24.5 / -9.6 | +130 / 24.2 / -8.7 | +148 / 24.5 / -9.6 | +75 / 27.8 / -16.3 | +84 / 57.7 / -24.6 | +59 / 33.6 / -23.3 |
| NYAM | +127 / 59.1 / -25.5 | +605 / 111.8 / -58.1 | +1086 / 82.6 / -41.3 | +1081 / 63.1 / -53.1 | +937 / 59.4 / -39.3 | +279 / 63.1 / -53.1 | +450 / 82.6 / -41.3 | +615 / 57.2 / -30.3 | +387 / 73.9 / -35.9 |
| NYPM | +120 / 12.5 / -5.1 | +303 / 38.5 / -15.8 | +195 / 54.6 / -31.2 | +229 / 54.5 / -16.0 | +181 / 51.7 / -13.7 | +92 / 54.5 / -16.0 | +47 / 54.6 / -31.2 | +128 / 24.4 / -16.9 | +156 / 38.5 / -15.8 |
| WHOLE DAY | +351 / 53.7 / -12.6 | +1174 / 67.1 / -41.1 | +1787 / 66.7 / -40.2 | +1961 / 97.1 / -58.1 | +1438 / 64.8 / -23.8 | +723 / 97.1 / -58.1 | +719 / 57.5 / -40.2 | +1028 / 66.7 / -20.7 | +729 / 67.1 / -32.1 |

## 2. Whole-day max drawdown: peak 2026-03-16 -> trough 2026-03-27, 97.1k. Each session's P&L inside that window
| session | P&L inside the window | share of the drawdown | session own max DD | session own DD window |
|---|---|---|---|---|
| ASIA | -41.5k | 43% | 50.6k | 2026-03-18 -> 2026-03-27 |
| LONDON | +11.0k | -11% | 69.1k | 2023-10-24 -> 2024-02-28 |
| NYAM | -42.7k | 44% | 111.8k | 2024-03-01 -> 2024-04-02 |
| NYPM | -24.0k | 25% | 54.6k | 2025-07-30 -> 2025-08-12 |

Whole-day max DD 97.1k against the SUM of the session max DDs 286.1k: ratio 0.34 (1.00 = all sessions draw down together; the gap is the diversification between sessions).

## 3. Correlation (daily P&L of the exact series, trading days with any trade; weekly in brackets)
| | ASIA | LONDON | NYAM | NYPM |
|---|---|---|---|---|
| ASIA | 1.00 (1.00) | 0.01 (0.16) | 0.01 (0.07) | 0.03 (0.10) |
| LONDON | 0.01 (0.16) | 1.00 (1.00) | 0.01 (-0.04) | -0.02 (-0.01) |
| NYAM | 0.01 (0.07) | 0.01 (-0.04) | 1.00 (1.00) | -0.04 (0.00) |
| NYPM | 0.03 (0.10) | -0.02 (-0.01) | -0.04 (0.00) | 1.00 (1.00) |

## 4. Co-losses: 798 trading days; days with 2+ sessions losing 440 (55%), 3+ 149, all four 26; weeks with 2+ sessions losing 68 of 166, 3+ 19

Ten worst whole days (P&L k per session):
| day | total | ASIA | LONDON | NYAM | NYPM |
|---|---|---|---|---|---|
| 2026-03-24 | -49.9k | -8.5 | -6.9 | -32.7 | -1.8 |
| 2024-04-12 | -42.2k | -1.6 | -5.9 | -29.1 | -5.6 |
| 2026-04-20 | -40.2k | +0.1 | -0.2 | -35.9 | -4.2 |
| 2026-02-20 | -39.7k | +7.8 | -11.5 | -30.3 | -5.7 |
| 2026-06-24 | -36.4k | -10.7 | +5.7 | -38.4 | +7.0 |
| 2025-03-21 | -36.2k | -10.7 | +4.7 | -24.2 | -5.9 |
| 2023-10-03 | -35.7k | +2.1 | -2.8 | -25.5 | -9.4 |
| 2026-03-17 | -34.8k | +5.1 | +0.0 | -39.9 | -0.1 |
| 2025-10-31 | -34.4k | -15.0 | +2.9 | +6.4 | -28.6 |
| 2024-12-19 | -33.8k | -12.2 | +11.5 | -35.7 | +2.6 |

Eight worst whole weeks:
| week ending | total | ASIA | LONDON | NYAM | NYPM |
|---|---|---|---|---|---|
| 2026-03-29 | -58.1k | -44.2 | +20.3 | -27.4 | -6.8 |
| 2024-04-14 | -41.1k | -15.8 | +1.7 | -33.8 | +6.7 |
| 2026-02-22 | -40.8k | +0.7 | +2.3 | -40.1 | -3.8 |
| 2025-11-02 | -40.2k | -10.0 | +4.2 | -3.8 | -30.6 |
| 2026-04-12 | -36.5k | +19.4 | -1.6 | -53.1 | -1.2 |
| 2024-03-24 | -33.9k | -10.0 | +6.0 | -26.3 | -3.6 |
| 2024-09-22 | -32.1k | -5.5 | +11.7 | -32.8 | -5.5 |
| 2025-09-14 | -30.5k | -4.5 | +6.1 | -41.3 | +9.2 |