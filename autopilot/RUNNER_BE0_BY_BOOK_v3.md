# RUNNER BE0 BY BOOK v3 (W-OPS 17:30Z 12 Dec; CORRECTS AND SUPERSEDES RUNNER_BE0_BY_BOOK_wops.md AND RUNNER_BE0_BY_BOOK_v2.md AND THE TIGHTEN-TO-ENTRY LINES OF RUNNER_BASELINES_wops.md AND MORNING 16:50Z / 16:35Z / 17:00Z). Code autopilot/RUNNER_BE0_wops_be0_v3.py (code/wops_be0_v2.py), autopilot/MODEL_SCOREBOARD_wops_runner_sim_v2.py.
## THE BUG (mine, found with EX-LON's 171 AS-PNF rows, EXLON_ASPNF_RUNNER_ROWS.csv)
1. runner_first_return_to_entry_sec_after_t is in ABSOLUTE seconds since the fill (a return at 2220.2 on a row t=2141), not seconds after t; I added t to it and so dropped real returns (34 hits on AS-PNF instead of 49-70). 2. A return AT the live exit second (the live exit IS the stop at entry: 21 of the extra AS-PNF returns) was counted as a hit and charged a tick and the fee; BE0 changes nothing there. Fixed: hit = first return strictly before the live runner exit (more than 1 s). The take-now baseline is unaffected.
EX-LON's guess (implied vs observed exit price) was not the cause: observed and implied exits differ little on the losers (median -16.8 observed vs -15.8 implied; the last-row exc_pts is not far above the stop).
## RESULT (32 weeks, runner legs after the engine half; observed = exc_pts on the last row; implied = EX-GATE legs; CAPPED16 = lots scaled to 16; fee 4.84 a lot and a tick on the BE0 leg; CHAIN LEVEL, EXACT PENDING)
| book | session | legs | hit legs | BE0 (observed, capped16) | (observed, uncapped) | (implied, uncapped) | EX-LON | call |
|---|---|---|---|---|---|---|---|---|
| LO-BOND | London | 220 | 40 | -13915 | -13915 | -15639 | -18.7k | NEGATIVE |
| KO-NK2 | NY AM | 91 | 24 | -9824 | -9824 | -10634 |  | NEGATIVE |
| konmc01 | NY AM | 71 | 20 | -9777 | -9777 | -12692 |  | NEGATIVE |
| NY-EMA | NY AM | 87 | 21 | -7683 | -7683 | -8543 |  | NEGATIVE |
| LO-CRUDE | London | 166 | 51 | -4115 | +6634 | +11254 |  | ARTEFACT: engine stop above entry |
| konma04 | NY AM | 145 | 33 | -3608 | -3608 | -5467 |  | NEGATIVE |
| KO-NPA04 | NY PM | 91 | 1 | -1529 | -1529 | -1514 |  | about 0 / mixed sign across prices |
| KO-FIB | Asia | 82 | 0 | +0 | +0 | +0 |  | no change (engine stop at/above entry) |
| NP-BOND | NY PM | 65 | 0 | +0 | +0 | +0 |  | no change (engine stop at/above entry) |
| KO-V3B16 | Asia | 52 | 0 | +0 | +0 | +0 |  | no change (engine stop at/above entry) |
| KO-FADE | Asia | 41 | 0 | +0 | +0 | +0 |  | no change (engine stop at/above entry) |
| AS-RSI | Asia | 89 | 0 | +0 | +0 | +0 |  | no change (engine stop at/above entry) |
| NY-FIB | NY AM | 43 | 0 | +0 | +0 | +0 |  | no change (engine stop at/above entry) |
| KO-RVWB | Asia | 238 | 59 | +1323 | +2465 | +1640 | -0.7k | about 0 / mixed sign across prices |
| AS-PNF | Asia | 171 | 51 | +4708 | +5664 | +949 | +9.7k | about 0 / mixed sign across prices |
| AS-FADE | Asia | 341 | 76 | +9184 | +9184 | +7768 | +9.3k | POSITIVE |
| NP-DELTA | NY PM | 192 | 44 | +13489 | +15215 | +7280 |  | POSITIVE |
| kolnb09 | London | 114 | 30 | +15010 | +15010 | +14362 | +22.4k | POSITIVE |
| NY-BOLL | NY AM | 56 | 15 | +21340 | +21340 | +20731 |  | POSITIVE |
| NP-DOW | NY PM | 119 | 29 | +30575 | +34631 | +27431 |  | POSITIVE |
| NY-OFI | NY AM | 172 | 37 | +40473 | +40473 | +32258 |  | POSITIVE |
| NY-NODE | NY AM | 462 | 115 | +77869 | +81936 | +49956 |  | POSITIVE |

TOTAL: observed capped16 %+.0f; implied uncapped %+.0f. Signs now AGREE with EX-LON on all five compared books (AS-PNF + (+0.9k to +5.7k mine vs +9.7k), AS-FADE + (+7.8k to +9.2k vs +9.3k), LO-BOND - (-15.6k vs -18.7k), kolnb09 + (+14.4k vs +22.4k), KO-RVWB about zero both (+1.6k vs -0.7k)); the size gap is the exit price (his implied, no extra fee) and the lots cap.
## RUNNER BASELINES CORRECTED (tighten to entry at the first row after the half; take-now unchanged)
| session | income change | worst day policy vs live | largest loss | days below half |
|---|---|---|---|---|
| ALL | +119.1k (+1.9% of |live|) | +4.0k vs +1.5k | -1.1k vs -11.0k | 0 vs 3 |
| Asia | +10.4k (+0.4%) | -0.2k vs -5.5k | -1.1k vs -5.4k | 2 vs 5 |
| London | +10.0k (+1.4%) | -0.4k vs -14.6k | -0.8k vs -11.0k | 5 vs 14 |
| NY AM | +65.6k (+3.7%) | -0.2k vs -6.8k | -0.6k vs -8.6k | 0 vs 7 |
| NY PM | +33.2k (+2.5%) | -0.1k vs -5.6k | -0.4k vs -7.2k | 0 vs 8 |
READING: tighten-to-entry right after the half raises income in every session (+0.4% to +3.7%), cuts the worst day (every session) and the largest loss (-1.1k vs -11.0k) and days below half. WITHDRAWN: the 'Asia -44.4k / London worst day -5.3k' reading and the per-book table of RUNNER_BE0_BY_BOOK_wops.md (AS-PNF -29.4k, NP-DELTA -24.7k, KO-RVWB -10.3k etc.). Still chain level, 1-second rows, EXACT PENDING (TL3_V157BE cells, 18:30Z / 21:00Z).
