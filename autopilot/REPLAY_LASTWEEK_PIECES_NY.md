# REPLAY OF LAST WEEK (7-11 Dec 2026) NY TRADES WITH BE0 (EX-NYPM, 12 Dec; path replay on EX-GATE LIVEWEEK v5 labels; v2 counts BOTH sides: a trade that touched 0.5 T and came back to entry is closed at entry less a tick, which saves a loss and also cuts a trade that would have recovered; live lots; no half sold in the live NODE book so BE0 applies to all lots; chain level, the exact engine decides; times UTC, Mountain = UTC - 7)

Books: NY-NODE, NY-OFI, NY-BOLL, NP-DOW. NY-FIB half-cut does not survive the 32-week test: not replayed.

## Day by day (actual vs with BE0)
| day | book | trades | actual $ | with BE0 $ | change $ |
|---|---|---|---|---|---|
| 2026-12-08 | NP-DOW | 2 | +6024 | +6024 | +0 |
| 2026-12-09 | NP-DOW | 2 | +6364 | +2234 | -4130 |
| 2026-12-10 | NP-DOW | 2 | +7405 | +3940 | -3465 |
| 2026-12-10 | NY-BOLL | 1 | +3595 | -15 | -3610 |
| 2026-12-10 | NY-NODE | 29 | +10716 | +31228 | +20512 |
| 2026-12-10 | NY-OFI | 3 | +4196 | +4196 | +0 |
| 2026-12-11 | NP-DOW | 1 | -1520 | -1520 | +0 |
| 2026-12-11 | NY-BOLL | 3 | +4745 | +3565 | -1180 |
| 2026-12-11 | NY-NODE | 7 | -19074 | -18070 | +1004 |
| 2026-12-11 | NY-OFI | 2 | -17131 | -17131 | +0 |

TOTAL actual +5320, with BE0 +14451 (change +9131)

## Trades BE0 changed
- 2026-12-09 NP-DOW trade 97 (12 lots), exit 19:32 UTC = 12:32 MST: actual +4070; reached 0.5 T at 73s, back to entry at 86s, live exit 17.0 pts/lot; with BE0 -60 (change -4130)
- 2026-12-10 NY-NODE trade 121 (9 lots), exit 14:33 UTC = 07:33 MST: actual +5864; reached 0.5 T at 1s, back to entry at 7s, live exit 32.6 pts/lot; with BE0 -45 (change -5909)
- 2026-12-10 NY-BOLL trade 122 (3 lots), exit 14:36 UTC = 07:36 MST: actual +3595; reached 0.5 T at 6s, back to entry at 60s, live exit 59.9 pts/lot; with BE0 -15 (change -3610)
- 2026-12-10 NY-NODE trade 141 (9 lots), exit 15:08 UTC = 08:08 MST: actual -16510; reached 0.5 T at 63s, back to entry at 76s, live exit -91.7 pts/lot; with BE0 -45 (change +16465)
- 2026-12-10 NY-NODE trade 151 (9 lots), exit 15:30 UTC = 08:30 MST: actual +3319; reached 0.5 T at 89s, back to entry at 91s, live exit 18.4 pts/lot; with BE0 -45 (change -3364)
- 2026-12-10 NY-NODE trade 164 (9 lots), exit 14:33 UTC = 07:33 MST: actual +2385; reached 0.5 T at 825s, back to entry at 841s, live exit 13.2 pts/lot; with BE0 -45 (change -2430)
- 2026-12-10 NY-NODE trade 170 (18 lots), exit 17:00 UTC = 10:00 MST: actual -15840; reached 0.5 T at 6s, back to entry at 32s, live exit -44.0 pts/lot; with BE0 -90 (change +15750)
- 2026-12-10 NP-DOW trade 175 (9 lots), exit 18:45 UTC = 11:45 MST: actual +3420; reached 0.5 T at 820s, back to entry at 899s, live exit 19.0 pts/lot; with BE0 -45 (change -3465)
- 2026-12-11 NY-NODE trade 224 (9 lots), exit 14:33 UTC = 07:33 MST: actual -1049; reached 0.5 T at 153s, back to entry at 155s, live exit -5.8 pts/lot; with BE0 -45 (change +1004)
- 2026-12-11 NY-BOLL trade 234 (3 lots), exit 14:56 UTC = 07:56 MST: actual -55; reached 0.5 T at 24s, back to entry at 158s, live exit -0.9 pts/lot; with BE0 -15 (change +40)
- 2026-12-11 NY-BOLL trade 238 (3 lots), exit 15:26 UTC = 08:26 MST: actual +1205; reached 0.5 T at 13s, back to entry at 101s, live exit 20.1 pts/lot; with BE0 -15 (change -1220)

CAUTION: one week, path replay, the 10 Dec NODE string drives the total; exact BE0 cells decide.