# NYNP WORST DAYS v3: EXACT (EX-NYPM, 12 Dec 2026): NY AM from EXGATE_NYAM_K10_item2_ON_trades.csv (607 days) and NY PM from EXGATE_NYPM_K10_trades_v1.csv (605 days), cap 10k, net dollars; replaces the path catalogue v1 / v2.
## NY AM, 10 worst days (day = ET date of entry; "saved" = WL05 NODE+OFI saved-side LOWER BOUND from the trade list: trades that printed the arm, sold the half and whose runner ended below entry, runner loss avoided if the stop had sat at entry; the cut side (trades the moved stop would have closed that later ran) is NOT in the list)
| day | net | trades / stops / HIGH | WL05 saved (lower bound) | worst books |
|---|---|---|---|---|
| 2024-10-23 | -29,825 | 7 / 4 / 4 | 0 | OFI -9.6k, FIB -9.5k, NODE -8.8k |
| 2026-03-24 | -28,614 | 15 / 12 / 9 | 0 | FIB -9.6k, OFI -8.6k, NODE -5.4k |
| 2025-03-14 | -23,829 | 11 / 8 / 4 | 0 | OFI -9.6k, FIB -8.0k, NODE -6.7k |
| 2026-10-01 | -21,989 | 10 / 10 / 6 | 0 | OFI -9.5k, NK2 -7.1k, NODE -5.1k |
| 2026-09-02 | -21,573 | 14 / 12 / 3 | 0 | EMA -9.6k, NODE -8.6k, OFI -6.5k |
| 2025-02-13 | -20,284 | 7 / 3 / 4 | 0 | FIB -9.6k, OFI -5.7k |
| 2025-04-07 | -20,125 | 13 / 9 / 0 | +1,440 (1 trade) | NODE -6.4k, OFI -4.8k, FIB -4.6k |
| 2024-08-28 | -20,057 | 12 / 10 / 7 | +2,340 (1 trade) | NK2 -7.2k, FIB -4.8k, NODE -4.1k |
| 2024-11-04 | -19,774 | 14 / 11 / 3 | 0 | OFI -9.6k, NODE -5.4k |
| 2024-12-19 | -19,185 | 12 / 11 / 2 | 0 | NODE -7.9k, NK2 -5.5k, OFI -4.8k |
WL05 saved-side lower bound on these ten days: +3,780 in total, on 2 of the 10 days (+1.4k, +2.3k; the earlier path count of 3 of 20 pooled NY AM / PM days is replaced by this: 2 of 10 NY AM days, 0 of 10 NY PM days, as NY PM has no WL05). Over all 607 days the saved side is +292k NODE (178 trades, 1.44 a week) and +169k OFI (112 trades, 0.9 a week): the 1.44 a week on NODE matches the relay's 46 saved per 32 weeks.
Per-book 10 worst days (exact, book net on the day): NODE -11.8k to -8.8k (sum -93.9k); OFI -14.4k to -9.6k (-111.4k); FIB -9.6k x10 (-96.1k); BOLL -9.5k to -4.8k (-63.8k); konma04 -7.4k to -4.1k (-50.3k); konmc01 -9.6k to -4.8k (-72.8k); NK2 -7.2k to -5.0k (-65.5k); EMA -9.6k to -4.8k (-70.1k). OFI and FIB and NODE appear on 8, 5 and 8 of the ten worst days; the worst single-book day is OFI -14.4k (1 May 2026).
## NY PM, 10 worst days (no WL05 on the NY PM books)
| day | net | trades / stops | worst books |
|---|---|---|---|
| 2025-10-31 | -25,715 | 9 / 4 | BOND -15.9k, DOW -4.8k, DELTA -2.9k |
| 2025-05-28 | -18,028 | 6 / 4 | DELTA -8.2k, DOW -4.8k, BOND -3.9k |
| 2025-01-14 | -17,787 | 3 / 2 | DELTA -9.6k, DOW -8.2k |
| 2025-10-16 | -17,044 | 8 / 6 | DELTA -9.5k, DOW -6.7k |
| 2026-07-02 | -16,467 | 7 / 6 | DELTA -8.4k, BOND -5.9k, DOW -2.2k |
| 2025-05-30 | -15,640 | 7 / 4 | DOW -14.5k, DELTA -3.7k |
| 2024-08-29 | -14,951 | 5 / 4 | DOW -8.4k, DELTA -7.8k |
| 2026-04-15 | -14,001 | 5 / 3 | DELTA -8.2k, DOW -5.8k |
| 2026-02-05 | -13,956 | 7 / 6 | DOW -8.0k, DELTA -6.2k |
| 2024-11-13 | -13,850 | 7 / 4 | DELTA -12.5k, BOND -2.8k |
DELTA is among the worst books on 9 of 10 NY PM days, DOW on 8. The worst NY PM day (-25,715) is a BOND -15.9k day (more than the 10k cap per trade: several BOND entries stopped).
