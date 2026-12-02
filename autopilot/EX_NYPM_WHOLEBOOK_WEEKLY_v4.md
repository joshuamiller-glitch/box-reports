DATA END: last day with any P&L = 2026-10-30; sets carry months 2023-09..2026-10 (no 2026-11 data); 2025-11 is absent from every set and zeroed; the 37 common months are all months 2023-09..2026-10 except 2025-11. Weeks are Mon-Sun labelled by the Sunday; the final week (ending 2026-11-01) holds Mon-Sat 10-26..10-31 of data.

# Whole book as ONE exact lineup (session sets named in the table; exact daily series summed over 37 common months 2023-09-01..2026-10-31, Nov 2025 zeroed, p484; ALL IN-SAMPLE; day key = ET exit + 7 h; weeks = Mon-Sun of trading dates)

## Lots per book used (mean / max lots per trade in the exact sets; scale linearly to the build lots)
| session | exact set | desc | books: mean lots per trade (max) |
|---|---|---|---|
| ASIA | TL3_EXF_M6_W18b | Asia v1 MX02 x5, MX16 x3, N0122 x3, N0083 x7, keys + SZW3 + DLC N=3 + STK -6R (EX-FIT sec 13 baseline) | MF1 3.5 (5); MF2 2.1 (3); MF3 2.2 (3); MF4 4.5 (7) |
| LONDON | TL3_EXF_LA_lay_v4 | London ALL-NEW exact row v4 (9 lots: LNC08 1, LNB09 1, LNB07 2, LNA03 3, LNB04 1, LNH07 1) + SZW3 + DLC N=3 + STK -6R (EX-FIT stand-in for the recommended row) | MF11 2.2 (3); MF13 1.0 (1); MF14 1.0 (1); MF5 1.0 (1); MF7 1.0 (1); MF9 1.2 (2) |
| NYAM | TL3_EXF_NYX_fib_J1G | Josh's NY AM row: NY-FIB (live key, as-built stream lots, up to 6 open) + NMC01 x2 G=80/30 (target kept), NMA04 x2 G=70/85, NMA06 x4, NMD03 x4; other three live NY AM books OFF; NY layers as built (ER sizer 0.30, same-side governor, 28.8k stack cap, BookLock arm 2.0R keep 0.67) on all streams (EX-FIT set NYX_fib_J1G) | MF1 4.1 (6); MF11 2.7 (4); MF6 1.2 (2); MF7 1.2 (2); MF8 2.8 (4) |
| NYPM | TL3_DX_NP_SBK2_F2 | NY PM live as built | MF2 3.0 (6); MF3 3.3 (6) |

## Combined risk
| item | value |
|---|---|
| income | +4001k |
| max drawdown | 79.1k (2026-03-06 -> 2026-03-30) |
| worst week | -66.6k (week ending 2026-03-29) |
| worst day | -42.9k (2026-03-24) |
| worst month | -6.8k (2024-03) |

## Each session: income and share of the combined drawdown
| session | income | share of income | P&L inside the combined DD window | share of the combined DD |
|---|---|---|---|---|
| ASIA | +1031k | 26% | -34.9k | 44% |
| LONDON | +440k | 11% | +28.0k | -35% |
| NYAM | +1684k | 42% | -37.5k | 47% |
| NYPM | +847k | 21% | -34.9k | 44% |

## Weekly profit
| window | weeks | mean week | median week | winning weeks | best week | worst week | weekly std |
|---|---|---|---|---|---|---|---|
| ALL | 162 | +24.7k | +22.2k | 80% | +141.5k | -66.6k | 31.4k |
| 2023 (Sep-Dec) | 18 | +17.5k | +12.3k | 94% | +43.1k | -5.6k | 14.4k |
| 2024 | 52 | +15.9k | +11.6k | 67% | +96.5k | -29.7k | 27.1k |
| 2025 | 48 | +29.0k | +26.9k | 85% | +141.5k | -34.8k | 33.8k |
| 2026 (to Oct) | 44 | +33.4k | +34.1k | 82% | +121.7k | -66.6k | 35.9k |
| last 6 months = last 26 weeks (weeks ending 2026-05-10 .. 2026-11-01) | 26 | +37.0k | +37.3k | 88% | +121.7k | -20.7k | 30.8k |
| last 3 months = last 13 weeks (weeks ending 2026-08-09 .. 2026-11-01) | 13 | +27.4k | +31.9k | 85% | +62.7k | -20.7k | 28.2k |

Best 5 weeks: 2025-03-02 +141.5k; 2026-08-02 +121.7k; 2026-02-15 +97.8k; 2024-08-04 +96.5k; 2026-05-03 +91.2k
Worst 5 weeks: 2026-03-29 -66.6k; 2025-11-02 -34.8k; 2024-09-22 -29.7k; 2025-07-20 -28.8k; 2024-03-24 -28.3k

## Last 12 weeks, one by one (week ending Sunday; k)
| week ending | whole book | ASIA | LONDON | NYAM | NYPM |
|---|---|---|---|---|---|
| 2026-08-16 | +10.6 | -6.3 | +3.5 | +8.6 | +4.7 |
| 2026-08-23 | +62.7 | +2.9 | +5.1 | +36.5 | +18.3 |
| 2026-08-30 | +26.2 | +29.4 | -2.1 | +2.1 | -3.2 |
| 2026-09-06 | +53.1 | -8.6 | +13.4 | +33.7 | +14.5 |
| 2026-09-13 | -15.2 | -5.0 | -0.2 | -16.8 | +6.9 |
| 2026-09-20 | +54.3 | +14.6 | +10.2 | +16.3 | +13.2 |
| 2026-09-27 | +60.8 | +30.1 | -0.3 | +23.3 | +7.7 |
| 2026-10-04 | +4.9 | +7.4 | +12.0 | -31.6 | +17.0 |
| 2026-10-11 | +31.9 | +1.7 | +7.2 | +3.6 | +19.4 |
| 2026-10-18 | +7.0 | +8.8 | -4.9 | -6.3 | +9.5 |
| 2026-10-25 | +33.7 | +7.0 | +0.6 | +21.3 | +4.8 |
| 2026-11-01 | -20.7 | -0.2 | -6.7 | -30.4 | +16.6 |