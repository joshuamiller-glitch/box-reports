# WALKBACK LABEL PROFILE (W-OPS, 19:27Z box clock, 12 Dec 2026; code/walkback_label_profile_wops.py; weekly csv autopilot/WALKBACK_LABEL_PROFILE_WOPS.csv; read from the 12-month label parquet files /mnt/l2/l2vast/_exgate_v157_lead/pm7/WEEKS_<YYYYMMDD>_LABELS_v7_{AS,LO,NY,NP}.parquet; research only)
COUNTS VERIFIED (rows from the parquet metadata and again by reading every file; trades = distinct trade_id per weekly file): ASIA 3,757 trades / 9,395,323 rows; LONDON 1,507 / 3,359,551; NY AM 4,018 / 2,421,743; NY PM 1,466 / 2,383,971; TOTAL 10,748 trades / 17,560,588 rows: ALL MATCH EX-GATE; 54 weekly files per session (Mondays 2025-12-01 to 2026-12-07; EX-GATE's '53 weeks' counts 53 full weeks plus the live week).

## THE PERFECT-MANAGER GAP BY SESSION (12 months; GROSS points x lots x $20 of the LABELS columns perfect_exit_pnl_points and live_exit_pnl_points, per lot points; NO fees; the realistic perfect manager (5-second decisions, next print); the live exit = the engine's own exit at the Sunday cap lots): THE DENOMINATOR OF EVERY CAPTURE NUMBER
| session | weeks | trades | rows | live gross $ | perfect gross $ | GAP $ (perfect minus live) | gap per week: median (min to max) | 1% OF THE GAP = $ per week | tighten rows | exit_all rows | book_part rows |
|---|---|---|---|---|---|---|---|---|---|---|---|
| ASIA | 54 | 3,757 | 9,395,323 | 1,171,318 | 11,450,225 | 10,278,907 | 193,630 (50,899 to 318,443) | 1,904 | 28,866 | 3,757 | 2,678 |
| LONDON | 54 | 1,507 | 3,359,551 | 229,201 | 2,553,015 | 2,323,814 | 39,393 (1,630 to 90,110) | 430 | 6,629 | 1,507 | 860 |
| NY AM | 54 | 4,018 | 2,421,743 | 688,700 | 7,034,615 | 6,345,915 | 123,345 (19,830 to 175,516) | 1,175 | 18,548 | 4,018 | 2,340 |
| NY PM | 54 | 1,466 | 2,383,971 | 222,898 | 3,323,635 | 3,100,737 | 55,505 (16,935 to 97,627) | 574 | 9,011 | 1,466 | 1,029 |

READ: THE PERFECT MANAGER'S GAP IS LARGE (Asia perfect 11.5M against live 1.2M over 12 months: about 10x) BECAUSE IT KNOWS THE BEST SECOND OF EVERY TRADE: CAPTURE IS THE SHARE OF THAT GAP A MODEL CLOSES; a capture of a few percent is still real money (1 percent of the Asia gap is about 1.9k a week); EVERY POST STATES THE DOLLARS NEXT TO THE CAPTURE. The gap is gross; the scoreboard's income and dollars-vs-engine columns are net of fees (4.84 per lot) and carry the trades' own exits.
